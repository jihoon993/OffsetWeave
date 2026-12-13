# OffsetWeave · v0.1.5 Beta

[한국어](README.ko.md) · [Quick Start](QUICK_START.md#english) · [Release Notes](RELEASE_NOTES.md#english)

**Find what changed in a binary file and jump to the exact byte.** OffsetWeave is an offline Windows desktop tool for analyzing saved firmware dumps, equipment logs, and telemetry frames.

[![Free download for Windows x64](assets/download-en.svg)](https://github.com/jihoon993/OffsetWeave/releases/tag/v0.1.5-beta)

Windows 11 24H2 or later, x64 · ZIP with .NET and WPF included · English and Korean UI

> **Unsigned beta.** Windows may show an unverified-publisher warning or block the app. If that happens, stop and contact [Support](SUPPORT.md#english).

![OffsetWeave compares the fictional Bench Relay captures side by side and highlights changed bytes](screenshots/en-US/binary-compare.png)

## What you can do

| Work area | Typical use |
| --- | --- |
| **Binary Compare** | Compare a firmware readback with a reference dump. View HEX and ASCII side by side, inspect XOR bits, and export a CSV of differences. |
| **Offset Calculator** | Convert HEX and decimal offsets, calculate the byte range of a field, and jump to it in the viewer. |
| **Frame Inspector** | Decode a field in a recorded equipment frame using its layout, byte order, scaling, and tolerance. |
| **Batch Analysis** | Compare byte and bit distributions in known-good and faulty captures and trace a difference back to its source frame. |

[Offset Calculator](screenshots/en-US/offset-calculator.png) · [Frame Inspector](screenshots/en-US/frame-inspector.png) · [Batch Analysis](screenshots/en-US/batch-analysis.png)

## Try it with the Bench Relay sample

Get the Windows x64 ZIP from Releases and check its SHA-256 there. Extract the full ZIP and open `FrameTrace.App.exe`. In **Binary Compare**, open `samples/bench-normal.bin` and `samples/bench-fault.bin`. Expect **eight changed bytes**, starting at `0x03` with XOR `0x20`. [Fictional samples](samples/README.md) · [Quick Start](QUICK_START.md#english)

## Technical limits

- Binary Compare matches bytes at the same numeric offset. Automatic insertion/deletion alignment is unsupported.
- Frame Inspector and Batch Analysis use fixed-length frames with a user-specified layout.
- Batch results describe the supplied samples. They do not establish the cause of a fault.

Free for personal and internal business use under the [Terms](TERMS.md#english). [Privacy](PRIVACY.md#english) · [Support](SUPPORT.md#english)

Published by **slowdrive** · [chlwlgns0330@gmail.com](mailto:chlwlgns0330@gmail.com) · Copyright © 2026 slowdrive
