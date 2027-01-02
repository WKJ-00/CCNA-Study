# VLAN과 트렁크

> 작성 예시입니다. 감을 잡았으면 이 파일은 지우고 직접 쓴 노트로 바꾸세요.

## 한 줄 요약

VLAN은 스위치 하나를 여러 개의 분리된 네트워크로 나누는 기능이고, 트렁크는 여러 VLAN의 트래픽을 링크 하나로 옮기는 통로다.

## 핵심 개념

- VLAN 하나가 브로드캐스트 도메인 하나다.
- 액세스 포트는 (음성 VLAN을 빼면) VLAN 하나에만 속한다. 보통 PC를 연결한다.
- 트렁크 포트는 802.1Q 태그로 VLAN을 구분한다. 보통 스위치끼리 연결한다.
- 네이티브 VLAN의 프레임은 기본적으로 태그 없이 나간다.
- VLAN이 다르면 3계층 장비(라우터, L3 스위치)를 거쳐야 통신된다.

## 명령어

```
SW1(config)# vlan 10
SW1(config-vlan)# name SALES
SW1(config-vlan)# exit

SW1(config)# interface fa0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# exit

SW1(config)# interface g0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,20
```

## 확인 방법

- `show vlan brief`: 포트가 어느 VLAN에 속하는지. 트렁크로 동작 중인 포트는 여기에 안 나온다.
- `show interfaces trunk`: 트렁크 상태, 네이티브 VLAN, 허용된 VLAN 목록.

## 헷갈렸던 점

- 트렁크에 VLAN 30을 추가하려고 `switchport trunk allowed vlan 30`을 쓰면 기존 목록이 **덮어써진다**. 추가할 때는 `switchport trunk allowed vlan add 30`.
- 양쪽 네이티브 VLAN이 다르면 CDP가 불일치 경고 로그를 띄운다.
