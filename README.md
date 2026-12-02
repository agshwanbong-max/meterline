# Meterline

macOS 메뉴 막대에서 네트워크 속도와 CPU·메모리 사용량을 실시간으로 보여 주는 앱입니다.
A macOS menu-bar app that shows network speed, CPU, and memory usage in real time.

**[최신 버전 내려받기 / Download the latest release](https://github.com/agshwanbong-max/meterline/releases/latest)**

## 기능
- 메뉴 막대에 다운로드·업로드 속도(색 화살표), CPU, 메모리 표시 — 각각 켜고 끄고 순서 변경
- 클릭하면 실시간 차트, 연결 정보(Wi-Fi·이더넷), 핑, CPU 코어별 사용률, 메모리, 앱별 CPU·메모리 목록
- 속도 단위 선택(B/s·bit/s, 자동·고정, KB·KiB), 갱신 주기·인터페이스 선택
- 오늘·세션 누적 사용량, 일/주/월 사용량 기록(이 Mac에만 저장)
- 연결 끊김·속도·일일 사용량 알림, 로그인 시 자동 실행
- 기본 설정에서는 인터넷으로 아무것도 보내지 않습니다

## 요구 사항
- macOS 14 Sonoma 이상
- Apple Silicon, Intel 모두 지원(유니버설)

## 설치
1. [Releases](https://github.com/agshwanbong-max/meterline/releases)에서 `Meterline-<버전>.dmg`를 내려받습니다.
2. DMG를 열고 `Meterline.app`을 `Applications` 폴더로 끌어다 놓습니다.
3. `Applications`에서 Meterline을 실행합니다. 메뉴 막대에 속도가 나타납니다.

Apple의 공증(notarization)을 받은 앱이라 Gatekeeper 경고 없이 열립니다.

### 체크섬 확인(선택)
```
shasum -a 256 ~/Downloads/Meterline-1.0.0.dmg
```
릴리스에 함께 올린 `.sha256` 값과 같아야 합니다.

## 업데이트·제거
- 업데이트: 새 DMG의 `Meterline.app`으로 `Applications`의 앱을 덮어씁니다. 기록과 설정은 유지됩니다.
- 제거: 앱을 휴지통으로 옮깁니다. 기록까지 지우려면 앱의 설정 > 개인정보에서 "기록 모두 삭제"를 먼저 실행하세요.

## 개인정보
Meterline은 계정, 분석, 광고 추적을 쓰지 않습니다. 사용자가 켠 경우에만 인터넷 핑(1.1.1.1)과 공인 IP 조회(ipify)를 합니다. 자세한 내용은 [PRIVACY.md](PRIVACY.md)를 보세요.

## 문의
버그 신고와 문의는 [Issues](https://github.com/agshwanbong-max/meterline/issues)에 남겨 주세요. 이 저장소에는 배포 파일과 문서만 있고 소스 코드는 공개하지 않습니다.

## 라이선스
무료로 사용할 수 있습니다(개인·업무). 수정·재배포는 허용되지 않습니다. [LICENSE](LICENSE)를 보세요.

---

## English

- **Requirements:** macOS 14 Sonoma or later, Apple Silicon or Intel.
- **Install:** Download `Meterline-<version>.dmg` from [Releases](https://github.com/agshwanbong-max/meterline/releases), open it, and drag `Meterline.app` to `Applications`. The app is notarized by Apple.
- **Privacy:** No accounts, analytics, or ad tracking. Internet ping (1.1.1.1) and public IP lookup (ipify) run only if you turn them on. See [PRIVACY.md](PRIVACY.md).
- **Support:** Please open an [issue](https://github.com/agshwanbong-max/meterline/issues). Source code is not published in this repository.
- **License:** Free for personal and business use; modification and redistribution are not permitted. See [LICENSE](LICENSE).

Copyright © 2026 HwanBong Baek. All rights reserved.
