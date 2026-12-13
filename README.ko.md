# OffsetWeave · 오프셋위브 v0.1.5 Beta

[English](README.md) · [빠른 시작](QUICK_START.md#한국어) · [릴리스 노트](RELEASE_NOTES.md#한국어)

**바이너리 파일에서 바뀐 바이트를 찾고 정확한 위치로 이동하세요.** 오프셋위브는 저장된 펌웨어 덤프, 장비 로그, 텔레메트리 프레임을 분석하는 오프라인 Windows 도구입니다.

[![Windows x64 무료 다운로드](assets/download-ko.svg)](https://github.com/jihoon993/OffsetWeave/releases/tag/v0.1.5-beta)

Windows 11 24H2 이상, x64 · .NET과 WPF가 포함된 ZIP · 한국어·영어 UI

> **미서명 베타입니다.** Windows가 게시자를 확인할 수 없다는 경고를 표시하거나 실행을 차단할 수 있습니다. 이 경우 실행을 중단하고 [지원](SUPPORT.md#한국어)으로 문의해 주세요.

![가상 Bench Relay 캡처 두 개를 나란히 열고 달라진 바이트를 강조한 오프셋위브 화면](screenshots/ko-KR/binary-compare.png)

## 이런 작업에 쓸 수 있습니다

| 작업 영역 | 활용 사례 |
| --- | --- |
| **바이너리 비교** | 장비에서 읽어낸 펌웨어를 기준 덤프와 대조합니다. HEX와 ASCII를 나란히 보고, XOR로 바뀐 비트를 확인하고, 차이를 CSV로 저장합니다. |
| **오프셋 계산기** | HEX·10진 오프셋을 변환하고, 필드의 바이트 범위를 계산해 뷰어에서 해당 위치로 이동합니다. |
| **프레임 검사** | 저장된 장비 프레임의 필드 값을 레이아웃, 바이트 순서, 스케일, 허용 오차에 따라 확인합니다. |
| **배치 분석** | 정상·이상 캡처 그룹의 바이트와 비트 분포를 비교하고, 특정 차이가 나온 원본 프레임을 찾습니다. |

[오프셋 계산기](screenshots/ko-KR/offset-calculator.png) · [프레임 검사](screenshots/ko-KR/frame-inspector.png) · [배치 분석](screenshots/ko-KR/batch-analysis.png)

## Bench Relay 샘플로 확인하기

Releases에서 Windows x64 ZIP을 받아 SHA-256을 확인합니다. ZIP 전체를 풀고 `FrameTrace.App.exe`를 엽니다. **바이너리 비교**에서 `samples/bench-normal.bin`과 `samples/bench-fault.bin`을 비교하면 **변경 바이트 8개**가 표시됩니다. 첫 차이는 `0x03`이고 XOR는 `0x20`입니다. [가상 샘플](samples/README.md) · [빠른 시작](QUICK_START.md#한국어)

## 기술적 제한 사항

- 바이너리 비교는 파일의 같은 숫자 오프셋을 대조합니다. 삽입·삭제에 맞춘 자동 정렬은 지원하지 않습니다.
- 프레임 검사와 배치 분석은 사용자가 지정한 레이아웃과 고정 길이 프레임을 사용합니다.
- 배치 결과는 입력한 표본의 차이를 보여줍니다. 장애 원인을 판정하지 않습니다.

[이용 조건](TERMS.md#한국어)에 따라 개인 용도와 기업 내부 업무에 무료로 사용할 수 있습니다. [개인정보 처리방침](PRIVACY.md#한국어) · [지원](SUPPORT.md#한국어)

게시자 **slowdrive** · [chlwlgns0330@gmail.com](mailto:chlwlgns0330@gmail.com) · Copyright © 2026 slowdrive
