# OffsetWeave · v0.1.5 Beta

[한국어](README.ko.md) · [Quick Start](QUICK_START.md#english) · [Release Notes](RELEASE_NOTES.md) · [Terms](TERMS.md#english) · [Privacy](PRIVACY.md#english) · [Support](SUPPORT.md#english)

Published by **slowdrive** · [chlwlgns0330@gmail.com](mailto:chlwlgns0330@gmail.com) · Copyright © 2026 slowdrive

**Public preview.** This repository contains the product guide, screenshots, and fictional samples. The Windows app can available for download this link https://github.com/jihoon993/OffsetWeave/releases.

OffsetWeave is an offline Windows desktop tool for comparing binary captures from equipment and embedded systems. Find changed bytes and bits at the same offset, calculate field locations in fixed-length frames, and compare patterns across groups of captures.

![OffsetWeave Binary Compare with the Bench Relay samples](screenshots/en-US/binary-compare.png)

| Work area | What you can do |
| --- | --- |
| Binary Compare | View HEX and ASCII side by side, jump between differences, inspect XOR bits, and export CSV. |
| Offset Calculator | Convert HEX and decimal offsets, calculate a field's file position, and select it in the viewer. |
| Frame Inspector | Decode fixed-length frames using your field layout, byte order, scaling, and tolerances. |
| Batch Analysis | Compare byte and bit distributions in two groups and trace results to the original frames. |

[Offset Calculator](screenshots/en-US/offset-calculator.png) · [Frame Inspector](screenshots/en-US/frame-inspector.png) · [Batch Analysis](screenshots/en-US/batch-analysis.png)

## Try the sample

Use the two fictional files in [samples](samples/README.md). The pair has eight changed bytes. The first difference is at `0x03` with XOR `0x20`.

## Windows beta

OffsetWeave v0.1.5 Beta targets Windows 11 x64. The [free-use terms](TERMS.md#english) allow personal and internal business use of a copy made available by the publisher.

OffsetWeave compares the same numeric byte offsets. It does not automatically align insertions and deletions. Batch rankings describe the supplied samples and do not diagnose causes.
