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
여기에 설정 명령어
```

## 확인 방법

<!-- 어떤 show 명령으로, 출력의 어디를 보는지 -->

## 헷갈렸던 점

-
