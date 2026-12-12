# Quick Start · 빠른 시작

[English](#english) · [한국어](#한국어)

## English

The Windows app is not available for download from this repository. Preview the v0.1.5 Beta workflow with the [fictional samples](samples/README.md) and the [four captured work areas](README.md). The steps below show what to expect in the app.

1. Open `samples/bench-normal.bin` on the left and `samples/bench-fault.bin` on the right in **Binary Compare**. Select **Compare files**. Expect eight changed bytes. The first is at `0x03`, where XOR is `0x20`.
2. In **Offset Calculator**, enter file start 0, frame length 16, frame number 2, field offset 3, and field length 1. The result is 35 (`0x23`). **Show in HEX viewer** selects that byte.
3. In **Frame Inspector**, use frame 0 on each side and a frame length of 16. Inspect a one-byte `UInt8` field at offset 3. The decoded values are 16 and 48.
4. In **Batch Analysis**, use the same layout name, start 0, and frame length 16 for both files. Add the files to separate normal and abnormal groups. Expect eight frames per group and a 100% distribution gap at frame offset 3. Use the source trace to locate the selected frame in the viewer.

## 한국어

이 저장소에서는 Windows 앱을 다운로드할 수 없습니다. [가상 샘플](samples/README.md)과 [네 가지 작업 화면](README.ko.md)으로 v0.1.5 Beta의 작업 흐름과 예상 결과를 미리 볼 수 있습니다.

1. **바이너리 비교**에서 왼쪽에 `samples/bench-normal.bin`, 오른쪽에 `samples/bench-fault.bin`을 엽니다. 변경 바이트는 8개입니다. 첫 차이는 `0x03`이고 XOR는 `0x20`입니다.
2. **오프셋 계산기**에 파일 시작 0, 프레임 길이 16, 프레임 번호 2, 필드 오프셋 3, 필드 길이 1을 입력하면 결과는 35(`0x23`)입니다. 계산한 위치를 HEX 뷰어에서 선택할 수 있습니다.
3. **프레임 검사**에서 프레임 길이 16, 양쪽 프레임 번호 0을 선택합니다. 오프셋 3의 1바이트 `UInt8` 필드 값은 16과 48입니다.
4. **배치 분석**에서 두 파일에 같은 레이아웃 이름, 시작 0, 프레임 길이 16을 지정하고 정상·이상 그룹에 각각 추가합니다. 그룹당 8프레임이고 프레임 오프셋 3의 분포 격차는 100%입니다. 원본 추적에서 선택한 프레임의 바이트를 확인할 수 있습니다.
