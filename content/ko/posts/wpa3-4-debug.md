---
title: "WPA3 깊이 보기 ④ — 캡처로 확인하고, 안 붙을 때 원인 좁히기"
date: 2026-12-20T13:50:00+09:00
draft: false
series: ["WPA3 깊이 보기"]
tags: ["WPA3", "SAE", "Wireshark", "캡처", "디버깅", "wpa_supplicant", "hostapd", "보안점검"]
description: "WPA3로 바꿨더니 어떤 기기는 안 붙고, 어떤 기기는 느리게 붙는다. 비콘의 RSNE·RSNXE 읽기, SAE Commit·Confirm 캡처, 상태 코드로 원인 찾기, SAE 캡처 복호화, 그리고 직접 재 볼 측정 항목과 연재 종합 점검표."
---

> "WPA3 깊이 보기" 연재의 마지막 글이다. [1편](/ko/posts/wpa3-1-sae/) SAE, [2편](/ko/posts/wpa3-2-transition/) 전환 모드, [3편](/ko/posts/wpa3-3-owe-enterprise/) OWE와 Enterprise에 이어, 이번에는 **실제로 보고 고치는 법**이다.

## 기본: WPA3로 바꾼 뒤 흔한 문제

| 증상 | 흔한 이유 | 해볼 것 |
|---|---|---|
| 오래된 노트북·프린터가 안 붙는다 | WPA3를 모른다 | 그 기기용 WPA2 망을 따로 만든다(2편) |
| 폰은 되는데 PC가 안 붙는다 | 무선 드라이버가 오래됐다 | 노트북 제조사 사이트에서 무선 드라이버 업데이트 |
| 저장된 망에 갑자기 못 붙는다 | 예전 WPA2 설정이 남아 있다 | 그 망을 "삭제(저장 안 함)"하고 다시 연결 |
| 6 GHz만 안 보인다 | 6 GHz는 WPA3 전용 + 최신 방식만 | 공유기에서 6 GHz 보안이 WPA3인지, 기기가 6 GHz를 지원하는지 |
| 연결이 전보다 느리다 | WPA3 계산이 조금 더 든다 | 대부분 체감 못 할 수준. 매번 수 초 걸리면 공유기 펌웨어 확인 |

그리고 Airlens에서 공유기를 누르면 그 망이 **WPA2/WPA3 중 무엇을 광고하는지, 관리 프레임 보호가 필수인지**가 나온다. 바꾼 설정이 실제로 적용됐는지 먼저 여기서 확인한다.

![WPA3 연결 캡처: 비콘 → SAE → 연결 → 4-way에서 볼 지점](/images/wpa3-debug.svg)

## 전문가 노트

### 1단계: 비콘에서 광고 내용 읽기

연결 문제의 절반은 **AP가 무엇을 광고하는지**에서 풀린다. 비콘·프로브 응답에서 볼 것은 세 곳이다.

**RSNE(RSN 요소)**

- AKM 목록: 2(PSK), 8(SAE), 9(FT-SAE), 24(SAE-EXT-KEY), 18(OWE), 1·5(802.1X), 12(Suite B 192)
- 쌍 암호(pairwise)와 그룹 암호: CCMP-128, GCMP-256
- RSN Capabilities의 **MFPC(PMF 가능)·MFPR(PMF 필수)** 비트
- 그룹 관리 암호: BIP-CMAC-128, BIP-GMAC-256

**RSNXE(RSN Extension 요소)**

- **SAE H2E** 비트, SAE-PK 비트 등. RSNXE가 없으면 그 AP는 H2E를 쓰지 않는다.

**Supported Rates의 BSS membership selector**

- **123(SAE H2E only)**: 이게 있으면 H2E를 모르는 단말은 접속 대상에서 빠진다.

Wireshark 필터 예시:

```text
wlan.rsn.akms.type == 8                 # SAE를 광고하는 BSS
wlan.rsn.capabilities.mfpr == 1         # PMF 필수
wlan.fc.type_subtype == 0x08 && !wlan.rsnx   # RSNXE 없는 비콘
```

필드 이름은 버전에 따라 조금씩 다르므로 해당 버전의 필터 참조에서 확인한다.

### 2단계: SAE 교환 읽기

SAE는 **Authentication 프레임, 알고리즘 3**이다. `wlan.fixed.auth.alg == 3`으로 거른다.

| 시퀀스 번호 | 뜻 | 볼 것 |
|---|---|---|
| 1 | Commit | 그룹 번호, 상태 코드(0 = hunting-and-pecking, **126 = H2E**), anti-clogging 토큰 유무, 비밀번호 식별자 |
| 2 | Confirm | send-confirm 카운터 |

상태 코드로 원인을 바로 좁힐 수 있다.

| AP 응답 상태 코드 | 뜻 | 원인 |
|---|---|---|
| 76 | Anti-clogging token required | AP가 SAE 부하 상태. 단말이 토큰을 붙여 재시도하는지 확인 |
| 77 | Unsupported finite cyclic group | 단말 그룹이 `sae_groups`에 없음. 단말이 다른 그룹으로 재시도하는지 |
| 126 / 0 불일치 | H2E 여부 불일치 | AP는 H2E만(`sae_pwe=1`)인데 단말이 0으로 시도, 또는 그 반대 |
| Confirm 없이 반복 Commit | 비밀번호 불일치 또는 구현 문제 | 양쪽 Commit은 성공했는데 Confirm 검증 실패 → 비밀번호(또는 식별자) 확인 |
| 123 (Unknown password identifier) | 식별자 불일치 | `sae_password ...|id=` 목록과 단말 설정 |

SAE에서 **비밀번호가 틀리면 Commit은 정상적으로 오가고 Confirm에서 실패**한다. WPA2에서 "4-way handshake M2 MIC 실패"로 보이던 것이 WPA3에서는 이 위치로 옮겨 온다. 로그를 볼 때 이 차이를 기억해 둔다.

### 3단계: 연결과 4-way handshake

- Association Request의 RSNE에 **단말이 고른 AKM 하나와 PMKID**(캐시가 있으면)가 들어간다. SAE를 기대했는데 AKM 2가 보이면, 단말 프로필이 PSK로 저장된 것이다(2편 다운그레이드 조건).
- OWE라면 Association Request/Response에 **OWE DH Parameter 요소**가 보여야 한다(3편).
- 4-way handshake M3의 **RSNE가 비콘과 일치**하는지, Transition Disable KDE가 있는지 본다(M3는 암호화된 Key Data라 복호화가 필요하다).

### SAE 캡처 복호화

WPA2-PSK는 비밀번호와 SSID만 알면 PMK를 계산할 수 있었다. SAE와 OWE는 **PMK가 매 연결의 무작위 값에서 나오므로 비밀번호만으로는 복호화할 수 없다.** PMK를 직접 구해 넣어야 한다.

- 랩의 hostapd를 `-d -K`(키 데이터를 디버그 로그에 포함)로 띄우거나, 단말 쪽 wpa_supplicant를 `-d -K`로 띄워 로그에서 해당 연결의 **PMK**를 얻는다.
- Wireshark의 802.11 복호화 키에 **`wpa-psk`(PMK 16진수)** 형식으로 넣는다. PMK를 넣고 4-way handshake가 캡처돼 있으면 그 세션이 풀린다.
- 이 방법은 **내 랩 장비에서만** 쓴다. `-K` 로그에는 키가 그대로 남으므로 시험이 끝나면 로그를 지운다.

### 단말 쪽 설정과 로그

**Linux(wpa_supplicant)**

```ini
network={
    ssid="lab-wpa3"
    key_mgmt=SAE
    sae_password="long-random-password"
    ieee80211w=2
    sae_pwe=2
}
```

- `sae_pwe`는 hostapd와 같은 의미다. AP가 H2E만이면 단말도 1 또는 2여야 한다.
- NetworkManager라면 `nmcli con modify <이름> wifi-sec.key-mgmt sae`. NM이 SAE를 지원해도 하위 wpa_supplicant 빌드에 SAE가 빠져 있으면 실패하므로 둘 다 확인한다.
- 로그에서 `SAE:` 접두 메시지가 교환 단계를 보여 준다.

**Android / Windows / macOS·iOS**

- 대부분 망 보안을 자동으로 고르지만, 수동으로 "WPA3-Personal"을 고르는 칸이 있으면 기존 "WPA2/WPA3" 저장 프로필과 따로 저장된다. 안 붙으면 프로필을 지우고 다시 만드는 게 먼저다.
- Windows는 무선 드라이버가 WPA3·H2E 지원 여부를 결정한다. `netsh wlan show drivers`의 지원 인증 목록에서 WPA3-Personal이 보이는지 확인한다.

### 직접 재 볼 것: 랩 측정 항목

이 연재의 수치는 표준과 공개 자료에서 왔다. 내 AP와 단말에서 재 보면 그 자체로 쓸 만한 데이터가 된다.

- **연결 시간 분해**: 첫 SAE Commit → 마지막 Confirm → Association Response → EAPOL M4. WPA2-PSK와 같은 위치에서 번갈아 재고, 그룹 19·20, H2E·hunting-and-pecking별로 나눈다.
- **AP의 SAE 처리 한계**: 무작위 MAC으로 Commit을 늘려 가며, anti-clogging이 시작되는 시점과 정상 단말의 연결 시간이 얼마나 늘어나는지.
- **PMKSA 캐싱 효과**: 같은 AP에 재연결할 때 SAE를 건너뛰는지(Association Request에 PMKID), 그때 연결 시간이 얼마나 줄어드는지.
- **Transition Disable 동작**: 전환 모드 AP에서 `transition_disable=0x01`로 한 번 붙은 뒤, PSK만 광고하는 같은 SSID의 시험 AP에 단말이 붙는지(붙지 않아야 정상). 단말 OS별로 결과가 다를 수 있다.

### 연재 종합 점검표

- [ ] Personal: SAE + PMF 필수, `sae_pwe` 2(2.4/5 GHz)·1(6 GHz), 그룹 19 포함(1편)
- [ ] AP 펌웨어가 Dragonblood 이후 버전, SAE 폭주 시 anti-clogging 동작(1편)
- [ ] 전환 모드 최소화, 필요시 Transition Disable과 WPA2 전용 SSID 분리(2편)
- [ ] 비밀번호 게시 장소는 SAE-PK 검토(2편)
- [ ] 공공 개방망은 OWE(전환 모드면 Transition Disable 비트 3), 6 GHz는 OWE 전용(3편)
- [ ] 회사망은 PMF 필수, CA·서버 도메인 배포, EAP-TLS 지향, RADIUS 보호(3편)
- [ ] 같은 SSID 안의 모든 BSS·밴드·MLO 링크의 RSNE가 같은가([MLO 2편](/ko/posts/wifi7-mlo-2-setup-keys/))
- [ ] Wi-Fi 7 AP라면 AKM 24, GCMP-256, 비콘 보호
- [ ] 캡처로 비콘 RSNE·RSNXE, SAE 상태 코드, Association RSNE를 한 번씩 확인했는가(4편)

## 마치며

WPA3는 이름 하나지만 속은 여러 부품이다. Personal의 SAE, 그 주변을 지키는 Transition Disable과 SAE-PK, 개방망의 OWE, 회사망의 PMF와 192비트 모드. 연결이 안 될 때는 이 부품 중 **어디서 양쪽 기대가 어긋났는지**를 찾는 일이고, 순서는 늘 같다. 비콘의 광고 → SAE 상태 코드 → 연결 요청의 AKM → 4-way handshake.

네 편을 한 줄씩 정리하면 이렇다.

1. [SAE](/ko/posts/wpa3-1-sae/): 비밀번호에서 나온 값을 공중에 내놓지 않는다. H2E로 사이드채널을 닫았다.
2. [전환 모드](/ko/posts/wpa3-2-transition/): 섞인 망은 끌려 내려간다. Transition Disable과 SAE-PK로 막는다.
3. [OWE와 Enterprise](/ko/posts/wpa3-3-owe-enterprise/): OWE는 엿듣기만 막고, Enterprise는 인증서 검증이 전부다.
4. 캡처와 진단(이 글): 광고 → SAE → 연결 → 4-way 순으로 어긋난 곳을 찾는다.

> **직접 1분 점검 — Airlens.** 이 글에서 다룬 Wi-Fi 설정이 지금 쓰는 네트워크와 주변 AP, 내 단말(인증서·DNS)에 어떻게 돼 있는지 한 장에 모아 확인할 수 있다. 무엇을 왜 보는지는 [Airlens 보고서의 보안 점검](/ko/posts/airlens-security-report/)에 정리해 두었다.
>
> 📱 [Google Play에서 Airlens 받기](https://play.google.com/store/apps/details?id=app.airlens) — 점검은 **무료**, 결과를 **PDF로 남겨 건네려면 Pro**(₩4,900, 한 번 결제).

### 참고자료

- IEEE 802.11-2020 (RSNE, RSNXE, SAE 상태 코드, BSS membership selector)
- Wi-Fi Alliance, WPA3 Specification
- hostapd·wpa_supplicant 문서와 예제 설정 (`sae_pwe`, `-K` 디버그 옵션)
- Wireshark 문서: IEEE 802.11 디스플레이 필터 참조, WLAN 복호화 키 형식(`wpa-psk`)
