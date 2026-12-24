# ALLSEER 구축 및 운영 매뉴얼

**ALLSEER**는 저사양 클라우드(AWS EC2 4대) 환경에서 **자체 WireGuard 망 분리 → KISA 67개 항목 정기 자동 진단 및 회귀 탐지(Auto-Diff) → 중앙 TLS 로그 수집 및 실시간 침입 탐지 → 단방향 Discord 경보 → 내부 전용 관제 웹**까지 한 번에 운영하는 경량 보안 자동화 시스템입니다.

---

## 이 매뉴얼의 대상과 전제 조건

완전 입문용 리눅스 교재가 아니라, **실무 인수인계용 구축·운영 매뉴얼(Runbook)** 기준으로 작성했습니다. 아래 기본 환경만 준비되어 있으면 각 장의 명령어를 순서대로 따라 하며 동일한 구조를 재현할 수 있습니다.

- **대상 독자**: AWS EC2 인스턴스 생성, SSH 공개키 접속, 기본 Linux 명령어(`sudo`, `systemctl`, `cron`) 사용이 가능한 엔지니어
- **운영체제**: Ubuntu 24.04 LTS (4대: Hub, WEB, DB, FTPS)
- **네트워크**: 외부 접점은 WEB `80/443`만 개방하고, 모든 관리·DB·로그 통신은 자체 WireGuard 사설망(`10.0.0.0/24`)으로 격리
- **문서 구성 원칙**: 모든 단계는 **목표 → 실행 명령어 → 정상 출력 확인 → 막혔을 때(실전 트러블슈팅)** 4단 구조로 통일했습니다.

---

## 전체 아키텍처

```mermaid
flowchart LR
    User["외부 사용자"] -->|"HTTPS 443 / HTTP 80"| WEB["WEB 서버<br/>10.0.0.2"]
    WEB -->|"TCP 3306 (WireGuard)"| DB["DB 서버<br/>10.0.0.3 (공인IP 없음)"]
    FTPS["DMZ-FTPS<br/>10.0.0.4"] -.->|"동서 격리 차단<br/>(UFW + before.rules)"| DB

    subgraph Central["중앙 관제 Hub (10.0.0.1)"]
        WG["WireGuard Hub<br/>UDP 51820"]
        RS["rsyslog TLS<br/>TCP 6514"]
        STORE["진단 저장소 & SQLite<br/>(allseer-read 읽기전용)"]
        ALERT["Discord 알림 엔진<br/>(1분 감시 / 03:15 정기)"]
        DASH["관제 웹 대시보드<br/>:5000 (VPN 전용)"]
    end

    WEB -->|"TLS 6514 로그 / 03:00 진단 Push"| RS
    DB -->|"TLS 6514 로그 / 03:00 진단 Push"| RS
    FTPS -->|"TLS 6514 로그 / 03:08 진단 Push"| RS
    RS --> ALERT
    STORE --> ALERT
    STORE --> DASH
    ALERT -->|"단방향 HTTPS Webhook"| DISCORD["Discord 보안 채널"]
```

---

## 서버 및 포트 기준표

| 역할 | 호스트명 | WireGuard IP | 대외 개방 포트 | 내부(VPN) 전용 포트 | 중요도 가중치 |
| --- | --- | --- | --- | --- | --- |
| **중앙 관제 Hub** | `rsyslog` | `10.0.0.1` | `51820/udp` (WG) | `22`, `6514` (rsyslog TLS), `5000` (관제 웹) | - |
| **웹 서버** | `ubuntu` | `10.0.0.2` | `80`, `443` | `22` | `1.2` |
| **DB 서버** | `ip-172-31-24-105` | `10.0.0.3` | **없음 (공인 IP 미할당)** | `22`, `3306` (`10.0.0.2` 전용) | `1.5` |
| **DMZ FTPS** | `dmz-ftps` | `10.0.0.4` | **없음 (전 포트 filtered)** | `22`, `21`, `50000-50100` | `1.0` |
| **운영자 PC (6인)** | `member1~6` | `10.0.0.11~16` | - | VPN 경유 관리 접속 | - |

---

## 챕터별 구성 및 작성 현황

| 장 | 문서 | 담당 파트 | 상태 |
| --- | --- | --- | --- |
| **1장** | [사전 준비 및 WireGuard 망 분리](docs/01-prerequisites-and-network.md) | 곽용민 · 엄정필 | 초안 구성 (상세 설정 보강 가능) |
| **2장** | [KISA 67개 자동 진단 및 Auto-Diff](docs/02-kisa-auto-audit.md) | 엄정필 · 곽용민 | 초안 구성 (스크립트 세부 보강 가능) |
| **3장** | [중앙 로그 수집(rsyslog TLS) 및 진단 DB](docs/03-central-logging-and-db.md) | 김찬우 · 곽용민 | 초안 구성 (수집기 세부 보강 가능) |
| **4장** | **[단방향 Discord 보안 알림 엔진](docs/04-discord-alert-guide.md)** | **오현석** | **작성 완료 (표준 양식 레퍼런스)** |
| **5장** | [통합 관제 웹 대시보드](docs/05-dashboard.md) | 김지훈 · 전성진 | 초안 구성 (배포 명령 보강 가능) |
| **6장** | [일상 운영 점검 및 트러블슈팅 Runbook](docs/06-operations-and-troubleshooting.md) | 팀 공통 | 작성 완료 (GitBook 배포 가이드 포함) |

> **팀원 안내**: [4장 단방향 Discord 보안 알림 엔진](docs/04-discord-alert-guide.md)이 완성된 표준 예시입니다. 각자 담당 장에서 `<!-- 담당자 보강 -->` 표시가 붙은 구간만 실제 서버 설정값으로 채우면 전체 매뉴얼이 완성됩니다.
