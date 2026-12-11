# alioth: /data f2fs checkpoint left disabled by fs_mgr/vold

- **Date:** 2026-12-06
- **Device:** Redmi K40 / POCO F3 (alioth), 12+256 CN
- **ROM:** PixelOS 17.0-20261128-1315 (slot `b`)
- **Kernel:** `4.19.325-cip136-st20-perf-gcffc64d0d561`
  (KernelSU-Next + SUSFS build; the checkpoint state is below the kernel)
- **Related:** [A2DP/ADSP firmware report](2026-12-04-a2dp-adsp-firmware.md)

> **Correction (2026-12-12):** `sb_status` is printed in hexadecimal
> (`%lx`), not decimal. `0x401`/`0x481` therefore do **not** contain
> `SBI_CP_DISABLED` (`0x100`). The reproducible space retention on the
> 20261208 build was caused by a separate SUSFS `vfs_statx()`
> path-reference leak, fixed in commit `dd55e7e` by always calling
> `path_put()`. The fs_mgr/vold checkpoint state described below still
> exists and can hold space on some boots; see README §5 for the current
> split between the two issues.

## Summary

After boot, `/data` can be left with f2fs checkpointing disabled at mount,
but neither the mount options nor the on-disk checkpoint record show
`checkpoint=disable`:

```text
sb_status = 401        # hex; CP_DISABLED (0x100) is NOT set
cp_status = 0x46       # no CP_DISABLED_FLAG (0x1000)
/proc/mounts            # no checkpoint=disable
```

Deleted blocks are accounted as `unusable` and `df` does not grow until the
next reboot. The state is created by an **fs_mgr/vold mismatch**:

1. `fs_mgr` asks `vdc checkpoint needsCheckpoint`; it returns true, so
   `CheckpointManager::Update()` sets `fs_checkpoint_opts = ",checkpoint=disable"`
   for the `checkpoint=fs` fstab entry and mounts `/data` with it.
2. `vold`'s `cp_prepareCheckpoint` runs but does **not** set
   `isCheckpointing`.
3. `cp_commitChanges` then refuses to commit:

```text
Checkpoint: cp_needsCheckpoint called
Checkpoint: cp_prepareCheckpoint called
Checkpoint: cp_commitChanges called
Checkpoint: NOT COMMITTING CHECKPOINT BECAUSE isCheckpointing == false
```

The kernel is correctly honoring the `checkpoint=disable` mount option, but
the userspace side never completes or rolls back that checkpoint. Rebooting
commits the previous state and temporarily releases the blocks; the next boot
can repeat the same sequence.

## Evidence

`/vendor/etc/fstab.qcom` (read-only erofs):

```text
/dev/block/bootdevice/by-name/userdata /data f2fs ... checkpoint=fs
```

Boot dmesg:

```text
F2FS-fs (dm-45): Adjust unusable cap for checkpoint=disable = 5873660 / 10%
F2FS-fs (dm-45): Start checkpoint disabled!
F2FS-fs (dm-45): Mounted with checkpoint version = 238ca410
init: starting service 'exec 4 (/system/bin/vdc checkpoint prepareCheckpoint)'...
F2FS-fs (dm-45): checkpoint=enable has some unwritten data.
F2FS-fs (dm-45): Adjust unusable cap for checkpoint=disable = 5873660 / 10%
```

`logcat -b all -s vold`:

```text
Checkpoint: cp_needsCheckpoint called
Checkpoint: cp_commitChanges called
Checkpoint: NOT COMMITTING CHECKPOINT BECAUSE isCheckpointing == false
```

There is no pending OTA snapshot:

```text
/metadata/ota/state        empty
/metadata/ota/snapshots    empty
update_engine: Can't find any snapshot to merge
```

`vdc --wait checkpoint needsCheckpoint` and `prepareCheckpoint` both exit 0,
but `isCheckpointing` stays false and the f2fs flag remains set. A manual
`vdc checkpoint prepareCheckpoint` + `commitChanges` does not change
`sb_status`.

## fs_mgr code path

AOSP `fs_mgr.cpp`, `CheckpointManager`:

```cpp
if (!NeedsCheckpoint()) {
    return true;
}
...
if (entry->fs_mgr_flags.checkpoint_fs) {
    entry->fs_checkpoint_opts = ",checkpoint=disable";
}
```

`NeedsCheckpoint()` calls `vdc checkpoint needsCheckpoint`; a true result is
enough to add the option. There is no check that `vold` has actually
prepared/committed a checkpoint before `/data` is mounted.

## Impact

- Deleting files after boot does not return space to `df`; with ~3 GiB of
  `unusable` blocks observed, this is immediately user-visible.
- `gc_urgent`, `fstrim`, `drop_caches`, and further deletion do not help.
- Reboot is the only reliable release, and the next boot can recreate the
  same state.

## Suggested fix (userspace)

1. **Do not add `,checkpoint=disable` unconditionally.** Only add it after
   `vold` has successfully prepared an active checkpoint, or remove
   `checkpoint=fs` from the alioth `/data` fstab if userspace f2fs
   checkpointing is not used on this device.
2. **Make `vold` handle the already-disabled case.** `cp_prepareCheckpoint`
   should set `isCheckpointing` when f2fs is already checkpoint-disabled, or
   `cp_commitChanges` should perform an enable/commit instead of logging
   `isCheckpointing == false`.
3. **Document the requirement** if keeping `checkpoint=fs`: a device left
   with this state needs a reboot to release space; a runtime remount may not
   clear it.

A kernel workaround (ignoring `checkpoint=disable` from userspace) is not
recommended: it would break the rollback protection that the option exists
for. The kernel patch in this repository
(`patches/f2fs-clear-cp-disabled-on-failure.patch`) only handles the separate
case where `f2fs_disable_checkpoint()` itself fails to write the CP_PAUSE
checkpoint; it does not override a deliberately mounted
`checkpoint=disable`.

## KernelSU fstab overlay test (negative)

A KernelSU module was used to bind a modified `/vendor/etc/fstab.qcom`
(with `checkpoint=fs` removed) in `post-fs-data.sh`:

```sh
mount --bind "$MODDIR/fstab.qcom" /vendor/etc/fstab.qcom
```

The bind succeeded (`/proc/mounts` shows the modified file on
`/vendor/etc/fstab.qcom`), but `/data` was already mounted by the time
`post-fs-data` ran. Result after reboot:

```text
sb_status = 481        # hex; CP_DISABLED (0x100) is NOT set
cp_status = 0x46
free space: +130 MiB noise, not the ~3 GiB checkpoint
```

A `post-fs-data` bind mount is therefore too late. The fstab change must
happen in the vendor image / first-stage fstab, or the fix must be in
`fs_mgr`/`vold`; a KernelSU module alone cannot change the `/data` mount
options on this device.

## A2DP/ADSP follow-up

The A2DP silence issue is already covered in
[`2026-12-04-a2dp-adsp-firmware.md`](2026-12-04-a2dp-adsp-firmware.md). In
short:

- The ADSP firmware on the `modem` partition was the 2023-06 build.
- Replacing only `adsp.*` with the 2024-05-08 build from HyperOS
  `OS1.0.6.0.TKHEUXM` fixes aptX HD playback; the ADSP no longer restarts and
  `A2DP profile is not ready` disappears.
- The `modem` partition is not in the OTA payload, so users keep whatever
  firmware their last MIUI/HyperOS fastboot package installed.
- Request: add the 2024-05-or-newer ADSP firmware requirement to the alioth
  install/release notes. No audio HAL change is needed.

## Build/module_layout context

- The public kernel tree is the same tree as the release (`cffc64d0d561`).
- The release kernel uses clang `r596125`; `build.sh` points at `r547379` for
  maintainer testing.
- The vendor modules (`rmnet_perf`, `rmnet_shs`, `gspca_main`) still report
  `disagrees about version of symbol module_layout` when rebuilt from the
  public tree with the shipped `.config`, even after matching source and
  toolchain. If the release build applies private headers or config fragments
  that affect `struct module`/`kernel_symbol` layouts, publishing the exact
  release `.config` and `Module.symvers` (or a `vmlinux`/build metadata
  artifact) would make this reproducible.

## Attachments

- Boot log and `vold` log excerpts above.
- Kernel patch and README notes:
  `patches/f2fs-clear-cp-disabled-on-failure.patch`,
  `README.md` section "f2fs space not reclaimed after deleting files".
- A2DP firmware hashes and restore procedure:
  `docs/reports/2026-12-04-a2dp-adsp-firmware.md`.
