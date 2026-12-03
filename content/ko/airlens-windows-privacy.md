---
title: "Airlens for Windows 개인정보처리방침"
date: 2026-12-03
description: "Airlens Windows 앱이 무엇을 읽고, 무엇을 보관하며, 요청할 때만 실행하는 네트워크 측정이 무엇인지."
---

**시행일:** 2026년 12월 4일
**발행:** Sandbox Notes
**연락처:** sandbox.notes.lab@gmail.com

이 방침은 **Airlens for Windows**(Microsoft Store)에 적용됩니다. 안드로이드 앱은
별도 방침을 따릅니다: [Airlens 개인정보처리방침](/ko/airlens-privacy/).

## 요약

Airlens for Windows에는 서버도, 계정도 없습니다. 분석, 원격 측정, 오류 보고,
광고 코드도 들어 있지 않습니다. 측정한 내용은 개발자에게 전송되지 않습니다. 앱이
만드는 네트워크 트래픽은 사용자가 직접 시작하는 속도 측정뿐이며, 아래에 설명합니다.

## Airlens가 하지 않는 일

- 계정, 로그인, 사용자 식별자 없음
- 분석, 원격 측정, 오류 보고, 광고 SDK 없음
- 개발자에게 데이터를 전송하지 않음
- 백그라운드 동작 없음: 스캔은 앱 창이 열려 있는 동안에만 실행됩니다
- **위치를 요청하지 않습니다.** Airlens는 GPS나 Windows 위치 서비스를 읽지 않으며,
  위치를 추정하거나 저장하거나 전송하지 않습니다.

## Windows가 위치 권한을 묻는 이유

Windows는 주변 Wi-Fi AP 목록(BSSID)을 위치 정보로 취급합니다. 그래서 위치 권한이
있는 앱에만 Wi-Fi 스캔 결과를 돌려줍니다. Airlens가 `location` 권한을 선언하는
이유는 이것뿐입니다. Native Wifi API로 스캔 목록을 읽기 위해 Windows가 요구하는
조건이며, Airlens는 Windows에 위치를 요청하지 않습니다.

## 권한과 용도

| 권한 | 용도 |
|---|---|
| `location` | Windows가 Wi-Fi 스캔 결과를 돌려주기 위한 조건입니다. 위치는 요청하거나 저장하지 않습니다. |
| `runFullTrust` | Windows Native Wifi API를 쓰는 일반 데스크톱 앱이기 때문입니다. |
| `internetClient` | 인터넷 속도 측정에만 사용합니다(아래 참고). |
| `privateNetworkClientServer` | 사용자가 입력한 로컬 네트워크 주소로 하는 Wi-Fi 링크 측정(iperf3)에 사용합니다. |

## 두 가지 네트워크 측정

둘 다 **Start**를 눌렀을 때만 실행됩니다.

- **인터넷 속도 측정**은 `speed.cloudflare.com`에 연결해 약 16초 동안 임의의 시험
  데이터를 내려받고 올리며 걸린 시간을 잽니다. 모든 HTTPS 연결과 마찬가지로
  Cloudflare는 사용자의 IP 주소를 보게 되며, Airlens가 그 외에 보내는 것은
  없습니다. Cloudflare가 연결 정보를 다루는 방식은 Cloudflare의 개인정보처리방침을
  따릅니다.
- **Wi-Fi 링크 측정(iperf3)**은 사용자가 입력한 서버 주소(보통 사용자의 AP)에만
  연결해 임의의 시험 데이터를 주고받습니다.

결과는 화면에만 표시되며, 저장하거나 어디로도 보내지 않습니다.

## PC에 저장하는 데이터

실행 중인 동안의 기록 외에는 없습니다. 스캔 결과와 측정 결과는 메모리에만 있고
앱을 닫으면 사라집니다.

## 아동

Airlens는 네트워크 진단 도구이며 아동을 대상으로 하지 않습니다.

## 변경

이 방침이 바뀌면 같은 주소에 새 시행일과 함께 게시합니다.
