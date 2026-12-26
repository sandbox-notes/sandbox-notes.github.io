---
title: "6 GHz 깊이 보기 ④ — 캡처와 진단: 안 보이고, 안 붙고, 금방 끊길 때"
date: 2026-12-20T14:30:00+09:00
draft: false
series: ["6GHz 깊이 보기"]
tags: ["6GHz", "Wireshark", "monitor mode", "regulatory", "RNR", "트러블슈팅", "체크리스트"]
description: "6 GHz 캡처는 어댑터가 '이 나라에서 6 GHz를 써도 되는지' 확인하는 단계부터 막힌다. 국가 규정과 no-IR 표시, 모니터 모드 준비, 비콘·RNR·연결 과정에서 볼 곳, 그리고 '안 보인다·안 붙는다·금방 끊긴다' 증상별 진단표와 연재 종합 점검표."
---

> "6GHz 깊이 보기" 마지막 글이다. [①편](/ko/posts/wifi6g-1-band/) 채널, [②편](/ko/posts/wifi6g-2-discovery/) 발견과 보안, [③편](/ko/posts/wifi6g-3-power-afc/) 전력에 이어, 이번에는 현장에서 **확인하고 고치는 법**을 정리한다.

## 기본: 6 GHz 문제는 세 가지로 나뉜다

6 GHz 문의는 대부분 이 셋 중 하나다.

1. **안 보인다**: 와이파이 목록에 6 GHz가 없다.
2. **보이는데 안 붙는다**: 선택하면 실패하거나 5 GHz로 붙는다.
3. **붙었는데 금방 끊긴다**: 공유기와 조금만 멀어지면 끊기거나 느려진다.

### 먼저 집에서 확인할 것

- **기기 둘 다 6 GHz를 지원하나**: 폰·노트북과 공유기 모두 Wi-Fi 6E 또는 7이어야 한다. 노트북은 무선 칩이 6E여도 **드라이버와 OS**가 오래되면 6 GHz가 꺼져 있다. Windows는 무선 드라이버를 최신으로, Windows 11 이상을 권한다.
- **공유기 6 GHz 보안이 WPA3인가**: WPA2/WPA3 혼합이면 6 GHz가 꺼지거나 안 보이는 공유기가 많다(②편).
- **같은 방에서 시험했나**: 6 GHz는 셀이 작다(③편). 벽 두세 개 너머에서 5 GHz로 붙는 건 정상이다.
- **공유기가 자동으로 대역을 고르나**: 2.4/5/6 GHz를 한 이름으로 묶은 공유기는 기기를 알아서 옮긴다(밴드 스티어링). 6 GHz만 시험하려면 잠깐 6 GHz SSID를 따로 만든다.

![6 GHz 증상별 진단 순서: 안 보임 → 안 붙음 → 금방 끊김](/images/6g-debug.svg)

## 전문가 노트

### 캡처 준비: 어댑터가 먼저 "허락"을 받아야 한다

6 GHz 캡처의 첫 번째 벽은 Wireshark가 아니라 **규정**이다. 단말은 자기가 어느 나라에 있는지 모르면 6 GHz에서 먼저 송신하면 안 된다. 그래서 많은 어댑터와 드라이버가 처음에는 6 GHz 채널을 **no-IR(능동 송신 금지)**이나 비활성으로 둔다.

리눅스에서 상태를 보면 이렇다.

```bash
iw reg get                       # 현재 국가와 대역별 규칙
iw phy phy0 channels | grep -A2 "5955 MHz"   # 6 GHz 채널의 disabled / no IR 표시
iw dev wlan0 scan | grep -i "freq: 59"       # 주변 6 GHz AP가 들리는지
```

- 일부 칩(예: 인텔 AX210/BE200 계열)은 **주변 AP의 비콘에서 국가 정보를 확인한 뒤에야** 6 GHz를 연다. 6 GHz AP가 있는 곳에서 한 번 스캔한 다음 모니터 모드로 바꾸면 채널이 열리는 경우가 많다.
- `iw reg set KR`처럼 국가를 지정해도, 칩이 자체 규정 DB를 우선하면 효과가 없을 수 있다.
- 모니터 모드는 **수신만** 하므로 no-IR 채널도 들을 수 있는 경우가 있지만, 드라이버가 채널 전환 자체를 막기도 한다. 어댑터별로 직접 확인한다.

모니터 모드 채널 지정은 **주파수**로 하는 게 헷갈리지 않는다. 채널 번호는 5 GHz와 겹치기 때문이다(①편).

```bash
ip link set wlan0 down
iw dev wlan0 set type monitor
ip link set wlan0 up
iw dev wlan0 set freq 6135 80 6145   # ch 37 주 채널, 80 MHz, 중심 6145 MHz (ch 39)
```

80/160 MHz로 맞춰도 관리 프레임은 주 20 MHz에서 나가므로, 비콘과 연결 과정을 보려면 **주 채널**만 정확하면 된다. 데이터 프레임까지 다 보려면 폭과 중심도 맞아야 하고, 어댑터가 그 폭(특히 320 MHz)을 수신할 수 있어야 한다.

### 어디를 보나

**5 GHz 비콘(발견 단계)**

- RNR 요소가 있는가, 6 GHz 이웃의 operating class(131~137)와 채널이 실제와 같은가
- BSSID와 Short SSID가 6 GHz 쪽 실제 값과 같은가
- BSS Parameters의 Same SSID·co-located 비트, 20 MHz PSD 값

**6 GHz 비콘·FILS Discovery(광고 단계)**

- HE Operation의 6 GHz Operation Information: 주 채널, 폭, 중심, Regulatory Info(LPI/SP/VLP)
- Transmit Power Envelope(PSD 형식)
- RSNE: AKM이 SAE(8)·SAE-EXT-KEY(24)·OWE(18)·802.1X 계열인지, MFPR(PMF 필수) 비트가 서 있는지
- RSNXE의 H2E 비트, Supported Rates의 BSS membership selector 123
- 6 GHz 단독 AP라면 20 ms 이하 간격의 FILS Discovery나 broadcast Probe Response

**연결 단계**

- SAE Commit 상태 코드: 126(H2E)이어야 한다. 0(hunting-and-pecking)으로 오면 AP가 거절한다
- Association Request의 HE 6 GHz Band Capabilities 요소
- 4-way handshake와 PMF. 여기부터는 [WPA3 ④편](/ko/posts/wpa3-4-debug/)과 같다

Wireshark에서는 우선 이 필터로 범위를 좁힌다.

```text
wlan.fc.type_subtype == 0x0008                      # 비콘
wlan.fc.type_subtype == 0x0005                      # Probe Response
wlan.fc.type_subtype == 0x000b                      # Authentication (SAE)
wlan.fc.type_subtype == 0x0000 || wlan.fc.type_subtype == 0x0001   # Assoc Req/Resp
wlan.fc.type_subtype == 0x000d                      # Action (FILS Discovery 포함)
```

요소 이름으로 걸러 낼 때는 Wireshark 버전마다 필드 이름이 다르므로, 패킷 상세에서 해당 요소를 오른쪽 클릭해 **필터로 적용**하는 편이 정확하다.

### 증상별 진단표

**1. 안 보인다**

| 확인 | 원인 | 조치 |
|---|---|---|
| 단말 스캔 목록에 5 GHz는 있고 6 GHz만 없다 | 단말 드라이버·OS가 6 GHz 비활성, 국가 미확인 | 드라이버·OS 갱신, 국가 설정 확인 |
| 5 GHz 비콘에 RNR이 없다 | AP가 RNR을 안 넣음(설정·펌웨어) | RNR 활성화, 펌웨어 갱신 |
| RNR은 있는데 채널·BSSID가 틀리다 | AP 설정 변경 후 RNR 갱신 안 됨 | AP 재시작, 버그 보고 |
| 6 GHz 단독 AP, 주 채널이 PSC가 아니다 | PSC만 도는 단말이 못 찾음 | 주 채널을 PSC로 |
| 6 GHz 단독 AP, FILS/UPR이 없다 | 단말이 100 ms 비콘을 기다려야 함 | `fils_discovery_max_interval=20` |
| 6 GHz SSID가 숨김이다 | probe 제한으로 사실상 안 보임 | 숨김 해제 |
| 6 GHz 보안이 WPA2/전환 모드다 | AP가 6 GHz를 안 띄움 | 6 GHz를 WPA3-only/OWE로 |

**2. 보이는데 안 붙는다**

| 확인 | 원인 | 조치 |
|---|---|---|
| SAE Commit 단계에서 AP가 거절, 단말 Commit 상태 코드가 0 | 단말이 H2E 미지원 | 단말 갱신, 이 단말은 5 GHz로 |
| SAE는 되는데 Assoc에서 거절 | AKM·암호 조합 불일치(AKM 24, GCMP-256 등) | AP에서 AKM 8과 24 함께 광고 |
| 연결 직후 5 GHz로 옮겨 간다 | AP 밴드 스티어링·RSSI 임계값 | 스티어링 임계값 확인, 시험용 별도 SSID |
| 단말은 6 GHz를 고르지 않는다 | 단말이 5 GHz 신호가 더 좋다고 판단 | 정상일 수 있음. 같은 방에서 재시험 |
| MLO 단말에서 6 GHz 링크만 빠진다 | 6 GHz 쪽 보안·RNR MLD 정보 | [MLO ④편](/ko/posts/wifi7-mlo-4-debug-security/) 진단표 |

**3. 금방 끊긴다·느리다**

| 확인 | 원인 | 조치 |
|---|---|---|
| 비콘 RSSI는 괜찮은데 상향 재전송이 많다 | LPI 단말 전력이 AP보다 6 dB 낮음 | 상향 RSSI 기준으로 AP 추가·이동 |
| 벽 하나 넘으면 급감 | 6 GHz 벽 감쇠 | AP를 방 단위로 배치 |
| 160 MHz인데 속도가 기대보다 낮다 | 단말 공간 스트림·폭 제한, 이웃 AP와 겹침 | 단말 능력 확인, 80 MHz와 비교 측정 |
| 실외 SP AP 커버리지가 어느 날 줄었다 | AFC 갱신 실패로 LPI로 내려감 | AFC 연결·인증서·로그 확인 |
| 채널을 20 MHz로 좁혔는데 거리가 안 는다 | PSD 규정이라 좁혀도 MHz당 전력 같음 | 폭이 아니라 AP 배치로 해결 |

### 직접 재 볼 것

이 연재는 규정과 표준을 정리한 것이다. 실제 집이나 사무실에서 다음 몇 가지를 재 보면 훨씬 설득력 있는 자기 데이터가 된다.

- **같은 AP, 같은 지점에서 5 GHz와 6 GHz의 하향·상향 RSSI와 처리량** 비교: 벽 0·1·2개 지점
- **채널 폭 20/80/160 MHz에서 같은 지점의 RSSI와 처리량**: PSD 규정 때문에 넓힐수록 RSSI가 오히려 오르는지
- **6 GHz 발견 시간**: RNR이 있을 때와 6 GHz 단독(FILS 20 ms)일 때, 단말이 SSID를 목록에 띄우기까지
- **밴드 스티어링 임계값**: 거리를 늘리며 6 → 5 GHz로 넘어가는 지점

### 연재 종합 점검표

**채널(①)**
- [ ] 단독 AP의 주 채널이 PSC인가
- [ ] 채널을 operating class와 함께 기록하는가, 주 채널이 폭 묶음 안에 있는가
- [ ] 설치 국가에서 열린 대역 안인가

**발견과 보안(②)**
- [ ] 2.4/5 GHz 비콘의 RNR이 6 GHz BSS를 정확히 알리는가
- [ ] 6 GHz 단독 AP는 FILS Discovery나 UPR을 20 ms 이하로 내는가
- [ ] 6 GHz는 WPA3-only(SAE H2E)·OWE·WPA3-Enterprise이고 PMF 필수인가
- [ ] 같은 SSID의 2.4/5 GHz에 Transition Disable을 켰는가

**전력(③)**
- [ ] 등급(LPI/SP/VLP)이 설치 장소와 맞는가, TPE가 맞게 광고되는가
- [ ] 셀 경계를 상향 RSSI로 정했는가
- [ ] SP라면 AFC 갱신을 모니터링하는가

**진단(④)**
- [ ] 캡처 어댑터가 6 GHz 채널을 열 수 있는가(국가·no-IR 확인)
- [ ] 증상을 "안 보임·안 붙음·끊김"으로 나눠 순서대로 보는가

## 마치며

6 GHz 장애는 순서대로 보면 대부분 금방 갈린다. **안 보이면** 발견 경로(RNR·PSC·FILS)와 보안 설정, **안 붙으면** H2E와 AKM, **끊기면** 전력 규정과 상향 링크다. 그리고 캡처하는 쪽도 단말이라, 어댑터가 국가를 확인하고 6 GHz를 여는 것부터가 첫 단계다.

네 편을 한 줄씩 정리하면 이렇다.

1. [대역과 채널](/ko/posts/wifi6g-1-band/): 채널은 `5950 + 5n`, 단독 AP의 주 채널은 15개 PSC 중 하나.
2. [찾기와 보안](/ko/posts/wifi6g-2-discovery/): 6 GHz는 옆 대역의 RNR로 찾고, WPA3·OWE·PMF만 받는다.
3. [전력과 AFC](/ko/posts/wifi6g-3-power-afc/): 한도가 MHz당이라 넓은 채널이 손해가 아니고, 셀은 작다.
4. 캡처와 진단(이 글): 안 보임 → 안 붙음 → 끊김 순서로 본다.

> **직접 1분 점검 — Airlens.** 이 글에서 다룬 Wi-Fi 설정이 지금 쓰는 네트워크와 주변 AP, 내 단말(인증서·DNS)에 어떻게 돼 있는지 한 장에 모아 확인할 수 있다. 무엇을 왜 보는지는 [Airlens 보고서의 보안 점검](/ko/posts/airlens-security-report/)에 정리해 두었다.
>
> 📱 [Google Play에서 Airlens 받기](https://play.google.com/store/apps/details?id=app.airlens) — 점검은 **무료**, 결과를 **PDF로 남겨 건네려면 Pro**(₩4,900, 한 번 결제).

### 참고자료

- IEEE 802.11ax-2021 (6 GHz Operation Information, HE 6 GHz Band Capabilities, RNR, Transmit Power Envelope)
- Linux wireless 문서: `iw` 사용법, regulatory(`iw reg`)와 no-IR 플래그
- Wireshark 문서: IEEE 802.11 디스플레이 필터 참조
- hostapd.conf 예제 파일
