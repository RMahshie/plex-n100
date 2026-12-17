# Faster Plex transcoding on the UGREEN DXP4800 (Intel N100)

This script makes Plex transcode 4K HDR about 2.6× faster on the UGREEN DXP4800. Stock Plex transcodes 4K at 0.88× real time on this machine, so 4K transcoded streams buffer. With the script, it runs at 2.28×. Picture quality drops by less than one VMAF point at every resolution.

I built this for my exact machine and use case: remote 4K streams I need to transcode because of network limitations that the N100 can't encode fast enough.

## Before you start

- The script runs only on a UGREEN DXP4800 with an Intel N100, in the [LinuxServer Plex container](https://docs.linuxserver.io/images/docker-plex/). It checks for both and skips installation on anything else.
- Each time the container starts, the script runs a short test encode with its settings. It installs only if the test passes. If the test fails, Plex runs stock, and a log line starting with `[plex-n100] skipped:` gives the reason. I benchmarked it on Plex build `1.43.5.11079-b3b13e506-ls330`.
- You need Plex Pass, with [hardware acceleration, hardware encoding and HEVC encoding](https://support.plex.tv/articles/transcoder/) turned on.
- The script is unofficial. It replaces the Plex Transcoder inside the container with a wrapper and keeps the original beside it.

## What it changes

When Plex starts a hardware HEVC (H.265) transcode, the wrapper adds three encoder settings and then runs Plex's own transcoder.

- `-low_power 1` switches to [Intel's low-power encoding mode](https://github.com/intel/media-driver#readme). It runs on the N100's dedicated video encoder. Stock Plex uses the standard mode, which shares the work with the graphics cores.
- `-async_depth 4` lets the encoder work on up to [four frames at once](https://ffmpeg.org/ffmpeg-codecs.html#VAAPI-encoders), so it stays busy.
- `-bf 0` turns off B-frames at 1080p, 1440p and 4K. A B-frame borrows detail from frames that come after it, so the encoder has to wait for those frames. Without B-frames, it finishes each frame as soon as it arrives.

Plex still picks the resolution, bitrate and audio track. Direct Play and Direct Stream run as Plex normally runs them. If Plex sends any option the wrapper doesn't recognize, the wrapper runs Plex's transcoder with exactly what Plex sent.

### The B-frames vs I-Frames

B-frames give better quality per megabit. Turning them off costs a little quality at the same bitrate, and it makes encoding much faster. The N100's limit is encoding speed, not your network, so this script spends a little bitrate efficiency to get the speed. If you have the bandwidth, a slightly higher quality setting in Plex makes up the difference.

## Results

Speed is minutes of video transcoded per minute. At 2×, Plex transcodes two minutes of video in one minute. Below 1×, the stream can't keep up and buffers. 

| Output | Plex's video bitrate | Stock speed | With the script | CPU time per video minute | VMAF, stock → script |
| --- | ---: | ---: | ---: | ---: | ---: |
| 720p | 3.6 Mbps | 2.69× | 4.36× | 15% less | 86.33 → 85.98 |
| 1080p | 13.8 Mbps | 1.60× | 3.80× | 24% less | 94.90 → 94.48 |
| 1440p | 20 Mbps | 1.10× | 3.19× | 23% less | 94.71 → 94.25 |
| 4K | 20 Mbps | 0.88× | 2.28× | 16% less | 94.19 → 93.48 |

[VMAF](https://netflixtechblog.com/vmaf-v1-good-is-not-good-enough-60d7e4244ea8) is Netflix's 0–100 score that predicts how viewers rate picture quality compared with the source.

<details>
<summary>How I measured speed, CPU time and picture quality</summary>

I ran Plex Transcoder in an isolated container, one stream at a time. I used five minutes each from Air Force One, Minions and Alien in 4K HDR. Three repeats per movie, four resolutions and two configurations gave 72 runs. I alternated which configuration went first. Both configurations converted Dolby Digital 5.1 to stereo AAC.

Speed equals video duration divided by elapsed time. Each table value is the average of nine runs: three movies, three repeats each. Percentages use the unrounded averages.

Each run contributed a 12-second quality sample, starting at minute 0, 2 or 4 of the clip. VMAF 0.6.1 compared each output with the source scaled to the output's resolution. Each resolution has its own reference, so compare stock with the script within a row only.

HDR VMAF 1.1.8 compared each output with the original 4K source. It modeled a 1080p display for 720p and 1080p outputs, and a 4K display for 1440p and 4K.

| Output | HDR VMAF, stock → script |
| --- | ---: |
| 720p | 70.84 → 70.54 |
| 1080p | 87.02 → 86.83 |
| 1440p | 82.26 → 81.86 |
| 4K | 87.68 → 87.34 |

The wrapper supports MPEG-TS and Matroska segments, the two formats Plex streams in. I benchmarked MPEG-TS.

[Individual run measurements](benchmarks/Plex-measurements.csv) · [Quality scores by sample](benchmarks/Plex-quality.csv)

</details>

## Install

1. Save [90-plex-n100](90-plex-n100) beside your Compose file on the NAS. Run this command in that directory. LinuxServer runs [custom init scripts](https://docs.linuxserver.io/general/container-customization/#custom-scripts) only if they're executable, and they should be owned by root.

   ```sh
   sudo install -D -o root -g root -m 0755 90-plex-n100 ./plex-init/90-plex-n100
   ```

2. Add this line to the Plex service's `volumes` list. The container needs a writable filesystem, a persistent `/config` and access to `/dev/dri`.

   ```yaml
   - ./plex-init/90-plex-n100:/custom-cont-init.d/90-plex-n100:ro
   ```

3. Recreate the container when nobody is streaming. This command assumes the service is named `plex`.

   ```sh
   docker compose up -d --no-deps --force-recreate plex
   ```

4. After startup, run `docker compose logs plex | grep -F '[plex-n100]'`. It shows `ready`, or the reason the script skipped installation.

To go back to stock Plex, remove the volume line and repeat step 3. Recreating the container restores the original Plex Transcoder.

## License

MIT
