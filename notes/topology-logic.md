# 주제 이름

## 한 줄 요약
- 2계층: 코어와 분배를 합친 작은 규모용 구조
- 3계층: 엑세스, 분배, Core로 역활을 나눈 큰 규모용 구조
- Spine-leaf: 모든 leaf가 모든 spine에 연결되어있는 구조 (주로 Data-center에서 사용)
- WAN: 멀리 떨어진 지점을 이어주는 광대역 네트워크
- LAN: 근거리(ex:한 건물 내)를 이어주는 소규모 네트워크
<!-- 책을 덮고 친구에게 설명하듯 한두 문장으로 -->

## 핵심 개념

- 각 계층이 하는 일은? : access, 분배, 코어의 역할에 따라 다름. (Access: 단말 연결, 분배: VLAN간 Routing & policy 적용, Core: 신속한 전달을 담당)
- 2 tier 계층에서 core: 주로 분배 switch가 이를 담당.
- 3 tier 계층 구조가 필요할 때는? : 관리해야 할 구역이 늘면, 분배 Switch간 연결해야할 line이 과도해짐 -> 이를 centralize할 core를 두고, 각 구역끼리는 core만 연결하면 되어, 훨씬 유지보수에 유리.

## 명령어

```
spanning-tree vlan 1 root primary (secondary): root bridge 설정


```

## 확인 방법

- 2 tier 구조:
<img width="1281" height="747" alt="스크린샷 2026-12-31 144748" src="https://github.com/user-attachments/assets/d234beb7-9bec-45af-a9f0-d26abf59b9a4" />

- 아래와 같이 Primary를 DSW1로, Secondary를 DSW2로 설정하자, 우선적으로 DSW1을 거쳐, ping이 전달되는걸 확인 할 수 있었다.
<img width="2361" height="951" alt="스크린샷 2026-12-31 145130" src="https://github.com/user-attachments/assets/14288014-7fc7-46d7-85a3-b9441b849823" />

# troubleshooting : 만약 sw0 <-> DSW1의 연결에 장애가 생긴다면?
<img width="423" height="552" alt="image" src="https://github.com/user-attachments/assets/303d7c0b-a332-4de7-b6d4-16249fdedab7" />

- 연결에 장애가 생긴 상황을 연출 하기 위해, 해당 port에만 shutdown 명령어 사용

<img width="436" height="376" alt="image" src="https://github.com/user-attachments/assets/ccbba472-69a8-4119-ab0d-512e0c48cd14" />

- why? : 이는 Sw0에서 찾아볼 수 있었다.

<img width="624" height="415" alt="image" src="https://github.com/user-attachments/assets/4229ca04-e343-4176-b027-a56d141dda8f" />

캡쳐에서 볼 수 있다 시피, g0/1 port가 현재 administratively down이 되어 있다 -> 이는 누가 임의로 shutdown을 했다는 흔적이 된다. (즉 DSW1와 연결된 port가 down되었기에 ping이 전달이 안되었던 것)


+ 3 tier 구조:
<img width="792" height="581" alt="image" src="https://github.com/user-attachments/assets/782b9c61-49c6-4b1a-920b-7c60fd65dc87" />


<!-- 어떤 show 명령으로, 출력의 어디를 보는지 -->

## 헷갈렸던 점

- 이 구조를 생각해보면서 이런 생각을 해보았던 적이 있었다. 분명 각 switch들 (sw0, sw1)은 이중망 구조로 되어있고, 연결된거만 보면 sw0 -> DSW2으로 전송하고, 이를 DSW2가 sw1으로, PC5로 전송할 수 있는거 아닌가? 싶었다.
- 다만 이 구조는 여러차례 해본 결과, DSW1 -> SW0, SW1으로 가는 모든 선이 끊기고 나서야 적용되었다.
- 왜일까 생각을 하고, 찾아본 결과, 중요한 이유가 있었다. 내 임의대로 선을 전부 열어버린다고 하면, 현 구조는, switch끼리 고리 모양으로 이어지는 구조이다. 그리고 이더넷 frame엔, TTL값이 없기에, 결국 무한으로 뱅글뱅글 돌다가, 결국 네트워크가 마비되는 현상이 발생한다.
-> 이를 Broadcast Storm이라고 한다는 걸 알았다. 이러한 이유로 계층구조에서 이러한 원칙이 있을 수 밖에 없다는 것을 깨닫게 되었다.
