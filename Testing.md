## FFmpeg integration results

The [Linux run](https://github.com/groovybits/ffmpeg-roguedetect/actions/runs/50572531451) tested [RogueDetect 2ef6dbb](https://github.com/groovybits/ffmpeg-roguedetect/commit/2ef6dbb9b07846ef6582d9f36f0845c0321ea46e) against [FFmpeg master 942a84b4](https://github.com/FFmpeg/FFmpeg/commit/942a84b498609c3213513f16b79865c891c4517e). FATE is FFmpeg's automated regression suite. Counts include all tests enabled for each configuration and overlap across builds.

| Configuration | FATE passed | External samples |
|---|---:|---|
| Ubuntu 24.04, FFmpeg master | 7,059 / 7,059 | Official FATE corpus |
| Apple Silicon, FFmpeg master | 3,737 / 3,737 | Local tests only |
| Apple Silicon, FFmpeg 9.0.1 | 2,846 / 2,846 | Local tests only |

The subsequent Doxygen changes affected comments only. With both Clang and GCC on Apple Silicon, the filter object files matched byte for byte before and after those edits. The documented master patch was rebuilt and passed the focused FATE test again.

### Reproduce the integration checks

Follow the [patch and build instructions](https://github.com/groovybits/ffmpeg-roguedetect#ffmpeg-integration). From the configured, patched FFmpeg tree, run the focused test first. It generates eight pictures locally and checks the hashes, timestamps, two-frame event, single-frame event and end-of-stream behavior.

```sh
make fate-filter-metadata-roguedetect
make -j4 fate fate-build fate-hw
```

For the external tests, use a dedicated sample directory with rsync installed. The [Linux workflow](https://github.com/groovybits/ffmpeg-roguedetect/actions/workflows/ffmpeg-fate.yml) automates this run.

```sh
make fate-rsync SAMPLES="$PWD/fate-suite"
make -j4 fate fate-build fate-hw SAMPLES="$PWD/fate-suite"
```

### Detector-specific regressions

Run these in the RogueDetect repository after building. The first checks that a second detector clears stale results, retains unrelated metadata and ignores unused high bits. The second checks 30,000 frames across 12 option combinations.

```sh
python3 test_edges.py ./ffmpeg-rogue
python3 test_sequences.py ./ffmpeg-rogue
```

The [push-mode test](https://github.com/groovybits/ffmpeg-roguedetect/blob/main/test_push.c) checks 52 combinations of stream length, lookahead and input scheduling. AddressSanitizer and UndefinedBehaviorSanitizer reported no errors in the focused Apple Silicon checks, which included 140 size and layout combinations. These tests check integration and controlled inputs. Intentional flashes can still trigger alerts, and errors at a scene cut may go undetected.

## Run the checks

Run these commands from the repository root with the patched executable at `./ffmpeg-rogue`. The core checks use Python 3.10 or later and its standard library.

```sh
python3 test_native.py --ffmpeg ./ffmpeg-rogue
python3 test_formats.py ./ffmpeg-rogue
```

The first command runs 21 generated cases covering short streams, hard cuts, exact threshold boundaries, nonzero variable timestamps and end-of-stream behavior. The second compares decoded frame hashes and timing with and without the filter across 20 pixel formats.

## Exercise the video fixtures

If the three sample clips are missing, run `sh fixtures/make-fixtures.sh`. It regenerates and replaces `master.mp4`, `delivery.mp4` and `redelivery.mp4` under `fixtures/`. This step needs `ffmpeg` with libx264 and `ffprobe` on the executable search path.

```sh
python3 test_native.py --ffmpeg ./ffmpeg-rogue --fixtures fixtures
```

The expected final line is `25 checks passed`. The 12-second clips contain 360 frames each. The reported frame indices start at zero.

| Clip | Settings | Expected event starts |
|---|---|---|
| Delivery | Defaults | 45, 135, 225, 315 |
| Delivery | `pair=6` | 45, 135, 180, 225, 315 |
| Clean re-encode | Defaults | 45 |

Frame 45 is intentional. The two pictures starting at 180 differ by three hash bits. A wrong picture at 270 coincides with a hard cut and escapes both scans. The five alerts with `pair=6` cover four of the five planted faults plus the intentional insert.

## Compare against OpenCV

These optional checks need NumPy and an OpenCV build with `cv2.img_hash`. The video comparison also uses `ffmpeg` and `ffprobe`. The native filter itself runs independently of OpenCV.

```sh
python3 check_random.py
for mode in y bgra bgr24; do
  for clip in fixtures/master.mp4 fixtures/delivery.mp4 fixtures/redelivery.mp4; do
    python3 check_opencv.py "$clip" --native ./ffmpeg-rogue --pixels "$mode"
  done
done
```

On Apple Silicon, all 3,240 video comparisons and 863 seeded grayscale comparisons matched OpenCV 4.14.0 exactly. These checks measure fingerprint agreement. Detection accuracy still depends on footage and thresholds.

## Measure throughput

`sh benchmark.sh` runs a five-second, 60 fps synthetic source with one filter thread and a null output. One Apple Silicon run reached 11.9× real time at 1080p and 2.83× at 4K with detection enabled. Camera capture, network transport and production encoding are outside this measurement.

---

[Guide home](https://github.com/groovybits/ffmpeg-roguedetect/wiki) · [How it works](https://github.com/groovybits/ffmpeg-roguedetect/wiki/How-it-works) · [Troubleshooting](https://github.com/groovybits/ffmpeg-roguedetect/wiki/Troubleshooting)