---
title: "Wi-Fi 로밍 ② — 802.11k·v·r, 단말의 판단을 돕는 세 표준"
date: 2026-12-20T12:00:00+09:00
draft: false
series: ["Wi-Fi 로밍"]
tags: ["Wi-Fi", "로밍", "802.11k", "802.11v", "802.11r", "Fast BSS Transition", "hostapd"]
description: "802.11k는 어디를 볼지, 802.11v는 어디로 갈지, 802.11r은 얼마나 빨리 갈지를 돕는다. 기본 개념부터 IE·액션 프레임·상태 코드·hostapd 설정과 혼합 모드 함정까지."
---

> "Wi-Fi 로밍" 연재의 두 번째 글이다. [1편](/ko/posts/wifi-roaming-1-basics/)에서 로밍은 **단말이 결정**하고, 시간은 **스캔과 인증**에서 쓰인다고 했다. 이번 편은 그 두 곳을 줄이는 표준 이야기다. 앞은 **기본**, 뒤는 **전문가 노트**다.

## 기본: 세 표준이 각각 하는 일

로밍 표준은 흔히 "k/v/r"로 묶어 부르지만, 하는 일은 전혀 다르다.

| 표준 | 한 줄 요약 | 줄이는 것 |
|---|---|---|
| **802.11k** | "주변에 이런 AP들이 있어" — 이웃 목록을 알려 준다 | 스캔 시간 |
| **802.11v** | "저 AP로 가는 게 좋겠어" — 옮겨 갈 곳을 권한다 | 잘못된 선택, sticky client |
| **802.11r** | "인증은 미리 해 둘게" — 재연결을 빠르게 한다 | 인증·키 생성 시간 |

비유하면 이렇다. 802.11k는 **지도**를 주고, 802.11v는 **길을 권하고**, 802.11r은 **하이패스**처럼 요금소에서 서지 않게 한다. 셋 다 결정권을 단말에서 빼앗지 않는다. 단말은 지도를 안 볼 수도, 권유를 거절할 수도 있다.

![802.11k·v·r이 로밍의 어느 단계를 줄이는지](/images/roaming-kvr.svg)

### 켜면 무조건 좋은가

**k와 v는 대부분 켜도 된다.** 이해하지 못하는 단말은 해당 정보를 무시하기 때문이다.

**r은 조심해야 한다.** 802.11r을 켜면 AP가 비콘에 "고속 전환 방식도 쓸 수 있다"고 광고하는데, 오래된 단말 중에는 이 광고를 보고 **아예 연결을 못 하는** 것들이 있었다. 오래된 프린터, IoT 기기, 일부 노트북 드라이버가 대표적이다. 그래서 가정용 공유기는 r을 기본으로 꺼 두는 경우가 많다. 자세한 이유는 아래 전문가 노트에 적었다.

### 우리 집 AP가 지원하는지 보는 법

Wi-Fi 분석 앱으로 AP의 비콘을 보면 알 수 있다. Airlens는 네트워크를 누르면 나오는 상세 화면의 **로밍 지원**(Roaming support) 칸에 Neighbor Report(11k), BSS Transition(11v), Fast Transition(11r), Mobility Domain을 따로 보여 준다. 메시 공유기라면 셋 다 켜져 있는 것이 보통이고, 단일 공유기라면 대개 꺼져 있다. AP가 한 대뿐이면 옮겨 갈 곳이 없으니 상관없다.

## 전문가 노트

### 802.11k — Radio Resource Measurement

**광고**: 비콘과 Probe Response의 **RM Enabled Capabilities** 요소(Element ID 70). 5바이트 비트맵이고, 로밍에서 볼 비트는 다음 셋이다.

- bit 1: Neighbor Report
- bit 4~6: Beacon Report (Passive / Active / Table)

**Neighbor Report 교환**: 단말이 연결 직후나 로밍을 준비할 때 Radio Measurement 액션 프레임(Category 5)으로 요청한다.

- Action 4: Neighbor Report Request (SSID 하위 요소를 실을 수 있음)
- Action 5: Neighbor Report Response — **Neighbor Report 요소**(Element ID 52)를 여러 개 싣는다.

Neighbor Report 요소 하나에는 이웃 AP의 BSSID, **BSSID Information**(4바이트), Operating Class, Channel, PHY Type이 들어간다. BSSID Information에서 쓸모 있는 필드는 이렇다.

| 비트 | 필드 | 의미 |
|---|---|---|
| 0–1 | AP Reachability | 3이면 사전 인증 가능 |
| 2 | Security | 현재 AP와 같은 보안 설정 |
| 3 | Key Scope | 같은 인증자(키 공유 가능) |
| 10 | Mobility Domain | 현재 AP와 같은 MDID → FT 가능 |
| 11/12 | High Throughput / VHT | HT/VHT 지원 |

**스캔이 어떻게 줄어드나**: 단말은 Neighbor Report의 채널만 골라 스캔한다. 5 GHz 채널 25개를 다 도는 대신 이웃 AP가 있는 3~4개 채널만 본다. 6 GHz에서는 1편에서 말한 **RNR**이 비슷한 역할을 하고, 비콘에 실리기 때문에 요청조차 필요 없다.

**Beacon Report**는 반대 방향이다. AP가 단말에게 "네가 보는 비콘을 측정해서 알려 줘"라고 요청한다(Radio Measurement Request, Measurement Type 5). AP는 단말이 보는 RF 환경을 알게 되고, 그것으로 아래의 BTM 후보를 정한다.

**실무 함정**: Neighbor Report 목록은 대개 **정적으로 설정**되거나 컨트롤러가 만든다. AP를 옮기거나 채널이 바뀌었는데 목록을 갱신하지 않으면, 단말은 **엉뚱한 채널만 스캔**하고 실제 이웃을 못 찾는다. 차라리 k가 없는 편이 낫다.

### 802.11v — BSS Transition Management

**광고**: Extended Capabilities 요소(Element ID 127)의 **bit 19 (BSS Transition)**. AP와 단말 둘 다 이 비트를 켜야 BTM을 쓸 수 있다.

**프레임**: WNM 액션 프레임(Category 10).

- Action 6: BTM Query — 단말이 "갈 곳 추천해 줘"
- Action 7: BTM Request — AP가 "여기로 가"
- Action 8: BTM Response — 단말의 대답

**BTM Request의 Request Mode** 비트가 이 프레임의 성격을 정한다.

| 비트 | 이름 | 의미 |
|---|---|---|
| 0 | Preferred Candidate List Included | 후보 목록(Neighbor Report 요소)이 들어 있음 |
| 1 | Abridged | 목록에 없는 AP는 우선순위 0으로 보라 |
| 2 | Disassociation Imminent | 곧 연결을 끊겠다 |
| 3 | BSS Termination Included | 이 BSS가 곧 꺼진다(점검 등) |
| 4 | ESS Disassociation Imminent | ESS 전체에서 나가라 |

Disassociation Imminent가 켜져 있으면 **Disassociation Timer**(TBTT 단위)가 지난 뒤 AP가 실제로 연결을 끊는다. 권유가 아니라 **예고된 퇴장**이다. 꺼져 있으면 순수한 권유다.

후보 목록의 각 Neighbor Report에는 **BSS Transition Candidate Preference** 하위 요소(Subelement 3)가 붙는다. 0~255이고 클수록 우선이다.

**BTM Response의 Status Code**는 현장 디버깅에서 가장 많이 보는 값이다.

| 코드 | 의미 |
|---|---|
| 0 | Accept — 옮겨 가겠다 (Target BSSID 포함) |
| 1 | Reject — 이유 없음 |
| 2 | Reject — 후보의 비콘이 충분히 안 들림 |
| 3 | Reject — 용량 부족 |
| 4 | Reject — BSS 종료를 원하지 않음 |
| 5 | Reject — 지연 요청 (BSS Termination Delay 포함) |
| 6 | Reject — 내가 고른 후보 목록을 보냄 |
| 7 | Reject — 적합한 후보 없음 |
| 8 | Reject — ESS를 떠나는 중 |

**Accept를 했다고 옮겨 간 것은 아니다.** 일부 단말은 0을 보내 놓고 그대로 머문다. 그래서 검증할 때는 Response가 아니라 **실제 Reassociation이 일어났는지**를 봐야 한다.

**밴드 스티어링·로드 밸런싱**은 대부분 이 BTM 위에 만들어진다. 1편의 "Probe 응답 억제"보다 표준적이고 부작용이 적다.

### 802.11r — Fast BSS Transition (FT)

**광고**: 두 요소와 AKM.

- **Mobility Domain 요소**(MDE, Element ID 54): 2바이트 **MDID**와 FT Capability (bit 0: FT over DS, bit 1: Resource Request Protocol). 같은 MDID를 가진 AP끼리만 FT가 된다.
- **Fast BSS Transition 요소**(FTE, Element ID 55): MIC, ANonce, SNonce, 그리고 R0KH-ID·R1KH-ID 하위 요소. 인증·재연결 프레임에 실린다.
- **RSN 요소의 AKM**: FT-802.1X(3), FT-PSK(4), FT-SAE(9), FT-802.1X-SHA384(13).

**키 계층**이 핵심이다. 일반 로밍은 PMK 하나에서 PTK를 매번 4-way handshake로 만든다. FT는 PMK를 한 단계 더 나눈다.

- **PMK-R0**: 모빌리티 도메인 단위. R0KH(보통 처음 붙은 AP나 컨트롤러)가 가진다.
- **PMK-R1**: AP(R1KH)마다 따로 유도된다.
- **PTK**: PMK-R1과 두 nonce로 만든다.

그래서 새 AP에 갈 때 **4-way handshake가 없다.** 논스 교환과 MIC 검증이 **Authentication(FT, Algorithm 2)과 Reassociation 프레임 안에서** 끝난다. 프레임 4개로 인증·연결·키 설치가 모두 끝난다. 802.1X라면 RADIUS 왕복도 처음 한 번뿐이다.

**Over-the-Air vs Over-the-DS**

- Over-the-Air: 단말이 새 AP와 직접 FT Authentication을 주고받는다. 대부분 이 방식이다.
- Over-the-DS: 단말이 **현재 AP**에 FT Action 프레임(Category 6)을 보내고, 현재 AP가 유선으로 새 AP에 전달한다. 새 AP의 신호가 약한 순간에도 준비할 수 있지만, 구현 호환성 문제가 많아 끄는 경우가 많다.

**PMK-R1을 새 AP가 어떻게 받나**: 이게 실제 배치에서 가장 많이 깨지는 곳이다. 컨트롤러 기반이면 컨트롤러가 처리한다. 독립 AP라면 R0KH/R1KH 목록과 공유 키를 설정해야 한다. PSK에서는 hostapd의 `ft_psk_generate_local=1`로 **각 AP가 PSK에서 직접 PMK-R1을 만들게** 하면 키 전달이 필요 없다.

### 혼합 모드 함정: 왜 r이 레거시 단말을 깨뜨렸나

FT를 켜면서 기존 단말도 받으려면 AKM을 두 개 광고한다(`WPA-PSK FT-PSK`). 표준대로라면 모르는 AKM은 무시하면 된다. 그런데 일부 오래된 드라이버는 **RSN 요소에 모르는 AKM이 있거나 MDE가 붙으면 비콘 파싱을 실패**하고 그 SSID를 아예 못 보거나 연결에 실패했다.

대안은 세 가지다.

1. FT 전용 SSID를 따로 만든다(음성 단말용).
2. 레거시 단말이 없다는 걸 확인하고 혼합 모드로 켠다.
3. 일부 벤더의 "Adaptive 11r"처럼, 알려진 단말(예: 특정 OS)에게만 FT를 광고한다.

WPA3로 오면서 사정이 나아졌다. FT-SAE는 최신 단말 대부분이 지원하고, WPA3 인증 요건에 맞춰 드라이버도 정리됐다.

### hostapd 설정 예

```ini
# 802.11k
rrm_neighbor_report=1
rrm_beacon_report=1

# 802.11v
bss_transition=1

# 802.11r (PSK, 독립 AP 여러 대)
wpa_key_mgmt=WPA-PSK FT-PSK
ieee80211r=1
mobility_domain=a1b2          # 같은 ESS의 모든 AP에 동일하게
ft_over_ds=0                  # over-the-air만
ft_psk_generate_local=1       # PSK에서 PMK-R1 로컬 생성, R0KH/R1KH 불필요
nas_identifier=ap1.example    # AP마다 다르게
```

Neighbor Report 목록은 hostapd 단독으로는 자동으로 만들어지지 않는다. `hostapd_cli set_neighbor <BSSID> ssid=... nr=<hex>`로 넣거나, OpenWrt라면 `usteer`·`dawn` 같은 데몬이 AP끼리 정보를 주고받아 채운다.

### 검증 체크리스트

- 비콘에서 **RM Enabled Capabilities, Extended Capabilities bit 19, MDE**가 실제로 보이는가(설정했다고 켜진 게 아니다).
- 모든 AP의 **MDID가 같은가.** 하나만 달라도 그 AP로는 FULL 로밍이 된다.
- 캡처에서 새 AP와의 교환이 **Auth(FT) → Reassoc** 4프레임으로 끝나는가, 아니면 EAPOL 4-way가 따라오는가.
- BTM은 Response 코드가 아니라 **실제 Reassociation**으로 확인한다.

Airlens의 로밍 기록은 4-way handshake 관측 여부로 FAST/FULL을 나눈다. 그리고 **양쪽 AP가 모두 802.11r을 광고하고 같은 모빌리티 도메인에 있는데도** 완전 재인증이 일어났다면 "FT가 제공되는데 쓰이지 않는다"고 따로 짚는다. 이 경우 AP마다 over-the-DS/over-the-air 설정이 같은지, 인증 서버가 완전 재인증을 강제하지 않는지부터 본다.

## 마치며

k는 **어디를 볼지**, v는 **어디로 갈지**, r은 **얼마나 빨리 갈지**를 돕는다. 셋 다 결정은 여전히 단말 몫이고, 그래서 **켜는 것보다 확인하는 것**이 더 중요하다.

다음 편에서는 단말 쪽을 본다. 안드로이드·iOS·Windows가 실제로 어떤 기준으로 로밍을 시작하는지, 그리고 로밍 시간을 직접 재는 방법이다.

> **직접 1분 점검 — Airlens.** 이 글에서 다룬 Wi-Fi 설정이 지금 쓰는 네트워크와 주변 AP, 내 단말(인증서·DNS)에 어떻게 돼 있는지 한 장에 모아 확인할 수 있다. 무엇을 왜 보는지는 [Airlens 보고서의 보안 점검](/ko/posts/airlens-security-report/)에 정리해 두었다.
>
> 📱 [Google Play에서 Airlens 받기](https://play.google.com/store/apps/details?id=app.airlens) — 점검은 **무료**, 결과를 **PDF로 남겨 건네려면 Pro**(₩4,900, 한 번 결제).

### 참고자료

- IEEE Std 802.11-2020: Neighbor Report / RM Enabled Capabilities / Mobility Domain / Fast BSS Transition 요소, WNM BSS Transition Management 프레임, 13장 Fast BSS transition
- hostapd.conf 예제 파일 (`rrm_*`, `bss_transition`, `ieee80211r`, `ft_psk_generate_local`)
- Wi-Fi Alliance, Voice-Enterprise / Optimized Connectivity 프로그램 개요
