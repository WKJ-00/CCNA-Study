# CCNA 공부 기록

CCNA 200-301 v1.1 시험을 준비하면서 배운 내용과 실습을 정리하는 저장소입니다.

- **목표:** 2027년 2월 2일 이전 응시 (v1.1)

## 구성

| 위치 | 내용 |
|---|---|
| [notes](notes) | 주제별 개념 정리 |
| [labs](labs) | 실습 토폴로지, 설정, 문제 해결 기록 |
| [mistakes.md](mistakes.md) | 틀렸거나 헷갈린 것 모음 |

## 진도

<!--
사용법: 끝낸 항목은 [ ] 를 [x] 로 바꾸고, 노트를 썼다면 링크를 겁니다.
예)  - [x] 2.1 [VLAN과 VLAN 간 통신](notes/vlan.md)
이 안내문은 GitHub 화면에는 보이지 않습니다.
-->

### 1. Network Fundamentals (20%)

- [x] 1.1 [네트워크 장비의 역할 (라우터, 스위치, 방화벽/IPS, AP, 컨트롤러, PoE)](notes/network-devices.md) (2026-12-30 완료)
- [x] 1.2 [토폴로지 구조 (2계층, 3계층, 스파인-리프, WAN, SOHO, 클라우드)](notes/topology-logic.md) (2026-12-31 완료)
- [X] 1.3 [인터페이스와 케이블 종류](notes/interface&cable.md) (2027-01-02 완료)
- [X] 1.4 [인터페이스/케이블 문제 (충돌, 에러, duplex·speed 불일치)](notes/interface&cable.md) (2027-01-02 완료)
- [ ] 1.5 TCP와 UDP 비교
- [ ] 1.6 IPv4 주소 설정과 서브네팅
- [ ] 1.7 사설 IPv4 주소
- [ ] 1.8 IPv6 주소와 프리픽스 설정
- [ ] 1.9 IPv6 주소 유형
- [ ] 1.10 PC의 IP 설정 확인 (Windows, macOS, Linux)
- [ ] 1.11 무선 기본 원리
- [ ] 1.12 가상화 기초 (VM, 컨테이너, VRF)
- [ ] 1.13 스위칭 개념 (MAC 학습, 플러딩, MAC 주소 테이블)

### 2. Network Access (20%)

- [ ] 2.1 VLAN과 VLAN 간 통신
- [ ] 2.2 트렁크, 802.1Q, 네이티브 VLAN
- [ ] 2.3 CDP와 LLDP
- [ ] 2.4 EtherChannel (LACP)
- [ ] 2.5 Rapid PVST+ (루트, 포트 역할/상태, PortFast, 보호 기능)
- [ ] 2.6 Cisco 무선 구조와 AP 모드
- [ ] 2.7 WLAN 구성 요소 연결 (AP, WLC, 포트, LAG)
- [ ] 2.8 장비 관리 접속 (콘솔, Telnet, SSH, HTTP/HTTPS, TACACS+/RADIUS)
- [ ] 2.9 GUI로 WLAN 설정하기

### 3. IP Connectivity (25%)

- [ ] 3.1 라우팅 테이블 읽기
- [ ] 3.2 라우터의 포워딩 결정 방식
- [ ] 3.3 IPv4/IPv6 정적 라우팅 (디폴트, 네트워크, 호스트, 플로팅)
- [ ] 3.4 단일 영역 OSPFv2
- [ ] 3.5 FHRP 개념

### 4. IP Services (10%)

- [ ] 4.1 NAT (정적, 풀)
- [ ] 4.2 NTP
- [ ] 4.3 DHCP와 DNS의 역할
- [ ] 4.4 SNMP
- [ ] 4.5 Syslog (facility, severity)
- [ ] 4.6 DHCP 클라이언트와 릴레이
- [ ] 4.7 QoS PHB
- [ ] 4.8 SSH 원격 접속
- [ ] 4.9 TFTP와 FTP

### 5. Security Fundamentals (15%)

- [ ] 5.1 보안 핵심 개념
- [ ] 5.2 보안 프로그램 요소
- [ ] 5.3 로컬 비밀번호로 장비 접근 제어
- [ ] 5.4 비밀번호 정책
- [ ] 5.5 IPsec VPN (원격 접속, 사이트 간)
- [ ] 5.6 ACL
- [ ] 5.7 2계층 보안 (DHCP 스누핑, DAI, 포트 보안)
- [ ] 5.8 AAA 비교
- [ ] 5.9 무선 보안 프로토콜 (WPA, WPA2, WPA3)
- [ ] 5.10 GUI로 WPA2 PSK WLAN 설정

### 6. Automation and Programmability (10%)

- [ ] 6.1 자동화가 네트워크 관리에 주는 영향
- [ ] 6.2 전통적 네트워크와 컨트롤러 기반 네트워크 비교
- [ ] 6.3 컨트롤러 기반/소프트웨어 정의 구조
- [ ] 6.4 네트워크 운영의 생성형·예측형 AI와 머신러닝
- [ ] 6.5 REST API
- [ ] 6.6 구성 관리 도구 (Ansible, Terraform)
- [ ] 6.7 JSON 데이터 읽기
