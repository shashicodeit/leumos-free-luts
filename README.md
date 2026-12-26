# Free log to Rec.709 LUTs (.cube): Sony S-Log3, Apple Log, Apple Log 2, Panasonic V-Log

Neutral conversion LUTs that turn flat log footage into normal Rec.709 color. Free for any project, including paid
client work. No email, no account.

Works in DaVinci Resolve, Premiere Pro, Final Cut Pro and any editor that reads .cube files.

![Sony S-Log3 footage before and after the free Rec.709 LUT](previews/s-log3-before-after.jpg)

Left: the clip as shot in S-Log3. Right: the same frame with the LUT, nothing else changed.

## Which file do I need?

| Your camera recorded | 33-point file (editing) | 65-point file (finishing) |
|---|---|---|
| Sony S-Log3 / S-Gamut3.Cine (PP8 on Alpha, Cine EI on FX) | `Leumos_SLog3_SGamut3Cine_to_Rec709_33.cube` | `Leumos_SLog3_SGamut3Cine_to_Rec709_65.cube` |
| Sony S-Log3 / S-Gamut3 (PP9 on Alpha) | `Leumos_SLog3_SGamut3_to_Rec709_33.cube` | `Leumos_SLog3_SGamut3_to_Rec709_65.cube` |
| Apple Log (iPhone 15 Pro, 16 Pro, 17 Pro, 18 Pro) | `Leumos_AppleLog_to_Rec709_33.cube` | `Leumos_AppleLog_to_Rec709_65.cube` |
| Apple Log 2 (iPhone 17 Pro, 18 Pro) | `Leumos_AppleLog2_to_Rec709_33.cube` | `Leumos_AppleLog2_to_Rec709_65.cube` |
| Panasonic V-Log and V-Log L (LUMIX) | `Leumos_VLog_to_Rec709_33.cube` | `Leumos_VLog_to_Rec709_65.cube` |

Apple Log and Apple Log 2 are different formats and need different files. So do S-Gamut3.Cine and S-Gamut3.

## How do I load one?

First turn off your editor's own log conversion, so the clip isn't converted twice. Then:

- **DaVinci Resolve:** Project Settings, Color Management, Lookup Tables: click Open LUT Folder, copy the file in, then
  click Update Lists. On the Color page, right-click the clip and pick the file from the 3D LUT menu.
- **Premiere Pro 27:** Color tab, Color Controls, Add operation (+), LUT, then browse to the file. **Premiere 26 and
  earlier:** Lumetri Color, Basic Correction, Input LUT, Browse.
- **Final Cut Pro:** set Camera LUT to None in the Info inspector, add the Custom LUT effect, then Choose Custom LUT. For
  Apple Log, Final Cut Pro can also convert the clip on its own.

Put the LUT first, then adjust exposure and color. Shot brighter than normal? Lower exposure before the LUT.

## What does the conversion do?

It is the Standard color export of the Leumos studio: ACES 2.0 tone mapping (SDR, 100 nits), Rec.709 output at gamma 2.4.
It is a neutral starting point and adds no look.

## How close is it?

Each file is compared with a full ACES 2.0 render of the same real frames. The numbers are average ΔE 2000, where about 1.0
is the smallest difference an eye can see. This is the worst clip of each set:

| Format | Real clips checked | 65-point file |
|---|---|---|
| S-Log3 / S-Gamut3.Cine | 4 (Sony) | 0.08 |
| Apple Log | 3 (iPhone 16 Pro) | 0.05 |
| Apple Log 2 | 9 (iPhone 17 Pro Max) | 0.09 |
| V-Log L | 1 (LUMIX BGH1) | 0.06 |

The S-Gamut3 file is the same build, checked on a synthetic set.

| Apple Log | Apple Log 2 | V-Log L |
|---|---|---|
| ![Apple Log before and after](previews/apple-log-before-after.jpg) | ![Apple Log 2 before and after](previews/apple-log-2-before-after.jpg) | ![V-Log L before and after](previews/v-log-before-after.jpg) |

Full-size comparisons and the current numbers:

- S-Log3: https://leumos.ai/luts/s-log3-to-rec709
- Apple Log: https://leumos.ai/luts/apple-log-to-rec709
- Apple Log 2: https://leumos.ai/luts/apple-log-2-to-rec709
- V-Log: https://leumos.ai/luts/v-log-to-rec709
- Every other log format, with the camera makers' own free files: https://leumos.ai/luts

## License

Free for any project, including paid client work. Share them only unchanged, and don't sell them. See
[LICENSE.md](LICENSE.md).

## Made by

[Leumos](https://leumos.ai), a color grading studio that runs in your browser. Want a look on top? The
[free LUT generator](https://leumos.ai/tools/lut-generator) makes a .cube from any still.
