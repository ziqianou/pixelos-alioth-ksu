# KernelSU-Next + SUSFS kernel for PixelOS alioth

**English** | [简体中文](README.zh-CN.md)

Build a **KernelSU-Next + SUSFS** kernel for the Xiaomi Redmi K40 / POCO F3 /
Mi 11X (`alioth`) running **PixelOS 17**, entirely on GitHub Actions.

The workflow compiles the kernel from the same source, configuration and
toolchain as the shipped PixelOS kernel, then repacks the stock `boot.img`
with the new `Image`. The result is a normal boot image that can be flashed
with `fastboot flash boot`; no local Android build environment is needed.

[![Build](https://github.com/ziqianou/pixelos-alioth-ksu/actions/workflows/build.yml/badge.svg)](https://github.com/ziqianou/pixelos-alioth-ksu/actions/workflows/build.yml)

## Features

- **Stock-matching build** — exact PixelOS kernel source commit, the `.config`
  extracted from the shipped `boot.img`, and the same AOSP clang prebuilt.
- **KernelSU-Next 3.4.2** in manual-hook mode, with **SUSFS 2.3.0**.
- **f2fs checkpoint fix** — clears a stale in-memory `SBI_CP_DISABLED` left by
  a failed `checkpoint=disable`; otherwise deleted space can look used until
  reboot.
- **Repacked stock boot image** — `mkbootimg` replaces only the kernel, so the
  boot image header and vendor boot stay untouched.
- **No local toolchain** — one workflow run produces everything in ~25–30
  minutes.
- **Reproducible artifacts** — `boot-ksu.img`, bare `Image`, `System.map`,
  `.config`, the KernelSU manager APK and `SHA256SUMS`.

## Verified with

| Component | Version |
| --- | --- |
| ROM | PixelOS 17.0 `20261208` (alioth) |
| Kernel | `4.19.325-cip136-st20-perf-gcffc64d0d561` |
| Toolchain | AOSP `clang-r596125` (clang 22.0.2) |
| KernelSU-Next | 3.4.2 |
| SUSFS | 2.3.0 |

## Requirements

- An `alioth` device with an unlocked bootloader and PixelOS 17 installed.
- `adb` and `fastboot` on the machine you flash from.
- A GitHub account. After forking, open the **Actions** tab once to enable
  workflows on the fork.
- Optional: the [GitHub CLI](https://cli.github.com/) (`gh`).

## Quick start

### 1. Build

Fork the repository, then trigger the workflow from your fork:

```sh
gh workflow run build.yml --repo <your-user>/pixelos-alioth-ksu --ref main
gh run watch --repo <your-user>/pixelos-alioth-ksu
```

The inputs usually do not need to be changed:

| Input | Default | Description |
| --- | --- | --- |
| `rom_url` | `…/PixelOS_alioth-17.0-20261208-1433.zip` | ROM zip used to extract the stock `boot.img` |
| `kernel_src_url` | `…/archive/cffc64d0d561….tar.gz` | Kernel source tarball; its top-level directory is stripped |
| `jobs` | `4` | `make -j` parallelism |
| `debug` | `false` | Apply the temporary f2fs inode diagnostics (development only) |

### 2. Download

```sh
gh run download <run-id> --repo <your-user>/pixelos-alioth-ksu \
  -n pixelos-alioth-ksu-<run_number>
```

| File | Contents |
| --- | --- |
| `boot-ksu.img` | Repacked boot image, ready to flash |
| `kernel/out/arch/arm64/boot/Image` | Bare kernel |
| `kernel/out/System.map` / `.config` | Symbol table / effective configuration |
| `KernelSU_Next_v3.4.2_33355-release.apk` | KernelSU manager |
| `SHA256SUMS` | Checksums |

### 3. Flash

```sh
adb reboot bootloader
fastboot getvar current-slot
fastboot flash boot_b boot-ksu.img    # use the slot reported above
fastboot --set-active=b               # also resets the retry counter
fastboot reboot
```

> **`fastboot boot <img>` is a no-op on alioth.** It returns `Booting OKAY`
> but boots the kernel already on the partition; verification only works
> after flashing.

> **Always run `--set-active` after flashing.** Repeated boot failures mark a
> slot `unbootable`; the bootloader then falls back to the other slot, which
> may still contain an older system and can send the device into a boot loop.
> Keep a known-good `boot.img` for the current slot before experimenting.

> The KernelSU manager's "install to inactive slot" option does not work with
> a built-in KernelSU kernel. Flash the image with fastboot instead.

### 4. Verify

```sh
adb shell 'cat /proc/version'                       # …-perf-gcffc64d0d561
adb shell 'su -v'                                   # 3.4.2:KernelSU
adb shell 'su -c "cat /proc/sys/kernel/tainted"'    # 0
adb shell 'su -c "stat -f /system | sed -n 2p"'     # not overlay
adb shell 'getprop ro.custom.version'               # PixelOS build
```

## How it works

### Source, configuration and toolchain

| Layer | Approach |
| --- | --- |
| Source | Pinned to `PixelOS-Devices/android_kernel_xiaomi_sm8250` @ `cffc64d0d561`; relative to `f914d0b` it only re-disables UFS blk-mq in `drivers/scsi/ufs/ufshcd.c` to fix random freezes |
| Configuration | `config/device.config`, extracted from the shipped `boot.img` with `extract-ikconfig` — not the `build.sh` defconfig chain |
| Toolchain | AOSP prebuilt **`clang-r596125`** (clang 22.0.2, `main-kernel` branch), the same one used for the release kernel |
| Repack | `payload-dumper-go` extracts the stock `boot.img`; `mkbootimg` replaces only its kernel with the newly built `Image` |

The `build.sh` defconfig chain (`vendor/kona-perf_defconfig` plus the
`vendor/xiaomi/*.config` fragments) is intentionally **not** used: it enables
`CONFIG_CRYPTO_LZ4HC=y`, which is disabled in the shipped kernel and does not
compile in this tree (`crypto/lz4hc.c` uses the upstream name
`LZ4HC_DEFAULT_CLEVEL`, while `lib/lz4/lz4hc.h` only defines
`LZ4HC_CLEVEL_DEFAULT`).

### Vermagic and banner

The stock kernel gets `-perf-g<sha>` from `CONFIG_LOCALVERSION_AUTO`. A source
tarball has no `.git`, so the build pins the same string explicitly:

```conf
CONFIG_LOCALVERSION="-perf-gcffc64d0d561"
# CONFIG_LOCALVERSION_AUTO is not set
```

The workflow also writes `localversion-cip` / `localversion-st` to `-cip136` /
`-st20`, and sets `KBUILD_BUILD_USER`, `KBUILD_BUILD_HOST` and
`KBUILD_BUILD_TIMESTAMP` so `uname -v` matches the release kernel.

### Configuration fragment

`config/device.config` (shipped configuration) is merged with
`config/ksu.fragment`:

```conf
CONFIG_KSU=y
CONFIG_KSU_MANUAL_HOOK=y
CONFIG_KSU_SUSFS=y
CONFIG_LOCALVERSION="-perf-gcffc64d0d561"
# CONFIG_LOCALVERSION_AUTO is not set
CONFIG_KSU_SUSFS_SUS_OVERLAYFS=y     # report overlays as their lower filesystem
```

LTO, CFI, SHADOW_CALL_STACK and `FRAME_WARN=4096` are left at their shipped
values.

`SUS_OVERLAYFS` is defined in `ksu/drivers_kernelsu/Kconfig`: the integration
patch only contains the `#ifdef` checks, so without the Kconfig entry
`olddefconfig` would silently drop the option.

### Patches

| File | Purpose |
| --- | --- |
| `patches/kernelsu-susfs.diff` | KernelSU-Next manual-hook integration: `fs/susfs.c`, `include/linux/susfs*.h`, and hooks for execve/open/stat/faccessat/reboot |
| `patches/ksu-newfstat-hook.patch` | Android 17 libbase reads `fstat(2)`'s `st_size` exactly; makes the appended KSU `init.rc` visible |
| `patches/memcg-lru-size-warn.patch` | Turns the 4.19 `lru_size` debug check into `pr_warn` to avoid a boot-time kernel taint |
| `patches/ksu-avc-spoof-hook.patch` | Passes the `tsid` from `slow_avc_audit` to KernelSU so `avc_spoof` works |
| `patches/no-cpu-taint.patch` | Removes the `TAINT_CPU_OUT_OF_SPEC` warning/taint caused by Qualcomm's mixed big.LITTLE feature tables |
| `patches/nf-queue-skb-dev-ip-guard.patch` | Fixes a panic after network changes: the CIP `nf_queue` backport holds `skb->dev` on the IP `LOCAL_OUT` path where it can be stale; only hold it for bridged packets |
| `patches/f2fs-clear-cp-disabled-on-failure.patch` | Clears a stale in-memory `SBI_CP_DISABLED` when `checkpoint=disable` fails to write its checkpoint, and re-enables checkpointing on remount; otherwise `statfs()` keeps reserving deleted blocks until reboot |
| `patches/f2fs-inode-debug.patch` | Development-only diagnostics for the separate root-shell inode-retention issue; applied only when the `debug` input is `true` |
| `patches/cap-checkpoint-restore.patch` | Historical patch; already present in the stock source and **not applied** by the workflow |

### Pipeline

1. Free disk space and install build dependencies.
2. Download the AOSP `clang-r596125` prebuilt.
3. Fetch and unpack the kernel source tarball.
4. Copy `ksu/drivers_kernelsu` into the tree and apply the patches.
5. Merge `device.config` and `ksu.fragment`, run `olddefconfig`, verify the
   important options.
6. Build `Image` with `LLVM=1 LLVM_IAS=1` and the pinned `KBUILD_BUILD_*`.
7. Extract the stock `boot.img` from the ROM and repack it with the new kernel.
8. Upload the image, kernel, symbol table, configuration, manager APK and
   checksums.

## Updating for a new PixelOS release

1. Run the workflow with the new ROM zip URL and the matching kernel source
   commit (or update the defaults in `.github/workflows/build.yml`).
2. Set `CONFIG_LOCALVERSION` in `config/ksu.fragment` to
   `-perf-g<new-short-sha>`.
3. Update the workflow's `localversion-cip` / `localversion-st` values, the
   `kernel.release` assertion and `KBUILD_BUILD_TIMESTAMP` so the vermagic and
   `uname -v` match the new stock kernel.
4. If the shipped `.config` changed, refresh `config/device.config` from the
   new `boot.img`:

   ```sh
   kernel/scripts/extract-ikconfig boot.img > config/device.config
   ```

5. Re-check that every patch still applies; adjust or drop the ones already
   merged upstream.
6. After installing the OTA, flash the new image to the slot that will boot
   **before rebooting**:

   ```sh
   adb reboot bootloader
   fastboot getvar current-slot
   fastboot flash boot_a boot-ksu.img   # use the slot reported above
   fastboot --set-active=a
   fastboot reboot
   ```

OTA updates replace the `boot` partition and switch slots, but do not touch
the `modem` firmware or `/data`, so user data survives. The `modem` partition
is **per-slot**, however: re-check the ADSP hash after a slot switch (see
"A2DP silence" below) and reapply the firmware fix to the new active slot if
needed.

## Repository layout

```
.github/workflows/build.yml     # build, repack and upload
config/device.config            # shipped kernel configuration (extract-ikconfig)
config/ksu.fragment             # KernelSU / vermagic / SUSFS overrides
ksu/drivers_kernelsu/           # KernelSU-Next 3.4.2 legacy source
patches/                        # kernel patches (see above)
docs/reports/                   # analyses and upstream reports
LICENSE                         # GPL-2.0
README.md
```

## Notes and known issues

### 1. Vendor modules: `module_layout` mismatch

Three vendor modules fail to load with:

```
rmnet_perf: disagrees about version of symbol module_layout
rmnet_shs:  disagrees about version of symbol module_layout
gspca_main: disagrees about version of symbol module_layout
```

`module_layout`'s CRC covers the layouts of `struct module`,
`struct modversion_info`, `struct kernel_param`, `struct kernel_symbol` and
`struct tracepoint` (`kernel/module.c:4543`). The following were verified
against the release build:

| Check | Result |
| --- | --- |
| Source commit | Same as the release (`cffc64d0d561`) |
| Toolchain | Both `clang-r547379` (20.0.0) and the release `clang-r596125` (22.0.2) — mismatch remains |
| Vermagic | Identical, including `-gcffc64d0d561` |
| CRC-relevant config | `MODULE_UNLOAD`, `MODULE_SIG`, `KALLSYMS`, `TRACEPOINTS`, `JUMP_LABEL`, CFI and LTO options all match |
| KSU/SUSFS patches | Do not touch `kernel/module.c` or `include/linux/module.h` |

The release build's `genksyms` therefore saw a header state that differs from
the public commit (consistent with the three `techpack/audio` files that also
differ). It cannot be reproduced from the public tree.

Impact is limited to the network performance modules and the UVC camera
driver; boot, calls and mobile data are unaffected. If these modules are
needed, build them in CI with `make modules` and overlay the resulting `.ko`
files through a KernelSU module.

### 2. A2DP silence on alioth: stale ADSP firmware

Symptoms: A2DP connects but plays silence, the audio HAL logs
`A2DP profile is not ready`, and the ADSP crashes/restarts:

```
adsp subsystem failure reason:
  err_qdi.c:1038:EX:audio_process:0x1:CC10:0xa4:PC=0xb08c04f4
```

The cause is the ADSP firmware on the **`modem` partition**
(`/vendor/firmware_mnt/image/adsp.*`), which is **not** part of the ROM or its
OTA payload. Older MIUI/HyperOS firmware (2023-06) contains a buggy ADSP
build; the 2024-05 build from HyperOS `OS1.0.6.0.TKHEUXM` fixes it.

Only the ADSP files need to be replaced; leave `modem.b*` and the baseband
untouched. The `modem` partition is **per-slot** (`modem_a` / `modem_b`), and
`/vendor/firmware_mnt` is always the active slot's copy. After an OTA switches
slots, the newly active slot can still have the old 2023-06 files even when the
other slot was already fixed; check the hash again and reapply to the active
slot if necessary. With the ADSP files on the host:

```sh
adb push adsp_new/. /data/local/tmp/adsp_new/
adb shell su -c 'mount -o remount,rw /vendor/firmware_mnt'
adb shell su -c 'cp /data/local/tmp/adsp_new/adsp.* /vendor/firmware_mnt/image/ && sync'
adb shell su -c 'sha256sum /vendor/firmware_mnt/image/adsp.b11'   # 68de5983…
adb shell su -c 'mount -o remount,ro /vendor/firmware_mnt'
adb reboot
```

then check:

```
subsys-pil-tz 17300000.qcom,lpass: adsp: Brought out of reset
```

Full investigation, firmware hashes, backup and restore procedure:
[`docs/reports/2026-12-04-a2dp-adsp-firmware.md`](docs/reports/2026-12-04-a2dp-adsp-firmware.md).

### 3. SUSFS version

Upstream SUSFS for 4.19 is stale (v1.5.5, 2025-02); this tree integrates
v2.3.0. Do not "upgrade" to the upstream 4.19 branch. Also, the `AUTO_ADD_SUS_*`
options in this patch are declared but not implemented — enabling them breaks
the link.

### 4. AVB and `verifiedbootstate`

Do not spoof `androidboot.verifiedbootstate` from the kernel (for example by
rewriting `boot_command_line` or `/chosen/bootargs` in `setup_arch`). Those
values decide whether init runs the locked/AVB path; setting them too early
hangs the device at the first boot screen. Change `ro.boot.*` from userspace
after init instead.

For the same reason, SUSFS `spoof_cmdline=1` is best left disabled: it changes
`/proc/cmdline` but not `/proc/device-tree/chosen/bootargs`, and the mismatch
is itself detectable.

### 5. f2fs space not reclaimed after deleting files

Symptom: `df` does not grow after deleting files; `gc_urgent`, `fstrim` and
`drop_caches` do not help; a reboot releases the space.

#### Fixed: SUSFS `vfs_statx()` path-reference leak

On the 20261208 build the reproducible cause was a reference leak in the
SUSFS integration: `vfs_statx()` called `path_put(&path)` only in the `#else`
branch of `CONFIG_KSU_SUSFS_SUS_MOUNT`. Because `SUS_MOUNT=y`, every
`stat`/`fstatat`/`statx` leaked a mount and dentry reference. The leaked
dentry kept the unlinked f2fs inode alive, so its blocks were not reclaimed
until reboot. It reproduced with both shell and root deletions, while the
stock PixelOS kernel reclaimed the same 256 MiB immediately. The workflow
`debug` input (`f2fs-inode-debug.patch`) showed a persistent dentry reference
and no f2fs eviction. Fixed by always calling `path_put()` after the
`#ifdef` (commit `dd55e7e`); shell and root 256 MiB deletions now reclaim
immediately.

#### Remaining: fs_mgr/vold checkpoint state

A separate userspace checkpoint state still exists. `fs_mgr` mounts `/data`
with `checkpoint=disable` when `vdc checkpoint needsCheckpoint` returns true,
but `vold`'s `cp_prepareCheckpoint` does not always set `isCheckpointing`, and
`cp_commitChanges` logs:

```text
Checkpoint: NOT COMMITTING CHECKPOINT BECAUSE isCheckpointing == false
```

The kernel can then log `checkpoint=enable has some unwritten data`, and
`f2fs_statfs()` keeps subtracting `sbi->unusable_block_count`; deleted blocks
are held until the next checkpoint or reboot. This is not the path leak above,
and the fix belongs in userspace (fstab/`fs_mgr`/`vold`, for example removing
`checkpoint=fs` or waiting for a prepared checkpoint).

Check the state:

```sh
adb shell su -c 'cat /sys/fs/f2fs/dm-45/stat/sb_status'
adb shell su -c 'cat /sys/fs/f2fs/dm-45/stat/cp_status'
adb shell su -c 'cat /sys/fs/f2fs/dm-45/unusable'
```

Both files print hexadecimal (`%lx`/`%x`). Read them as hex:
`SBI_CP_DISABLED` is `0x100`, so `0x401`/`0x481` do **not** have it set. The
abnormal case is `0x100` set while `/proc/mounts` has no
`checkpoint=disable` and `cp_status` has no `CP_DISABLED_FLAG` (`0x1000`).
When `checkpoint=disable` is not set, the `unusable` sysfs value is a
different, computed estimate; shrinking it with GC does not change statfs.

`patches/f2fs-clear-cp-disabled-on-failure.patch` clears
`SBI_CP_DISABLED` and the unusable counter on the failure path, and
re-enables checkpointing on a remount when the mount options say it should be
enabled. With an unpatched kernel the only fix for that failure state is a
reboot (or a remount that re-enables checkpointing).

Full investigation and developer report:
[`docs/reports/2026-12-06-alioth-checkpoint-vold.md`](docs/reports/2026-12-06-alioth-checkpoint-vold.md).

### 6. Dentry LRU corruption on SUS_PATH lookup (fixed)

The SUSFS `walk_component()` hook read `path.dentry` before `lookup_fast()`
had set it. When `lookup_fast()` discarded a SUS path dentry it returned 0
without storing anything in `path`; a stale non-NULL stack value then skipped
`lookup_slow()`, and the bogus path reached `follow_managed()`/`dput()`,
corrupting the dentry LRU list:

```text
list_del corruption...
kernel BUG at lib/list_debug.c:61
__dentry_kill -> dentry_kill -> dput -> path_openat -> do_sys_open
```

Fixed by initializing the local path in `walk_component()` to
`{ .dentry = NULL, .mnt = NULL }` (commit `fbeb4e1`), so the slow lookup runs
when `lookup_fast()` returns without a dentry. Stress-tested with repeated
`/system`, `/vendor`, `/product`, `/data/app` and GMS data lookups; the panic
did not reproduce.

## Troubleshooting

### Boot loop or unbootable slot

```sh
fastboot getvar current-slot
fastboot getvar slot-unbootable:a
fastboot getvar slot-unbootable:b
```

If a slot is marked unbootable, the bootloader falls back to the other one.
When that slot contains an older system, it cannot boot the new `/data` and the
device loops at the first screen. Recover with a known-good image:

```sh
fastboot --set-active=b
fastboot flash boot_b <known-good-boot.img>
fastboot reboot
```

### Build fails on a new source tree

Check that the patches still apply, and that the `kernel.release` assertion in
the workflow matches the new `CONFIG_LOCALVERSION`. If the new shipped config
contains new options, refresh `config/device.config` from the new `boot.img`.

### Duplicate module daemons / `system_server` crash

If `lspd` or `zn-daemon` appears twice (the second copy has `ppid=1`) and
LSPosed logs `DeadObjectException` / `map::at: key not found` during boot,
check `/data/adb/service.d` before blaming the kernel or LSPosed. A script
such as `00-ksu-services.sh` that runs

```sh
setsid sh /data/adb/modules/zygisk_lsposed/service.sh
```

duplicates the start that KernelSU's `on_services` already performs; two
daemons race and `system_server` can abort. Remove the duplicate `setsid`
lines and reboot. Do not add a lock to the module's `service.sh`: on this
ROM the second invocation can be the one with the usable environment, and
blocking it can leave no `lspd` at all.

HMA-OSS entering `Sick mode - Disabled hooks` means another HMA/HMAL package
is still installed; uninstall the old package and reboot. Play Integrity
verdicts and keyboxes are outside this repository's scope.

## Scope

This repository only builds the kernel and its boot image. Root-manager
modules, Play Integrity/keybox setups and other device-specific tweaks are
user configuration and are intentionally not covered here.

## Credits

- Kernel source: [PixelOS-Devices/android_kernel_xiaomi_sm8250](https://github.com/PixelOS-Devices/android_kernel_xiaomi_sm8250)
- Root: [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next)
- Hiding: [SUSFS](https://gitlab.com/simonpunk/susfs4ksu) / [susfs4ksu module](https://github.com/sidex15/ksu_module_susfs)
- Repacking: [payload-dumper-go](https://github.com/ssut/payload-dumper-go), [mkbootimg](https://android.googlesource.com/platform/system/tools/mkbootimg)
- ROM: [PixelOS](https://pixelos.net/) — alioth maintainer Tkiliay

## License

The build scripts, configuration and kernel patches in this repository are
licensed under the **GNU General Public License version 2**. See
[LICENSE](LICENSE).

The Linux kernel source and the vendored KernelSU-Next kernel driver retain
their own upstream licenses; see `ksu/drivers_kernelsu/LICENSE` for the driver
license.

## Contact

- Issues: <https://github.com/ziqianou/pixelos-alioth-ksu/issues>
- Email: <Samuelziqianou@gmail.com>
- GitHub: [@ziqianou](https://github.com/ziqianou)
