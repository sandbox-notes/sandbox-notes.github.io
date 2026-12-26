---
title: "Wi-Fi Sensing — IEEE 802.11bf, Wi-Fi가 센서가 된다"
date: 2026-10-28T09:00:00+09:00
draft: false
series: ["Wi-Fi 신규 스펙"]
tags: ["Wi-Fi", "802.11bf", "Wi-Fi Sensing", "CSI", "privacy", "AP"]
description: "통신용 전파로 움직임과 재실을 감지하는 첫 공식 표준 802.11bf의 원리와 구조, 시장 현황, 그리고 프라이버시 이슈."
---

> 이 글은 공개 표준 문서와 공개 보도를 기준으로 합니다. 제품·일정 정보는 2026년 10월 기준입니다.

## 들어가며

IEEE 802.11bf는 2025년 5월 28일 승인되고 9월 26일 발행된, Wi-Fi를 센서로 쓰기 위한 첫 공식 표준이다. 통신용 전파를 그대로 이용해서 사람의 움직임, 재실 여부, 심지어 호흡까지 감지하는 기술이 드디어 표준 안으로 들어왔다.

Wi-Fi 센싱 자체는 새로운 게 아니다. 학계에서는 10년 넘게 CSI 기반 연구가 이어졌고, 일부 ISP는 이미 독자 기술로 "WiFi Motion" 같은 서비스를 팔고 있다. 달라진 점은 이제 칩셋·AP·단말이 **같은 절차로** 측정을 주고받을 수 있게 됐다는 것이다.

신규 스펙 연재 첫 편으로 802.11bf를 고른 이유는 AP 제조사 입장에서 가장 직접적인 기회이자 숙제이기 때문이다. 이 글은 원리, 표준 구조, 시장 현황, 그리고 보안 연재답게 프라이버시 이슈까지 다룬다.

## 원리: 전파가 사람을 "본다"

Wi-Fi 센싱의 재료는 CSI(Channel State Information)다. 사람이 움직이면 다중경로가 바뀌고, 그 변화가 서브캐리어별 진폭·위상 변화로 CSI에 그대로 찍힌다.

실내에서 송신기와 수신기 사이 전파는 직선 하나로 가지 않는다. 벽, 가구, 사람 몸에 반사·흡수되면서 수십 개 경로로 퍼진다. OFDM 수신기는 복조를 위해 이 채널을 서브캐리어마다 추정하는데, 이 추정값이 CSI다. 원래는 이퀄라이저용 내부 값이었는데, 이걸 시계열로 쌓으면 환경 변화를 읽는 센서 데이터가 된다.

- **재실·움직임 감지:** CSI 분산이 커지면 누군가 움직이는 것이다. 가장 단순하고 상용화도 가장 많이 된 영역이다.
- **위치·방향:** 여러 링크나 안테나 배열의 위상 차이로 AoA(도래각)를 추정한다.
- **호흡·심박:** 가슴의 mm 단위 움직임이 위상에 주기적인 변화를 만든다. 도플러 성분을 분리하면 분당 호흡수 정도는 뽑을 수 있다.
- **제스처·행동 인식:** 시간-주파수 패턴을 머신러닝으로 분류한다.

대역폭이 넓을수록 시간 해상도가, 안테나가 많을수록 공간 해상도가 좋아진다. Wi-Fi 7의 320 MHz와 다중 안테나가 센싱 측면에서도 의미가 있는 이유다. 60 GHz 대역은 파장이 짧아 레이더에 가까운 정밀 측정이 가능하다.

## 802.11bf 표준 구조

802.11bf는 새 PHY를 만든 게 아니라, 기존 HE/EHT(Wi-Fi 6/7)와 DMG/EDMG(60 GHz) 위에 "센싱 측정을 요청하고 보고받는 절차"를 얹은 MAC 중심 amendment다. 적용 대역은 1~7.125 GHz와 45 GHz 이상이다.

### 역할

- **Sensing initiator / responder:** 센싱을 요청하는 쪽과 응하는 쪽. AP와 STA 어느 쪽이든 될 수 있다.
- **Sensing transmitter / receiver:** 실제로 측정용 프레임(NDP)을 쏘는 쪽과 받아서 CSI를 측정하는 쪽.

요청 역할과 송수신 역할이 분리돼 있다는 게 포인트다. 예를 들어 AP가 initiator이면서 receiver가 되면, 여러 STA가 쏜 신호를 AP가 측정하는 구조가 된다.

### 센싱 절차 (sub-7 GHz)

1. **Sensing session setup:** 양쪽이 센싱 기능을 교환하고 세션을 연다.
2. **Sensing measurement setup:** 측정 파라미터(대역폭, 보고 형식 등)를 합의하고 ID를 부여한다.
3. **Sensing measurement instance:** 실제 측정을 반복 수행한다.
4. **Sensing measurement setup termination:** 설정을 해제한다.

측정 인스턴스는 두 방식이 있다.

- **TB(Trigger-Based) 센싱:** AP가 initiator. Trigger 프레임으로 여러 STA를 한 번에 불러 NDP 사운딩을 하고 보고를 받는다. 다수 단말을 효율적으로 묶을 수 있어 AP 중심 서비스에 맞다.
- **Non-TB 센싱:** STA가 initiator, AP가 responder. 단말 주도로 측정할 때 쓴다.

### SBP (Sensing By Proxy)

센싱 능력이 없거나 부족한 non-AP STA가 AP에게 "나 대신 센싱해서 결과만 줘"라고 요청하는 기능이다. 스마트폰 앱이 AP의 센싱 결과를 받아 쓰는 시나리오를 상정한 것이다.

### DMG 센싱 (60 GHz)

monostatic(혼자 쏘고 혼자 받기), bistatic, multistatic, coordinated monostatic 등 레이더에 가까운 모드를 정의한다. 빔포밍 기반이라 정밀도가 높지만 커버리지가 짧다.

## 표준화 현황

표준은 끝났고, 이제 칩셋 탑재와 인증 프로그램 단계다. 2026년 10월 기준 Wi-Fi Alliance의 Wi-Fi 센싱 인증 프로그램 출시는 확인되지 않았다.

| 시점 | 내용 |
|---|---|
| 2025-09-26 | IEEE Std 802.11bf-2025 발행 (802.11 Amendment 4, 약 228쪽) |
| 2025-05-28 | IEEE SA 표준위원회 승인 (D8.0 기준) |
| 2023 | 첫 드래프트 공개 |
| 2020 | Task Group 802.11bf 작업 시작 |
| 2018~ | WBA(Wireless Broadband Alliance)가 Wi-Fi 센싱 백서 발간, 표준화 논의 견인 |

표준 문서상 802.11bf는 802.11-2024에 802.11be(Wi-Fi 7) 등이 반영된 버전을 기반으로 한 amendment다. 즉 Wi-Fi 7 세대 칩부터 본격 탑재되는 흐름이고, 실제로 MediaTek, Qualcomm 등 주요 칩 벤더가 Wi-Fi 7 이후 칩에 802.11bf를 넣는 작업을 진행 중이라고 알려져 있다.

WBA는 별도로 Wi-Fi 센싱 테스트 방법론과 배포 가이드라인 문서를 내고 있고, 인증 프로그램의 기반이 될 테스트 계획을 만드는 작업 흐름도 열어둔 상태다.

## 활용 사례와 상용 제품

상용 시장은 표준보다 먼저 열렸다. 지금 팔리는 서비스는 대부분 802.11bf 이전의 독자 기술이고, ISP가 홈 게이트웨이에 소프트웨어로 얹어 파는 모델이 주류다.

| 사업자/기업 | 형태 | 비고 |
|---|---|---|
| Comcast (Xfinity WiFi Motion) | ISP 서비스 | 2026년 8월 Xfinity Shield의 일부로 본격 제공(일부 보도는 그 전부터 일부 사용자에게 노출됐다고 함). 게이트웨이와 집 안 연결 기기 사이 신호 변화로 움직임을 감지하고 Home/Away/Dark Watch 모드를 제공 |
| Cognitive Systems (WiFi Motion) | 라이선스 소프트웨어 | Broadcom Wi-Fi 6/6E AP 칩에 기본 탑재, Qualcomm·Marvell과도 협력. 다수 ISP가 채택 |
| Origin Wireless | 라이선스 소프트웨어 | 재실·웰니스 중심 |

주요 용도는 이렇다.

- **홈 시큐리티:** 외출 중 움직임 알림. 가장 먼저 돈이 된 영역이다.
- **고령자 케어:** 생활 패턴 모니터링, 장시간 무활동 알림, 낙상 감지.
- **에너지 관리:** 재실 여부로 조명·냉난방 제어. 상업 건물의 공간 활용 분석으로도 확장된다.
- **네트워크 진단:** 센싱 데이터를 Wi-Fi 품질 분석에 역으로 활용.

카메라를 달 수 없는 욕실·침실까지 커버할 수 있다는 게 최대 셀링 포인트다. 그리고 이게 그대로 다음 절의 프라이버시 문제로 이어진다.

## AP 개발자 관점

AP 입장에서 802.11bf는 "칩이 지원하면 끝"이 아니라, 펌웨어·드라이버·사용자 공간·클라우드까지 이어지는 새 파이프라인을 만드는 일이다. 특히 센싱과 통신이 같은 에어타임을 나눠 쓴다는 점을 설계 초기에 잡아야 한다.

- [ ] **칩셋 지원 범위 확인:** 802.11bf 절차를 펌웨어가 처리하는지, CSI만 노출하고 절차는 호스트가 해야 하는지 벤더 SDK에서 확인한다.
- [ ] **CSI 추출 경로 설계:** 드라이버 → netlink/디버그FS → 사용자 공간 데몬 → 분석 엔진. 측정 주기가 짧으면 CPU와 메모리 부하가 생각보다 크다.
- [ ] **에어타임 영향 측정:** TB 센싱의 사운딩·보고 오버헤드가 처리량과 지연에 얼마나 영향을 주는지 수치로 잡아둔다. 센싱 켰더니 VoIP가 끊긴다는 민원이 가장 먼저 온다.
- [ ] **멀티 AP 환경:** 메시 구성에서 어느 AP가 센싱을 주도할지, 결과를 어떻게 합칠지. EasyMesh 같은 멀티 AP 프레임워크와의 연동이 아직 정리되지 않은 영역이다.
- [ ] **MLO와의 관계:** Wi-Fi 7 MLD에서 어느 링크로 센싱할지, 링크별 결과를 어떻게 다룰지 정책이 필요하다.
- [ ] **기본값 정책:** 센싱을 기본 꺼둘지, 켜둘지, 누가 켤 수 있는지. 이건 기술 문제이자 다음 절의 프라이버시 문제다.

## 보안·프라이버시 이슈

Wi-Fi 센싱의 가장 큰 리스크는 "벽 너머를 보는 센서가 이미 모든 집에 깔려 있다"는 점이다. 카메라는 렌즈를 가리면 되지만, 전파는 사용자가 인지하기도 어렵다.

- **패시브 도청:** CSI는 수신만 해도 얻을 수 있다. 연구 수준에서는 공격자가 집 밖에서 Wi-Fi 신호만으로 재실 여부, 움직임, 심지어 키 입력 패턴까지 추정한 사례들이 보고돼 왔다. 802.11bf 이전부터 존재한 위협이고, 표준이 생겼다고 사라지지 않는다.
- **측정 데이터 자체가 민감 정보:** 호흡·수면·생활 패턴은 건강 정보에 가깝다. 이 데이터가 AP에서 ISP 클라우드로 올라가는 구조라면 수집 동의, 보관, 3자 제공 문제가 따라온다. Comcast의 경우 개인 식별이나 영상은 제공하지 않는다고 안내하지만, 영장 등 법적 요청이 있으면 시각이 기록된 움직임 데이터를 제공할 수 있다는 보도가 나와 논란이 됐다.
- **센싱 요청 남용:** 연결된 단말이 SBP나 non-TB 센싱으로 AP에 측정을 요청할 수 있다면, 같은 네트워크의 다른 사람(룸메이트, 게스트)이 센싱 결과를 얻는 시나리오도 생긴다. 게스트 네트워크와 센싱 권한 분리가 필요하다.
- **측정 보고 위변조:** 센싱 결과로 보안 알림이나 자동화가 돌아간다면, 보고 프레임을 위조하거나 재전송해서 "아무도 없음"으로 속이는 공격도 생각해야 한다. 보고가 PMF 같은 보호 프레임 경로를 타는지 구현에서 확인해야 한다.

정리하면, 802.11bf 구현은 기능 개발이면서 동시에 개인정보 처리 시스템을 만드는 일이다. 기본값 off, 명시적 사용자 동의, 센싱 권한의 역할 분리, 데이터 로컬 처리 우선이 최소한의 원칙이다.

## 마치며

802.11bf로 Wi-Fi는 통신망이면서 센서망이 됐다. AP 제조사에게는 새 서비스 기회지만, 동시에 에어타임 관리와 프라이버시 설계라는 숙제가 같이 왔다.

다음 신규 스펙 편은 Wi-Fi 8의 기반이 될 **802.11bn(UHR)**을 다룬다.

> **직접 1분 점검 — Airlens.** 이 글에서 다룬 Wi-Fi 설정이 지금 쓰는 네트워크와 주변 AP, 내 단말(인증서·DNS)에 어떻게 돼 있는지 한 장에 모아 확인할 수 있다. 무엇을 왜 보는지는 [Airlens 보고서의 보안 점검](/ko/posts/airlens-security-report/)에 정리해 두었다.
>
> 📱 [Google Play에서 Airlens 받기](https://play.google.com/store/apps/details?id=app.airlens) — 점검은 **무료**, 결과를 **PDF로 남겨 건네려면 Pro**(₩4,900, 한 번 결제).

### 참고자료

- [IEEE Std 802.11bf-2025 (표준 문서 PDF)](https://people.freebsd.org/~adrian/net80211/80211bf-2025.pdf) — 승인·발행일
- [ANSI Webstore: IEEE 802.11bf-2025](https://webstore.ansi.org/standards/ieee/ieee80211bf2025) — 적용 PHY와 대역
- [An Overview on IEEE 802.11bf: WLAN Sensing (arXiv)](https://arxiv.org/pdf/2207.04859) — 절차, DMG 센싱, 기술 후보
- [NIST: IEEE 802.11bf: Enabling the Widespread Adoption of Wi-Fi Sensing](https://www.nist.gov/node/1742991)
- [WBA Wi-Fi Sensing 프로젝트](https://wballiance.com/wi-fi-sensing/)
- [TechSpot: Comcast의 Xfinity 라우터 모션 센싱 (2026)](https://www.techspot.com/news/113538-comcast-adds-home-motion-sensing-millions-xfinity-routers.html)
- [The Next Web: Comcast Xfinity Shield WiFi Motion과 프라이버시](https://thenextweb.com/news/comcast-xfinity-shield-wifi-motion-privacy)
- [Lightwave: Cognitive Systems, Broadcom Wi-Fi 6/6E AP 탑재](https://www.lightwaveonline.com/broadband/article/55031708/cognitive-systems-brings-motion-sensing-to-broadcoms-wi-fi-6-6e-access-points)
