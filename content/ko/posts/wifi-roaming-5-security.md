---
title: "Wi-Fi 로밍 ⑤ — 로밍 중 보안: 빨라진 만큼 어디가 열리나"
date: 2026-12-20T12:30:00+09:00
draft: false
series: ["Wi-Fi 로밍"]
tags: ["Wi-Fi", "로밍", "보안", "802.11r", "PMF", "WPA3", "KRACK", "PMKID"]
description: "빠른 로밍은 인증을 건너뛰는 대신 미리 나눠 둔 키를 믿는다. 그 키는 어디에 있고, 누가 가져갈 수 있나. 가짜 AP, 강제 연결 해제, PMKID 오프라인 공격, FT의 KRACK, 키 배포 채널까지 로밍이 여는 틈과 막는 설정."
---

> "Wi-Fi 로밍" 연재의 마지막 글이다. [1편](/ko/posts/wifi-roaming-1-basics/)부터 [4편](/ko/posts/wifi-roaming-4-cell-design/)까지 로밍을 **빠르고 매끄럽게** 만드는 법을 다뤘다. 이번에는 반대편에서 본다. 빨라진 로밍이 공격자에게 무엇을 열어 주는지다. 앞은 **기본**, 뒤는 **전문가 노트**다.

## 기본: 로밍과 보안이 만나는 네 지점

### 1. 빠른 로밍은 "인증을 건너뛰는 것"이다

처음 연결할 때 단말은 비밀번호나 회사 계정으로 인증하고 키를 만든다. 802.11r(FT)이나 PMK 캐싱으로 빠르게 로밍한다는 건, 다음 AP에서 이 인증을 **다시 하지 않는다**는 뜻이다. 대신 처음 만든 키에서 파생한 키를 AP들이 **미리 나눠 갖고** 있다.

그래서 보안 질문이 바뀐다. "인증이 튼튼한가"에 더해 **"나눠 둔 키가 어디에 있고, 누가 가져갈 수 있나"**를 물어야 한다.

### 2. 단말은 같은 이름이면 믿고 옮긴다

로밍 기준은 결국 "같은 SSID 중 신호가 더 센 AP"다(3편). 공격자가 같은 이름의 가짜 AP(evil twin)를 더 세게 띄우면, 단말은 스스로 그쪽으로 옮겨 간다.

- **비밀번호 하나를 모두 쓰는 망(WPA2/WPA3-Personal)**: 가짜 AP를 만들려면 공격자도 비밀번호를 알아야 한다. 카페처럼 비밀번호가 벽에 붙은 곳은 **누구나 진짜 AP 행세를 할 수 있다.**
- **회사 계정 망(802.1X)**: 단말이 서버 인증서를 제대로 검증하지 않으면 가짜 AP가 계정 정보를 받아 낸다.

### 3. 강제로 옮기게 만들 수 있다

연결 해제(Deauthentication) 프레임은 원래 아무나 위조할 수 있었다. 공격자가 이걸 보내면 단말은 끊기고, 다시 연결하면서 **가장 센 AP**, 즉 공격자의 AP를 고를 수 있다. 이걸 막는 게 **PMF(802.11w, 관리 프레임 보호)**다. WPA3에서는 필수다.

### 4. 비밀번호 망은 집에 가져가서 풀 수 있다

WPA2-Personal에서는 연결 과정의 일부를 캡처하면, 공격자가 **집에서 비밀번호를 하나씩 대입**해 볼 수 있다(오프라인 사전 공격). 단말이 없어도 AP가 보내는 첫 메시지 하나로 가능한 방법도 알려져 있다. 짧거나 흔한 비밀번호는 시간문제다. **WPA3-Personal(SAE)**은 이 공격이 통하지 않도록 설계됐다.

### 사용자와 관리자가 할 일

- 가능하면 **WPA3**, 안 되면 WPA2 + **PMF 켜기**.
- 비밀번호 망은 **길고 무작위인 비밀번호**. 손님용은 따로 분리한다.
- 회사 망은 단말 설정에서 **CA 인증서와 서버 도메인을 지정**한다. "인증서 확인 안 함"은 쓰지 않는다.
- AP와 단말 펌웨어를 최신으로 둔다. 아래 KRACK의 FT 변형은 AP 업데이트로 고쳐졌다.
- Airlens에서 AP를 누르면 **관리 프레임 보호** 항목이 "필수 / 지원하지만 필수 아님 / 미지원"으로 나온다. 보안 탭은 같은 밴드 안에서 **설정이 다른 같은 이름 AP(복제 SSID)**와 **WPA3 전환 모드**를 짚어 준다.

![로밍 키가 머무는 곳과 공격 지점](/images/roaming-security.svg)

## 전문가 노트

### 로밍 키가 사는 곳: 방식별 신뢰 경계

세 가지 빠른 재연결 방식은 키를 나누는 범위가 다르다. **AP 한 대가 털렸을 때 어디까지 위험한가**로 비교하면 이렇다.

| 방식 | 키를 가진 곳 | AP 한 대가 털리면 |
|---|---|---|
| PMKSA 캐싱 | 처음 인증한 그 AP | 그 AP에서의 재연결만 |
| OKC(Opportunistic Key Caching) | 같은 PMK를 모든 AP(또는 컨트롤러)가 공유 | **같은 PMK로 모든 AP에** 붙을 수 있다 |
| 802.11r FT | PMK-R0는 R0KH, PMK-R1은 AP마다 따로 | R1은 그 AP 전용. **R0KH가 털리면 전체** |

FT의 PMK-R1은 R1KH-ID(대개 BSSID)를 넣어 유도하므로 AP-B의 R1으로 AP-C에 붙을 수 없다. 설계상 OKC보다 낫다. 대신 R0KH, 즉 처음 인증한 AP나 컨트롤러가 R0를 들고 있고, hostapd 기본값으로 **PMK-R0 수명은 14일**(`ft_r0_key_lifetime=1209600`)이다. 엔터프라이즈 망이라면 RADIUS 재인증 주기에 맞춰 줄이는 걸 검토할 만하다.

OKC는 표준이 아니라 업계 관행이다. hostapd의 `okc=1`은 **같은 hostapd 프로세스 안의** BSS끼리만 PMK 캐시를 공유한다. 컨트롤러 기반 제품은 이걸 컨트롤러 전체로 넓힌다.

### FT 키 배포 채널 지키기

FT를 쓰면 AP끼리 PMK-R1을 주고받는다. 이 통신은 유선 L2로 오가고, hostapd에서는 `r0kh`/`r1kh` 줄에 적은 키로 보호된다.

```ini
# <MAC> <NAS-Identifier 또는 R1KH-ID> <256비트 키(16진수 64자)>
r0kh=02:00:00:00:00:0a ap-a.example 7f3c...(64자)
r1kh=02:00:00:00:00:0b 02:00:00:00:00:0b 9d41...(64자)
```

- **키 길이**: 예전 메시지 형식은 128비트 키였다. 지금도 설정 호환을 위해 받아 주고 256비트로 늘려 쓰지만, hostapd 문서는 새로 구성할 때 **256비트 키**를 권한다. 무작위로 만든다(`openssl rand -hex 32`).
- **와일드카드 항목**(`r0kh=ff:ff:ff:ff:ff:ff * <key>`, `r1kh=00:00:00:00:00:00 ...`)은 편하지만, **그 키를 아는 L2상의 누구나** R1KH로 등록되어 키를 요청할 수 있다는 뜻이다. 운영망에서는 AP를 명시적으로 나열한다.
- **`pmk_r1_push=1`**은 새 PMK-R0가 생길 때마다 등록된 **모든** R1KH에 R1을 미리 밀어 넣는다. 로밍 지연은 줄지만 쓰이지도 않을 키 사본이 늘어난다. 끄면 필요할 때 당겨 오고(pull), 그만큼 첫 로밍이 조금 늦다.
- 이 통신은 **관리용 VLAN**에 두고, 클라이언트가 붙는 VLAN에는 흘리지 않는다.
- **FT-PSK라면 `ft_psk_generate_local=1`**로 배포 자체를 없앨 수 있다. 모든 AP가 같은 PSK를 알고 있으니 각자 R1을 만든다. 단, **FT-SAE에는 적용되지 않는다.** SAE의 PMK는 연결마다 새로 만들어지는 값이라 비밀번호만으로는 다시 만들 수 없기 때문이다. WPA3로 FT를 쓰면 R0KH/R1KH 배포가 다시 필요하다.

### KRACK의 FT 변형: CVE-2017-13082

[KRACK 글](/ko/posts/wifi-krack/)에서 다룬 10개 CVE 중 **AP 쪽 취약점은 이것 하나**다. FT 재연결 때 AP가 재전송된 Reassociation Request를 받으면 PTK를 다시 설치하고, 그 결과 송신 nonce가 처음으로 돌아간다. 공격자는 중간자 위치 없이 그 프레임을 다시 보내기만 하면 된다. **로밍 성능을 위해 802.11r을 켠 망이 정확히 표적**이었다.

- 대응은 패치다. 업데이트할 수 없는 AP라면 FT를 끈다.
- 혼동 주의: hostapd의 `wpa_disable_eapol_key_retries=1`은 **단말 쪽** 4-way/그룹 키 재설치(CVE-2017-13077~13081)를 AP에서 완화하는 옵션이다. FT 변형의 대책이 아니다.
- 검증은 공개된 krackattacks-scripts의 FT 테스트로 한다. AP가 재전송된 Reassociation Request에 PTK를 다시 설치하지 않으면 통과다.

### PSK 망의 오프라인 공격: PMKID

PMK 캐싱과 FT는 키에 이름을 붙인다. PMKID가 그 이름이다.

```text
PMKID = HMAC-SHA1-128(PMK, "PMK Name" || AP MAC || STA MAC)
```

PSK 망에서 PMK는 비밀번호와 SSID만으로 계산된다. 그래서 2018년 hashcat 개발자가 공개한 방법처럼, **AP가 4-way handshake 메시지 1에 PMKID를 실어 보내면** 그 한 프레임으로 비밀번호를 오프라인 대입할 수 있다. 정상 단말이 연결하는 순간을 기다릴 필요도 없다. FT-PSK의 인증 교환에 들어가는 키 이름과 MIC도 결국 PSK에서 유도되므로 원리상 같은 재료가 된다.

- **대책 1**: 비밀번호를 길고 무작위로. 대입 공격의 비용은 비밀번호 공간이 정한다.
- **대책 2**: WPA3-SAE. SAE의 PMK는 매 연결 Diffie-Hellman 교환에서 나오므로, PMKID를 캡처해도 비밀번호를 대입해 볼 수식이 없다. **FT-SAE(AKM 9)**로 빠른 로밍도 유지된다.
- SAE도 초기 구현에는 Dragonblood(사이드 채널, 다운그레이드)가 있었다. hostapd의 `sae_pwe=1`(H2E만) 또는 `2`(둘 다)로 hash-to-element를 켠다. H2E는 문제의 hunting-and-pecking 루프를 쓰지 않는다.

### 관리 프레임으로 로밍을 조종하기

로밍에 쓰는 관리 프레임은 PMF가 없으면 모두 위조할 수 있다.

| 프레임 | 위조하면 | PMF 적용 |
|---|---|---|
| Deauth / Disassoc | 강제 끊김 → 재연결 때 가짜 AP 선택 유도 | 보호됨 |
| BTM Request(11v) | "저 AP로 가라"고 지정 | WNM은 보호 대상(robust) 액션 |
| Neighbor Report(11k) | 후보 목록에 공격자 BSSID 끼워 넣기 | Radio Measurement도 보호 대상 |
| Beacon의 채널 전환(CSA) | 단말을 다른 채널로 끌고 가 중간자 위치 확보 | 비콘 보호가 따로 필요 |

마지막 줄은 KRACK이 실제로 쓴 기법이다. 단말을 다른 채널의 복제 AP로 옮겨 두 채널 사이에서 프레임을 중계하는 **다중 채널 중간자**다. 대책은 세 겹이다.

```ini
ieee80211w=2     # PMF 필수 (WPA3-Personal 전용 모드의 요구 사항)
beacon_prot=1    # 비콘 보호 (PMF와 드라이버 지원 필요)
ocv=1            # Operating Channel Validation: 핸드셰이크에 현재 채널 정보를 넣어 검증
```

`ocv=1`은 hostapd 문서가 직접 "다중 채널 중간자 공격 대책"이라고 설명하는 옵션이다. 단말 지원이 아직 고르지 않으니, 켜고 나서 오래된 단말이 붙는지 확인한다(`ocv=2`는 호환 우회 모드인데 보호 수준이 낮아진다).

### WPA3 전환 모드와 FT

WPA3로 옮기는 중인 망은 보통 PSK와 SAE를 함께 받는다. FT까지 켜면 AKM이 네 개가 된다(`WPA-PSK FT-PSK SAE FT-SAE`). 이 구성에서는:

- WPA3를 지원하는 단말도 **공격자가 WPA2만 광고하는 가짜 AP를 띄우면** PSK로 내려가 붙을 수 있다(전환 모드 다운그레이드). 이때 공격자는 다시 오프라인 대입 재료를 얻는다.
- PMF가 "선택(1)"이라 PMF 없는 오래된 단말이 같은 BSS에 섞인다.
- 2편에서 본 혼합 모드 함정, 즉 FT AKM을 모르는 오래된 드라이버가 RSN 정보를 잘못 해석하는 문제가 남아 있다.

전환 모드는 옛 단말이 남아 있는 동안의 **임시 상태**다. 가능하면 WPA3 전용 SSID를 따로 만들고 옛 단말은 WPA2 SSID에 격리한다.

### 같은 MAC, 다른 연결: MacStealer

2023년 Vanhoef 등은 AP가 단말 앞으로 쌓아 둔 프레임 큐를 이용해, **같은 망에 접속할 권한이 있는 공격자**가 피해자의 MAC 주소로 접속하면 피해자에게 가야 할 프레임을 가로챌 수 있음을 보였다(CVE-2022-47522, "MacStealer"). 클라이언트 격리를 켠 핫스팟이나 회사 망에서 "다른 사용자"를 막는 장치가 MAC 주소 기준이라면 우회된다.

로밍과 닮은 지점이 있다. 로밍 때 망은 "이 MAC이 저쪽으로 옮겼다"는 신호(3편의 L2 Update 프레임)를 받고 경로를 바꾼다. **MAC 주소는 신원이 아니라 이름표일 뿐**이라는 걸 전제로, 사용자끼리 믿지 않는 망은 인증 정보 단위로 분리해야 한다.

### 엔터프라이즈: 가짜 AP가 노리는 순간

802.1X 망에서 FT나 PMK 캐싱이 동작하는 동안에는 EAP 교환이 없다. 공격자가 계정 정보를 받아 낼 수 있는 건 **전체 인증이 일어나는 순간**, 즉 처음 연결할 때와 캐시가 만료되거나 끊긴 뒤다. PMF가 없으면 위조 deauth로 그 순간을 공격자가 만들 수 있다. 그래서 두 대책은 같이 간다.

- 단말 프로필에 **CA 인증서와 서버 도메인 이름**을 지정한다(MDM으로 배포).
- **PMF 필수**로 강제 끊김을 막는다.

### 점검 체크리스트

- [ ] 모든 AP가 PMF를 지원하고, WPA3 SSID는 `ieee80211w=2`인가
- [ ] AP 펌웨어가 CVE-2017-13082 패치 이후 버전인가(FT 사용 시)
- [ ] FT-PSK는 `ft_psk_generate_local=1`, FT-SAE·FT-802.1X는 R0KH/R1KH를 **명시적으로, 256비트 키로** 나열했는가
- [ ] R0KH/R1KH 통신이 관리용 VLAN에만 흐르는가
- [ ] `pmk_r1_push`, `ft_r0_key_lifetime`을 망의 재인증 정책에 맞게 정했는가
- [ ] 비밀번호 망의 PSK가 충분히 길고 무작위인가. 가능하면 SAE + `sae_pwe=2`
- [ ] 지원 단말이 있다면 `beacon_prot=1`, `ocv=1`을 시험해 봤는가
- [ ] 802.1X 단말 프로필에 CA와 서버 도메인이 지정됐는가
- [ ] 걸으면서 같은 SSID의 **모르는 BSSID**가 보이지 않는가. Airlens 보안 탭의 복제 SSID 경고가 출발점이다

## 마치며

로밍을 빠르게 만드는 모든 장치는 **인증을 한 번만 하고 그 결과를 여러 AP가 믿게 하는 것**이다. 그래서 보안의 무게중심이 "인증의 강도"에서 **"키가 어디에 몇 부 있고, 누가 그 키를 달라고 할 수 있나"**로 옮겨 간다. 거기에 단말은 같은 이름의 센 AP를 믿고 옮긴다는 사실을 더하면 이번 글의 대책이 나온다. PMF로 강제 이동을 막고, SAE로 오프라인 대입을 막고, 키 배포 채널을 좁히고, 패치를 유지한다.

이걸로 "Wi-Fi 로밍" 연재를 마친다. 다섯 편을 한 줄씩 정리하면 이렇다.

1. [기본 동작](/ko/posts/wifi-roaming-1-basics/): 결정은 단말이 한다. 트리거, 스캔, 인증, 연결의 네 단계.
2. [802.11k/v/r](/ko/posts/wifi-roaming-2-kvr/): 후보를 알려 주고, 옮기라고 권하고, 키 교환을 줄인다.
3. [단말별 로밍](/ko/posts/wifi-roaming-3-clients/): iPhone, Mac, Android, Windows는 기준이 다르고, 측정법도 다르다.
4. [셀 설계](/ko/posts/wifi-roaming-4-cell-design/): 두 번째 AP가 -67 dBm 이상, 출력은 단말에 맞춰.
5. 보안(이 글): 빨라진 만큼 키가 퍼진다. 퍼진 범위를 관리한다.

> **직접 1분 점검 — Airlens.** 이 글에서 다룬 Wi-Fi 설정이 지금 쓰는 네트워크와 주변 AP, 내 단말(인증서·DNS)에 어떻게 돼 있는지 한 장에 모아 확인할 수 있다. 무엇을 왜 보는지는 [Airlens 보고서의 보안 점검](/ko/posts/airlens-security-report/)에 정리해 두었다.
>
> 📱 [Google Play에서 Airlens 받기](https://play.google.com/store/apps/details?id=app.airlens) — 점검은 **무료**, 결과를 **PDF로 남겨 건네려면 Pro**(₩4,900, 한 번 결제).

### 참고자료

- hostapd.conf 예제 파일 (`ieee80211w`, `beacon_prot`, `ocv`, `sae_pwe`, `okc`, `r0kh`/`r1kh`, `pmk_r1_push`, `ft_psk_generate_local`, `ft_r0_key_lifetime`)
- Mathy Vanhoef, Frank Piessens, "Key Reinstallation Attacks: Forcing Nonce Reuse in WPA2" (CCS 2017)
- Jens Steube, hashcat 포럼, PMKID 기반 WPA/WPA2 공격 공개 (2018)
- Mathy Vanhoef, Eyal Ronen, "Dragonblood: Analyzing the Dragonfly Handshake of WPA3 and EAP-pwd" (IEEE S&P 2020)
- Domien Schepers, Aanjhan Ranganathan, Mathy Vanhoef, "Framing Frames: Bypassing Wi-Fi Encryption by Manipulating Transmit Queues" (USENIX Security 2023)
- IEEE 802.11-2020 (FT 키 계층, PMF, OCV)
