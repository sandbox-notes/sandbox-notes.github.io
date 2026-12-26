---
title: "Wi-Fi 성능 측정 깊이 보기 ④ — 캡처로 성능 진단: MCS, 재시도, 집적을 프레임에서 읽기"
date: 2026-12-20T15:10:00+09:00
draft: false
series: ["Wi-Fi 성능 측정 깊이 보기"]
tags: ["Wi-Fi", "성능", "Wireshark", "radiotap", "A-MPDU", "Block Ack", "재시도", "체크리스트"]
description: "암호화된 와이파이도 성능 진단에는 복호화가 필요 없다. radiotap 헤더의 신호·MCS·폭, 재시도 비트, A-MPDU 집적과 Block Ack, Wireshark의 공중 시간 추정으로 '왜 느린가'를 프레임 단위로 보는 법. 증상별 진단표와 연재 종합 점검표."
---

> "Wi-Fi 성능 측정 깊이 보기" 마지막 글이다. [①편](/ko/posts/wifi-perf-1-numbers/) 숫자 읽기, [②편](/ko/posts/wifi-perf-2-iperf/) 처리량, [③편](/ko/posts/wifi-perf-3-latency-airtime/) 지연과 공중 시간에 이어, 이번에는 **캡처로 원인을 확인하는 법**이다.

## 기본: 캡처는 "무슨 일이 있었는지"를 보여 준다

측정 숫자는 결과만 알려 준다. "다운로드가 300 Mbps밖에 안 나온다"는 건 알지만, 그게 **신호가 약해서인지, 계속 실패해서 다시 보내서인지, 이웃이 공중을 쓰고 있어서인지**는 모른다. 와이파이를 공중에서 직접 캡처하면 프레임 하나하나에 **어떤 속도로 보냈는지, 다시 보낸 건지, 얼마나 묶어 보냈는지**가 찍혀 있다.

### 내용은 몰라도 된다

와이파이 데이터는 암호화돼 있지만, 성능 진단에는 내용이 필요 없다. 속도·신호·재전송 표시는 암호화되지 않은 부분(무선 헤더)에 있다. 그래서 비밀번호 없이도 성능 분석은 할 수 있다. 물론 **내 망, 내 기기**에서만 한다.

### 무엇이 필요한가

- **모니터 모드**를 지원하는 무선 어댑터(리눅스 노트북이나 USB 어댑터). 측정하려는 단말과 같은 폭·스트림 수를 받을 수 있어야 정확하다.
- Wireshark.
- 캡처하는 동안 ②편 방식으로 iperf3를 돌려, 결과 숫자와 프레임을 맞춰 본다.

![캡처로 보는 성능: radiotap의 MCS·신호, 재시도 비트, A-MPDU와 Block Ack](/images/perf-capture.svg)

## 전문가 노트

### 캡처 준비

```bash
iw dev wlan0 set type monitor
ip link set wlan0 up
iw dev wlan0 set freq 5180 80 5210      # ch 36 주 채널, 80 MHz
tcpdump -i wlan0 -w perf.pcapng
```

- 관리·제어 프레임은 주 20 MHz로 나가지만, 데이터 프레임을 보려면 **폭과 중심**이 맞아야 한다(6 GHz는 [6GHz ④편](/ko/posts/wifi6g-4-debug/)의 국가·no-IR 주의).
- 캡처 어댑터의 공간 스트림 수가 단말보다 적으면 **2스트림 프레임을 못 받는** 경우가 많다. 캡처에 데이터가 비면 이것부터 의심한다.
- **OFDMA·MU-MIMO 프레임**은 일반 어댑터로 해석이 제한된다. 이 경우 단말 쪽 통계(`station dump`)와 함께 본다.
- 캡처 어댑터는 **측정 대상 단말 가까이** 둔다. 캡처 어댑터가 놓친 프레임을 "재전송"으로 오해하지 않도록, 상향과 하향을 모두 잘 듣는 위치가 좋다.

### radiotap: 프레임마다 붙는 수신 정보

모니터 모드 캡처의 각 프레임 앞에는 **radiotap 헤더**가 붙는다. Wireshark는 이를 정규화해 `wlan_radio` 아래에 보여 준다.

| 보는 것 | Wireshark 필드 예 | 의미 |
|---|---|---|
| 신호 세기 | `wlan_radio.signal_dbm` | 캡처 어댑터가 받은 세기(단말이 받은 세기와 다름) |
| 데이터 속도 | `wlan_radio.data_rate` | 이 프레임의 PHY 속도(Mbps) |
| MCS·NSS·폭 | `wlan_radio.11ax.*`, `wlan_radio.11ac.*` 계열 | ①편 공식의 재료 |
| 공중 시간 추정 | `wlan_radio.duration` | 프리앰블 포함 이 프레임이 공중을 쓴 시간(µs) |
| A-MPDU | `radiotap.ampdu.reference` | 같은 값이면 한 묶음 |

필드 이름은 Wireshark 버전마다 조금씩 다르다. 패킷 상세에서 해당 항목을 오른쪽 클릭해 **열로 적용(Apply as Column)**하면 표처럼 보기 편하다.

### 재시도

802.11 헤더의 Frame Control에 **Retry 비트**가 있다. 다시 보낸 프레임에 선다.

```text
wlan.fc.retry == 1                                   # 재전송 프레임
wlan.fc.type == 2 && wlan.ta == <AP MAC>             # AP가 보낸 데이터
wlan.fc.type == 2 && wlan.ta == <AP MAC> && wlan.fc.retry == 1
```

**Statistics → I/O Graphs**에 두 줄을 그린다: 전체 데이터 프레임, 재전송 프레임. 처리량이 떨어진 구간에 재전송이 같이 튀면 링크 품질 문제이고, 재전송은 그대로인데 프레임 수 자체가 줄면 **송신 기회를 못 얻는 것**(공중 혼잡, 경쟁)이다.

재전송이 몇 %면 나쁜가에 고정 기준은 없다. 속도 적응은 일부러 높은 MCS를 시도하므로 어느 정도의 재전송은 정상이다. **같은 지점의 좋은 시간대와 나쁜 시간대를 비교**하는 게 의미 있다.

### 집적과 Block Ack

①편의 효율 핵심인 **A-MPDU 집적**은 캡처에서 이렇게 보인다.

- 같은 `radiotap.ampdu.reference` 값을 가진 프레임들이 한 묶음이다. 묶음 크기(프레임 수)를 보면 집적이 잘 되는지 안다.
- 묶음 뒤에 수신 측이 **Block Ack**(`wlan.fc.type_subtype == 0x0019`)를 보낸다. Block Ack의 비트맵은 묶음 중 어떤 프레임을 받았는지 표시한다. 비트맵에 구멍이 많으면 묶음 안에서 일부가 깨지고 있다는 뜻이다.
- **Block Ack Request**(`0x0018`)가 자주 보이면 Block Ack를 제대로 못 받아 송신 측이 다시 묻는 상황이다.

집적이 작게만 나오는 원인은 보통 셋이다. **보낼 데이터가 적다**(작은 패킷 트래픽, TCP 창이 작음), **협상된 최대 집적 크기가 작다**(Association과 ADDBA 교환에서 확인), **속도 적응이 실패를 줄이려고 묶음을 줄였다**.

```text
wlan.fc.type_subtype == 0x000d && wlan.fixed.category_code == 3   # ADDBA 요청·응답(Block Ack 협상)
```

### 공중 시간으로 보기

Wireshark의 `wlan_radio.duration`을 송신자별로 합치면 **누가 공중을 얼마나 썼는지**를 추정할 수 있다. Statistics → Conversations(WLAN)나, `tshark`로 직접 합산한다.

```bash
tshark -r perf.pcapng -Y "wlan_radio.duration" \
  -T fields -e wlan.ta -e wlan_radio.duration \
  | awk '{a[$1]+=$2} END {for (k in a) printf "%s %.1f ms\n", k, a[k]/1000}' | sort -k2 -nr | head
```

결과 상위에 내 AP·단말이 아닌 **이웃 BSS**가 많으면 채널 혼잡이 원인이다(③편의 survey dump와 같은 결론을 프레임 단위로 확인). 내 단말 중 **낮은 속도로 공중을 많이 쓰는 단말**이 있으면 ③편의 성능 이상 현상이다.

### 증상별 진단표

| 증상 | 캡처에서 볼 것 | 흔한 원인 | 조치 |
|---|---|---|---|
| 처리량이 링크 속도보다 한참 낮다 | A-MPDU 묶음 크기, Block Ack 비트맵 | 집적이 작음, 묶음 내 손실 | TCP 병렬·창 확인, 간섭 확인 |
| 처리량이 시간대별로 출렁인다 | 재전송 비율, 이웃 BSS 공중 시간 | 이웃 혼잡, 간섭 | 채널 변경, 폭 조정 |
| 신호는 좋은데 MCS가 낮다 | 데이터 속도 분포, 재전송 | 간섭, 숨은 노드, 노이즈 상승 | 채널 변경, AP 위치 |
| 업로드만 느리다 | 단말 송신 프레임의 속도·재전송 | 단말 송신 전력·안테나 약함 | 상향 기준 AP 배치(6 GHz는 [③편](/ko/posts/wifi6g-3-power-afc/)) |
| 지연이 튄다 | 프레임 사이 간격, 비콘의 TIM, 절전 비트 | 단말 절전, 대기열 | 절전 분리 측정, SQM·AQM |
| 한 단말 때문에 다 느리다 | 송신자별 공중 시간, 그 단말의 속도 | 먼 단말의 낮은 MCS | airtime fairness, 셀 축소 |
| 캡처에 데이터 프레임이 없다 | radiotap 폭·NSS, 채널 설정 | 캡처 어댑터 능력 부족 | 같은 능력의 어댑터, 폭·중심 확인 |

### 직접 재 볼 것

- **거리별 MCS 분포**: 벽 0·1·2개 지점에서 같은 iperf3 부하를 걸고, 데이터 프레임의 MCS 히스토그램과 재전송 비율을 비교
- **채널 폭별 효율**: 20/80/160 MHz에서 처리량 ÷ 링크 속도 비율
- **부하 중 지연**: SQM 끄고/켜고, 절전 끄고/켜고의 95백분위 지연
- **집적 크기**: 대용량 TCP와 화상회의 트래픽의 A-MPDU 묶음 크기 차이

### 연재 종합 점검표

**숫자(①)**
- [ ] 링크 속도를 폭 × MCS × 스트림 수로 나눠 읽는가
- [ ] 같은 기기로 RSSI를, 가능하면 SNR을 비교하는가
- [ ] 송신·수신 링크 속도를 따로 보는가

**처리량(②)**
- [ ] iperf3 서버가 유선 쪽이고 유선 기준선을 먼저 쟀는가
- [ ] 방향별, 단일·병렬 스트림별로 30초 이상 3회 쟀는가
- [ ] 조건(BSSID·채널·RSSI·MCS)을 결과와 함께 기록했는가

**지연·공중 시간(③)**
- [ ] 부하 중 지연을 쟀는가, 회선 쪽과 무선 쪽을 나눴는가
- [ ] 채널 사용률과 이웃 비중을 확인했는가
- [ ] 절전·WMM 영향을 분리했는가

**캡처(④)**
- [ ] 캡처 어댑터가 단말과 같은 폭·스트림 수를 받는가
- [ ] 재전송, 집적, 송신자별 공중 시간을 봤는가
- [ ] 결론을 단말 통계(`station dump`)와 교차 확인했는가

## 마치며

성능 진단은 숫자를 쪼개는 일이다. 처리량은 링크 속도 × 효율, 링크 속도는 폭 × MCS × 스트림, 효율은 집적·재전송·경쟁으로 나뉜다. 캡처는 그 각각을 **프레임 단위로 확인**하게 해 준다. 내용을 복호화할 필요도 없다.

네 편을 한 줄씩 정리하면 이렇다.

1. [숫자 읽기](/ko/posts/wifi-perf-1-numbers/): 링크 속도는 공식으로 계산되는 천장이고, SNR이 정한다.
2. [처리량 재기](/ko/posts/wifi-perf-2-iperf/): 유선 쪽 서버, 방향별, 여러 번, 조건 기록.
3. [지연과 공중 시간](/ko/posts/wifi-perf-3-latency-airtime/): 부하 중 지연을 재고, 줄이 어디서 길어지는지 찾는다.
4. 캡처로 진단(이 글): MCS·재전송·집적·공중 시간을 프레임에서 읽는다.

> **직접 1분 점검 — Airlens.** 이 글에서 다룬 Wi-Fi 설정이 지금 쓰는 네트워크와 주변 AP, 내 단말(인증서·DNS)에 어떻게 돼 있는지 한 장에 모아 확인할 수 있다. 무엇을 왜 보는지는 [Airlens 보고서의 보안 점검](/ko/posts/airlens-security-report/)에 정리해 두었다.
>
> 📱 [Google Play에서 Airlens 받기](https://play.google.com/store/apps/details?id=app.airlens) — 점검은 **무료**, 결과를 **PDF로 남겨 건네려면 Pro**(₩4,900, 한 번 결제).

### 참고자료

- radiotap 헤더 정의(radiotap.org)
- Wireshark 문서: IEEE 802.11 디스플레이 필터 참조, I/O Graphs, WLAN 통계
- IEEE 802.11-2020 (A-MPDU, Block Ack, ADDBA)
- Linux `iw`·`tcpdump`·`tshark` 문서
