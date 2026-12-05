---
title: "Airlens for Windows 출시 — Wi-Fi 7을 제대로 읽는 PC용 분석기"
date: 2026-12-05T09:00:00+09:00
draft: true
tags: ["Airlens", "Wi-Fi 7", "802.11be", "MLO", "Windows", "Microsoft Store", "iperf3"]
description: "안드로이드판에 이어 Windows용 Airlens를 Microsoft Store에 냈다. 무엇을 보여주는지, Windows에서 만들며 부딪힌 것, 스토어 제출 과정을 정리한다."
---

> Microsoft Store 인증을 통과해 공개되면 이 문단을 지우고 게시한다. 스토어 주소: <https://apps.microsoft.com/detail/9P395VQ0R463>

## 들어가며

안드로이드용 Wi-Fi 분석기 [Airlens](https://play.google.com/store/apps/details?id=app.airlens)를 11월 말에 Google Play에 냈다. 그런데 AP를 개발하고 검증하는 일상에서는 폰보다 노트북을 켜 둔 시간이 훨씬 길다. 그래서 같은 이름으로 Windows판을 만들었고, 오늘 Microsoft Store에 **무료**로 제출했다.

Windows용 Wi-Fi 분석기는 이미 여럿 있다. 그런데 Wi-Fi 7 AP를 띄워 놓고 보면 대부분 MLO가 묶인 링크인지, 320 MHz인지, 펑처링이 걸렸는지를 보여주지 못한다. 비콘에는 다 들어 있는데 파서가 EHT와 Multi-Link 요소를 아직 모르는 것이다. Airlens for Windows는 이 부분을 처음부터 목표로 잡았다.

## 무엇을 보여주나

![Airlens for Windows 네트워크 목록과 5 GHz 채널 그래프](/images/airlens-win-networks.png)

- **주변 BSSID 전체**: SSID, 제조사, 신호, 밴드, 채널, 대역폭(20~320 MHz), 규격(n/ac/ax/be), 보안(WPA2/WPA3/OWE/Enterprise), 스트림 수, BSS Load의 접속 단말 수와 채널 사용률
- **Wi-Fi 7 정보**: Multi-Link 요소의 MLD 주소(같은 AP의 2.4/5/6 GHz 링크를 묶어 볼 수 있다), EHT Operation, 320 MHz와 프리앰블 펑처링, 6 GHz Operation 정보
- **채널 그래프**: 2.4/5/6 GHz 각각, 네트워크마다 실제 대역폭 폭으로 그린다. 320 MHz BSS는 정말 320 MHz만큼 넓게 나온다.
- **신호 이력**: 최근 5분
- **IE 디코더 트리**: HT, VHT, HE, EHT, RSN(암호·AKM·PMF), BSS Load, Country, 802.11k/v/r, WMM, WPS
- **속도 측정**: 인터넷(speed.cloudflare.com, 병렬 8스트림, 지연·지터)과 Wi-Fi 링크(내장 iperf3 클라이언트)

![6 GHz 320 MHz BSS와 IE 디코더](/images/airlens-win-wifi7.png)

계정, 광고, 추적은 없다. 사용자가 직접 시작한 속도 측정 말고는 아무것도 PC 밖으로 나가지 않는다.

> 위 스크린샷은 데모 모드(`--demo`)로 찍었다. 802.11 규격대로 만든 가상 비콘 21개를 실제 파서가 해석한 화면이라, 진짜 SSID·BSSID·IP는 하나도 없다. BSSID는 위치 DB에서 좌표로 바뀌므로 실제 화면을 공개하면 촬영 장소가 드러난다.

## Windows에서 만들며 부딪힌 것

### 1. 스캔 결과에 위치 권한이 필요하다

Windows 11 24H2부터는 데스크톱 앱도 **위치 접근이 켜져 있어야** `WlanGetNetworkBssList`가 BSSID를 돌려준다. 꺼져 있으면 에러가 아니라 빈 목록이 온다. BSSID만 있으면 위치를 알아낼 수 있기 때문이다.

그래서 앱은 위치 권한을 선언하지만 좌표는 한 번도 요청하지 않는다. 권한이 꺼져 있으면 *설정 › 개인 정보 및 보안 › 위치*로 가는 배너를 띄운다.

### 2. 드라이버가 주파수를 0으로 주는 경우

Realtek 8812AU 계열 USB 어댑터에서 일부 BSS의 중심 주파수가 0으로 보고됐다. 이때는 비콘의 DS Parameter, HT/VHT/HE/EHT Operation 요소에서 채널을 다시 계산하도록 했다. 비콘은 거짓말을 덜 한다.

### 3. iperf3를 exe 없이

무선 구간만 재려면 AP에서 `iperf3 -s`를 띄우고 PC에서 붙는 게 가장 정확하다. 사용자가 iperf3.exe를 따로 받지 않아도 되게 iperf3 프로토콜(제어 채널의 JSON 교환과 데이터 스트림)을 직접 구현했다. 안드로이드판에서 쓰던 코드를 C#으로 옮기다가 **두 번째 스트림부터 id를 잘못 매기던 버그**를 찾았는데, 원본에도 같은 버그가 있었다. 포팅도 코드 리뷰가 된다.

유선과 Wi-Fi가 같은 대역에 있는 PC라면 트래픽이 유선으로 나갈 수 있다. 그래서 *Via* 칸에서 Wi-Fi 어댑터를 골라 소켓을 그 주소에 바인딩해야 무선 구간을 측정한다.

## Microsoft Store 제출 과정

처음이라 막힌 곳이 몇 군데 있었다. 다음에 낼 사람(그리고 미래의 나)을 위해 적어 둔다.

| 단계 | 메모 |
|---|---|
| 개발자 계정 | 개인 계정으로 등록. 이름 예약은 나중에 추가도 된다(처음엔 "WiFi 7 Analyzer"만 예약했다가 "Airlens - WiFi 7 Analyzer"를 더 예약). |
| 패키지 | WPF .NET 8을 **self-contained**로 MSIX 패키징(약 70MB). Store에는 .NET 8 데스크톱 런타임 프레임워크 패키지가 없다. 서명하지 않고 올리면 Store가 서명한다. |
| 매니페스트 | `Identity`의 Name·Publisher와 `PublisherDisplayName`은 Partner Center의 *제품 ID* 값을 그대로. `DisplayName`은 **예약한 이름과 똑같아야** 한다. |
| 제한된 기능 | `runFullTrust`는 사유를 적어야 한다. Native Wifi API와 raw 소켓은 부분 신뢰 앱에서 못 쓴다고 설명했다. |
| 개인정보 | 위치 권한이 있으니 처리방침 URL을 넣었다([Airlens for Windows 개인정보처리방침](/ko/airlens-windows-privacy/)). |
| 연령 등급 | IARC 설문(유틸리티, 전부 "아니요") → 전체 이용가. |
| 스토어 목록 | 언어 칸은 패키지를 올린 뒤에 생긴다(매니페스트의 `Resources` 기준). 스크린샷은 1366×768 이상 PNG. |

인증은 보통 몇 시간, 길면 영업일 3일이라고 한다. 통과하면 이 글을 공개한다.

## 마치며

수익은 기대하지 않는다. Wi-Fi 7 AP를 만드는 입장에서 **MLO와 320 MHz를 제대로 읽는 Windows 도구를 먼저 내놓는 것**이 목표였다. 버그나 "이 IE도 해석해 달라"는 요청은 sandbox.notes.lab[at]gmail.com으로 보내 주면 반영하겠다.

- Microsoft Store: <https://apps.microsoft.com/detail/9P395VQ0R463>
- Google Play(안드로이드): <https://play.google.com/store/apps/details?id=app.airlens>
