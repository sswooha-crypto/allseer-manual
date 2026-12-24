# 4. 단방향 Discord 보안 알림 엔진 구축 가이드

> **담당**: 오현석 (Part 4) | **설치 대상**: 중앙 관제 서버 Hub (`10.0.0.1`) | **소요 시간**: 약 15분

이 장에서는 중앙 관제 서버(`10.0.0.1`)에 수집되는 **실시간 공격 탐지 로그**와 **매일 03:00 정기 KISA 진단 결과**를 Discord 전용 채널로 자동 통보하는 파이프라인을 구축합니다.

---

## 왜 Bot 토큰이 아닌 단방향 Webhook인가?

Discord 알림 방식에는 양방향 Bot과 단방향 Webhook 두 가지가 있습니다. ALLSEER는 보안성을 우선해 **단방향 HTTPS Webhook**만 사용합니다.

| 항목 | 양방향 Discord Bot | ALLSEER 단방향 Webhook |
| --- | --- | --- |
| 통신 방향 | Discord ↔ 중앙 서버 (양방향 명령 가능) | 중앙 서버 → Discord (단방향 POST 전용) |
| 탈취 시 피해 | 채팅방·토큰 탈취 시 방화벽 조작·원격 명령 위험 | 메시지 발송만 가능, 서버 제어 원천 불가 |
| 외부 의존성 | `discord.py` 등 외부 패키지·상시 데몬 필요 | **Python 3 표준 라이브러리(`urllib.request`) 전용** |
| 리소스 사용 | 메모리 상시 점유 | `cron` + `flock`으로 실행 후 즉시 종료 |

---

## 파일 구성

배포 디렉터리(`/home/<USER>/allseer_alert/`, 권한 `700`)에는 아래 3개 모듈만 배치합니다.

- `discord_notifier.py`: 공통 전송 모듈 (`.env` `600` 권한 검증, HTTPS Webhook 도메인 검사, SHA-256 300초 중복 차단, HTTP `429`/`5xx` 재시도, 실패 시 `logs/alert_failures.jsonl` 기록)
- `log_alert_watcher.py`: `/var/log/remote/` 실시간 공격 로그 감시기 (`inode + offset` 증분 읽기, `logrotate` 자동 리셋, 4종 파서 + 1분 다건 요약)
- `audit_alert.py`: `/var/lib/allseer/diag/store/` 정기 진단 결과·Auto-Diff 회귀·결과 미수신 지연 감시기

---

## Step 1. Discord 전용 채널과 Webhook URL 생성

### 목표
외부인 접근이 차단된 팀 내부 알림 채널을 만들고, 해당 채널 전용 Webhook URL을 발급받습니다.

### 절차
1. Discord 서버에서 보안 알림 전용 비공개 채널을 생성합니다. (예: `#보안-알림-테스트` 또는 `#보안-알림-운영`)
2. 채널 이름 옆 **톱니바퀴(채널 편집) → 연동 → 웹후크 → 새 웹후크**를 클릭합니다.
3. 이름을 `ALLSEER 보안알림`으로 지정하고 **웹후크 URL 복사**를 누릅니다.

> **주의**: 복사한 Webhook URL은 비밀번호와 같습니다. Git 저장소, 코드, 스크린샷, 채팅 기록에 절대 평문으로 남기지 마세요.

---

## Step 2. 중앙 서버 배포 및 `.env` 안전 격리 (`chmod 600`)

### 목표
로컬 코드를 중앙 관제 서버(`10.0.0.1`)로 복사하고, 소유자 외에는 읽을 수 없도록 권한을 잠급니다.

### 실행 명령어

로컬 PC에서 중앙 서버로 스크립트 3종을 전송합니다.

```bash
# 1) 중앙 서버에 전용 디렉터리 생성 (소유자 전용 700)
ssh <USER>@10.0.0.1 'mkdir -p ~/allseer_alert/{state,logs} && chmod 700 ~/allseer_alert'

# 2) 파이썬 모듈 3종 배포
scp discord_notifier.py log_alert_watcher.py audit_alert.py <USER>@10.0.0.1:~/allseer_alert/
```

중앙 서버에 접속한 뒤, `.env` 파일을 `600` 권한으로 생성합니다. (터미널 히스토리에 Webhook URL이 남지 않도록 `read -s` 사용)

```bash
ssh <USER>@10.0.0.1
read -s -p "Webhook URL 입력 후 Enter: " WH_URL && echo
umask 077 && printf 'DISCORD_WEBHOOK_URL=%s\nALLSEER_ALERT_COOLDOWN=300\n' "$WH_URL" > ~/allseer_alert/.env
unset WH_URL
ls -ld ~/allseer_alert ~/allseer_alert/.env
```

### 정상 출력 예시

```text
drwx------ 4 ohs ohs 4096 Dec 14 06:10 /home/ohs/allseer_alert
-rw------- 1 ohs ohs  169 Dec 14 06:10 /home/ohs/allseer_alert/.env
```

디렉터리가 `drwx------` (`700`), `.env`가 `-rw-------` (`600`)이면 정상입니다.

---

## Step 3. 3색 경보 실발송 및 300초 중복 방지 검증

### 목표
전송 모듈이 정상(`초록`) · 주의(`노랑`) · 긴급(`빨강`) 3단계 카드를 발송하고, 같은 이벤트가 300초 안에 다시 들어오면 자동으로 차단하는지 확인합니다.

### 실행 명령어

```bash
# 1) 실제 전송 없이 JSON 페이로드만 사전 검증
python3 ~/allseer_alert/discord_notifier.py --test-suite --dry-run

# 2) 실제 채널로 3색 카드 발송 (HTTP 204 확인)
python3 ~/allseer_alert/discord_notifier.py --test-suite

# 3) 직후 동일 명령 재실행 -> 3건 모두 deduplicated 확인
python3 ~/allseer_alert/discord_notifier.py --test-suite
```

### 정상 출력 예시

- 1차 실발송: `"status": "sent"`, `"http_status": 204`
- 2차 재실행(300초 이내): `"status": "deduplicated"` (Discord 채널에 중복 카드가 쌓이지 않음)

---

## Step 4. 최소 권한(`allseer-read`) 읽기 검증

### 목표
알림 계정이 중앙 진단 저장소(`/var/lib/allseer/diag/store`)를 **읽기만 가능하고 쓰기·삭제는 불가능**한지 확인합니다.

### 실행 명령어

```bash
# 1) 소속 그룹 확인 (allseer-read 포함 여부)
id

# 2) 3대 서버 최신 진단 결과 링크 읽기 확인
ls -ld /var/lib/allseer/diag/store/{web,db,ftps}/latest

# 3) 쓰기 차단 확인 (Permission denied가 정상)
touch /var/lib/allseer/diag/store/web/test_write 2>&1 || true
```

### 정상 출력 예시

```text
lrwxrwxrwx 1 root root 19 Dec 21 18:02 /var/lib/allseer/diag/store/db/latest -> 20261221T180053Z_db
lrwxrwxrwx 1 root root 21 Dec 21 18:08 /var/lib/allseer/diag/store/ftps/latest -> 20261221T180812Z_ftps
lrwxrwxrwx 1 root root 20 Dec 21 18:10 /var/lib/allseer/diag/store/web/latest -> 20261221T180819Z_web
touch: cannot touch '/var/lib/allseer/diag/store/web/test_write': Permission denied
```

---

## Step 5. 실시간 로그 감시 및 정기 진단 크론 등록

### 목표
- **실시간 공격 경보**: 매분(`* * * * *`) 중앙 rsyslog 로그(`/var/log/remote/`)를 증분 스캔
- **정기 진단 요약 및 지연 감시**: 매일 `03:15 KST` (`18:15 UTC`)에 3대 서버(`web,db,ftps`) 결과와 전일 대비 Auto-Diff를 집계해 발송
- 두 작업 모두 `flock -n` 잠금을 걸어 이전 실행이 안 끝났을 때 중복 실행되는 사고를 막습니다.

### 실행 명령어

먼저 `--dry-run`으로 3대 서버가 정상 판독되는지 확인합니다.

```bash
python3 ~/allseer_alert/audit_alert.py \
  --data-dir /var/lib/allseer/diag/store \
  --expected-assets web,db,ftps \
  --env ~/allseer_alert/.env \
  --dry-run
```

이상이 없으면 `crontab -e`로 아래 두 줄을 등록합니다. (중앙 서버 OS 시간대가 `UTC`인 기준)

```cron
# 1) 매분 실시간 공격 탐지 로그 감시 (allseer-detect, ModSecurity, SSH/FTPS 브루트포스, MariaDB DCL)
* * * * * /usr/bin/flock -n /home/<USER>/allseer_alert/state/watcher.lock /usr/bin/python3 /home/<USER>/allseer_alert/log_alert_watcher.py --once >> /home/<USER>/allseer_alert/logs/watcher.log 2>&1

# 2) 매일 03:15 KST (= 18:15 UTC) 정기 KISA 진단 요약 및 미수신 지연 감시
15 18 * * * /usr/bin/flock -n /home/<USER>/allseer_alert/state/audit.lock /usr/bin/python3 /home/<USER>/allseer_alert/audit_alert.py --data-dir /var/lib/allseer/diag/store --expected-assets web,db,ftps --env /home/<USER>/allseer_alert/.env >> /home/<USER>/allseer_alert/logs/audit_alert.log 2>&1
```

시연처럼 5초 단위로 즉시 반응이 필요할 때는 아래 연속 감시 모드를 사용합니다.

```bash
python3 ~/allseer_alert/log_alert_watcher.py --watch --interval 5
```

---

## 알림 중복 제거·요약 정책 한눈에 보기

| 상황 | 처리 방식 | 이유 |
| --- | --- | --- |
| 같은 규칙 + **같은** 파일/명령어가 300초 내 재발생 | `dedup_key` 일치 → **발송 차단(쿨다운)** | 알림 폭주 및 Discord Rate Limit(`429`) 방지 |
| 같은 규칙 + **다른** 파일/명령어가 별도 주기에 발생 | `dedup_key` 불일치 → **별개 경보 발송** | 서로 다른 공격 행위 누락 방지 |
| 같은 1분 스캔 주기 안에 동일 규칙 2건 이상 동시 발생 | **1장 요약 카드**로 압축 (`총 N건 요약` + 대상 목록 최대 5개) | AIDE·웹쉘 연속 명령 폭주 시 가독성 유지 |
| 원본 로그 보관 여부 | **삭제·생략 없음 (전량 원본 유지)** | 요약·쿨다운은 알림 발송 단계에만 적용, 사후 포렌식 보장 |

---

## 막혔을 때 (실전 트러블슈팅 4선)

실제 ALLSEER 구축·운영 중 겪고 해결한 4가지 사례입니다.

### 1) `latest/` 폴더에서 전날 진단 결과가 계속 읽히는 문제
- **증상**: 당일 03:00 진단이 정상 수신됐는데도 알림에 어제 날짜 결과가 표시됨.
- **원인**: `rsync`로 번들을 묶어 복사할 때 디렉터리 안 파일들의 `mtime`이 같아져, 파일 수정 시각 기준 정렬이 엉뚱한 파일을 선택함.
- **해결**: `audit_alert.py`가 파일 `mtime` 대신 JSON 내부의 `compared_at` 타임스탬프를 파싱해 최신 파일을 고르도록 수정.

### 2) 새벽 03:15에 예약한 크론이 낮 12:15에 실행되는 문제
- **증상**: 크론에 `15 3 * * *`을 넣었더니 한국 시각 `12:15`에 알림이 도착함.
- **원인**: AWS EC2 Ubuntu 기본 시스템 시간대가 `UTC` (`timedatectl` 확인).
- **해결**: `UTC` 기준 `15 18 * * *`으로 등록해 매일 한국 시각 `03:15` 정각에 발송되도록 고정.

### 3) `audit-stale:ftps` 58.8시간 수신 지연 경보가 실제 발동한 사례
- **증상**: 12/21 `03:15` 정기 알림에서 WEB·DB는 `[정상]`이었으나 FTPS만 `[긴급] 정기 진단 결과 수신 지연` 카드가 도착함.
- **원인**: FTPS 서버의 자동 전송 래퍼 설정 누락으로 `03:08` 타이머가 실행되지 않고 있었음.
- **해결**: FTPS 래퍼 수정 및 타이머 등록 후 `audit_alert.py --dry-run`으로 3대 전원 `[info]` 정상 복귀 확인. (**매일 03:15 정기 알림이 침묵 장애를 잡아내는 Heartbeat 역할을 실증한 사례**)

### 4) AIDE 무결성 점검 시 알림 카드가 9장씩 쏟아지던 문제
- **증상**: 패키지 갱신·파일 변경이 겹치면 같은 AIDE 규칙 경보가 한 번에 9~11장 연속 발송됨.
- **원인**: 단건 이벤트마다 Webhook POST를 개별 호출함.
- **해결**: `log_alert_watcher.py`에 `aggregate_alerts()`를 추가해 같은 주기 내 동일 규칙 다건을 1장(`총 9건 요약` + 대상 경로 목록)으로 압축하고, 카드 간 `0.4초` 간격을 두어 Discord `429` 차단 방지.
