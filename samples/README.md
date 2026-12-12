# Bench Relay Recorder V1 · 가상 샘플

[bench-normal.bin](bench-normal.bin) and [bench-fault.bin](bench-fault.bin) are fictional captures with eight 16-byte frames each. Bit 5 of the status byte at frame offset 3 changes from 0 to 1 in all eight fault frames.

두 파일은 16바이트 프레임을 8개씩 담은 가상 캡처입니다. 이상 그룹에서는 프레임 오프셋 3에 있는 상태 바이트의 비트 5가 8번 모두 0에서 1로 바뀝니다.

| Frame offset | Size | Field | Format / example |
| ---: | ---: | --- | --- |
| 0 | 2 | Header | Raw HEX `D36A` |
| 2 | 1 | Layout version | UInt8 `1` |
| 3 | 1 | Status | UInt8 `0x10` → `0x30` |
| 4 | 4 | Sequence | UInt32 big-endian, 100–107 |
| 8 | 2 | Reading | Int16 little-endian, 245–247 repeating, scale 0.1 V |
| 10 | 4 | Gain | Float32 big-endian, 1.25 |
| 14 | 2 | Result | ASCII `OK` |

Each file is 128 bytes. Expected absolute offsets (decimal) are **3, 19, 35, 51, 67, 83, 99, 115**, with XOR `0x20` in every case. The first-ranked batch field is offset 3 with a 100% group gap. Sequence offset 7 varies within both groups and has a 0% gap.
