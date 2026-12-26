---
title: "WPA3 깊이 보기 ② — 전환 모드의 함정: 다운그레이드, Transition Disable, SAE-PK"
date: 2026-12-20T13:30:00+09:00
draft: false
series: ["WPA3 깊이 보기"]
tags: ["WPA3", "전환 모드", "다운그레이드", "Transition Disable", "SAE-PK", "evil twin", "hostapd"]
description: "WPA2와 WPA3를 함께 받는 전환 모드에서는 WPA3 단말도 WPA2로 끌려 내려갈 수 있다. 공격이 어떻게 성립하는지, 단말이 'WPA3만'을 기억하게 하는 Transition Disable, 그리고 비밀번호가 벽에 붙은 곳에서도 가짜 AP를 막는 SAE-PK."
---

> "WPA3 깊이 보기" 연재의 두 번째 글이다. [1편](/ko/posts/wpa3-1-sae/)에서 SAE가 캡처 기반 대입을 막는 원리를 봤다. 이번에는 SAE 바깥의 틈, **WPA2와 WPA3가 섞인 망**과 **비밀번호를 아는 사람의 가짜 AP**를 다룬다.

## 기본: "WPA2/WPA3 혼합"이 기본값인 이유와 대가

공유기에서 WPA3를 켜려고 보면 대개 "WPA3 전용"과 "WPA2/WPA3 혼합(전환 모드)" 두 가지가 있다. 집에 WPA3를 모르는 오래된 기기(구형 노트북, 프린터, 스마트 플러그)가 하나라도 있으면 혼합을 고르게 된다. 혼합 모드에서는:

- WPA3를 아는 기기는 WPA3로 붙는다.
- 모르는 기기는 WPA2로 붙는다.

편리하지만 대가가 있다. **공격자가 WPA2만 되는 가짜 공유기를 같은 이름으로 띄우면, WPA3를 아는 폰도 WPA2로 붙을 수 있다.** 폰 입장에서는 "이 망은 원래 WPA2도 되는 망"이었기 때문이다. 그 순간 1편에서 막았던 **캡처 후 대입 공격**이 다시 가능해진다. 비밀번호를 몰라도 가짜 공유기는 연결 초반 메시지를 받아 낼 수 있다.

### 할 수 있는 일

- **새 기기만 쓰는 망은 WPA3 전용**으로 둔다.
- 오래된 기기는 **별도 이름의 WPA2 망**에 모은다. 가능하면 손님망처럼 내부 기기와 분리한다.
- 공유기에 **"Transition Disable"**(또는 "WPA3 전환 비활성화" 같은 이름) 설정이 있으면 켠다. 한 번 WPA3로 붙은 기기는 그 망을 WPA3 전용으로 기억하게 된다.
- 비밀번호를 여전히 길고 무작위로 한다. 다운그레이드가 성공해도 대입 공격이 오래 걸리게 만드는 마지막 방어선이다.

![전환 모드 다운그레이드와 Transition Disable, SAE-PK](/images/wpa3-transition.svg)

## 전문가 노트

### 전환 모드의 정확한 모습

WPA3-Personal 전환 모드는 하나의 BSS가 두 AKM을 함께 광고하는 구성이다.

```ini
wpa_key_mgmt=WPA-PSK SAE     # AKM 2 + AKM 8
ieee80211w=1                 # PMF 선택 (WPA2 단말을 받으려면 필수로 둘 수 없다)
sae_pwe=2
```

- RSNE의 AKM 목록에 2(PSK)와 8(SAE)이 모두 있다. FT를 쓰면 4(FT-PSK)와 9(FT-SAE)까지 네 개다.
- PMF가 "선택"이라, PMF를 모르는 WPA2 단말이 같은 BSS에 섞인다. 그 단말들은 위조 deauth에 노출된다.
- WPA3 단말은 AKM 8을 고르고 PMF를 쓴다. 이 단말 자체는 안전하다. **이 단말이 이 BSS에 붙는 한은.**

### 다운그레이드 공격의 성립 조건

Dragonblood 논문이 정리한 전환 모드 다운그레이드는 이렇게 진행된다.

1. 공격자가 같은 SSID로 **AKM 2(PSK)만 광고하는 가짜 AP**를 띄운다. 진짜 AP와 다른 채널에, 더 센 신호로.
2. 단말은 이 SSID를 "PSK도 허용되는 망"으로 저장하고 있으므로 가짜 AP에 PSK로 연결을 시도한다. 필요하면 위조 deauth로 진짜 AP에서 떼어 낸다(PMF 선택이라 WPA2 쪽 단말엔 통한다. WPA3 단말은 PMF가 있으니 다른 계기로 재연결할 때를 노린다).
3. 가짜 AP는 비밀번호를 모르지만, **4-way handshake 메시지 1을 보내고 단말의 메시지 2를 받을 수는 있다.** 메시지 2에는 비밀번호에서 유도한 PTK로 계산한 MIC가 들어 있다.
4. 공격자는 메시지 1·2를 가지고 집에서 오프라인 대입을 한다.

핵심은 **단말이 "이 망은 WPA3"라는 걸 기억하지 못한다**는 것이다. 비콘의 RSNE는 서명되지 않으므로, 단말이 처음 보는 비콘만으로는 진짜와 가짜를 구분하지 못한다. 진짜 AP에 붙으면 4-way handshake M3의 RSNE 비교로 다운그레이드가 드러나지만, **가짜 AP에서는 M3까지 가지 않는다.** 메시지 2를 받아 낸 시점에 공격자의 목적은 이미 달성된다.

### 대책 1: Transition Disable

WPA3 규격(그리고 802.11)은 **Transition Disable** 표시를 정의한다. AP가 4-way handshake **M3**에 Transition Disable KDE를 넣어 "이 망에 대해 전환 모드를 끄라"고 알린다. M3는 키로 보호되므로 위조할 수 없다.

| 비트 | 의미 |
|---|---|
| 0 | WPA3-Personal: 이 SSID에 PSK(AKM 2)로 붙지 말 것 |
| 1 | SAE-PK: 이 SSID는 SAE-PK로만 |
| 2 | WPA3-Enterprise: PMF 없는 802.1X로 붙지 말 것 |
| 3 | Enhanced Open: 이 SSID의 Open 쪽으로 붙지 말 것 |

```ini
transition_disable=0x01
```

- 단말은 이 표시를 **망 프로필에 저장**한다. 이후 같은 SSID의 PSK 전용 가짜 AP가 나타나도 붙지 않는다.
- 한계: **처음 연결 전에는 효과가 없다.** 첫 연결이 가짜 AP라면 막을 방법이 없다. 그리고 단말이 이 표시를 지원해야 한다. 최근 Android, wpa_supplicant 기반 Linux는 지원한다. 다른 OS는 버전별로 확인이 필요하다.
- 운영상 의미: Transition Disable을 켠다는 건 "**WPA3로 한 번이라도 붙은 기기는 앞으로 WPA2로 이 망에 붙지 않는다**"는 뜻이다. AP를 WPA2 전용으로 되돌리는 롤백 계획이 있다면 그 기기들의 프로필을 지워야 한다.

### 대책 2: 망 분리와 H2E-only

- **WPA3 전용 SSID**에서는 PSK를 광고하지 않으니 단말 프로필도 처음부터 SAE 전용으로 저장된다. 가짜 PSK AP에 붙을 여지가 없다.
- `sae_pwe=1`(H2E만)과 BSS membership selector 123을 쓰면, 그 SSID를 저장한 단말은 H2E만 기대한다. hunting-and-pecking으로 끌어내리는 경로도 닫힌다.
- 6 GHz는 처음부터 WPA3 전용 + H2E만이다. 같은 SSID를 2.4/5 GHz에서 전환 모드로 운영하면 **같은 이름 안에 보안 수준이 다른 BSS가 섞인다.** [MLO 2편](/ko/posts/wifi7-mlo-2-setup-keys/)에서 본 것처럼 MLO도 깨질 수 있다.

### 남은 문제: 비밀번호를 아는 사람은 진짜 AP가 될 수 있다

SAE는 "비밀번호를 아는 두 당사자"를 서로 확인한다. 거꾸로 말하면 **비밀번호를 아는 사람은 누구든 AP 역할을 할 수 있다.** 카페, 호텔, 사무실 회의실처럼 비밀번호가 벽에 붙은 곳에서는 손님 누구나 같은 SSID·같은 비밀번호로 가짜 AP를 띄우고, 다른 손님의 트래픽을 중계할 수 있다. WPA2든 WPA3든 같다.

### 대책 3: SAE-PK

**SAE-PK**(SAE Public Key)는 이 문제를 비밀번호 자체에 AP의 공개 키 지문을 넣어 푼다.

- AP 운영자는 키 쌍을 만든다. 비밀번호는 **AP 공개 키의 해시 일부를 담은 문자열**이 된다(Base32 문자, `-` 구분, 대략 `abcd-efgh-ijkl` 같은 모양).
- 연결할 때 AP는 SAE Confirm 단계에서 **개인 키로 서명한 값과 공개 키**를 함께 보낸다. 단말은 서명이 맞는지, 그 공개 키의 해시가 비밀번호에 들어 있는 지문과 맞는지 확인한다.
- 비밀번호만 아는 공격자는 **AP의 개인 키가 없으므로** 서명을 만들 수 없다. 가짜 AP가 연결을 완성하지 못한다.
- 지문 일부만 비밀번호에 넣으므로, 공격자가 같은 지문을 가진 키 쌍을 찾는 것(두 번째 원상 공격)을 어렵게 하려고 키 생성 때 **추가 계산(Sec 파라미터)**을 요구한다. Sec 값을 높일수록 비밀번호가 짧아지는 대신 키 생성이 오래 걸린다.

hostapd에서는 `sae_pk_gen` 도구로 키와 비밀번호를 만들고, `sae_password`에 `|pk=` 꼬리를 붙인다.

```ini
wpa_key_mgmt=SAE
ieee80211w=2
sae_pwe=1                    # SAE-PK는 H2E가 필요
sae_password=<sae_pk_gen이 만든 비밀번호>|pk=<개인 키 Base64>
transition_disable=0x02      # 이 SSID는 SAE-PK로만
```

- 단말 지원이 필요하다. SAE-PK를 모르는 WPA3 단말은 그 비밀번호를 그냥 SAE 비밀번호로 쓰므로 **연결은 되지만 보호는 못 받는다.** 그래서 Transition Disable 비트 1로 "한 번 SAE-PK로 붙은 단말은 이후 SAE-PK만"을 고정한다.
- 비밀번호가 바뀌면 키도 바뀐다. 즉 **키를 교체하면 벽에 붙은 비밀번호도 바꿔야 한다.** 운영 절차에 넣어 둔다.

### 덤: Enterprise에서의 같은 문제

802.1X 망에서 "가짜 AP"는 서버 인증서 검증으로 막는다. 단말이 인증서를 검증하지 않으면 SAE-PK가 없는 Personal 망과 같은 처지가 된다. WPA3-Enterprise와 그 검증 요건은 다음 편에서 다룬다.

### 점검 체크리스트

- [ ] WPA3 전용으로 둘 수 있는 SSID를 전환 모드로 운영하고 있지 않은가
- [ ] 전환 모드가 꼭 필요하다면 `transition_disable=0x01`을 켰는가, 롤백 계획에 단말 프로필 정리가 있는가
- [ ] 같은 SSID 안에서 밴드별 보안이 다르지 않은가(6 GHz는 WPA3 전용 + H2E만)
- [ ] 비밀번호가 공개된 장소의 망이라면 SAE-PK를 검토했는가, 주요 단말이 지원하는가
- [ ] SAE-PK 키 교체 시 게시된 비밀번호를 함께 바꾸는 절차가 있는가
- [ ] 걸으면서 같은 SSID의 **PSK만 광고하는 BSSID**가 보이지 않는가(다운그레이드 시도의 흔적)

## 마치며

SAE는 튼튼하지만 혼자서는 망 전체를 지키지 못한다. 전환 모드는 단말이 "이 망은 WPA3"라고 기억하지 못하는 틈을 남기고, 비밀번호 공유 망은 "비밀번호를 아는 사람 = AP 자격"이라는 틈을 남긴다. 앞의 틈은 **Transition Disable과 망 분리**로, 뒤의 틈은 **SAE-PK**로 닫는다.

다음 편은 Personal 바깥의 두 가지, 비밀번호 없는 공공망을 암호화하는 **Enhanced Open(OWE)**과 **WPA3-Enterprise(192비트 모드 포함)**를 다룬다.

> **직접 1분 점검 — Airlens.** 이 글에서 다룬 Wi-Fi 설정이 지금 쓰는 네트워크와 주변 AP, 내 단말(인증서·DNS)에 어떻게 돼 있는지 한 장에 모아 확인할 수 있다. 무엇을 왜 보는지는 [Airlens 보고서의 보안 점검](/ko/posts/airlens-security-report/)에 정리해 두었다.
>
> 📱 [Google Play에서 Airlens 받기](https://play.google.com/store/apps/details?id=app.airlens) — 점검은 **무료**, 결과를 **PDF로 남겨 건네려면 Pro**(₩4,900, 한 번 결제).

### 참고자료

- Wi-Fi Alliance, WPA3 Specification (전환 모드, Transition Disable, SAE-PK)
- IEEE 802.11-2020 (RSNE·RSNXE, 4-way handshake KDE)
- Mathy Vanhoef, Eyal Ronen, "Dragonblood: Analyzing the Dragonfly Handshake of WPA3 and EAP-pwd" (IEEE S&P 2020)
- hostapd.conf 예제 파일과 `sae_pk_gen` 도구 (`transition_disable`, `sae_password ... |pk=`)
