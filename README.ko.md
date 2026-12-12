# OffsetWeave · 오프셋위브 v0.1.5 Beta

[English](README.md) · [빠른 시작](QUICK_START.md#한국어) · [릴리스 노트](RELEASE_NOTES.md) · [이용 조건](TERMS.md#한국어) · [개인정보](PRIVACY.md#한국어) · [지원](SUPPORT.md#한국어)

게시자 **slowdrive** · [chlwlgns0330@gmail.com](mailto:chlwlgns0330@gmail.com) · Copyright © 2026 slowdrive

**공개 소개 자료입니다.** 이 저장소에는 제품 가이드, 화면 캡처, 가상 샘플이 있습니다. Windows 앱은 아직 다운로드할 수 없습니다.

오프셋위브는 장비나 임베디드 시스템의 바이너리 캡처를 PC에서 분석하는 Windows 도구입니다. 같은 오프셋에서 달라진 바이트와 비트를 찾고, 고정 길이 프레임의 필드 위치를 계산하고, 두 캡처 그룹의 차이를 비교합니다.

![Bench Relay 샘플을 연 오프셋위브 바이너리 비교 화면](screenshots/ko-KR/binary-compare.png)

| 작업 영역 | 할 수 있는 일 |
| --- | --- |
| 바이너리 비교 | HEX와 ASCII를 나란히 보고, 변경 위치와 XOR 비트를 확인하고, CSV를 저장합니다. |
| 오프셋 계산기 | HEX·10진 오프셋을 변환하고, 필드의 파일 내 위치를 계산해 뷰어에서 선택합니다. |
| 프레임 검사 | 지정한 필드 레이아웃, 바이트 순서, 스케일과 허용 오차로 고정 길이 프레임을 해석합니다. |
| 배치 분석 | 두 그룹의 바이트·비트 분포를 비교하고 결과의 원본 프레임을 찾습니다. |

[오프셋 계산기](screenshots/ko-KR/offset-calculator.png) · [프레임 검사](screenshots/ko-KR/frame-inspector.png) · [배치 분석](screenshots/ko-KR/batch-analysis.png)

## 샘플로 확인하기

[samples](samples/README.md)의 가상 바이너리 두 개를 비교하면 변경 바이트 8개를 볼 수 있습니다. 첫 차이는 `0x03`이고 XOR는 `0x20`입니다.

## Windows 베타

OffsetWeave v0.1.5 Beta는 Windows 11 x64용입니다. 게시자가 제공한 사본은 [무료 이용 조건](TERMS.md#한국어)에 따라 개인 용도와 기업 내부 업무에 사용할 수 있습니다.

비교는 파일 내의 같은 숫자 오프셋을 기준으로 합니다. 삽입·삭제에 맞춘 자동 정렬은 지원하지 않습니다. 배치 결과는 입력한 표본의 차이를 나타내며 원인을 진단하지 않습니다.
