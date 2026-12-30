# 주제 이름
네트워크 장비와 역활
## 한 줄 요약
- Switch: MAC주소 기반 forwarding을 진행해주는 장비. (L2 기반)
- Router: 논리적, OR 물리적으로 분리된 망 사이를 지나는 패킷의 최적화된 경로를 지정해주는 기능을 수행해주는 장비 (L3 기반 = L3 switch 라고 부르기도 함)
- PoE: 이더넷 케이블에서 데이터와 같이 48V DC 전원을 같이 보내는 기술.
- Firewall: IP와 port기반의 접근 통제를 담당
- IPS: 허용된 traffic 내부의 악성 payload를 검출해, 능동적으로 차단함
- AP(Access Point): 무선 랜 서비스를 제공하는 접속 HUB
- SDN: 여러대의 AP, switch, router, virtual network의 설정을 한곳에서 정책, topology, security를 밀어 넣는, 제어의 역활을 담당한다.
<!-- 책을 덮고 친구에게 설명하듯 한두 문장으로 -->

## 핵심 개념

- switch는 full-duplex통신으로, port별로 전용대역폭이 존재한다 (이로 인해 port별 Collision Domain이 분리됨 (by physical)) 
- Router의 경우, 기존의 Collision Domain이 분리됨에, 추가로 BroadCast Domain이 분리된다. 즉, 이러한 요소로 인해, Router는 서로 다른 Network를 연결하는 Function을 가질 수 있게 된다.
- Switch와 Router를 비교를 하면 아래와 같다.

| 구분 | Switch | Router |
|---|---|---|
| 계층 | L2 | L3 |
| 전달 기준 | MAC 주소 | IP 주소 |
| 참조 테이블 | MAC address table | Routing table |
| Collision Domain | 포트별로 분리 | 포트별로 분리 |
| Broadcast Domain | 분리 안 됨 (VLAN으로 분리 가능) | 인터페이스별로 분리 |
| 주 역할 | 같은 네트워크 내 장비 연결 | 서로 다른 네트워크 연결 |

<img width="1374" height="1212" alt="KakaoTalk_20261230_213940748" src="https://github.com/user-attachments/assets/6574f6d8-7990-4cde-9c38-63beed3a1a02" />


## 명령어

```
sh ip interface brief : 두 port가 살아있는지 확인 (R1)
show mac address-table : MAC주소와 Port 확인 (SW1)
show ip route : Connect 여부 확인 (R1)
```

## 확인 방법
<img width="2069" height="961" alt="스크린샷 2026-12-30 220034" src="https://github.com/user-attachments/assets/ee458957-64ae-4479-81c5-9a1049821cdd" />


<img width="2112" height="938" alt="스크린샷 2026-12-30 220038" src="https://github.com/user-attachments/assets/2c776960-a116-4979-a998-057bc489d1f1" />

- packet tracer를 통해서, Router를 거칠 때, MAC주소는 각 Router에 할당된 port대로, 그리고 Source와 Destination의 ip주소는 변함이 없음을 확인 할 수 있었다.
<!-- 어떤 show 명령으로, 출력의 어디를 보는지 -->

## 헷갈렸던 점

- 처음에는 당연하게 출발지에서 보내지는 packet의 MAC address는, Dest node의 Mac address라고 생각했다. 다만 Router의 역활에 대해서 알고 나선, 헷갈렸던게 해소되었다.
