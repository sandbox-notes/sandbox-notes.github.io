---
title: "WPA3 깊이 보기 ③ — Enhanced Open과 WPA3-Enterprise: 비밀번호 없는 망과 회사 망"
date: 2026-12-20T13:40:00+09:00
draft: false
series: ["WPA3 깊이 보기"]
tags: ["WPA3", "OWE", "Enhanced Open", "WPA3-Enterprise", "802.1X", "EAP-TLS", "192비트", "RADIUS"]
description: "비밀번호 없는 공공 와이파이도 암호화할 수 있다. 다만 상대가 진짜인지는 확인하지 않는다. OWE가 막는 것과 못 막는 것, OWE 전환 모드의 숨은 SSID, 그리고 WPA3-Enterprise의 세 모드와 192비트 모드, 서버 인증서 검증, RADIUS 구간의 약점까지."
---

> "WPA3 깊이 보기" 연재의 세 번째 글이다. [1편](/ko/posts/wpa3-1-sae/)과 [2편](/ko/posts/wpa3-2-transition/)은 비밀번호 하나를 나눠 쓰는 Personal 망이었다. 이번에는 그 양옆, **비밀번호가 아예 없는 공공망**과 **계정으로 들어가는 회사망**이다.

## 기본: 공공 와이파이와 회사 와이파이의 WPA3

### Enhanced Open: 비밀번호 없는데 암호화

카페나 공항의 "비밀번호 없는 와이파이"는 지금까지 **암호화가 전혀 없었다.** 옆 사람이 공중의 전파를 받기만 하면 내 통신의 바깥 모습을 볼 수 있었다([공공 와이파이 글](/ko/posts/public-wifi-danger/)). 요즘은 대부분 HTTPS라 내용은 보호되지만, 어떤 사이트에 가는지 같은 정보는 새어 나간다.

**Enhanced Open(OWE)**은 비밀번호 없이도 **기기마다 따로 암호화**한다. 연결하는 순간 공유기와 폰이 즉석에서 비밀 키를 만들어 나눠 갖는다. 그래서:

- **옆에서 엿듣기만 하는 사람**은 아무것도 못 본다.
- 하지만 **가짜 공유기를 같은 이름으로 띄운 사람**은 막지 못한다. OWE는 상대가 진짜인지 확인하지 않는다. 가짜 공유기와도 똑같이 암호화된 연결을 만들 뿐이다.

폰에서는 보통 자물쇠가 없는 "개방형"처럼 보이거나 "Enhanced Open"으로 표시된다. 사용자가 할 일은 없다. 공유기 쪽에서 켜 주면 된다.

### WPA3-Enterprise: 회사 계정 와이파이

회사나 학교에서 아이디와 비밀번호(또는 인증서)로 들어가는 와이파이는 **Enterprise** 방식이다. 연결할 때 폰이 회사의 인증 서버와 대화한다. 여기서 가장 중요한 건 WPA3냐 아니냐보다 **폰이 "이 서버가 진짜 우리 회사 서버인가"를 확인하는지**다.

- 회사가 안내한 대로 **CA 인증서와 서버 도메인을 지정**한다.
- "인증서 확인 안 함"을 고르면, 같은 이름의 가짜 공유기가 내 회사 계정 비밀번호를 받아 갈 수 있다.

![Enhanced Open과 WPA3-Enterprise: 막는 것과 못 막는 것](/images/wpa3-owe-ent.svg)

## 전문가 노트

### OWE: 연결 요청에 실린 Diffie-Hellman

OWE(Opportunistic Wireless Encryption, RFC 8110)는 **AKM 18**이다. 인증 프레임은 Open System 그대로이고, 키 교환은 **Association Request/Response**에 실린다.

1. 단말은 Association Request에 **OWE Diffie-Hellman Parameter 요소**(그룹 번호 + 자기 공개 키)를 넣는다.
2. AP는 같은 요소를 Association Response에 넣어 자기 공개 키를 돌려준다.
3. 양쪽은 ECDH 공유 비밀에서 HKDF로 **PMK**를 만든다. PMKID는 두 공개 키의 해시로 만든다.
4. 그 PMK로 평소의 4-way handshake를 한다.

- **그룹 19는 필수**, 20·21은 선택이다. AP가 지원하지 않는 그룹이면 상태 코드 77로 거절하고 단말이 다른 그룹으로 재시도한다.
- **PMF는 필수다.** Enhanced Open 인증은 PMF를 요구한다. 그래서 개방망에서 흔하던 위조 deauth도 막힌다.
- 공개 키는 연결마다 새로 만든다. 매 세션 키가 다르고, 한 사용자의 키로 다른 사용자의 통신을 풀 수 없다. 개방망에서도 **사용자 간 도청**이 막힌다.

**못 막는 것**은 분명하다. 인증이 없으므로 공격자의 AP도 정상적으로 OWE를 수행한다. 능동적인 evil twin은 그대로 성립한다. OWE의 목표는 "수동 도청 방지"이고, 그 이상을 기대하면 안 된다. 상대 확인이 필요하면 비밀번호를 게시하더라도 **SAE-PK**(2편)가 맞는 도구다.

### OWE 전환 모드: 숨은 SSID 한 쌍

개방망을 OWE로 바꾸는 순간 OWE를 모르는 단말은 접속하지 못한다. 그래서 **OWE 전환 모드**는 BSS 두 개를 짝지어 운영한다.

- **개방 BSS**: 보이는 SSID(예: `Cafe-WiFi`), 암호화 없음. 비콘에 **OWE Transition Mode 요소**(Wi-Fi Alliance 벤더 요소)를 넣어 짝이 되는 OWE BSS의 BSSID와 SSID를 알린다.
- **OWE BSS**: **숨은 SSID**(예: `Cafe-WiFi-owe`), AKM 18. 비콘에 같은 요소로 개방 BSS를 가리킨다.
- OWE를 아는 단말은 사용자가 `Cafe-WiFi`를 고르면 실제로는 숨은 OWE BSS에 붙는다. 모르는 단말은 개방 BSS에 붙는다.

```ini
# 개방 BSS
ssid=Cafe-WiFi
owe_transition_ifname=wlan0-1

# OWE BSS (같은 무선의 두 번째 BSS)
bss=wlan0-1
ssid=Cafe-WiFi-owe
ignore_broadcast_ssid=1
wpa=2
wpa_key_mgmt=OWE
rsn_pairwise=CCMP
ieee80211w=2
owe_transition_ifname=wlan0
```

- 전환 모드에도 Personal과 같은 다운그레이드가 있다. 공격자가 개방 BSS만 띄우면 OWE 단말도 개방으로 붙는다. Transition Disable **비트 3**이 이걸 막는다. 한 번 OWE로 붙은 단말은 그 SSID의 개방 쪽에 붙지 않는다.
- 숨은 SSID라서 스캐너에 SSID가 빈 BSSID가 하나씩 더 보인다. 망 점검 때 "모르는 숨은 AP"로 오인하지 않도록 목록에 기록해 둔다.
- 6 GHz에는 개방망이 허용되지 않는다. 6 GHz 공공망은 **OWE 전용**이어야 한다.

### WPA3-Enterprise의 세 모드

WPA3-Enterprise는 하나가 아니다.

| 모드 | AKM | PMF | 암호 | 뜻 |
|---|---|---|---|---|
| WPA3-Enterprise only | 802.1X (AKM 1 또는 5 등) | **필수** | CCMP-128 등 | 사실상 "WPA2-Enterprise + PMF 필수" |
| 전환 모드 | 802.1X | 선택 | CCMP-128 | PMF 없는 옛 단말 허용 |
| **192비트 모드** | **AKM 12 (Suite B 192)** | **필수** | **GCMP-256**, 관리 프레임 BIP-GMAC-256 | CNSA 수준, 정부·금융 대상 |

- 일반 기업에 필요한 건 대부분 첫 줄이다. 핵심 변화는 **PMF 필수**이고, 인증 자체는 여전히 EAP다. 그래서 EAP 방식과 인증서 검증이 보안을 결정한다.
- **192비트 모드**는 모든 구간을 맞춘다. EAP는 EAP-TLS만, TLS 암호 모음은 `TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384` 계열, 인증서는 ECDSA P-384 또는 RSA 3072비트 이상. 하나라도 어긋나면 연결이 실패하므로, 서버 인증서와 단말 인증서의 키 종류·길이부터 확인한다.

```ini
# hostapd, 192비트 모드 감각
wpa_key_mgmt=WPA-EAP-SUITE-B-192
rsn_pairwise=GCMP-256
group_cipher=GCMP-256
group_mgmt_cipher=BIP-GMAC-256
ieee80211w=2
ieee8021x=1
```

### 진짜 약점은 EAP와 인증서 검증

[로밍 5편](/ko/posts/wifi-roaming-5-security/)에서 말했듯 Enterprise 망의 가짜 AP 공격은 **단말이 서버 인증서를 제대로 검증하지 않을 때** 성립한다. 특히 PEAP-MSCHAPv2는:

- 서버 검증이 없으면 가짜 RADIUS 서버가 MSCHAPv2 응답을 받아 내고, 그 응답은 오프라인에서 비밀번호 대입이 가능하다.
- 사용자가 인증서 경고를 "연결"로 넘기는 순간 같은 처지가 된다.

그래서 WPA3 규격의 Enterprise 쪽 개정은 **단말의 서버 인증서 검증**을 강하게 요구하는 방향으로 갔다. 설정된 CA가 없을 때 사용자에게 처음 본 인증서를 확인시키고 기억하는 절차(TOFU 계열)까지 정의한다. 하지만 운영자 입장에서 정답은 여전히 하나다.

- **MDM으로 CA 인증서와 서버 도메인(`domain_suffix_match` 등)을 배포**한다.
- 가능하면 **EAP-TLS**(클라이언트 인증서)로 간다. 비밀번호가 없으니 받아 낼 비밀번호도 없다.
- PEAP/TTLS를 유지한다면 CA 고정 + 도메인 일치를 강제하고, 사용자에게 수동 설정을 맡기지 않는다.

### RADIUS 구간: AP 뒤쪽도 망이다

무선 구간을 아무리 막아도, AP와 RADIUS 서버 사이가 약하면 소용없다. 2024년 공개된 **Blast-RADIUS**(CVE-2024-3596)는 RADIUS/UDP의 MD5 기반 응답 인증자를 중간자가 위조해, **Access-Reject를 Access-Accept로** 바꿀 수 있음을 보였다. AP(NAS)와 RADIUS 서버 사이의 경로에 공격자가 있어야 하지만, 지점 AP가 인터넷을 건너 본사 RADIUS로 붙는 구성은 정확히 그 조건이다.

- 양쪽에서 **Message-Authenticator 속성을 필수**로 한다(최근 FreeRADIUS·hostapd 등은 이를 강제하는 설정이 있다).
- 가능하면 **RADIUS over TLS(RadSec)**를 쓰거나, 최소한 RADIUS 트래픽을 관리용 VPN·VLAN 안에 둔다.
- RADIUS 공유 비밀도 길고 무작위로, AP마다 다르게 둔다.

### 점검 체크리스트

- [ ] 공공 개방망을 OWE(또는 OWE 전환 모드)로 바꿨는가. 6 GHz는 OWE 전용인가
- [ ] OWE 전환 모드라면 `transition_disable=0x08`을 켰는가, 숨은 OWE BSSID를 자산 목록에 기록했는가
- [ ] OWE가 evil twin을 막지 않는다는 점을 안내·정책에 반영했는가
- [ ] 회사망이 최소 "WPA3-Enterprise only"(PMF 필수)인가
- [ ] 단말 프로필에 CA 인증서와 서버 도메인이 **배포**되어 있는가(사용자 수동 설정 금지)
- [ ] PEAP-MSCHAPv2를 EAP-TLS로 옮길 계획이 있는가
- [ ] 192비트 모드라면 서버·단말 인증서의 키 종류·길이와 TLS 암호 모음이 요건에 맞는가
- [ ] RADIUS에 Message-Authenticator 필수, RadSec 또는 보호된 경로, AP별 고유 공유 비밀

## 마치며

Enhanced Open은 "비밀번호 없는 망에도 최소한 개인별 암호화"를, WPA3-Enterprise는 "회사망에 PMF와 더 강한 암호 선택지"를 준다. 둘 다 같은 한계를 기억해야 한다. **OWE는 상대를 확인하지 않고, Enterprise는 단말이 서버를 확인할 때만 안전하다.** 그리고 무선 뒤쪽의 RADIUS 구간도 같은 망의 일부다.

마지막 편은 지금까지 본 WPA3의 각 부분을 **캡처로 확인하고, 연결이 안 될 때 원인을 좁히는 법**이다.

> **직접 1분 점검 — Airlens.** 이 글에서 다룬 Wi-Fi 설정이 지금 쓰는 네트워크와 주변 AP, 내 단말(인증서·DNS)에 어떻게 돼 있는지 한 장에 모아 확인할 수 있다. 무엇을 왜 보는지는 [Airlens 보고서의 보안 점검](/ko/posts/airlens-security-report/)에 정리해 두었다.
>
> 📱 [Google Play에서 Airlens 받기](https://play.google.com/store/apps/details?id=app.airlens) — 점검은 **무료**, 결과를 **PDF로 남겨 건네려면 Pro**(₩4,900, 한 번 결제).

### 참고자료

- RFC 8110, Opportunistic Wireless Encryption
- Wi-Fi Alliance, WPA3 Specification (Enterprise 모드, 192비트 모드, 서버 인증서 검증), Wi-Fi CERTIFIED Enhanced Open
- IEEE 802.11-2020 (AKM 12·18, BIP-GMAC-256)
- Goldberg 외, "RADIUS/UDP Considered Harmful" (Blast-RADIUS, USENIX Security 2024), CVE-2024-3596
- hostapd.conf 예제 파일 (`owe_transition_ifname`, `transition_disable`, `WPA-EAP-SUITE-B-192`, `group_mgmt_cipher`)
