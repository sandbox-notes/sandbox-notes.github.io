---
title: "Wi-Fi 7 MLO ② — 한 번의 연결로 링크 셋을 묶는 법: ML 연결과 MLD 단위 키"
date: 2026-12-20T12:50:00+09:00
draft: false
series: ["Wi-Fi 7 MLO"]
tags: ["Wi-Fi 7", "802.11be", "MLO", "4-way handshake", "WPA3", "SAE", "GCMP-256"]
description: "MLO 연결은 한 링크에서 한 번만 일어나지만, 그 안에서 링크 셋의 수락 여부와 키가 함께 정해진다. Per-STA Profile, MLD 주소로 만드는 PTK, 링크마다 따로인 GTK·IGTK·BIGTK, 그리고 다른 링크로 재전송해도 다시 암호화할 필요가 없는 이유."
---

> "Wi-Fi 7 MLO" 연재의 두 번째 글이다. [1편](/ko/posts/wifi7-mlo-1-structure/)에서 단말이 AP MLD의 링크들을 **알아내는** 과정을 봤다. 이번에는 그 링크들을 **한 번의 연결로 묶는** 과정이다.

## 기본: 연결은 한 번, 결과는 링크 여러 개

MLO 단말은 링크마다 따로 연결하지 않는다. **링크 하나에서 한 번 연결 요청을 보내면서 "나머지 링크도 같이 쓰겠다"고 적는다.** 공유기는 링크별로 허락 여부를 돌려준다. 그 뒤 비밀번호 확인과 암호 키 만들기도 **한 번만** 한다.

그래서 이런 일이 생길 수 있다.

- 셋 중 **두 링크만** 붙는다. 공유기가 한 링크를 거절했거나, 단말이 애초에 그 링크를 요청하지 않은 것이다.
- 6 GHz 링크만 빠진다. 6 GHz는 **WPA3와 관리 프레임 보호(PMF)가 필수**라서, 다른 밴드를 WPA2로 열어 둔 공유기에서 흔히 생긴다.

### 공유기 설정에서 할 일

- MLO를 쓸 SSID는 **모든 밴드를 WPA3(SAE)로** 맞춘다. "WPA2/WPA3 혼합"은 MLO를 꺼 버리거나 일부 링크만 붙게 만들 수 있다.
- **PMF는 "필수"**로 둔다.
- 옛 기기가 WPA2만 된다면 **별도의 SSID**를 만들어 그쪽에 붙인다. 이건 [로밍 연재 5편](/ko/posts/wifi-roaming-5-security/)에서 권한 것과 같다.

![MLO 연결: 한 링크에서 협상하고, 키는 MLD 단위와 링크 단위로 나뉜다](/images/mlo-keys.svg)

## 전문가 노트

### ML 연결: Per-STA Profile

연결은 단말이 고른 링크 하나(흔히 **setup link** 또는 association link라고 부른다)에서 일어난다. 흐름은 보통의 연결과 같다. 인증(SAE 등) → Association Request/Response → 4-way handshake. 다른 점은 프레임 안이다.

**Association Request**에는 Basic Multi-Link 요소가 들어간다.

- Common Info: **non-AP MLD의 MLD MAC 주소**, EML·MLD Capabilities
- 같이 쓰고 싶은 다른 링크마다 **Per-STA Profile** 하나: Link ID, 그 링크에서 쓸 **단말의 링크 주소**, 그 링크에서의 능력(HT/VHT/HE/EHT Capabilities 등). 1편의 상속 규칙으로 setup link와 같은 건 생략한다.

**Association Response**도 같은 구조다. 링크별 Per-STA Profile에 **상태 코드**가 따로 붙어서, 어떤 링크는 성공이고 어떤 링크는 거절일 수 있다. setup link 자체의 결과는 프레임 본문의 상태 코드다. setup link가 거절되면 전체가 실패한다.

디버깅할 때 보는 순서는 이렇다.

1. 단말이 요청한 링크가 몇 개인가(Association Request의 Per-STA Profile 수). **요청을 안 했으면 AP 문제가 아니다.**
2. 응답의 링크별 상태 코드. 거절 이유가 여기 있다.
3. 수락된 링크에서 단말의 링크 주소가 실제로 데이터 프레임에 나타나는가.

### 인증과 PMKSA는 MLD 주소로

SAE 인증 프레임에도 Basic ML 요소가 실려 **MLD MAC 주소**를 알린다. SAE 교환과 그 결과인 **PMKSA는 두 MLD 주소 사이**에 만들어진다. 어느 링크로 인증했든 같은 PMKSA다. 다음에 다른 링크를 setup link로 써서 다시 붙어도 PMKSA 캐싱이 통한다.

### 4-way handshake: PTK 하나, 그룹 키는 링크마다

EAPOL-Key 교환은 setup link에서 한 번 일어난다. 핵심은 **키 유도에 들어가는 주소**다.

- **PTK**는 AA = AP MLD 주소, SPA = non-AP MLD 주소로 유도한다. 즉 **링크와 무관한 PTK 하나**가 모든 링크에서 쓰인다.
- 메시지에는 MLO용 KDE들이 붙는다.

| KDE | 메시지 | 내용 |
|---|---|---|
| MAC Address KDE | M1·M2 | 각자의 MLD 주소 |
| MLO Link KDE | M2·M3 | 링크별 Link ID와 링크 주소. M3 쪽에는 각 링크의 **RSNE/RSNXE** |
| MLO GTK KDE | M3 | 링크별 GTK (Link ID 포함) |
| MLO IGTK KDE | M3 | 링크별 IGTK (PMF) |
| MLO BIGTK KDE | M3 | 링크별 BIGTK (비콘 보호) |

M3의 MLO Link KDE에 **각 링크의 RSNE가 실리는 것**이 중요하다. 단말은 연결 전에 비콘·프로브 응답으로 본 각 링크의 보안 설정과, 키로 보호된 M3 안의 값을 비교한다. 공격자가 다른 링크의 비콘을 위조해 약한 보안을 광고했더라도 여기서 어긋나 연결이 깨진다. 기존 RSNE 검증(다운그레이드 방지)을 **모든 링크로 넓힌 것**이다.

그룹 키 갱신(Group Key Handshake)도 MLO GTK/IGTK/BIGTK KDE로 **모든 링크의 그룹 키를 한 번에** 갱신한다.

### 왜 그룹 키는 링크마다인가

브로드캐스트·멀티캐스트는 **링크마다 따로** 나간다. 각 affiliated AP가 자기 채널의 레거시 단말에게도 같은 프레임을 보내야 하기 때문이다. 레거시 단말은 그 링크의 GTK만 알고 있으니, 그룹 키는 링크마다 다를 수밖에 없다.

그 결과 MLO 단말은 같은 브로드캐스트를 링크 수만큼 받을 수 있다. AP MLD는 같은 그룹 프레임을 링크마다 보낼 때 **같은 시퀀스 번호**를 쓰고, 단말 MLD는 그걸로 중복을 버린다. 이 중복 제거가 빠진 드라이버에서는 mDNS·ARP가 두세 번씩 위로 올라가는 현상이 보인다.

### 유니캐스트 암호화는 MLD 주소로: 링크를 바꿔 재전송해도 그대로

MLO의 가장 우아한 부분이다. 개별 주소 프레임을 CCMP/GCMP로 암호화할 때, **AAD와 nonce에 링크 주소 대신 MLD 주소**를 넣는다.

- 공중에 나가는 헤더의 A1/A2는 링크 주소다(그 링크의 BSSID와 단말 링크 주소).
- 하지만 MIC와 nonce 계산은 MLD 주소 기준이라, **같은 MPDU를 다른 링크로 다시 보내도 다시 암호화할 필요가 없다.** 헤더의 주소만 바꿔 끼우면 된다.
- PN(패킷 번호)은 PTK가 하나이므로 **링크를 통틀어 하나의 공간**이다. 수신 측 재전송 방지 카운터도 링크가 아니라 MLD 기준이다.

같은 이유로 **시퀀스 번호와 Block Ack**도 MLD 단위다. TID별 시퀀스 번호 공간은 링크를 통틀어 하나이고, ADDBA 협상은 한 링크에서 한 번 하면 모든 링크에 적용된다. 재정렬 버퍼는 MLD 수준에 있다. 그래서 TID 하나의 MPDU들이 여러 링크로 흩어져 나가도 순서대로 조립된다.

> 실무 함정: 캡처로 복호화할 때 링크 주소로 nonce를 만들면 MIC가 맞지 않는다. 복호화 도구가 MLO 연결의 MLD 주소를 알아야 한다(④편).

### Wi-Fi 7과 보안 요건

6 GHz 링크는 원래부터 **WPA3-Personal(SAE)·Enhanced Open(OWE)·WPA3-Enterprise만** 허용하고 PMF가 필수다. MLD의 링크들 사이에 보안 설정이 다르면 ① 단말이 일부 링크만 요청하거나 ② AP가 MLO를 꺼 버리는 식으로 구현마다 다르게 깨진다. 같은 SSID의 모든 링크를 같은 AKM·같은 PMF 정책으로 맞추는 것이 실무의 정답이다.

Wi-Fi Alliance의 WPA3 규격은 Wi-Fi 7 기기에 다음을 요구한다.

- **AKM 24 (SAE-EXT-KEY)**: SAE를 더 큰 그룹과 SHA-384 계열로 확장한 AKM. 기존 AKM 8(SAE)과 함께 광고할 수 있다.
- **GCMP-256** 암호 모음 지원
- **비콘 보호(Beacon Protection)**

hostapd로 시험할 때의 감각은 이 정도다.

```ini
wpa_key_mgmt=SAE SAE-EXT-KEY
rsn_pairwise=CCMP GCMP-256
ieee80211w=2
sae_pwe=2          # H2E 사용 (6 GHz는 H2E 필수)
beacon_prot=1
```

MLD 구성 자체(어떤 BSS들을 한 AP MLD로 묶을지)는 hostapd 버전과 드라이버(특히 벤더 드라이버)에 따라 설정 방식이 다르므로, 해당 트리의 예제를 따른다.

### 링크 하나가 끊기면

MLD 단위 연결이므로 **Deauthentication/Disassociation은 MLD 전체**를 끊는다. 어느 링크로 받았든 모든 링크가 해제된다. 그래서 PMF가 꺼진 MLO 망에서 위조 deauth 한 장은 세 링크를 한꺼번에 끊는다. 링크 하나만 내려놓는 건 별도 절차(③편의 링크 재구성, TID-to-Link Mapping으로 비활성화)다.

### 점검 체크리스트

- [ ] 단말의 Association Request에 기대한 수만큼 Per-STA Profile이 있는가
- [ ] Association Response의 링크별 상태 코드가 모두 성공인가. 거절이면 코드값을 기록
- [ ] 모든 링크의 RSNE가 같고(AKM·PMF·암호 모음), M3의 MLO Link KDE 안 RSNE와 비콘이 일치하는가
- [ ] 6 GHz 링크 포함 시 SAE H2E, PMF 필수가 설정됐는가
- [ ] Wi-Fi 7 단말 상대로 AKM 24 + GCMP-256 연결이 실제로 성립하는가
- [ ] 그룹 키 갱신 후 **모든 링크**에서 브로드캐스트가 복호화되는가(링크 하나만 갱신되는 버그 확인)
- [ ] 단말 쪽에서 링크별 중복 브로드캐스트가 걸러지는가(ARP·mDNS 중복 수신 여부)

## 마치며

MLO 연결은 "한 링크에서 한 번"이지만, 그 한 번 안에 **링크별 수락 여부**, **MLD 단위의 PTK·PN·시퀀스 번호·Block Ack**, **링크 단위의 GTK·IGTK·BIGTK**가 함께 정해진다. 기준을 기억하면 헷갈리지 않는다. 유니캐스트는 MLD 것이고, 레거시 단말과 나눠 쓰는 것(그룹 키, 비콘)은 링크 것이다.

다음 편은 이렇게 묶은 링크들 위에서 **트래픽을 어느 링크로 보낼지, 링크를 어떻게 끄고 바꾸는지**를 다룬다. EMLSR의 전환 비용도 거기서 숫자로 본다.

> **직접 1분 점검 — Airlens.** 이 글에서 다룬 Wi-Fi 설정이 지금 쓰는 네트워크와 주변 AP, 내 단말(인증서·DNS)에 어떻게 돼 있는지 한 장에 모아 확인할 수 있다. 무엇을 왜 보는지는 [Airlens 보고서의 보안 점검](/ko/posts/airlens-security-report/)에 정리해 두었다.
>
> 📱 [Google Play에서 Airlens 받기](https://play.google.com/store/apps/details?id=app.airlens) — 점검은 **무료**, 결과를 **PDF로 남겨 건네려면 Pro**(₩4,900, 한 번 결제).

### 참고자료

- IEEE 802.11be-2024 (ML setup, Per-STA Profile, MLO KDE들, MLD 주소 기반 AAD/nonce, 그룹 주소 프레임 중복 제거)
- IEEE 802.11-2020 (RSNA, 4-way handshake, PMF, 비콘 보호)
- Wi-Fi Alliance, WPA3 Specification (Wi-Fi 7 요구 사항: AKM 24, GCMP-256, 비콘 보호)
- hostapd.conf 예제 파일 (`wpa_key_mgmt`, `rsn_pairwise`, `ieee80211w`, `sae_pwe`, `beacon_prot`)
