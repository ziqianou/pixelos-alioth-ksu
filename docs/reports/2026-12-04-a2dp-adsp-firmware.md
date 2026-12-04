# alioth A2DP silence: root cause is stale ADSP firmware, not the ROM

- **Date:** 2026-12-04
- **Device:** Redmi K40 / POCO F3 (alioth), CN variant (`ro.boot.hwc=CN`)
- **ROM:** PixelOS 17.0-20261128-1315 (slot `b`)
- **Kernel:** `4.19.325-cip136-st20-perf-gcffc64d0d561`, built from the PixelOS
  `android_kernel_xiaomi_sm8250` tree at `cffc64d0d561` with KernelSU/SUSFS.
  The issue is below the kernel and is unrelated to root.

## Summary

A2DP connects but plays silence; the audio HAL reports
`A2DP profile is not ready` and the ADSP crashes/restarts in a loop.

The trigger is the **ADSP firmware stored on the `modem` partition**
(`/vendor/firmware_mnt/image/adsp.*`), which is **not** part of the ROM or its
OTA payload. On this device it was the **2023-06-07** build (baseband `...0607_0624...`,
consistent with MIUI `V14.0.7.0.TKHCNXM`). Replacing only the ADSP files with the **2024-05-08**
build from HyperOS `OS1.0.6.0.TKHEUXM` fixes playback; the modem firmware and
the CN baseband are untouched.

## Symptom (before)

```
E audio_hw_primary: start_output_stream: ... A2DP profile is not ready, return error
```

```
adsp subsystem failure reason:
  err_qdi.c:1038:EX:audio_process:0x1:CC10:0xa4:PC=0xb08c04f4
```

The `A2DP profile is not ready` message is a downstream symptom: it is emitted
when the offload stream cannot reach the ready state because the ADSP has
crashed. It is not a Bluetooth-stack/profile problem.

## Investigation

Reverse engineering of `/vendor/lib64/hw/audio.primary.kona.so`:

- The error string lives at `.rodata + 0x27000`; the check is at `0x3e04c` in
  `start_output_stream`, returning `-EINVAL`.
- It is gated by a stream field at `+0x2ac`; the HAL only opens the
  `compress-offload-playback` path for A2DP (`a2dp_sink_address=...`), there is
  no PCM fallback.
- The crash is independent of codec: it also happened with SBC forced on both
  ends, which pointed away from the encoder and towards the ADSP offload path.

## Firmware comparison

| | Old (pre-fix) | New |
| --- | --- | --- |
| Files | `image/adsp.b00..b18`, `adsp.mdt`, `adspr.jsn`, `adspua.jsn` | same names |
| File date | 2023-06-07 | 2024-05-08 |
| Source (inferred) | MIUI `V14.0.7.0.TKHCNXM` era (baseband `...0607_0624...`) | HyperOS `OS1.0.6.0.TKHEUXM` |
| Visible version | `ADSP.HT.5.3-00589-SM8250-1` | same string, different payload |
| `adsp.b11` SHA-256 | `a2f46c7a54d154ebb3e81f3acba199880ca154d6bcef91f1ffaf46a0ee14d88f` | `68de5983210a219ae7c6938d454a815df7fe6e0670a879a8d44ac9855341e9be` |
| `adsp.mdt` SHA-256 | `658a33c221ba85dc4b9c8bdabaf6027e97a40b2d2f8a243c4468c1206cb5ba92` | `605f2d41ec969b6b1854e4c0bc53b389a18dadc4da26f7967b9e11b9b2e31263` |

Source package:
`fw_alioth_miui_ALIOTHEEAGlobal_OS1.0.6.0.TKHEUXM_5b9445cf78_13.0.zip`
(SHA-256 `954ef539de0d69da2942f71846a486bdd1ee3094ad9ee6259b40f32978fdd719`),
from Xiaomi Firmware Updater release `stable-01.12.2026`. Only `modem.img` from
that package was used; `modem.b*`, `mba.mbn`, etc. were **not** installed.

## Fix

On the device (root), with the active slot's `modem` partition mounted at
`/vendor/firmware_mnt`:

```sh
adb push adsp_new/. /data/local/tmp/adsp_new/
adb shell su -c 'mount -o remount,rw /vendor/firmware_mnt'
adb shell su -c 'cp /data/local/tmp/adsp_new/adsp.* /vendor/firmware_mnt/image/ && sync'
adb reboot
```

`dmesg` after reboot:

```
subsys-pil-tz 17300000.qcom,lpass: adsp: loading from 0x8bb00000 to 0x8e000000
subsys-pil-tz 17300000.qcom,lpass: adsp: Brought out of reset
subsys-pil-tz 17300000.qcom,lpass: adsp: Power/Clock ready interrupt received
```

## Verification

- Phone → Linux host (`ziqianou-ubuntu`, PipeWire bluez A2DP sink).
- Negotiated **aptX HD**; AudioFlinger used the **OFFLOAD** output thread
  (`AUDIO_OUTPUT_FLAG_COMPRESS_OFFLOAD`).
- Host-side `parec` recording confirmed real audio (RMS ≈ 2590, peak ≈ 3725).
- Three stop/restart cycles: no ADSP SSR/restart, no `err_qdi`, no
  `A2DP profile is not ready` (previously ×126–×291 per attempt).
- CN baseband unchanged (`2.5.c1-50.1a-14515.23-0607_0624_1c06388e58`); voice
  and data both `IN_SERVICE`.

## Suggested actions for the ROM team

1. **Document the firmware requirement for alioth.** The `modem` partition
   (which carries `adsp.*`) is not in the OTA payload, so users keep whatever
   ADSP firmware their last MIUI/HyperOS fastboot package installed. Add a
   note to the release/install instructions: A2DP requires the ADSP firmware
   from HyperOS `OS1.0.6.0.TKHEUXM` (2024-05-08) or newer.
2. **Optionally ship a firmware-only package** (or link the Xiaomi Firmware
   Updater zip) in the release notes, so users do not have to flash a full
   stock ROM.
3. **Do not chase the HAL error.** `audio.primary.kona.so` needs no change; the
   `A2DP profile is not ready` path is a symptom of the crashed ADSP. The same
   HAL works with the 2024-05 firmware.
4. If a runtime check is desired, the 2023-06 build can be recognized by the
   `adsp.b11` hash above; a warning in `init`/device docs would be enough.

## Attachments

- Backup, restore steps, old/new ADSP files and hashes:
  `downloads/alioth/firmware/2024-05-adsp/` in this repository.
- Raw pre-change `modem_b` partition image (448 MiB):
  `modem_b_backup_before_adsp_20261204.img` (same directory).
