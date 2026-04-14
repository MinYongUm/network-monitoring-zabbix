# 설치 및 실행 가이드

## 사전 요구사항

- Docker Engine 24.0 이상
- Docker Compose Plugin v2.0 이상
- EVE-NG 홈 서버에 Zabbix Agent2 바이너리 설치 (별도 절차, 아래 참조)


## 환경변수 설정

```bash
cp .env.example .env
```

`.env` 파일을 편집하여 실제 값 입력:

| 변수 | 설명 | 비고 |
|---|---|---|
| POSTGRES_USER | PostgreSQL 사용자명 | |
| POSTGRES_PASSWORD | PostgreSQL 비밀번호 | 12자 이상 권장 |
| POSTGRES_DB | PostgreSQL 데이터베이스명 | |
| ZABBIX_WEB_USER | Zabbix Web UI 관리자 계정 | 기본값: Admin (대소문자 구분) |
| ZABBIX_WEB_PASSWORD | Zabbix Web UI 비밀번호 | 초기값 zabbix → 반드시 변경 |
| GRAFANA_ADMIN_USER | Grafana 관리자 계정 | |
| GRAFANA_ADMIN_PASSWORD | Grafana 관리자 비밀번호 | 12자 이상 권장 |
| GRAFANA_SECRET_KEY | Grafana 세션 서명 키 | `openssl rand -base64 24` |
| APIC_URL | ACI APIC URL | https:// 포함 |
| APIC_USERNAME | APIC 계정명 | Read-only 계정 권장 |
| APIC_PASSWORD | APIC 비밀번호 | |
| SNMP_AUTH_USERNAME | SNMPv3 사용자명 | |
| SNMP_AUTH_PASSWORD | SNMPv3 SHA 인증 비밀번호 | 8자 이상 |
| SNMP_PRIV_PASSWORD | SNMPv3 AES 암호화 비밀번호 | 8자 이상 |
| SNMP_COMMUNITY | SNMPv2c 커뮤니티 문자열 | |


## 스택 기동

```bash
# 1. 이미지 빌드 및 컨테이너 기동
docker compose up -d --build

# 2. 기동 확인 (모든 서비스 healthy 상태 확인)
docker compose ps

# 3. Zabbix Server 로그 확인
docker compose logs zabbix-server

# 4. Grafana 로그 확인 (플러그인 설치 완료 여부)
docker compose logs grafana
```


## 접속 정보

| 서비스 | URL | 초기 계정 |
|---|---|---|
| Zabbix Web UI | http://localhost:8080 | Admin / zabbix (반드시 변경) |
| Grafana | http://localhost:3001 | .env GRAFANA_ADMIN_USER/PASSWORD |


## Zabbix 초기 설정 (Web UI)

스택 기동 후 Zabbix Web UI 에서 아래 순서로 설정:

### 1. 관리자 비밀번호 변경

```
User settings → Change password
```

### 2. SNMPv3 글로벌 매크로 등록

```
Administration → General → Macros
```

| 매크로 | 값 |
|---|---|
| {$SNMP_AUTH_USERNAME} | .env SNMP_AUTH_USERNAME 값 |
| {$SNMP_AUTH_PASSWORD} | .env SNMP_AUTH_PASSWORD 값 |
| {$SNMP_PRIV_PASSWORD} | .env SNMP_PRIV_PASSWORD 값 |
| {$SNMP_COMMUNITY} | .env SNMP_COMMUNITY 값 |

### 3. XML 템플릿 임포트

자세한 절차는 [docs/template-import-guide.md](docs/template-import-guide.md) 참조

```
Configuration → Templates → Import
```

임포트 순서:
1. `zabbix/templates/zbx_cisco_ios_snmp.xml`
2. `zabbix/templates/zbx_cisco_nxos_snmp.xml`
3. `zabbix/templates/zbx_eveng_agent2.xml`

### 4. 호스트 등록

```
Configuration → Hosts → Create Host
```

| 항목 | Cisco IOS | Cisco NX-OS | EVE-NG 서버 |
|---|---|---|---|
| 호스트명 | R1.lab.local | NX-LAB | EVE-NG |
| IP | 192.168.0.201 | 192.168.0.202 | 192.168.0.200 |
| 인터페이스 | SNMP (161/UDP) | SNMP (161/UDP) | Agent (10050/TCP) |
| 템플릿 | zbx_cisco_ios_snmp | zbx_cisco_nxos_snmp | zbx_eveng_agent2 |

### 5. Slack 알림 설정

```
Administration → Media types → Create media type
  Type: Script
  Script name: slack_notify.sh
  Script parameters:
    {ALERT.SENDTO}
    {ALERT.SUBJECT}
    {ALERT.MESSAGE}
```


## EVE-NG 홈 서버 Zabbix Agent2 설치

> **주의:** EVE-NG 서버(192.168.0.200)에 Docker 를 설치하면 EVE-NG 네트워크 충돌로
> 가상 장비 통신이 불가해질 수 있습니다. **반드시 바이너리 직접 설치**를 사용하십시오.

EVE-NG 서버에서 직접 실행:

```bash
# 1. Zabbix 저장소 등록 (Ubuntu 22.04 기준)
wget https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_7.0-2+ubuntu22.04_all.deb
dpkg -i zabbix-release_7.0-2+ubuntu22.04_all.deb
apt update

# 2. Agent2 설치
apt install -y zabbix-agent2

# 3. PSK 파일 생성 (암호화 키)
openssl rand -hex 32 > /etc/zabbix/zabbix_agent2.psk
chmod 640 /etc/zabbix/zabbix_agent2.psk
chown root:zabbix /etc/zabbix/zabbix_agent2.psk

# PSK 내용 확인 (Zabbix Web UI 에 등록 필요)
cat /etc/zabbix/zabbix_agent2.psk

# 4. Agent2 설정
cat > /etc/zabbix/zabbix_agent2.conf << 'EOF'
Server=<Zabbix_Server_IP>
ServerActive=<Zabbix_Server_IP>
Hostname=EVE-NG
TLSConnect=psk
TLSAccept=psk
TLSPSKIdentity=EVE-NG-PSK
TLSPSKFile=/etc/zabbix/zabbix_agent2.psk
EOF

# 5. Agent2 기동
systemctl enable zabbix-agent2
systemctl start zabbix-agent2
systemctl status zabbix-agent2
```

PSK 값을 Zabbix Web UI 호스트 Encryption 탭에 등록:
```
Configuration → Hosts → EVE-NG → Encryption
  Connections from host: PSK
  PSK identity: EVE-NG-PSK
  PSK: <cat /etc/zabbix/zabbix_agent2.psk 출력값>
```


## 스택 종료

```bash
docker compose down
```

데이터 볼륨 포함 삭제:
```bash
docker compose down -v
```