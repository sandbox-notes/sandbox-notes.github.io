---
title: "WPA3 깊이 보기 ① — SAE: 비밀번호를 보내지 않고 서로 확인하는 법"
date: 2026-12-20T13:20:00+09:00
draft: false
series: ["WPA3 깊이 보기"]
tags: ["WPA3", "SAE", "Dragonfly", "H2E", "Dragonblood", "PMKID", "hostapd"]
description: "WPA2-PSK는 캡처 한 번이면 집에서 비밀번호를 대입해 볼 수 있었다. WPA3의 SAE는 왜 그게 안 되나. Commit·Confirm 교환, 매 연결 새로 생기는 PMK, anti-clogging, 그리고 Dragonblood 이후 표준이 된 H2E까지."
---

> 새 연재 "WPA3 깊이 보기"의 첫 글이다. 앞서 [로밍](/ko/posts/wifi-roaming-5-security/)과 [Wi-Fi 7 MLO](/ko/posts/wifi7-mlo-2-setup-keys/) 연재에서 "WPA3로 바꾸라"는 말을 여러 번 했다. 이번 연재는 그 WPA3가 **실제로 무엇을 막고, 무엇은 못 막는지**를 프레임과 설정 단위로 본다. 순서는 ① SAE → ② 전환 모드와 다운그레이드 → ③ Enhanced Open과 WPA3-Enterprise → ④ 점검·캡처·장애 진단이다. 앞은 **기본**, 뒤는 **전문가 노트**다.

## 기본: WPA2와 WPA3-Personal은 무엇이 다른가

집 와이파이처럼 비밀번호 하나를 모두가 쓰는 망을 Personal 망이라고 한다. WPA2와 WPA3 모두 비밀번호로 연결하지만, **연결 과정에서 비밀번호를 다루는 방식**이 근본적으로 다르다.

### WPA2: 캡처하면 집에서 풀 수 있다

WPA2-Personal에서는 단말이 연결할 때 주고받는 메시지 몇 개만 엿들으면, 공격자가 그걸 집으로 가져가 **비밀번호 후보를 하나씩 넣어 맞는지 확인**할 수 있다(오프라인 사전 공격). 단말이 연결하는 순간을 기다릴 필요도 없이 공유기가 보내는 메시지 하나로 되는 방법도 있다. 흔하거나 짧은 비밀번호는 그래픽카드 몇 장으로 금방 풀린다.

### WPA3: 엿들어도 대입해 볼 재료가 없다

WPA3-Personal은 **SAE**라는 방식으로 연결한다. 핵심은 세 가지다.

- **비밀번호를 대입해 볼 수식이 공중에 나오지 않는다.** 캡처한 메시지로는 "이 비밀번호가 맞나"를 집에서 확인할 수 없다. 공격자가 확인하려면 **공유기에 직접 한 번씩 연결을 시도**해야 하고, 그건 느리고 눈에 띈다.
- **연결할 때마다 새 키가 생긴다.** 나중에 비밀번호가 새어도, 그 전에 녹화해 둔 통신은 풀 수 없다(전방향 안전성).
- **관리 프레임 보호(PMF)가 필수다.** 위조된 연결 해제로 단말을 끊어 내는 공격이 막힌다.

### 그래도 비밀번호는 길게

WPA3는 오프라인 대입을 막지만, 공격자가 **현장에서 직접 하나씩 시도하는 것**까지 막지는 않는다. 그리고 비밀번호를 아는 사람은 누구든 망에 들어온다. 손님이 많은 곳이라면 손님용 망을 따로 두는 게 여전히 기본이다.

![WPA2-PSK와 WPA3-SAE: 공중에 나오는 것과 공격자가 할 수 있는 것](/images/wpa3-sae.svg)

## 전문가 노트

### SAE 교환: Commit과 Confirm

SAE(Simultaneous Authentication of Equals)는 Dragonfly 키 교환(RFC 7664)을 802.11 인증 프레임에 실은 것이다. 이름처럼 **양쪽이 대등하다.** AP와 단말 누구든 먼저 보낼 수 있고, 두 방향 모두 같은 계산을 한다. 인증 알고리즘 번호는 3이다.

교환은 Authentication 프레임 네 장이다.

1. **Commit (단말 → AP)**: 그룹 번호, `commit-scalar`, `COMMIT-ELEMENT`
2. **Commit (AP → 단말)**: 같은 구성
3. **Confirm (단말 → AP)**: `send-confirm` 카운터와 `confirm` 값
4. **Confirm (AP → 단말)**

흐름을 수식으로 줄이면 이렇다(타원곡선 그룹 기준).

```text
PWE        = 비밀번호(+SSID 등)에서 유도한 곡선 위의 점
rand, mask = 무작위 비밀값
scalar     = (rand + mask) mod r
ELEMENT    = inverse(mask • PWE)

K          = rand • (peer-scalar • PWE + PEER-ELEMENT)   ← 양쪽이 같은 점에 도달
k          = K의 x좌표
kck | PMK  = KDF(k, "SAE KCK and PMK", (scalar + peer-scalar) mod r)
PMKID      = L((scalar + peer-scalar) mod r, 0, 128)
confirm    = HMAC(kck, send-confirm, scalar, peer-scalar, ELEMENT, PEER-ELEMENT)
```

여기서 보안 성질이 나온다.

- 공중에 나오는 `scalar`와 `ELEMENT`는 `rand`와 `mask`로 가려져 있다. 비밀번호 후보 하나를 넣어 맞는지 검사하려면 `rand`를 알아야 하는데, 그건 공중에 나오지 않는다. 그래서 **캡처로는 오프라인 대입이 성립하지 않는다.**
- 공격자가 비밀번호 후보 하나를 확인하는 방법은 **직접 Commit을 보내고 Confirm이 맞는지 보는 것**뿐이다. 시도 한 번에 후보 하나다(온라인 공격).
- PMK는 매 교환의 무작위 값에서 나온다. 비밀번호가 나중에 새어도 지난 세션의 PMK를 되살릴 수 없다.
- **PMKID도 비밀번호와 무관한 값**(두 scalar의 합)이다. [로밍 5편](/ko/posts/wifi-roaming-5-security/)에서 본 PMKID 공격이 SAE 망에서 통하지 않는 이유가 이것이다.

SAE가 끝나면 그 PMK로 **평소와 같은 4-way handshake**를 한다. SAE는 PSK 망의 "PMK = PBKDF2(비밀번호, SSID)" 한 줄을 대체할 뿐, 그 뒤의 키 계층은 같다.

### 그룹

- **그룹 19(NIST P-256)**는 필수다. 20(P-384), 21(P-521)은 선택이다.
- hostapd `sae_groups=19 20 21`로 허용 그룹을 정한다. 단말이 AP가 허용하지 않는 그룹으로 Commit을 보내면 AP는 상태 코드 **77(UNSUPPORTED_FINITE_CYCLIC_GROUP)**로 거절하고, 단말은 다른 그룹으로 다시 시도한다.
- 이 "거절 → 재시도" 과정은 원래 보호되지 않아서, 공격자가 위조 거절로 **약한 그룹으로 끌어내리는** 공격이 가능했다. H2E에서는 거절당한 그룹 목록(Rejected Groups 요소)을 다음 Commit에 넣어 Confirm 계산에 묶으므로 이 다운그레이드가 드러난다.

### PWE를 만드는 두 방법: hunting-and-pecking과 H2E

비밀번호를 곡선 위의 점(PWE)으로 바꾸는 과정이 SAE에서 가장 까다로운 부분이다.

**hunting-and-pecking(원래 방식)**은 비밀번호·두 MAC 주소·카운터를 해시해 x좌표를 만들고, 그게 곡선 위의 점이 될 때까지 카운터를 올리며 반복한다. 문제는 **몇 번 만에 찾았는지가 비밀번호에 따라 달라진다**는 것이다.

2019년 Vanhoef와 Ronen의 **Dragonblood** 연구는 이 점을 파고들었다.

- **타이밍 사이드채널**(CVE-2019-9494): 반복 횟수에 따른 응답 시간 차이를 원격으로 측정해 비밀번호 후보를 걸러 낸다. 특히 MODP 그룹(22–24)에서 두드러졌다.
- **캐시 사이드채널**(CVE-2019-9495): 같은 기기에서 돌아가는 비특권 코드가 캐시 접근 패턴으로 분기 정보를 얻는다.
- **다운그레이드**: 전환 모드에서 WPA2로 끌어내리기(②편), 그룹 끌어내리기(위).
- **서비스 거부**: Commit 하나를 처리하는 계산이 비싸서, 위조 Commit 폭주로 AP CPU를 묶는다.

대응으로 hunting-and-pecking 구현은 **반복 횟수를 고정**(hostapd는 최소 40회 돌고, 찾은 뒤에도 끝까지 돈다)하고 분기 없는 연산을 쓰도록 고쳐졌다. 그리고 802.11-2020에 근본 해결책이 들어갔다.

**H2E(Hash-to-Element)**는 비밀번호와 SSID(그리고 선택적으로 비밀번호 식별자)로부터 **PT라는 점을 결정적으로, 반복 없이** 만든다. MAC 주소가 들어가지 않으므로 PT는 미리 계산해 둘 수 있고, 연결마다 PT와 두 MAC 주소로 PWE를 만든다. 반복 루프가 없으니 비밀번호에 따른 시간 차이가 없다.

H2E 사용은 이렇게 알린다.

- AP는 RSNXE(RSN Extension 요소)에 **SAE H2E 지원 비트**를 세운다.
- H2E만 받는 AP는 Supported Rates에 **BSS membership selector 123(SAE H2E only)**을 넣는다. 이걸 모르는 단말은 "지원 안 하는 기본 속도"로 보고 접속하지 않는다.
- H2E로 하는 Commit은 상태 코드 **126(SAE_HASH_TO_ELEMENT)**을 단다. 상태 코드 0이면 hunting-and-pecking이다.

```ini
# hostapd
wpa_key_mgmt=SAE
ieee80211w=2
sae_pwe=2        # 0: hunting-and-pecking만, 1: H2E만, 2: 둘 다
sae_groups=19
```

**6 GHz는 H2E만 허용된다.** `sae_pwe=1`이 아니면 6 GHz에서 SAE가 성립하지 않는다. 2.4/5 GHz는 오래된 WPA3 단말을 위해 `2`를 쓰는 게 일반적이다.

### Anti-clogging: Commit 폭주 막기

SAE Commit 처리는 타원곡선 연산이라 비싸다. 공격자가 MAC 주소를 바꿔 가며 Commit을 쏟아부으면 AP가 계산에 묶인다. 그래서 **anti-clogging token**이 있다.

- 진행 중인 SAE 세션이 임계값(hostapd `sae_anti_clogging_threshold`, 기본 5)을 넘으면, AP는 새 Commit에 계산 없이 상태 코드 **76(ANTI_CLOGGING_TOKEN_REQUIRED)**과 토큰을 돌려준다.
- 토큰은 단말 MAC 주소에 묶인 값이다. 단말은 토큰을 넣어 Commit을 다시 보내고, AP는 그때서야 계산한다.
- **그 MAC 주소로 실제로 응답을 받을 수 있는** 공격자만 계산을 유발할 수 있으므로, 무작위 위조 주소 폭주는 걸러진다. 실제 수신이 가능한 공격자의 폭주까지 막지는 못한다.

AP 쪽에서는 SAE 처리를 별도 큐로 빼고 초당 처리량을 제한하는 구현이 흔하다. 저사양 AP에서 MLO나 다중 SSID까지 겹치면 SAE 폭주가 실제 장애로 이어질 수 있으니 부하 시험 항목에 넣는다.

### 비밀번호 식별자: 사람마다 다른 비밀번호

SAE는 **Password Identifier**를 지원한다. 한 SSID에 비밀번호 여러 개를 두고, 단말이 Commit에 식별자를 실어 "이 비밀번호를 쓰겠다"고 알린다.

```ini
sae_password=family-pass-long-random|id=family
sae_password=guest-pass-long-random|id=guest|vlanid=20
```

PSK 망의 "개인별 PSK(PPSK)"와 비슷한 효과를 표준 방식으로 낸다. 다만 단말 쪽 지원이 OS마다 고르지 않고, 식별자가 평문으로 나가므로 식별자 자체에 개인정보를 넣지 않는다.

### 점검 체크리스트

- [ ] SAE 망은 `ieee80211w=2`(PMF 필수)인가
- [ ] `sae_pwe`가 2.4/5 GHz는 2(또는 1), 6 GHz는 1인가
- [ ] `sae_groups`에 19가 있고, 불필요한 MODP 그룹은 빠졌는가
- [ ] AP 펌웨어가 Dragonblood 이후(반복 횟수 고정, 분기 없는 연산) 버전인가
- [ ] Commit 폭주 시험에서 anti-clogging이 동작하고 AP가 정상 단말 연결을 계속 받는가
- [ ] 비밀번호가 여전히 길고 무작위인가(온라인 대입과 내부자는 SAE가 막지 못한다)

## 마치며

SAE는 "비밀번호를 아는지"를 **비밀번호에서 나온 값을 하나도 공중에 내놓지 않고** 서로 증명하는 방법이다. 그래서 캡처는 무의미해지고, 공격자는 AP 앞에서 한 번에 하나씩 시도해야 한다. 구현의 약점(Dragonblood)은 H2E와 상수 시간 구현으로 정리됐다.

남은 틈은 SAE 자체가 아니라 그 **주변**에 있다. WPA2와 WPA3를 함께 받는 전환 모드, 그리고 비밀번호를 아는 사람이 진짜 AP 행세를 하는 문제다. 다음 편은 그 두 가지, 전환 모드의 다운그레이드와 이를 막는 Transition Disable, SAE-PK를 다룬다.

> **직접 1분 점검 — Airlens.** 이 글에서 다룬 Wi-Fi 설정이 지금 쓰는 네트워크와 주변 AP, 내 단말(인증서·DNS)에 어떻게 돼 있는지 한 장에 모아 확인할 수 있다. 무엇을 왜 보는지는 [Airlens 보고서의 보안 점검](/ko/posts/airlens-security-report/)에 정리해 두었다.
>
> 📱 [Google Play에서 Airlens 받기](https://play.google.com/store/apps/details?id=app.airlens) — 점검은 **무료**, 결과를 **PDF로 남겨 건네려면 Pro**(₩4,900, 한 번 결제).

### 참고자료

- IEEE 802.11-2020 (SAE, H2E, Rejected Groups, 상태 코드 76·77·126, RSNXE, BSS membership selector)
- RFC 7664, Dragonfly Key Exchange
- Mathy Vanhoef, Eyal Ronen, "Dragonblood: Analyzing the Dragonfly Handshake of WPA3 and EAP-pwd" (IEEE S&P 2020)
- Wi-Fi Alliance, WPA3 Specification
- hostapd.conf 예제 파일 (`sae_pwe`, `sae_groups`, `sae_anti_clogging_threshold`, `sae_password`)
