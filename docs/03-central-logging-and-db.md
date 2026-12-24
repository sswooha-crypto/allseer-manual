# 3. 중앙 로그 수집(rsyslog TLS) 및 진단 DB

> **담당**: 김찬우 · 곽용민 (WEB·DB 포워더: 오현석) | **대상**: 중앙 관제 서버 Hub (`10.0.0.1`)

이 장에서는 3대 서버의 시스템·웹·DB·탐지 로그를 **TLS 6514 암호화 채널**로 중앙 서버에 모으고, 정기 진단 결과를 **SQLite + 최소 권한 읽기 그룹(`allseer-read`)**으로 관리하는 구조를 설명합니다.

---

## Step 1. 중앙 rsyslog TLS (`10.0.0.1:6514`) 수신 및 로테이션

### 목표
- 모든 서버 로그를 사설 CA 기반 `x509/name` 상호 검증 TLS(`6514/tcp`)로 중앙 수집합니다.
- 원본 로그는 서버 로컬에도 유지하고 중앙(`/var/log/remote/<HOST>/`)에 복제 저장합니다.
- 중앙 서버에 `logrotate`(`monthly`, `rotate 13`, `0640 syslog adm`)를 적용해 디스크 고갈을 막습니다.

### 실행 명령어 (WEB·DB 포워더 적용 예시)

```bash
# WEB 서버(10.0.0.2) 적용
sudo ./scripts/common/setup_log_forwarder.sh --role web --collector 10.0.0.1 --proto tls --port 6514 --apply

# DB 서버(10.0.0.3) 적용 (MariaDB server_audit 플러그인 연동 포함)
sudo ./scripts/common/setup_log_forwarder.sh --role db --collector 10.0.0.1 --proto tls --port 6514 --apply
```

### 정상 출력 확인 (Hub `10.0.0.1`)

```bash
# 6514 포트 LISTEN 및 3대 서버 ESTAB 세션 확인
sudo ss -tnlp | grep 6514
sudo ss -tn | grep 6514

# 서버별 원격 로그 디렉터리 수신 확인
ls -la /var/log/remote/
```

<!-- 담당자 보강 (곽용민): 사설 CA 및 CN/SAN=IP:10.0.0.1 인증서 발급 명령과 /etc/rsyslog.d/ 수신 설정 핵심 블록을 추가해 주세요. -->

---

## Step 2. 실시간 침입 탐지 모듈 (`allseer-detect`)

### 목표
WEB 서버에서 웹쉘 업로드·실행(`www-data`의 `execve`)·파일 변조를 커널 및 시그니처 수준으로 탐지해 중앙 rsyslog로 전송합니다.

- **`auditd`**: 커널 레벨에서 `uid=33` (`www-data`)의 `execve` 시스템콜 즉시 기록
- **`allseer-detect` 실행 주기**:
  - `YARA` · `auditd` 파서: **5분 주기** (`*/5 * * * *`)
  - `AIDE` 파일 무결성 점검: **매시 17분** (`17 * * * *`)

<!-- 담당자 보강 (김찬우): allseer-detect 설치 경로, auditctl -l 핵심 룰, 테스트 스크립트 실행 명령을 추가해 주세요. -->

---

## Step 3. 중앙 진단 저장소 및 SQLite (`allseer-read` 최소 권한)

### 목표
WEB·DB·FTPS에서 매일 새벽 Push된 진단 번들을 `/var/lib/allseer/diag/store/<asset>/latest`에 적재하고, SQLite 중앙 DB에 이력을 기록합니다.

### 설계 포인트: 왜 SQLite WAL 모드를 끄고 `allseer-read` 그룹을 썼는가?
- 알림 엔진(`ohs`)과 대시보드 API는 중앙 DB와 저장소에 **읽기 전용(`r-x`)** 권한만 가져야 합니다.
- SQLite에서 WAL(Write-Ahead Logging) 모드를 켜면 **읽기 전용 사용자도 `-wal`/`-shm` 파일에 쓰기 권한이 필요**해져 최소 권한 원칙과 충돌합니다.
- 따라서 WAL을 의도적으로 비활성화하고, 전용 그룹 `allseer-read`(`drwxr-x--- root:allseer-read`)로 안전한 읽기 격리를 유지했습니다.

<!-- 담당자 보강 (김찬우): 중앙 수신 서비스/스크립트 실행 명령, SQLite 스키마 위치, 그룹 권한 설정(setgid) 명령을 보강해 주세요. -->

---

## 막혔을 때 (실전 트러블슈팅)

### 1) `logger` 테스트 메시지가 중앙 서버에 안 보이는 문제
- **원인**: `logger` 기본 facility(`user.notice`)가 rsyslog 전송 필터와 맞지 않음.
- **해결**: `logger -p authpriv.info -t ALLSEER_TEST "message"`처럼 전송 대상 facility를 지정해 테스트.

### 2) WireGuard 전환 후 TLS 인증서 검증 실패
- **원인**: 기존 Tailscale IP(`100.80.209.27`)로 발급된 인증서가 WireGuard IP(`10.0.0.1`)와 불일치.
- **해결**: 기존 사설 CA를 유지한 채 `SAN=IP:10.0.0.1`로 서버 인증서를 재발급하고 포워더의 `StreamDriverPermittedPeers="10.0.0.1"`을 통일.
