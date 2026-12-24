# 1. 사전 준비 및 WireGuard 망 분리

> **담당**: 곽용민 · 엄정필 (검증: 오현석 · 김지훈) | **대상**: 4대 서버 전체 (`10.0.0.1~4`) 및 운영자 PC (`10.0.0.11~16`)

이 장에서는 외부 관리망(Tailscale) 의존을 제거하고, **자체 구축 WireGuard Hub-and-Spoke 사설망(`10.0.0.0/24`)**과 **동서 격리(FTPS → DB·WEB 차단)**를 구성하는 절차를 다룹니다.

---

## Step 1. AWS EC2 및 보안 그룹(Security Group) 사전 준비

### 목표
외부 공격면을 WEB `80/443`과 Hub `51820/udp`로만 최소화하고, DB 서버에는 공인 IP를 부여하지 않습니다.

| 서버 | 인바운드 허용 (외부 공인망) | 인바운드 허용 (WireGuard `wg0` 내부) |
| --- | --- | --- |
| **Hub (`10.0.0.1`)** | `51820/udp` (WireGuard) | `22/tcp`, `6514/tcp` (`10.0.0.2~4` 전용), `5000/tcp` |
| **WEB (`10.0.0.2`)** | `80/tcp`, `443/tcp` | `22/tcp` |
| **DB (`10.0.0.3`)** | **전면 차단 (공인 IP 미할당)** | `22/tcp`, `3306/tcp` (`10.0.0.2` 전용) |
| **FTPS (`10.0.0.4`)** | **전면 차단 (전 포트 filtered)** | `22/tcp`, `21/tcp`, `50000-50100/tcp` |

---

## Step 2. WireGuard Hub 및 10노드 피어 연결

### 목표
중앙 관제 서버(`10.0.0.1`)를 Hub로 설정하고, 3대 운영 서버(`10.0.0.2~4`)와 6명의 운영자 PC(`10.0.0.11~16`)를 `/32` 피어로 연결합니다.

### 실행 명령어

```bash
# Ubuntu 24.04 공통 패키지 설치
sudo apt-get update && sudo apt-get install -y wireguard

# 키 쌍 생성 (개인키는 절대 외부 공유 금지)
umask 077 && wg genkey | tee private.key | wg pubkey > public.key
```

<!-- 담당자 보강 (곽용민): /etc/wireguard/wg0.conf Hub 및 Spoke 설정 예시(키는 <REDACTED> 처리)와 sysctl net.ipv4.ip_forward=1 활성화 명령을 보강해 주세요. -->

### 정상 출력 확인 (Hub `10.0.0.1`)

```bash
sudo wg show wg0
```

- 3대 서버(`10.0.0.2/32`, `10.0.0.3/32`, `10.0.0.4/32`) 및 운영자 PC 피어의 `latest handshake`가 정상 갱신되면 연결 완료입니다.

---

## Step 3. 동서 격리 (FTPS → DB · WEB 차단)

### 목표
DMZ 성격의 FTPS 서버(`10.0.0.4`)가 침해되더라도 내부 DB(`10.0.0.3`)나 WEB(`10.0.0.2`)으로 수평 이동(Lateral Movement)하지 못하도록 Hub에서 라우팅을 차단합니다.

### 실행 명령어 (Hub `10.0.0.1`)

```bash
# UFW 포워딩 차단 규칙을 허용 규칙 상단에 배치
sudo ufw route insert 1 deny in on wg0 out on wg0 from 10.0.0.4 to 10.0.0.3
sudo ufw route insert 2 deny in on wg0 out on wg0 from 10.0.0.3 to 10.0.0.4
sudo ufw route insert 3 deny in on wg0 out on wg0 from 10.0.0.4 to 10.0.0.2
sudo ufw route insert 4 deny in on wg0 out on wg0 from 10.0.0.2 to 10.0.0.4
```

### 정상 출력 확인

1. **차단 확인** (`FTPS 10.0.0.4`에서 실행):
   ```bash
   ping -c 3 10.0.0.3
   # 기대 결과: 3 packets transmitted, 0 received, 100% packet loss
   ```
2. **정상 서비스 허용 확인** (`WEB 10.0.0.2` → `DB 10.0.0.3:3306`):
   ```bash
   nc -zv -w 3 10.0.0.3 3306
   # 기대 결과: Connection to 10.0.0.3 3306 port [tcp/mysql] succeeded!
   ```
3. **DB 사설 IP 단독 바인딩 확인** (`DB 10.0.0.3`에서 실행):
   ```bash
   sudo ss -tnlp | grep 3306
   # 기대 결과: 10.0.0.3:3306 단독 LISTEN
   ```

---

## Step 4. 외부 공인망 포트 은닉 검증 (`nmap`)

### 목표
VPN을 끈 순수 외부망에서 관리 포트(`21, 22, 3306, 5000, 6514`)가 모두 `filtered`로 은닉되는지 확인합니다.

### 실행 명령어 (로컬 PC · **WireGuard VPN OFF 상태**)

```bash
nmap -Pn -p 21,22,80,443,3306,5000,6514 <WEB_공인IP> <HUB_공인IP> <FTPS_공인IP>
```

### 정상 출력 기준
- **WEB**: `80/tcp open`, `443/tcp open`, 나머지 전부 `filtered`
- **Hub / FTPS**: `21, 22, 80, 443, 3306, 6514` 전부 `filtered`

---

## 막혔을 때 (실전 트러블슈팅)

### 1) `ufw route deny`를 넣었는데도 FTPS → DB `ping`이 통과하는 문제
- **원인**: Ubuntu `/etc/ufw/before.rules` 43행의 `ufw-before-forward` 체인에 ICMP `echo-request ACCEPT`가 먼저 선언되어 있어, `ufw-user-forward`의 `DENY` 규칙보다 우선 평가됨.
- **해결**: `/etc/ufw/before.rules`의 `ufw-before-forward` 중 ICMP type `8` (`echo-request`)만 주석 처리(오류 제어용 type `3, 11, 12`는 유지) 후 `sudo ufw reload`.

### 2) WireGuard 전환 후 기존 Tailscale 잔존 데몬 주의
- **원인**: `tailscale down`만 실행하면 재부팅 후 `tailscaled`가 다시 올라오거나 구 `tailscale0` 방화벽 규칙이 남을 수 있음.
- **해결**: 전 서버 WireGuard SSH 접속을 검증한 뒤 `tailscale` 패키지를 완전 제거(`purge`)하고 `ip link show tailscale0` 미존재를 확인.
