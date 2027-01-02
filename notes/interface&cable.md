# 주제 이름

## 한 줄 요약

**cable 종류: Coaxial(동축), Twisted Pair(UTP), Fiber(광섬유)**

- Coaxial: 케이블 중앙에 구리를 사용하고, 구리 외부에 도체를 그물형태로 씌운 cable, 주로 TV, 무전기 안테나, CCTV등을 연결하는데 사용한다.
- Twisted Pair: 별도의 금속 차폐막 없이, 2가닥씩 꼬아 만든 구리선 (일반적으로 8가닥)으로 이루어진 cable, 주로 Packet기반의 data, 즉 Ethernet, VoIP, POE에 사용된다.
- Fiber: 레이저를 케이블 내부에서 전반사시키는 방식으로, 기존 구리선 대비, 장거리 & 고속 통신이 가능. 주로 건물 사이간 network, DataCenter같이 대용량의 data를 빠르게 전송해야할때 사용한다.

<!-- 책을 덮고 친구에게 설명하듯 한두 문장으로 -->

## part 1 핵심 개념

- UTP에는 크게 2가지 구조가 있다. Straight Cable, Cross-over Cable

** Straight Cable**
: 케이블 순서가 동일한 구조이며, 서로 연결하는 두 장비가 다를 때 적용하는 Cable이다. (MDI - MDI-x) (흔히 흰주주흰초파... 이 구조는 T568B 표준의 Straight Cable이다)

<img width="504" height="412" alt="image" src="https://github.com/user-attachments/assets/63878212-e767-4b85-832f-1904d649dd14" /> (출처: Claude)

**Cross-over**
: 케이블 순서가 Cross되어 있는 구조이며, 두 장비가 동일할 때 사용되는 Cable이다.
<img width="505" height="396" alt="image" src="https://github.com/user-attachments/assets/01c40a55-b96d-4d15-a5c6-130888540b6b" /> (출처: Claude)

- 위의 구조를 더 자세하기 이해하기 위해서는 MDI, MDI-x에 대해서 이해할 필요가 있었다.

**MDI, MDI-X (장비에서의 물리 port)**
:장비 Port의 pin 배치를 말하며, MDI와 MDI-X는 서로 TX와 RX의 위치가 반대이다.

| 구분 | 보내는 핀 (TX) | 받는 핀 (RX) | 장비 |
|---|---|---|---|
| **MDI** | 1, 2 | 3, 6 | PC, 서버, 라우터 |
| **MDI-X** | 3, 6 | 1, 2 | 스위치(Port마다 따로 연결되어, full-duplex이며, 충돌 위험은 X), 허브(한번에 한대만 보낼 수 있어, half-duplex이며, 충돌 위험 존재) |

**다만, 최근 장비들은, Cross Over를 잘 쓰지 않는다, 이는 장비가 Auto MDI, MDI-X가 존재하여, 자동으로 Porting 해주기 때문이다.**

- 광케이블에도 두가지의 Mode가 존재한다.

**Single Mode Fiber (SMF)**
- 개념: 1개의 mode
- core: 지름이 8~10um (small)
- 장점: 장거리 & 고속전송 가능
- 단점: 고가
- 종류: OS1, OS2
- 색깔: **노란색 (Always!)**

**Multi Mode Fiber (MMF)**
- 개념: 여러개의 mode
- core: 지름이 50~62um (big)
- 장점: 저렴한 가격
- 단점: 짧은 전송거리
- 종류: OM1 ~ OM5
- 색깔: 주황색, 아쿠아, 보라색

**광섬유 Cable Connector**

1. SC: 플러그를 눌러서 고정하고 당기면 빠지는 Push-pull 구조 (장점: 다루기 쉽고, 저렴, 단점: 플러그가 큼)
2. LC: RJ-45와 같이 플러그를 눌러서 고정시키는 방식 (장점: SC보다 크기가 작아, 더 많은 port를 연결 가능 -> **이로 인해 현재 가장 많이 이용됨!**)
3. MPO: 12가닥, 24가닥 광섬유를 연결한 구조.

**Transceiver**

- 주요 목적은 광 <-> 전 사이를 변환해준다.
- 대표적인 Transceiver: 1G(SFP), 10G(SFP+), 25G(SFP28), 100G(QSFP28)...
- 장비의 해석은, 속도_Baseband_(거리or파장) 형식이다.

**ex)**
<img width="1217" height="643" alt="image" src="https://github.com/user-attachments/assets/dc21c838-351c-44da-9eb2-48bd58fed62c" /> (출처: Amazon)

**본 트랜시버의 경우는 1000BASE-SX, 즉 속도는 1Gbps를 지원하고, SX이므로, Short Wave방식으로, 단거리 전용의 트랜시버임을 알 수 있다.**


## part 2 핵심 개념

- Interface와 Cable에는 어떤 문제가 발생 할 수 있을까?

| 문제 | 링크 상태 | 증상 |
|---|---|---|
| **speed 불일치** | down/down (양쪽 다 연결 안 됨) | 통신 불가 |
| **duplex 불일치** | up/up | 느리고, 가끔 끊기고, 오류가 쌓임 |

(이 표에서 특히 duplex 불일치의 경우는, Link 상태가 up/up으로 보이기에, 더욱 찾기 어려운 경우이다.)
-> **이는 흔히, 한쪽만 수동으로 설정하여 서로 협상 정보를 못받아 half로 전환되어, duplex가 불일치 되는 경우이기에, 반드시 양쪽을 Auto로 설정해야 한다!**

(실제 packet tracer에서 실습은, 아래의 확인 방법에서 확인)

## 명령어

```
show interfaces status: 스위치 포트의 연결 상태, VLAN, duplex, speed를 한눈에 확인
speed auto: 속도를 상대 장비와 자동으로 맞춤
duplex auto: full/half를 상대 장비와 자동으로 맞춤
description TO-SW2: 포트에 설명을 붙임 (동작에는 영향 없음)
```

## trouble shooting!
**다음 구조에서, 아래와 같은 문제가 발생한다고 하면 어떻게 할 것인가?**

조건은 아래와 같다.
| 장비 | IP (모두 255.255.255.0) | 게이트웨이 |
|---|---|---|
| PC1 ~ PC4 | 192.168.10.11 ~ 14 | 192.168.10.1 |
| 서버 | 192.168.20.10 | 192.168.20.1 |
| R1 G0/0 | 192.168.10.1 | - |
| R1 G0/1 | 192.168.20.1 | - |

port:
| 연결 | 포트 |
|---|---|
| PC1, PC2 ↔ SW1 | F0/1, F0/2 |
| PC3, PC4 ↔ SW2 | F0/1, F0/2 |
| SW1 ↔ SW2 | F0/24 ↔ F0/24 |
| SW1 ↔ R1 | G0/1 ↔ G0/0 |
| SW3 ↔ R1 | F0/24 ↔ G0/1 |
| 서버 ↔ SW3 | F0/1 |

<img width="1520" height="749" alt="image" src="https://github.com/user-attachments/assets/46cee2bc-1765-4e15-a7b4-3d0a892e8af7" />

- 신고 1: PC2에선 그 어느곳과도 통신이 되지 않는다!

:<img width="573" height="622" alt="image" src="https://github.com/user-attachments/assets/9d523683-9b24-45e8-90e9-f1be03a99c2c" />

현 상황에서는, PC2는 그 어느곳과도 통신이 되지 않는 걸 확인할 수 있었다.

원인 분석: 우선적으로 PC에 문제가 없다면 PC와 연결된 SW를 보는게 맞다. 그러므로 SW1에서 show interfaces status를 보면서 상황을 파악한다.

<img width="574" height="106" alt="image" src="https://github.com/user-attachments/assets/8efed431-013f-4327-a1ba-c91051e988f3" />

확인 결과, PC2쪽의 Status가 Disable된 것을 볼 수 있었다. SW상에서 disable은 누가 임의로 shutdown을 해놓았기에 발생하는 현상이므로, 해당 port의 shutdown을 해제 한다.

<img width="605" height="250" alt="image" src="https://github.com/user-attachments/assets/a3eaaa6c-6ef7-4304-bda2-7cf692cee354" />


**조치 결과**

<img width="452" height="477" alt="image" src="https://github.com/user-attachments/assets/47c9da2e-9a05-48a0-b5ef-784d7aed1bfa" />

이제 PC2 <-> PC1간 통신은 복구가 되었으나, 서버와 PC3~4간은 여전히 복구가 되지 않았다는걸 확인 할 수 있었다.


- 신고 2: 2층 PC끼리는 되는데, 다른층과 서버에는 접속이 안된다!

:이는 이전 신고 1의 조치결과 확인때도 확인했다시피, 각 층끼리, 그리고 서버가 연결이 안되는걸 확인 하였다. 이를 확인하기 위해서, SW1, SW2의 설정을 확인해본다.

-SW1:
<img width="570" height="16" alt="image" src="https://github.com/user-attachments/assets/a3c3ae26-c880-4e3e-8d86-34c8c614a55b" />

-SW2:
<img width="563" height="17" alt="image" src="https://github.com/user-attachments/assets/5954bb09-a10b-40e9-ae6d-b4fc589dcee0" />

확인을 해보니, 두 SW간 speed차이가 존재하였다. 그러기에 서로 Link가 올라오지 못한 것이다.

<img width="591" height="346" alt="image" src="https://github.com/user-attachments/assets/25ac1af7-df66-408b-af9a-02d5f68d221b" />

-> F0/24 port가 Down된걸 확인

조치: 그러므로 양 SW에, Speed와 Duplex를 둘 다 Auto로 설정해놓는다.

<img width="1343" height="218" alt="image" src="https://github.com/user-attachments/assets/5a17a514-b447-4515-9469-d9ea6b17b9eb" />


**조치 결과**

<img width="453" height="335" alt="image" src="https://github.com/user-attachments/assets/338fbfd0-4b7d-4fd2-ad07-f14abf90df06" />

이제, 1층과 2층간 연결이 되는 것을 확인 했지만, 아직 서버와의 연결은 되지 않음을 확인 할 수 있다.

그렇담, SW1과 R1, 그리고 SW3의 상태를 서로 비교해볼 필요가 있다 (SW2는 서버와 연결하기 위해선, SW1를 거쳐야하므로, 문제가 있어도, SW1-R1에서 생길 것임)

1. SW1:
<img width="597" height="16" alt="image" src="https://github.com/user-attachments/assets/ceac042d-9ebc-4cf0-9429-6267c2df7524" />


(Speed, duplex: 100, auto)

2. R1:
<img width="622" height="386" alt="image" src="https://github.com/user-attachments/assets/552d1d3d-0ba6-4aac-a833-229b40cfc85c" />

(Speed, duplex: 100, auto)

3. SW3:
<img width="576" height="20" alt="image" src="https://github.com/user-attachments/assets/074725e4-a478-4be6-b0b7-3459101509e1" />

(Speed, duplex: 100, **half**)

-> SW3에서 duplex가 half으로 설정되었기에, link가 제대로 설정이 되지 못한 걸 확인 했다.

조치: SW3, R1의 speed와 Duplex 설정을 전부 auto로 전환.

<img width="1182" height="133" alt="image" src="https://github.com/user-attachments/assets/298796c5-a80e-4568-b884-033882ae7b2d" />

**조치 결과**

<img width="421" height="178" alt="image" src="https://github.com/user-attachments/assets/de4905dd-e8ec-4919-a38e-1ddb97404c27" />

이제, Server까지 정상적으로 ping이 전송된 것을 확인 할 수 있었다. 또한 속도를 전부 auto로 맞췄기에, 속도도 각 port가 낼 수 있는 최대 속도로 작동한다.


<!-- 어떤 show 명령으로, 출력의 어디를 보는지 -->

## 헷갈렸던 점

- 단순히 Connected 이면 문제가 없을까?: 그렇지 않다, 연결은 되어도, 속도가 터무니 없이 낮을 수 있으므로, 최대한의 속도를 뽑을 수 있는 auto 설정이 필요하다.
- 한 장비만 설정에 문제가 있다면 한쪽만 바꾸면 안되나? : 그렇게 하면, duplex 불일치가 새로 생길 수 있기에, 바꿀꺼라면 양쪽 모두를 바꿔야 한다.
- Up/Down은 정확하게 뭘 말하는 건가? : 앞쪽은 1계층 (물리), 뒤쪽은 2계층 (프로토콜)을 말한다.
  
- **다시 한번 각인: speed며, duplex며, 고정값을 넣는 순간, 연결된 다른 장비에게 협상 정보를 전혀 보내주지 X -> 그러기에 반대 장비는 들어오는 신호를 보고 속도는 알아내도, duplex는 알아낼 수 없으므로, 안전한 방향인 half-duplex으로 default 됨!!!!!!**
