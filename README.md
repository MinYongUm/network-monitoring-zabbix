# network-monitoring-zabbix

Cisco ACI, IOS, NX-OS 및 EVE-NG 홈 서버를 대상으로 Zabbix + PostgreSQL + Grafana 스택을 사용하여
네트워크 메트릭을 수집하고 시각화하는 프로젝트입니다.

> 본 프로젝트는 [network-monitoring-telegraf](https://github.com/MinYongUm/network-monitoring-telegraf) 와
> 동일한 수집 대상을 다른 방식으로 구현하여 비교합니다.<br>
> 비교 결과는 [docs/comparison-with-telegraf.md](docs/comparison-with-telegraf.md) 를 참고하십시오.


## 목차

- [스택 구성](#스택-구성)
- [프로젝트 구조](#프로젝트-구조)
- [수집 대상](#수집-대상)
- [Grafana 대시보드](#grafana-대시보드)
- [관련 프로젝트](#관련-프로젝트)


## 스택 구성

```
Zabbix Server (SNMP 폴링 + External Check) → PostgreSQL (저장) → Grafana (시각화)
     ↑
aci_externalcheck.py (External Check 스크립트)
     └── ACI APIC REST API 호출 → Zabbix Item 값 반환
```

| 컴포넌트 | 이미지 | 역할 |
|---|---|---|
| Zabbix Server | zabbix/zabbix-server-pgsql:7.0 + Python3 | SNMP 폴링 및 External Check 실행 |
| PostgreSQL | postgres:15-alpine | 수집 메트릭 및 이벤트 저장 |
| Zabbix Web | zabbix/zabbix-web-nginx-pgsql:7.0 | Web UI (템플릿 임포트 / 호스트 등록) |
| Grafana | grafana/grafana:10.4.2 | 대시보드 시각화 |


## 프로젝트 구조

```
network-monitoring-zabbix/
├── docker-compose.yml              # 스택 전체 구성 정의
├── Dockerfile.zabbix-server        # Python3 추가 커스텀 이미지
├── .env.example                    # 환경변수 템플릿 (실제 값 미포함)
├── .env                            # 실제 환경변수 (Git 추적 제외)
├── .gitignore                      # Git 추적 제외 목록
├── README.md                       # 프로젝트 개요 (본 문서)
├── INSTALL.md                      # 설치 및 실행 가이드
├── zabbix/
│   ├── scripts/                    # External Check 스크립트
│   │   ├── aci_externalcheck.py    # ACI APIC REST API 수집
│   │   └── requirements.txt        # Python 패키지 의존성
│   ├── alertscripts/               # 알림 스크립트
│   │   └── slack_notify.sh         # Slack 알림
│   └── templates/                  # Zabbix XML 템플릿
│       ├── zbx_cisco_ios_snmp.xml  # Cisco IOS SNMPv3 템플릿
│       ├── zbx_cisco_nxos_snmp.xml # Cisco NX-OS SNMPv3 템플릿
│       └── zbx_eveng_agent2.xml    # EVE-NG Agent2 템플릿
├── grafana/
│   ├── provisioning/
│   │   ├── datasources/
│   │   │   └── zabbix.yml          # Zabbix 데이터소스 자동 프로비저닝
│   │   ├── dashboards/
│   │   │   └── dashboard.yml       # 대시보드 자동 로드 설정
│   │   └── plugins/
│   │       └── zabbix.yml          # alexanderzobnin-zabbix-app 활성화
│   └── dashboards/
│       ├── aci_fabric.json         # ACI Fabric 대시보드
│       ├── snmp_traffic.json       # 인터페이스 트래픽 대시보드
│       └── homelab.json            # 홈 서버 시스템 대시보드
└── docs/
    ├── template-import-guide.md    # Zabbix 템플릿 임포트 및 호스트 등록 가이드
    └── comparison-with-telegraf.md # Telegraf 구현과의 비교 분석
```


## 수집 대상

| 대상 | 프로토콜 | 수집 항목 |
|---|---|---|
| Cisco ACI APIC | REST API (HTTPS) | Fault(severity별), Health Score, Node 상태 |
| Cisco IOS | SNMPv3 (AuthPriv) | 인터페이스 트래픽(BPS/PPS), 에러 카운터, 링크 상태 |
| Cisco NX-OS | SNMPv3 (AuthPriv) | 인터페이스 트래픽, 에러 카운터, CPU |
| EVE-NG 홈 서버 | Zabbix Agent2 (TCP 10050) | CPU, 메모리, 디스크, 네트워크 I/O |

### SNMPv3 설정 기준

- 인증 모드: AuthPriv
- 인증 알고리즘: SHA
- 암호화 알고리즘: AES (AES-128)


## Grafana 대시보드

스택 기동 후 아래 대시보드가 자동으로 프로비저닝됩니다.

| 대시보드 | 파일 | 주요 패널 |
|---|---|---|
| ACI Fabric | aci_fabric.json | Fault(severity별 집계), Fabric Health Score, Node Up/Down |
| SNMP Traffic | snmp_traffic.json | 인터페이스 BPS/PPS, 에러율, 링크 상태 |
| Homelab | homelab.json | CPU, 메모리, 디스크 사용률, 네트워크 I/O |


## 관련 프로젝트

- [network-monitoring-telegraf](https://github.com/MinYongUm/network-monitoring-telegraf) — 동일 수집 대상의 TIG 스택 구현