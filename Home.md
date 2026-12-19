**RogueDetect** flags one- and two-frame picture interruptions in FFmpeg. It compares a short sequence of perceptual hashes, tags the first suspect frame and passes every picture through in order. It needs no OpenCV library or NDI SDK.

![At six seconds, two test cards interrupt a fractal](https://raw.githubusercontent.com/groovybits/ffmpeg-roguedetect/main/docs/images/RogueSequence.png)

## Start here

1. [Build the patched FFmpeg](Installation) and check that the executable lists the filter.
2. [Scan a recording](Usage) and read the frame numbers and timestamps.
3. [Review the pictures](Visual-review) before deciding whether to change the edit.

## Run a scan

From the project directory after building, replace the input path with your video.

```sh
./ffmpeg-rogue -hide_banner -nostats -i "input.mp4" -map 0:v:0 -an -vf roguedetect=pair=6 -f null -
```

In the pictured event, the test cards occupy frames 180 and 181. The outside pictures differ by four bits. The two test cards differ by three bits, so the default exact-pair setting skips them. With the six-bit tolerance, the log contains this line.

```text
start=180 pts=92160 time=6 length=2 in=24 out=31 return=4
```

## Reference

| Guide | What it covers |
|---|---|
| [Options and tuning](Options-and-tuning) | Set the change threshold, surrounding match and pair tolerance. |
| [Metadata and reports](Metadata-and-reports) | Export timestamps, Hamming distances and all 64-bit hashes. |
| [How it works](How-it-works) | Follow the grayscale, DCT and hash calculations. |
| [Testing](Testing) | Reproduce the fixtures, regression checks and performance measurements. |
| [Troubleshooting](Troubleshooting) | Investigate missing events, false alarms and build problems. |

**Review every flag.** Intentional flashes can trigger the detector. A faulty frame on a real cut can escape it. Detection leaves the original video intact.

[Repository](https://github.com/groovybits/ffmpeg-roguedetect) · [C source](https://github.com/groovybits/ffmpeg-roguedetect/blob/main/vf_roguedetect.c) · [Integration patch](https://github.com/groovybits/ffmpeg-roguedetect/blob/main/source/roguedetect.patch)