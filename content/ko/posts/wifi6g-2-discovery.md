---
title: "6 GHz 깊이 보기 ② — 찾기와 보안 요구: RNR, FILS Discovery, 그리고 WPA2 금지"
date: 2026-12-20T14:10:00+09:00
draft: false
series: ["6GHz 깊이 보기"]
tags: ["6GHz", "RNR", "FILS Discovery", "Short SSID", "Probe", "WPA3", "OWE", "PMF"]
description: "6 GHz AP는 59개 채널 중 어디에 있을까. 2.4/5 GHz 비콘에 실린 RNR, 20 ms마다 나가는 FILS Discovery와 broadcast Probe Response, 제한된 probe, Short SSID. 그리고 6 GHz에서 WPA2·개방망이 금지된 이유와 그 결과."
---

> "6GHz 깊이 보기" 두 번째 글이다. [①편](/ko/posts/wifi6g-1-band/)에서 6 GHz의 채널과 PSC를 봤다. 이번에는 단말이 6 GHz AP를 **어떻게 찾는지**, 그리고 6 GHz에 들어가려면 **어떤 보안 조건**을 맞춰야 하는지 본다.

## 기본: 6 GHz는 "옆 대역이 알려 준다"

예전 방식대로라면 단말은 모든 채널을 돌며 "누구 있어요?"(probe)라고 묻거나, 각 채널에서 공유기 신호(비콘)를 기다린다. 6 GHz에서 이걸 59개 채널에 하면 너무 느리고, 수많은 기기가 6 GHz 전 채널에 질문을 쏟아내면 그 자체가 소음이 된다.

그래서 6 GHz는 주로 **옆 대역이 알려 주는** 방식으로 찾는다.

- 요즘 공유기는 2.4/5/6 GHz를 함께 켠다. **5 GHz 비콘 안에 "나 6 GHz 채널 37에도 있어"라는 안내**가 들어간다.
- 단말은 이미 듣고 있던 5 GHz에서 이 안내를 보고, 6 GHz의 그 채널로 바로 간다.
- 6 GHz만 켜 둔 공유기는 대신 6 GHz에서 **짧은 안내 신호를 자주(20 ms마다)** 보낸다.

### 그리고 6 GHz는 WPA3만 받는다

6 GHz에는 **WPA2나 비밀번호 없는 개방망을 만들 수 없다.**

- 비밀번호 망은 **WPA3-Personal**만 된다.
- 비밀번호 없는 망은 **Enhanced Open(OWE)**만 된다. 개방망처럼 비밀번호 없이 붙지만 통신은 암호화된다.
- 회사망은 **WPA3-Enterprise**다.

공유기에서 "WPA2/WPA3 혼합"으로 설정해 두면 2.4/5 GHz는 떠도 **6 GHz만 안 뜨거나 안 보이는** 일이 흔하다. 공유기 설정에서 6 GHz만 WPA3 전용으로 따로 맞춰 주면 해결된다.

![6 GHz AP를 찾는 세 길: 2.4/5 GHz의 RNR, 6 GHz의 FILS Discovery·Probe Response, PSC 수동 스캔](/images/6g-discovery.svg)

## 전문가 노트

### 세 가지 발견 경로

802.11ax는 6 GHz AP를 찾는 방법을 세 갈래로 정리했다.

| 경로 | 어디서 | 무엇으로 | 비고 |
|---|---|---|---|
| out-of-band | 2.4/5 GHz | 비콘·Probe Response의 **RNR** 요소 | 실무의 주 경로 |
| in-band (능동 알림) | 6 GHz | **FILS Discovery** 또는 **broadcast Probe Response**, 20 ms 이하 간격 | 6 GHz 단독 AP에 필요 |
| in-band (수동 스캔) | 6 GHz PSC | 비콘(보통 100 TU) | 느림, 마지막 수단 |

### RNR: 옆 대역 비콘 속 6 GHz 안내

**Reduced Neighbor Report(RNR)**는 [MLO ①편](/ko/posts/wifi7-mlo-1-structure/)에서 본 그 요소다. 원래 목적이 바로 6 GHz 안내다. 구조는 Neighbor AP Information 필드의 나열이고, 각 필드에 이런 정보가 있다.

- **Operating Class와 채널 번호**: 6 GHz AP가 있는 곳(예: class 133, ch 37)
- **TBTT Information**: 그 AP의 다음 비콘까지 남은 시간(TBTT offset), **BSSID**, **Short SSID**, **BSS Parameters**, **20 MHz PSD**(①·③편의 전력 정보)

BSS Parameters에는 단말이 판단에 쓰는 비트가 모여 있다.

| 비트 | 뜻 |
|---|---|
| Same SSID | 이 비콘을 보낸 AP와 같은 SSID |
| Multiple BSSID / Transmitted BSSID | 6 GHz 쪽이 Multiple BSSID 묶음인지, 그중 비콘을 내는 대표인지 |
| Member of ESS with 2.4/5 GHz co-located AP | 같은 ESS가 2.4/5 GHz에도 있음 → 단말은 그쪽 비콘을 믿고 6 GHz 스캔을 줄여도 됨 |
| Unsolicited Probe Responses Active | 6 GHz AP가 broadcast Probe Response를 주기적으로 냄 |
| Co-Located AP | 같은 장비의 다른 라디오 |
| OCT Recommended | 6 GHz 쪽 관리 프레임 교환을 현재 대역에서 터널링(On-Channel Tunneling) 권장 |

**Short SSID**는 SSID의 CRC-32 값(4바이트)이다. RNR과 probe에 SSID 전체 대신 실어 공간을 아낀다. 숨김 SSID라도 Short SSID는 계산되므로, "숨김"이 숨김이 아닌 이유가 하나 더 생긴다.

**TBTT offset**은 생각보다 중요하다. 단말은 6 GHz 채널로 옮겨 가서 그 시각에 맞춰 비콘을 듣거나 바로 probe를 보낼 수 있다. 이 값이 틀리면 단말이 엉뚱한 때 듣다가 놓친다.

### FILS Discovery와 broadcast Probe Response

2.4/5 GHz 라디오가 없는 **6 GHz 단독 AP**는 RNR로 알릴 데가 없다. 그래서 6 GHz 안에서 짧은 신호를 자주 보낸다.

- **FILS Discovery 프레임**: 802.11ai의 Public Action 프레임. SSID(또는 Short SSID), 채널 폭, 보안 요약 등 최소한만 담아 짧다.
- **Unsolicited broadcast Probe Response(UPR)**: 누가 묻지 않아도 probe 응답을 브로드캐스트한다. 비콘과 거의 같은 내용이다.

둘 중 하나를 **20 ms 이하** 간격으로 보낸다. 단말은 PSC 채널에 와서 20 ms 남짓만 들으면 AP가 있는지 안다. 비콘 간격(100 TU ≈ 102.4 ms)보다 훨씬 빠르다.

```ini
# hostapd (6 GHz 단독 AP 예)
fils_discovery_max_interval=20
# 또는
unsol_bcast_probe_resp_interval=20
```

비용도 있다. 20 ms마다 나가는 관리 프레임이 공중 시간을 먹는다. 2.4/5 GHz와 함께 켜진 AP라면 RNR이 있으니 이 기능을 꺼도 된다.

### Probe 제한

6 GHz에서 단말은 **아무 채널에서나 와일드카드 probe를 쏟아낼 수 없다.** 표준은 대략 이런 방향으로 제한한다.

- 단말은 RNR이나 수동 수신으로 **그 채널에 AP가 있다는 걸 먼저 알아야** 그 채널에서 probe를 보낸다.
- PSC에 와서도 바로 묻지 않고 **잠깐(최대 20 ms 정도) 듣는다**. FILS Discovery나 UPR이 들리면 probe가 필요 없다.
- probe를 보낼 때는 와일드카드보다 **BSSID나 Short SSID를 지정**한다.

이 때문에 6 GHz에서는 "단말이 probe로 숨김 SSID를 찾는" 방식이 잘 동작하지 않는다. 6 GHz에서 숨김 SSID는 RNR에 실리지 않으면 사실상 안 보인다.

### 6 GHz 보안 요구

Wi-Fi Alliance의 6 GHz 인증 요구는 짧다. **새 대역에는 레거시 보안을 들이지 않는다.**

| 허용 | 금지 |
|---|---|
| WPA3-Personal (SAE, **H2E만**) | WPA2-Personal(PSK), WPA2-Enterprise(PMF 없는) |
| WPA3-Enterprise (192비트 포함) | 개방망(Open), WEP, TKIP |
| Enhanced Open (OWE) | **WPA3 전환 모드**, **OWE 전환 모드** |
| PMF 필수(`ieee80211w=2`) | PMF 선택 |

여기서 실무 함정이 몇 개 나온다.

- **SAE는 H2E만.** [WPA3 ①편](/ko/posts/wpa3-1-sae/)의 `sae_pwe=1`이다. hunting-and-pecking만 하는 구형 WPA3 구현은 6 GHz에서 실패한다. 비콘의 Supported Rates에 BSS membership selector 123이 있다.
- **전환 모드 금지.** 2.4/5 GHz를 WPA2/WPA3 전환 모드로 두고 같은 SSID를 6 GHz에도 내면, 6 GHz 쪽만 WPA3-only로 광고해야 한다. 그러면 [WPA3 ②편](/ko/posts/wpa3-2-transition/)의 Transition Disable과 자연스럽게 이어진다. 6 GHz로 한 번 SAE 연결한 단말이 그 SSID를 WPA3 전용으로 기억하면, 2.4/5 GHz에서도 WPA2로 끌려 내려가지 않는다.
- **OWE 전환 모드 금지.** [WPA3 ③편](/ko/posts/wpa3-3-owe-enterprise/)의 "숨김 OWE SSID + 개방 SSID" 짝은 6 GHz에서 안 된다. 6 GHz에는 OWE SSID를 그대로 보이게 낸다.
- **AKM 고르기.** Wi-Fi 7 6 GHz 링크는 `SAE-EXT-KEY`(AKM 24)와 GCMP-256 조합을 요구하는 흐름이다([MLO ②편](/ko/posts/wifi7-mlo-2-setup-keys/)). 6E와 7 단말이 섞이면 AKM 8과 24를 함께 광고한다.

### 발견 경로의 보안 관점

RNR은 **비콘 안의 정보**다. 비콘은 기본적으로 보호되지 않으므로, 이론적으로는 위조 비콘의 RNR로 단말이 들을 6 GHz 채널과 BSSID를 엉뚱한 곳으로 유도할 수 있다. 다만 6 GHz에서 실제로 연결하려면 결국 SAE/OWE/EAP를 거쳐야 하고, PMF가 필수라 연결 해제 위조도 막힌다. 그래서 RNR 위조로 얻을 수 있는 것은 주로 **"6 GHz로 못 가게 하기"**, 즉 단말을 더 약한 2.4/5 GHz에 붙잡아 두는 쪽이다.

이걸 줄이는 장치가 **beacon protection**(BIGTK로 비콘에 MIC를 붙임)이다. 연결된 단말은 위조된 비콘 내용을 걸러 낼 수 있다. 연결 전 스캔 단계는 여전히 보호되지 않는다는 한계도 알아 둔다.

### 점검 체크리스트

- [ ] 2.4/5 GHz 비콘의 RNR에 6 GHz BSS가 정확한 operating class·채널·BSSID·Short SSID로 실리는가
- [ ] RNR의 BSS Parameters(Same SSID, co-located)가 실제 구성과 맞는가
- [ ] 6 GHz 단독 AP라면 FILS Discovery나 UPR이 20 ms 이하로 나가는가, 주 채널이 PSC인가
- [ ] 6 GHz SSID가 WPA3-only(SAE H2E) 또는 OWE이고 PMF 필수인가
- [ ] 같은 SSID의 2.4/5 GHz 쪽은 Transition Disable을 켰는가
- [ ] 6 GHz에서 숨김 SSID를 쓰지 않는가(RNR이 없으면 거의 안 보인다)

## 마치며

6 GHz는 스스로 외치기보다 **옆 대역이 알려 주는** 대역이다. 2.4/5 GHz 비콘의 RNR이 주 경로이고, 단독 AP는 20 ms마다 FILS Discovery나 broadcast Probe Response로 자신을 알린다. 그리고 6 GHz는 처음부터 WPA3·OWE·PMF만 받는다. 레거시가 없는 새 대역이라 가능한 선택이다.

다음 편은 6 GHz의 가장 큰 제약인 **송신 전력**이다. 실내 저전력(LPI), 표준 전력(SP)과 AFC, 초저전력(VLP), 그리고 "넓은 채널일수록 오히려 멀리 간다"는 6 GHz만의 계산을 본다.

> **직접 1분 점검 — Airlens.** 이 글에서 다룬 Wi-Fi 설정이 지금 쓰는 네트워크와 주변 AP, 내 단말(인증서·DNS)에 어떻게 돼 있는지 한 장에 모아 확인할 수 있다. 무엇을 왜 보는지는 [Airlens 보고서의 보안 점검](/ko/posts/airlens-security-report/)에 정리해 두었다.
>
> 📱 [Google Play에서 Airlens 받기](https://play.google.com/store/apps/details?id=app.airlens) — 점검은 **무료**, 결과를 **PDF로 남겨 건네려면 Pro**(₩4,900, 한 번 결제).

### 참고자료

- IEEE 802.11ax-2021 (6 GHz 발견, RNR, Short SSID, probe 제한, unsolicited Probe Response)
- IEEE 802.11ai (FILS Discovery 프레임)
- Wi-Fi Alliance, Wi-Fi 6E·WPA3 Specification (6 GHz 보안 요구)
- hostapd.conf 예제 파일 (`fils_discovery_max_interval`, `unsol_bcast_probe_resp_interval`, `sae_pwe`)
