# 6. 일상 운영 점검 및 트러블슈팅 Runbook

> **대상**: ALLSEER 운영자 전원 | **권장 점검 주기**: 매일 오전 출근 직후 1분 + 주 1회 디스크/로그 점검

이 장은 시스템 구축이 끝난 뒤 매일 안전하게 운영하기 위한 **체크리스트**, **장애 대응 절차**, 그리고 **이 매뉴얼을 GitBook 웹사이트로 5분 만에 공개하는 방법**을 정리합니다.

---

## 1. 매일 아침 1분 점검 루틴

1. **Discord 채널 확인 (`03:15 KST` 정기 카드)**:
   - `WEB`, `DB`, `FTPS` 3대 모두 `[정상]` 카드가 도착했는지 확인합니다.
   - `[주의]` 또는 `[긴급]` 카드가 떴다면 **신규 취약점(Auto-Diff)**인지, **결과 수신 지연(`audit-stale`)**인지 확인합니다.
2. **관제 웹 접속 (`http://10.0.0.1:5000`, WireGuard VPN ON)**:
   - 관리 서버 `3/3` 최신 날짜 반영 및 `진단 실패 0건` 여부를 확인합니다.

### 한 줄 일괄 상태 점검 명령어 (운영자 PC · VPN ON)

```bash
ssh <USER>@10.0.0.1 'ls -ld /var/lib/allseer/diag/store/{web,db,ftps}/latest; tail -n 12 ~/allseer_alert/logs/audit_alert.log'
```

---

## 2. 주간 디스크·로그 보관(Retention) 점검

저사양 서버에서 로그가 쌓여 디스크가 가득 차는 사고를 막기 위해 주 1회 용량을 확인합니다.

```bash
ssh <USER>@10.0.0.1 'df -h /; du -sh /var/lib/allseer/diag/store /var/log/remote 2>/dev/null'
```

- **rsyslog 원격 로그**: `/etc/logrotate.d/rsyslog-remote` (`monthly`, `rotate 13`, `gzip` 압축) 자동 순환
- **권장 운영 정책**: 상세 원본 로그는 30~90일 보관 후 정리하고, 일별 위험도 요약 지표만 장기 보관

---

## 3. 알려진 아키텍처 한계 및 고도화 방향 (Hub SPOF)

현재 WireGuard Hub-and-Spoke 구조에서는 중앙 Hub(`10.0.0.1`)가 다운되면 `WEB(10.0.0.2) → DB(10.0.0.3:3306)` 통신도 함께 중단됩니다. (단일 장애점, SPOF)

- **단기 대응**: Hub 헬스체크 모니터링 및 AWS 스냅샷 정기 백업 유지
- **장기 고도화**:
  1. 서비스 트래픽(`WEB ↔ DB`)을 동일 VPC 사설망 또는 직접 Peer로 분리해 관리망(Hub) 장애와 격리
  2. 예비 Hub(Active-Standby) 이중화 구성

---

## 4. 이 매뉴얼을 GitBook에 5분 만에 연결하는 방법

이 폴더(`gitbook_manual/`)는 이미 GitBook 공식 규격(`.gitbook.yaml`, `SUMMARY.md`, `README.md`, `docs/*.md`)에 맞춰 구성되어 있습니다.

1. **GitHub 저장소에 업로드**:
   - 팀 GitHub 저장소(예: `ALLSEER`)에 `gitbook_manual/` 폴더(또는 루트에 파일 배치)를 `main` 브랜치로 Push합니다.
2. **GitBook 계정 생성 및 Space 생성**:
   - [https://www.gitbook.com](https://www.gitbook.com)에 GitHub 계정으로 무료 로그인 → **New Space** 생성.
3. **Git Sync 연결**:
   - 좌측 하단 **Configure Git Sync** 클릭 → GitHub 저장소와 브랜치(`main`) 선택.
   - 프로젝트 디렉터리(Project directory)를 `gitbook_manual`로 지정(루트에 올렸다면 비워둠) → **Sync** 완료.
4. **공개 링크 공유**:
   - 우측 상단 **Share → Publish to the web** 활성화 → 생성된 `https://<팀명>.gitbook.io/allseer` URL을 최종 발표 PPT 마지막 슬라이드(QR코드)와 개인 포트폴리오에 첨부합니다.

> **팁**: 이후 GitHub에서 마크다운 파일만 수정하고 Push하면 GitBook 웹사이트에 자동으로 반영됩니다.
