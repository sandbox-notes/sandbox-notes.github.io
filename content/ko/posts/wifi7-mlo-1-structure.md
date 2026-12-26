---
title: "Wi-Fi 7 MLO ① — AP 하나에 BSSID 셋: MLD 구조와 링크 발견"
date: 2026-12-20T12:40:00+09:00
draft: false
series: ["Wi-Fi 7 MLO"]
tags: ["Wi-Fi 7", "802.11be", "MLO", "MLD", "EMLSR", "RNR", "AP"]
description: "MLO는 '세 밴드를 동시에 쓴다'는 한 줄로 설명되지만, 실제로는 주소 두 겹, 링크 발견, 단말 라디오 구조(STR·NSTR·EMLSR)가 얽혀 있다. AP MLD가 비콘에 무엇을 싣고, 단말은 어떻게 나머지 링크를 알아내는지 프레임 단위로 본다."
---

> "Wi-Fi 7 MLO" 연재의 첫 글이다. [로밍 연재](/ko/posts/wifi-roaming-1-basics/)처럼 앞은 **기본**, 뒤는 **전문가 노트**로 나누지만, 이번 연재는 AP와 드라이버를 다루는 사람을 위해 전문가 노트를 더 길게 썼다. 순서는 ① 구조와 발견 → ② 연결과 키 → ③ 트래픽과 링크 관리 → ④ 측정·디버깅·보안 점검이다.

## 기본: MLO는 "연결 하나, 길 여러 개"

Wi-Fi 6까지는 단말이 한 번에 **한 밴드의 한 AP**에만 붙었다. 2.4 GHz와 5 GHz를 둘 다 지원하는 공유기라도, 단말 입장에서는 이름이 같은 AP 두 대였다. 밴드를 바꾸려면 연결을 끊고 다시 붙어야 했다.

Wi-Fi 7의 **MLO(Multi-Link Operation)**는 이걸 바꾼다. 공유기의 2.4/5/6 GHz를 **하나의 장치(MLD)**로 묶고, 단말은 **한 번 연결해서 여러 밴드를 길(링크)처럼 골라 쓴다.**

- 연결과 IP 주소는 하나다. 링크를 바꿔도 끊기지 않는다.
- 한 링크가 붐비거나 간섭을 받으면 다른 링크로 보낸다. 그래서 **지연이 들쭉날쭉한 게 줄어든다.**
- 단말이 여러 링크로 동시에 보낼 수 있으면 **속도도 합쳐진다.** 다만 이건 단말의 라디오 구조에 달렸다(아래).

### "세 밴드 합산 속도"는 대부분의 폰에 해당하지 않는다

광고에서는 MLO를 "세 밴드를 동시에 써서 속도 합산"으로 설명하지만, 지금 나오는 폰 대부분은 **라디오 하나를 빠르게 옮겨 다니는 방식(EMLSR)**이다. 여러 링크를 듣고 있다가, 먼저 비는 링크 하나로 데이터를 주고받는다. 이득은 **최고 속도보다 안정적인 지연**에서 나온다. 노트북이나 일부 고급 기기는 5 GHz와 6 GHz를 정말 동시에 쓰기도 한다.

### MLO는 로밍이 아니다

MLO 링크 사이를 오가는 건 **같은 공유기 안**의 일이다. 다른 공유기로 옮겨 가는 로밍은 여전히 [로밍 연재](/ko/posts/wifi-roaming-1-basics/)에서 본 방식 그대로다. Wi-Fi 7이 로밍을 없애 주지는 않는다.

### 내 연결이 MLO인지 보려면

- **Airlens**(안드로이드/Windows)에서 AP를 누르면 같은 MLD 주소로 묶인 2.4/5/6 GHz 링크가 한 덩어리로 보인다. 접속 중이면 지금 쓰는 링크도 표시된다.
- 공유기 설정에 "MLO" 또는 "Multi-Link" 항목이 따로 있는 경우가 많다. 기본값이 꺼져 있는 제품도 있다.
- 단말도 Wi-Fi 7과 MLO를 지원해야 하고, OS·드라이버 버전에 따라 MLO를 쓰지 않을 수 있다.

![AP MLD 구조: 주소 두 겹과 링크 발견](/images/mlo-structure.svg)

## 전문가 노트

### 용어: MLD, affiliated AP, 링크

802.11be는 장치를 두 층으로 나눈다.

| 층 | AP 쪽 | 단말 쪽 | 주소 |
|---|---|---|---|
| MLD (위) | AP MLD | non-AP MLD | **MLD MAC 주소** 하나 |
| 링크 (아래) | affiliated AP (링크마다 하나) | affiliated STA (링크마다 하나) | **링크 주소**(AP는 BSSID) 링크마다 |

- **AP MLD**는 affiliated AP 여러 개를 거느린다. 각 affiliated AP는 자기 채널에서 **자기 BSSID로 비콘을 보내는 보통의 AP**이기도 하다. 그래서 MLO를 모르는 Wi-Fi 6 단말은 그냥 그중 하나에 붙는다.
- 각 affiliated AP에는 MLD 안에서 고유한 **Link ID**(0–14)가 붙는다.
- **MLD MAC 주소**는 MAC 계층 위쪽(MAC SAP)에서 보이는 주소다. 브리지·DHCP·ARP가 보는 단말 주소는 이것이다. 공중에 실제로 오가는 프레임의 A1/A2는 대부분 **링크 주소**다. 이 "주소 두 겹"이 MLO 디버깅의 절반이다.
- AID는 MLD 단위로 하나를 받는다. 그래서 AP MLD는 affiliated AP 전체에서 겹치지 않게 AID를 나눠 준다.

### 비콘에 실리는 것: Basic Multi-Link 요소

affiliated AP의 비콘·프로브 응답에는 **Basic Multi-Link 요소**가 들어간다. 공통 정보(Common Info)에 주로 이것들이 있다.

- **AP MLD MAC 주소**
- **Link ID 정보**: 이 비콘을 보낸 affiliated AP의 링크 번호
- **BSS Parameters Change Count**: 이 링크의 중요한 파라미터가 바뀔 때마다 증가(③편의 critical update)
- **Medium Synchronization Delay 정보**: NSTR·EMLSR 단말이 링크로 돌아올 때 쓸 보수적 채널 접근 규칙
- **EML Capabilities**: EMLSR/EMLMR 지원, 패딩 지연·전환 지연 값
- **MLD Capabilities**: 동시에 쓸 수 있는 최대 링크 수, TID-to-Link Mapping 협상 지원 여부 등

비콘의 Basic ML 요소는 보통 **공통 정보만** 싣는다. 다른 링크의 전체 설정(Per-STA Profile의 complete profile)은 비콘에 다 넣기엔 너무 크기 때문에, 단말이 따로 물어보거나 연결 응답에서 받는다.

### 나머지 링크는 RNR로 알아낸다

단말이 5 GHz 비콘 하나만 들었다면 2.4 GHz와 6 GHz 링크는 어떻게 알까. **Reduced Neighbor Report(RNR)** 요소다. RNR은 원래 6 GHz AP를 2.4/5 GHz 비콘에서 미리 알리려고(out-of-band discovery) Wi-Fi 6E 때 들어왔는데, 11be에서 **TBTT Information 필드에 MLD 파라미터**가 붙었다.

- **AP MLD ID**: 이 이웃이 어느 MLD 소속인지(같은 MLD면 0)
- **Link ID**
- **BSS Parameters Change Count**
- 해당 링크의 채널·BSSID·짧은 SSID

그래서 한 비콘의 Basic ML 요소 + RNR만 봐도 "이 AP MLD에는 링크가 셋이고, 각각 어느 채널의 어느 BSSID"인지가 나온다. Airlens가 MLD를 묶어 보여 주는 것도 이 두 요소를 합친 결과다.

6 GHz만 있는 링크를 직접 스캔하지 않고 찾는 것도 같은 RNR 덕분이다. 6 GHz는 수동 스캔이 느리고 무작위 프로브가 제한되므로, 실무에서는 **2.4/5 GHz 비콘의 RNR이 6 GHz 링크 발견의 주 경로**다. RNR이 빠지거나 틀리면 "6 GHz 링크만 안 붙는" 증상이 나온다.

### 전체 프로필이 필요하면: ML Probe Request

단말은 연결 전에 다른 링크의 전체 능력(HT/VHT/HE/EHT Capabilities, 보안 등)이 필요할 수 있다. 이때 **Multi-Link Probe Request**를 보낸다. 프로브 요청 안에 Probe Request 변형의 Multi-Link 요소를 넣어 "MLD ID X의 링크 Y, Z의 전체 프로필을 달라"고 하면, 응답의 Basic ML 요소에 링크별 **Per-STA Profile**이 실려 온다. 프로필은 앞 링크와 같은 요소는 생략하고 다른 것만 싣는 **상속(inheritance)** 규칙으로 줄여 담는다. 파서를 짤 때 가장 많이 틀리는 곳이 이 상속 처리다.

### 단말 라디오 구조: STR, NSTR, EMLSR, EMLMR

MLO의 실제 성능은 단말이 링크들을 **어떻게 동시에 다룰 수 있느냐**로 갈린다.

| 모드 | 뜻 | 흔한 기기 | 얻는 것 |
|---|---|---|---|
| STR | 한 링크로 보내면서 다른 링크로 받을 수 있음 | AP, 일부 노트북(5+6 GHz) | 처리량 합산 + 지연 |
| NSTR | 링크들이 가까워(예: 5 GHz 상단과 6 GHz 하단) 동시 송수신 불가 | 필터 여유가 적은 기기 | 동시 송신·동시 수신은 가능, 섞기는 불가 |
| EMLSR | 여러 링크를 저능력 상태로 듣다가, 신호가 오면 라디오 전부를 그 링크로 모음 | 대부분의 Wi-Fi 7 폰 | 먼저 비는 링크 선점 → 지연 안정 |
| EMLMR | EMLSR과 같은데 여러 라디오를 링크 사이에 재배치 | 드묾 | 상황별 공간 스트림 집중 |
| MLSR | 라디오 하나, 한 번에 한 링크만 | 저가형 | 링크 전환만 (EMLSR보다 느림) |

- **NSTR 링크 쌍**과 일하는 AP는 그 단말에 보내는 PPDU들의 **끝 시각을 맞춰야** 한다. 한 링크에서 단말의 ACK 송신이 다른 링크의 수신을 망치기 때문이다.
- **EMLSR**은 AP가 링크를 고른 뒤 **초기 제어 프레임**(보통 MU-RTS 트리거)을 먼저 보내고, 단말은 그 패딩 시간 동안 라디오를 모은다. 이 비용이 ③편의 주제다.
- 이 능력들은 비콘의 EML/MLD Capabilities와 단말의 연결 요청에서 서로 알린다. 즉 **"MLO 지원"이라는 말만으로는 성능을 예측할 수 없다.** 스펙 시트에서 STR인지 EMLSR인지부터 본다.

### Medium Synchronization Delay

NSTR이나 EMLSR 단말은 한 링크에서 송신하는 동안 다른 링크를 **듣지 못한다.** 그 사이에 다른 링크의 NAV(누가 채널을 예약했는지) 정보를 놓쳤으므로, 돌아오자마자 평소처럼 채널에 접근하면 숨은 노드 충돌을 낼 수 있다. 그래서 돌아온 뒤 일정 시간(MediumSyncDelay) 동안은 **더 낮은 ED 임계값과 TXOP 시도 횟수 제한**으로 조심스럽게 접근한다. 값은 AP가 Basic ML 요소로 알려 준다. 붐비는 환경에서 EMLSR 단말의 업링크 지연 꼬리가 길어지는 원인 중 하나다.

### 레거시 단말과 같은 BSS를 쓴다

affiliated AP는 레거시 단말에게 평범한 AP다. 그래서 비콘이 커진다. EHT Operation, Basic ML, RNR(MLD 파라미터 포함)이 모든 비콘에 붙고, 링크가 셋이면 RNR 항목도 늘어난다. 실무에서 겪는 문제는 이렇다.

- **오래된 드라이버의 파싱 오류**: 모르는 요소는 건너뛰어야 정상이지만, 큰 RNR이나 새 요소에서 넘치는 구현이 실제로 있었다. MLO를 켰더니 특정 구형 단말이 아예 안 보인다면 비콘 크기와 요소 순서부터 의심한다.
- **비콘 airtime**: 2.4 GHz 링크는 낮은 기본 속도로 비콘을 보내므로, 요소가 늘어난 만큼 매 비콘마다 airtime이 늘어난다. SSID가 여러 개면 곱해진다.

### 점검 체크리스트

- [ ] 모든 affiliated AP 비콘에 같은 AP MLD 주소가 실리고, Link ID가 겹치지 않는가
- [ ] 2.4/5 GHz 비콘의 RNR에 6 GHz 링크가 **MLD ID 0**으로, 정확한 채널·BSSID와 함께 실리는가
- [ ] BSS Parameters Change Count가 채널·EDCA 변경 때 실제로 증가하는가
- [ ] EML Capabilities의 패딩·전환 지연 값이 칩셋 문서와 맞는가
- [ ] MLO를 켠 뒤 레거시 단말(Wi-Fi 5/6) 연결이 그대로인가. 비콘 크기와 2.4 GHz airtime을 기록해 둔다
- [ ] 대상 단말이 STR/NSTR/EMLSR 중 무엇인지 연결 요청의 능력 필드로 확인했는가

## 마치며

MLO의 첫 단추는 **"같은 장치의 링크들을 어떻게 알아보나"**다. AP MLD는 각 링크를 보통의 AP로 유지하면서, Basic ML 요소로 "나는 어느 MLD의 몇 번 링크"라고 말하고, RNR로 형제 링크들을 알린다. 단말은 그걸 보고 필요하면 ML 프로브로 전체 정보를 받는다.

그리고 MLO의 효과는 단말의 라디오 구조가 정한다. STR 단말은 속도를 합치고, EMLSR 단말은 지연을 다듬는다. 다음 편은 이렇게 알아낸 링크들을 **한 번의 연결로 묶는 과정**, 즉 링크별 연결 요청과 MLD 단위의 키를 다룬다.

> **직접 1분 점검 — Airlens.** 이 글에서 다룬 Wi-Fi 설정이 지금 쓰는 네트워크와 주변 AP, 내 단말(인증서·DNS)에 어떻게 돼 있는지 한 장에 모아 확인할 수 있다. 무엇을 왜 보는지는 [Airlens 보고서의 보안 점검](/ko/posts/airlens-security-report/)에 정리해 두었다.
>
> 📱 [Google Play에서 Airlens 받기](https://play.google.com/store/apps/details?id=app.airlens) — 점검은 **무료**, 결과를 **PDF로 남겨 건네려면 Pro**(₩4,900, 한 번 결제).

### 참고자료

- IEEE 802.11be-2024 (Multi-link operation, Basic Multi-Link 요소, RNR의 MLD 파라미터, EMLSR/EMLMR, Medium Synchronization)
- IEEE 802.11ax-2021 (Reduced Neighbor Report, 6 GHz out-of-band discovery)
- Wi-Fi Alliance, Wi-Fi CERTIFIED 7 개요 자료
- Wireshark 802.11 dissector (EHT, Multi-Link 요소 필드 이름)
