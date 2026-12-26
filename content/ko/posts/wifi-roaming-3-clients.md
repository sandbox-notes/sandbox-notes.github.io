---
title: "Wi-Fi 로밍 ③ — iPhone·안드로이드·Windows는 언제 로밍하나, 그리고 로밍 시간 재는 법"
date: 2026-12-20T12:10:00+09:00
draft: false
series: ["Wi-Fi 로밍"]
tags: ["Wi-Fi", "로밍", "iOS", "Android", "Windows", "roam trigger", "측정"]
description: "로밍은 단말이 정한다. 그렇다면 단말마다 기준은 어떻게 다를까. 애플이 공개한 -70/-75 dBm 트리거와 8/12 dB 규칙, 펌웨어에 맡기는 안드로이드, 드라이버 설정에 숨은 Windows, 그리고 '로밍 시간'을 세 가지로 정의하고 재는 방법."
---

> "Wi-Fi 로밍" 연재의 세 번째 글이다. [1편](/ko/posts/wifi-roaming-1-basics/)은 로밍의 구조, [2편](/ko/posts/wifi-roaming-2-kvr/)은 802.11k·v·r을 다뤘다. 이번에는 결정을 내리는 **단말 쪽**을 본다. 앞은 **기본**, 뒤는 **전문가 노트**다.

## 기본: 같은 자리에서도 폰마다 다르게 움직인다

같은 사무실에서 iPhone은 회의실로 들어가자마자 옆 AP로 옮겨 가는데, 노트북은 복도 끝 AP를 붙잡고 있는 일이 흔하다. 둘 중 하나가 고장 난 게 아니다. **로밍을 시작하는 기준이 다를 뿐**이다.

단말이 보는 기준은 크게 두 가지다.

1. **언제 찾기 시작하나** — 지금 신호가 몇 dBm 아래로 떨어지면 주변을 둘러볼까(로밍 트리거).
2. **어디로 갈까** — 후보가 지금보다 얼마나 더 좋아야 옮길까(로밍 차이).

트리거가 높으면(예: -65 dBm) 일찍, 자주 옮긴다. 낮으면(예: -80 dBm) 버틸 수 있을 때까지 버틴다. 차이 기준이 크면 비슷한 AP 사이를 왔다 갔다 하지 않는 대신, 더 좋은 AP가 있어도 늦게 옮긴다.

### 운영체제별 한눈에

| | 로밍 트리거 | 후보 조건 | 공개 여부 |
|---|---|---|---|
| iPhone·iPad | -70 dBm | 데이터 전송 중 8 dB, 대기 중 12 dB 더 강해야 | 애플이 공개 |
| Mac | -75 dBm | 12 dB 더 강해야 | 애플이 공개 |
| 안드로이드 | 칩셋 펌웨어가 결정 | 제조사·드라이버마다 다름 | 대부분 비공개 |
| Windows 노트북 | 무선랜 드라이버가 결정 | 드라이버 설정으로 일부 조절 | 대부분 비공개 |

애플만 숫자를 공개했다. 그래서 망 설계할 때 iPhone 기준이 사실상의 표준처럼 쓰인다.

### 숫자로 보는 sticky client

iPhone이 -75 dBm에서 붙어 있다면, 후보는 -67 dBm 이상이어야 한다(데이터 전송 중 8 dB). Mac이라면 -63 dBm 이상이다. 그래서 **Mac이 iPhone보다 늦게 옮긴다.** 셀 경계를 -67 dBm로 설계했는데 Mac이 계속 먼 AP에 붙어 있다면, 이 12 dB 규칙 때문일 가능성이 높다.

### 내가 할 수 있는 것

- **Windows 노트북**: 장치 관리자 › 네트워크 어댑터 › 무선랜 › 고급 탭에 "로밍 적극성(Roaming Aggressiveness)" 같은 항목이 있으면 한 단계 올려 본다. 인텔은 1(가장 낮음)~5(가장 높음)이고 기본은 3이다.
- **폰**: 설정이 없다. 대신 와이파이를 껐다 켜면 그 자리에서 가장 좋은 AP를 다시 고른다.
- **망 관리자**: 단말을 고칠 수 없으니 **셀 겹침과 802.11k/v**로 단말이 옳은 판단을 하게 돕는다.

![단말별 로밍 트리거와 후보 조건](/images/roaming-clients.svg)

## 전문가 노트

### iOS·macOS: 공개된 유일한 규칙

애플 배포 가이드의 "Wi-Fi roaming support" 문서가 밝힌 동작을 정리하면 이렇다.

- **트리거**: iOS/iPadOS -70 dBm, macOS -75 dBm. 이 값을 넘어서야 같은 ESSID의 후보 BSSID를 스캔한다.
- **후보 조건**: iOS는 데이터 전송 중 **+8 dB**, 대기 중 **+12 dB**. macOS는 **+12 dB**.
- **스캔 범위**: 2.4/5 GHz 전 채널과 6 GHz PSC. 6 GHz는 2.4/5 GHz 비콘의 RNR로도 찾는다.
- **802.11k**: Neighbor Report의 **처음 6개 항목**으로 스캔할 채널 우선순위를 정한다. 11k가 없으면 모든 채널을 돌아야 해서 **수 초가 더 걸릴 수 있다**고 적었다.
- **802.11v**: 로밍이 필요할 때 BTM 정보를 참고한다.
- **802.11r**: PSK·802.1X 모두 지원. 단, 인텔 Mac은 FT를 지원하지 않는다(FT 망에 연결은 된다).
- 후보를 고를 때 채널 사용률, 단말 수, 신호를 함께 보고, 더 새로운 세대(Wi-Fi 7 > 6)와 더 넓은 채널을 선호한다.

설계에서 중요한 함의는 **트리거(-70)와 셀 겹침(-67)의 간격이 3 dB밖에 안 된다**는 점이다. 겹침을 -67로 맞춰도 iPhone은 -70까지 내려가야 움직이기 시작하므로, 기대보다 한 AP에 오래 머문다. 애플 문서도 이 점을 짚는다.

### 안드로이드: 결정은 대부분 펌웨어에 있다

안드로이드 프레임워크(`WifiNetworkSelector`)가 하는 일은 주로 **어느 네트워크(SSID)에 붙을지**다. 같은 SSID 안에서 BSSID를 옮기는 로밍은 대부분 **칩셋 펌웨어가 오프로드해서** 처리한다. 프레임워크는 펌웨어에 차단 BSSID 목록 같은 설정을 내려 줄 뿐, 트리거 값을 직접 정하지 않는 경우가 많다.

그래서 기준은 **칩셋과 제조사 빌드마다 다르다.** 예를 들어 퀄컴 드라이버 계열의 설정 파일(`WCNSS_qcom_cfg.ini` 등)에는 "이 RSSI 아래에서 이웃 탐색을 시작한다"(`gNeighborLookupThreshold`), "후보가 몇 dB 더 좋아야 옮긴다"(`RoamRssiDiff`) 같은 항목이 있다. 값은 제조사가 제품마다 조정하므로 같은 칩이라도 폰마다 다르다.

Android 15부터는 기업 관리 기기(디바이스 오너 등)가 SSID별로 로밍 모드를 정할 수 있는 API(`WifiManager#setPerSsidRoamingMode`: NONE / NORMAL / AGGRESSIVE)가 생겼다. 일반 앱은 쓸 수 없지만, 창고 스캐너처럼 빨리 옮겨야 하는 업무용 단말에는 의미가 있다.

**MLO는 로밍이 아니다.** Wi-Fi 7 단말이 한 AP MLD의 2.4/5/6 GHz 링크 사이에서 데이터를 옮기면 BSSID(링크 주소)는 바뀌지만 연결(MLD 단위 association)은 그대로다. BSSID 변화만 보고 로밍을 세면 MLO 단말에서 로밍 횟수가 부풀려진다. Airlens는 MLD 주소를 확인해 이것을 **링크 전환**으로 따로 분류한다.

### Windows: 드라이버 고급 속성

Windows는 WLAN AutoConfig가 네트워크를 고르고, 같은 SSID 안의 로밍은 **무선랜 드라이버와 펌웨어**가 정한다. 사용자에게 보이는 손잡이는 드라이버 고급 속성뿐이다.

- 인텔: **Roaming Aggressiveness** 1~5, 기본 3(중간). 올리면 트리거가 높아지고 더 자주 스캔한다.
- 리얼텍 등: "Roaming Sensitivity Level" 같은 비슷한 항목이 있는 드라이버가 있다.

어느 쪽이든 정확한 dBm 값은 공개되지 않는다. 그래서 Windows 단말은 **실측**으로 판단해야 한다.

### "로밍 시간"은 세 가지다

로밍이 "몇 ms 걸렸다"는 말은 무엇을 쟀는지부터 밝혀야 한다.

| 정의 | 시작 → 끝 | 무엇이 포함되나 |
|---|---|---|
| ① 무선 핸드오버 | 새 AP로 Auth(또는 Reassoc Req) → 키 설치 완료(EAPOL M4 / FT Reassoc Resp) | 인증·연결·키 생성 |
| ② 데이터 공백 | 이전 AP의 마지막 데이터 프레임 → 새 AP의 첫 데이터 프레임 | ① + 스캔 마무리, 채널 전환 |
| ③ 서비스 공백 | 앱이 체감하는 끊김(핑 손실, 통화 끊김) | ② + 유선망 학습, IP 확인 |

①은 짧아도 ③이 길 수 있다. 대표적인 원인이 **유선 스위치의 MAC 테이블**이다. 단말이 AP-B로 옮겼는데 스위치가 아직 단말 MAC을 AP-A 포트에 매핑하고 있으면, 내려가는 트래픽은 AP-A로 간다. 그래서 AP는 연결 직후 단말 MAC을 출발지로 한 **Layer 2 Update 프레임**(802.2 XID 브로드캐스트)을 유선으로 보내 스위치가 빨리 배우게 한다. hostapd도 연결 시 이 프레임을 보낸다. 컨트롤러나 터널 구조에서는 이 과정이 다르게 일어나므로, ③이 유독 길면 유선 쪽부터 본다.

### 재는 방법

**1. AP 로그 (정의 ①)** — 가장 쉽다. hostapd를 `-t`(타임스탬프)와 디버그 수준으로 돌리면 새 AP에서 Authentication, Association, "pairwise key handshake completed"가 시간과 함께 찍힌다. FT라면 FT 인증 메시지가 보이고 4-way 로그가 없다.

**2. 무선 캡처 (정의 ①②)** — 이전 AP와 새 AP의 채널에 모니터 모드 어댑터를 **하나씩** 두고 동시에 캡처해 타임스탬프로 합친다. 어댑터 하나로 채널을 돌리면 한쪽을 놓친다. Wireshark 필터 예:

```text
wlan.addr == <단말 MAC> && (wlan.fc.type_subtype in {0x0b 0x02 0x03} || eapol)
```

(0x0b Authentication, 0x02/0x03 Reassociation Request/Response)

**3. 핑 공백 (정의 ③)** — 유선 쪽 호스트에서 단말로 짧은 간격의 핑을 보내고, 걸으면서 끊긴 순번을 센다.

```bash
# 유선 리눅스 호스트에서 (10 ms 간격은 root 필요)
sudo ping -i 0.01 -D <단말 IP> | tee roam.log
```

끊긴 순번 수 × 간격이 서비스 공백이다. 방향이 중요하다. **단말 → 유선**만 재면 위의 MAC 테이블 문제가 보이지 않는다. 폰은 절전 모드 때문에 핑 응답이 늦을 수 있으니, 측정 중에는 화면을 켜 두거나 앱을 앞에 띄운다.

**4. 단말 로그**

- 안드로이드: supplicant 상태 변화. Airlens가 이 방법을 쓴다.
- Windows: 이벤트 뷰어 › `Microsoft-Windows-WLAN-AutoConfig/Operational`. `netsh wlan show wlanreport`가 연결·로밍 이력을 HTML로 만들어 준다.
- macOS: `sudo wdutil info`로 현재 상태를 보고, 시스템 로그에서 Wi-Fi 하위 시스템의 로밍 기록을 찾는다.

### Airlens 실측: 처음 연결 1.8초, 로밍 76 ms

Airlens는 안드로이드가 알려 주는 supplicant 상태 변화로 로밍을 잰다. 정의 ①에 가깝다. 갤럭시 Z Fold4(Android 16)에서 잰 두 경로는 차이가 컸다.

```text
처음 연결  ASSOCIATING → ASSOCIATED → FOUR_WAY_HANDSHAKE →
           GROUP_HANDSHAKE → COMPLETED                     1,777 ms
실제 로밍  ASSOCIATED → COMPLETED                              76 ms
```

로밍 중에 `FOUR_WAY_HANDSHAKE` 상태가 보이면 키 교환을 처음부터 다시 한 것이다(FULL). 2편의 802.11r이 없애려는 바로 그 단계다. 그래서 Airlens는 이 상태 하나로 FAST와 FULL을 나눈다. 1편에서 말했듯 주파수와 RSSI는 `COMPLETED` 뒤 안정된 값을 기록한다.

이 방법의 한계도 분명하다. 펌웨어 오프로드 로밍은 스캔과 일부 단계를 프레임워크에 보고하지 않으므로, **스캔 시간과 유선 학습은 이 숫자에 들어 있지 않다.** 통화 품질을 판단하려면 3번 핑 공백을 함께 봐야 한다.

## 마치며

로밍 문제를 볼 때 첫 질문은 "AP가 뭘 잘못했나"가 아니라 **"이 단말은 무엇을 기준으로 움직이나"**다. iPhone은 -70 dBm과 8/12 dB, Mac은 -75 dBm과 12 dB라는 공개된 기준이 있다. 안드로이드와 Windows는 칩셋마다 다르니 재 봐야 한다. 재기 전에는 **어떤 로밍 시간을 잴지**부터 정해야 한다.

다음 편에서는 이 기준들을 바탕으로 **로밍이 잘 되는 셀 설계**를 다룬다. 셀 겹침, 출력, 채널 계획, 그리고 메시에서 생기는 함정이다.

> **직접 1분 점검 — Airlens.** 이 글에서 다룬 Wi-Fi 설정이 지금 쓰는 네트워크와 주변 AP, 내 단말(인증서·DNS)에 어떻게 돼 있는지 한 장에 모아 확인할 수 있다. 무엇을 왜 보는지는 [Airlens 보고서의 보안 점검](/ko/posts/airlens-security-report/)에 정리해 두었다.
>
> 📱 [Google Play에서 Airlens 받기](https://play.google.com/store/apps/details?id=app.airlens) — 점검은 **무료**, 결과를 **PDF로 남겨 건네려면 Pro**(₩4,900, 한 번 결제).

### 참고자료

- Apple Platform Deployment, "Wi-Fi roaming support in Apple devices" (support.apple.com/guide/deployment/dep98f116c0f)
- Android Developers, `WifiManager#setPerSsidRoamingMode` (Android 15)
- Intel, 무선 어댑터 고급 설정의 Roaming Aggressiveness 설명
- hostapd 소스: 연결 시 Layer 2 Update 프레임 전송
- Airlens `RoamEvent`: supplicant 상태로 FAST/FULL/재연결/링크 전환 분류
