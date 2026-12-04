# PixelOS alioth KernelSU 内核

给 Xiaomi Redmi K40 / POCO F3 / Mi 11X（`alioth`）的 **PixelOS 17（20261128）**
打一个带 **KernelSU-Next + SUSFS** 的内核，并重打包成可直接 `fastboot flash boot` 的镜像。

构建全部在 **GitHub Actions** 完成，本地不需要 Android 构建环境。

- 仓库：`ziqianou/pixelos-alioth-ksu`
- ROM：`PixelOS_alioth-17.0-20261128-1319.zip`（`ro.custom.version` 为 `…-20261128-1315`）
- 内核：`4.19.325-cip136-st20-perf-gcffc64d0d561`
  `#1 SMP PREEMPT Sat Nov 28 14:22:56 CET 2026`
- Root：KernelSU-Next 3.4.2；隐藏：SUSFS v2.3.0
- 加固：LTO + CFI + SHADOW_CALL_STACK（与官方内核一致）

---

## 快速开始

### 1. 触发构建

```sh
gh workflow run build.yml --repo ziqianou/pixelos-alioth-ksu --ref main
gh run watch --repo ziqianou/pixelos-alioth-ksu
```

三个输入一般不用改：

| 输入 | 默认值 | 说明 |
| --- | --- | --- |
| `rom_url` | `…/PixelOS_alioth-17.0-20261128-1319.zip` | 用于提取 stock `boot.img` |
| `kernel_src_url` | `…/archive/cffc64d0d561….tar.gz` | stock 内核源码 tarball |
| `jobs` | `4` | `make -j` 并行度 |

一次完整构建约 **25–30 分钟**（CI 还要重新下载 2.8 GB ROM）。

### 2. 下载产物

```sh
gh run download <run-id> --repo ziqianou/pixelos-alioth-ksu -n pixelos-alioth-ksu-<run_number>
```

| 文件 | 内容 |
| --- | --- |
| `boot-ksu.img` | 重打包好的镜像，直接刷入 |
| `kernel/out/arch/arm64/boot/Image` | 裸内核 |
| `kernel/out/System.map` / `.config` | 符号表 / 实际配置 |
| `KernelSU_Next_v3.4.2_33355-release.apk` | 管理器 |
| `SHA256SUMS` | 校验 |

### 3. 刷入

```sh
adb reboot bootloader
fastboot flash boot_b boot-ksu.img    # 槽位按当前系统来
fastboot --set-active=b               # 同时复位 retry 计数，避免槽位降级
fastboot reboot
```

> ⚠️ `fastboot boot <img>` 在这台机器上**是空操作**：返回 `Booting OKAY` 但不会加载传入的
> 镜像，只是重启进分区里的内核。只能用 `flash` 验证。

> ⚠️ 刷完务必 `--set-active`。连续启动失败会把槽位标成 `unbootable`，bootloader 自动切到
> 旧系统槽 → 旧系统配新 `/data` → 无限重启（见「排障」）。

### 4. 验证

```sh
adb shell 'cat /proc/version'                       # 4.19.325-cip136-st20-perf-gcffc64d0d561
adb shell 'su -v'                                   # 3.4.2:KernelSU
adb shell 'su -c "cat /proc/sys/kernel/tainted"'    # 0
adb shell 'su -c "stat -f /system | sed -n 2p"'     # 不是 overlay
adb shell 'getprop ro.custom.version'               # …-20261128-1315
```

---

## 构建是怎么做的

### 源码与二进制对齐

| 层 | 做法 |
| --- | --- |
| 源码 | 固定 `PixelOS-Devices/android_kernel_xiaomi_sm8250` @ `cffc64d0d561`（相对 `f914d0b` 只改 `drivers/scsi/ufs/ufshcd.c`，重新禁用 UFS blk-mq，修随机卡死） |
| vermagic | 覆盖 `localversion-cip/-st` 为 `-cip136`/`-st20`，fragment 里固定 `CONFIG_LOCALVERSION="-perf-gcffc64d0d561"`、关 `LOCALVERSION_AUTO`（tarball 无 `.git`，否则会追加 `+`） |
| 配置 | 直接用从 shipped `boot.img` 用 `extract-ikconfig` 提取的 `config/device.config`（20261128 与 20261112 **逐行一致**） |
| 工具链 | AOSP prebuilt **`clang-r596125`（clang 22.0.2，`main-kernel` 分支）**，与官方发行内核一致 |

> `build.sh` 里的 `clang-r547379`（clang 20.0.0）是维护者本地测试内核用的；官方发行内核用
> `clang-r596125`。两者差异会体现在模块 ABI（`module_layout` CRC）上，所以这里跟发行版走。

`build.sh` 里的 defconfig 链（`vendor/kona-perf_defconfig` + `vendor/xiaomi/*.config`）
**不能照抄**：它打开的 `CONFIG_CRYPTO_LZ4HC=y` 在 shipped 内核里是关闭的，而且该符号在
4.19 这棵树上编不过（`crypto/lz4hc.c` 用上游名 `LZ4HC_DEFAULT_CLEVEL`，
`lib/lz4/lz4hc.h` 只定义 `LZ4HC_CLEVEL_DEFAULT`）。

### 配置

`config/device.config`（shipped 配置）+ `config/ksu.fragment`（叠加）：

```conf
CONFIG_KSU=y
CONFIG_KSU_MANUAL_HOOK=y
CONFIG_KSU_SUSFS=y
CONFIG_LOCALVERSION="-perf-gcffc64d0d561"
# CONFIG_LOCALVERSION_AUTO is not set
CONFIG_KSU_SUSFS_SUS_OVERLAYFS=y     # overlay 挂载对非 root 呈现底层 fs
```

LTO / CFI / SHADOW_CALL_STACK / `FRAME_WARN=4096` 全部沿用 shipped 值。

`SUS_OVERLAYFS` 的 Kconfig 定义在 `ksu/drivers_kernelsu/Kconfig`：上游整合 patch 里只有
`#ifdef` 没有 config 项，不补定义会被 `olddefconfig` 静默丢弃。

### 补丁

| 文件 | 作用 |
| --- | --- |
| `patches/kernelsu-susfs.diff` | KSU-Next 手动 hook 总集成（`fs/susfs.c`、`include/linux/susfs*.h`、execve/open/stat/faccessat/reboot 等 hook） |
| `patches/ksu-newfstat-hook.patch` | Android 17 libbase 按 `fstat(2)` 的 `st_size` 精确读取，需让 KSU 追加的 init.rc 长度可见 |
| `patches/memcg-lru-size-warn.patch` | 4.19 的 `lru_size` 调试检查改 `pr_warn`，避免每次开机 taint（bit 9） |
| `patches/ksu-avc-spoof-hook.patch` | 让 `slow_avc_audit` 把 tsid 传给 KSU，`avc_spoof` 才生效 |
| `patches/no-cpu-taint.patch` | Qualcomm big.LITTLE 特性表每次开机打 `TAINT_CPU_OUT_OF_SPEC`（`tainted=4`）并留 dmesg warning；补丁去掉这两者 |
| `patches/nf-queue-skb-dev-ip-guard.patch` | CIP 的 `nf_queue` 回移在 IP LOCAL_OUT 路径会 `dev_hold()` 到失效的 `skb->dev`，网络切换后 panic；只在 bridge 包上保存/持有 |
| `patches/cap-checkpoint-restore.patch` | 历史补丁，stock 源码已自带，**workflow 不应用** |

### 流水线

1. 清理磁盘、装依赖；
2. 下载 AOSP `clang-r596125` 并加入 `PATH`；
3. 下载源码 tarball（剥顶层目录）；
4. 拷入 `ksu/drivers_kernelsu`，打全部补丁；
5. 合并 `device.config` + `ksu.fragment`，`olddefconfig`，校验关键开关；
6. `make LLVM=1 LLVM_IAS=1 Image`，固定 `KBUILD_BUILD_*` 使 `uname -v` 与 stock 一致；
7. 从 ROM 抽 `boot.img`（`payload-dumper-go`），`mkbootimg` 换 kernel 重打包；
8. 上传镜像、内核、符号表、配置、管理器、校验和。

---

## 仓库结构

```
.github/workflows/build.yml     # 构建 + 重打包
config/device.config            # shipped 内核配置（extract-ikconfig）
config/ksu.fragment             # KSU / vermagic / SUSFS 覆盖
ksu/drivers_kernelsu/           # KernelSU-Next 3.4.2 legacy 源码
patches/                        # 见上表
README.md
```

---

## 已知问题

### 1. `/vendor/lib/modules` 三个模块加载失败（已接受）

```
rmnet_perf: disagrees about version of symbol module_layout
rmnet_shs:  disagrees about version of symbol module_layout
gspca_main: disagrees about version of symbol module_layout
```

`module_layout` 的 CRC 由它的函数签名算出（`kernel/module.c:4543`）：

```c
void module_layout(struct module *mod, struct modversion_info *ver,
                   struct kernel_param *kp, struct kernel_symbol *ks,
                   struct tracepoint * const *tp) { }
EXPORT_SYMBOL(module_layout);
```

排查记录：

| 检查 | 结果 |
| --- | --- |
| 源码提交 | 与发版一致（`cffc64d0d561`） |
| 工具链 | 先 r547379（clang 20）后换成发版用的 r596125（clang 22.0.2）——**都不行** |
| vermagic | 模块与内核完全一致（含 `-gcffc64d0d561`），说明模块与内核对同一次构建 |
| 影响 CRC 的配置 | `MODULE_UNLOAD/SIG/KALLSYMS/TRACEPOINTS/JUMP_LABEL/CFI/LTO/…` 全部一致 |
| KSU/SUSFS 补丁 | 不改 `kernel/module.c`、不改 `include/linux/module.h` |

结论：出包那次构建里 `genksyms` 看到的头文件状态与公开提交不完全一致（与此前发现
`techpack/audio` 有 3 个文件差异吻合）。**无法在用户侧重现**，已接受。

影响：只影响网络性能模块和 UVC 摄像头驱动；开机、通话、数据网络正常。若确实需要，
可在 CI 里增加 `make modules` 用本内核重编这三个模块，再通过 KSU 模块覆盖
`/vendor/lib/modules`（代价是构建时间显著增加）。

### 2. 蓝牙 A2DP 无声音（已修复：换 ADSP 固件）

**2026-12-04 修复**。根因不在 ROM/HAL，而在 **ADSP 固件本身**：把 `modem` 分区
（`/vendor/firmware_mnt`）里的 ADSP 固件从 **2023-06-07** 换成 HyperOS
`OS1.0.6.0.TKHEUXM` 包中的 **2024-05-08** 版本后，aptX HD 播放正常。

- 只替换 `image/adsp.*`（b00–b18、mdt、adspr.jsn、adspua.jsn），**`modem.b*` 未动**，
  基带仍为 CN 版 `2.5.c1-50.1a-14515.23-0607_0624_1c06388e58`；
- 实测：手机 → Linux 主机 PipeWire A2DP sink，aptX HD，主机录音 RMS≈2590；
  连续 3 次停止/重播，`dmesg` 无 ADSP SSR/restart，logcat 无
  `A2DP profile is not ready`；
- 备份、还原和复现步骤：`downloads/alioth/firmware/2024-05-adsp/README.md`
  （含 448 MiB 的 `modem_b` 原始镜像）。
- 给开发组的反馈报告：`docs/reports/2026-12-04-a2dp-adsp-firmware.md`。

修复前的症状：A2DP 每秒 `Stream started/stopped` 抖动，主机收到数字静音，
ADSP 反复重启：

```
adsp subsystem failure reason: err_qdi.c:1038:EX:audio_process:0x1:CC10:0xa4:PC=0xb08c04f4
```

定位过程（2026-11）。逆向 `audio_hw_primary`
（`/vendor/lib64/hw/audio.primary.kona.so`）：

- 报错点是 `start_output_stream`（`.rodata` 0x27000 的格式串，代码 `0x3e04c`），返回
  `-EINVAL`；触发条件是流结构体 `+0x2ac` 的取值不在 `[3, 11]`；
- 该 HAL **只有 compress-offload 一条 A2DP 通路**（`adev_open_output_stream …
  usecase(compress-offload-playback)` + `out_set_parameters: a2dp_sink_address=…`），
  没有 PCM 回退。

| 当时的实验 | 结果 |
| --- | --- |
| offload 关（栈）+ HAL offload 关 | `A2DP profile is not ready` ×291，无声 |
| offload 关（栈）+ HAL offload 开 | 同样报错 ×126，无声 |
| offload 开，手机侧 codec 上限 sbc | 仍协商 aptX HD，ADSP 崩 |
| offload 开，**主机侧只允许 SBC** | `codec_type = 1`（确认 SBC），ADSP **照样崩** |

当时误判为「offload 通路问题、只能等 ROM 修复」；实际换 ADSP 固件即解决。
A2DP 仍不可用时可用 `scrcpy --audio-codec=opus --audio-source=playback` 临时替代。

### 3. 反 root 检测残留

Hunter 6.72 全量扫描后仍有三类：

| 项 | 原因 | 可否修 |
| --- | --- | --- |
| `SELinux Policy Oracle Untrusted` | KSU 改写内核 sepolicy，多探针通道不一致 | ❌ SUSFS 不参与策略生成 |
| `Find Prop Modify Mark`（`ro.boot.verifiedbootstate`） | Play Integrity 需要 `green`，只能 init 后 `resetprop` | ❌ 固有取舍 |
| `Kernel Runtime Consistency` | 同上：prop 是 green、cmdline 是 orange | ❌ 同上 |

已修好：`Kernel Tainted`（`tainted=0`）、`OVERLAYFS_SUPER_MAGIC`（`statfs /system`
返回 `ext3/4`，与隐藏后的 mountinfo 一致）。

### 4. Play Integrity 只有 BASIC

Tricky Store 注入本身是成功的（KeyAttestation 能看到
`Key Attestation CA1 → Droid CA2 → Droid CA3 → TEE/…`，并显示 bootloader 已上锁），但
Google 只给 `MEETS_BASIC_INTEGRITY`——公开流通的 keybox 被静默降级的典型表现。

这类 keybox 现在叶证书只有 **10 天左右**有效期（例如 11-28 → 12-10），到期就要换；
换法：替换 `/data/adb/tricky_store/keybox.xml`（`chmod 600`）后重启。

### 5. Tricky Store OSS v3.1.0 开机不自启

模块的 `service.sh` 是：

```sh
while true; do ./daemon "$MODDIR" || exit 1; sleep 2; done &
```

注入 `keystore2` 失败一次就 `exit 1`，循环直接退出，开机后模块不工作（`pidof
TrickyStoreOSS` 为空）。手动拉起：

```sh
su -c 'cd /data/adb/modules/tricky_store && \
       setsid sh -c "./daemon /data/adb/modules/tricky_store" </dev/null >/dev/null 2>&1 &'
```

注意 `daemon` 必须带模块目录参数，且工作目录要在模块目录里（它用相对路径调用 `./inject`）。

---

## 排障

### 卡第一屏 / 无限重启

```sh
fastboot getvar current-slot
fastboot getvar slot-unbootable:a
fastboot getvar slot-unbootable:b
```

槽位被标记不可启动时 bootloader 会切到另一个槽；若那个槽是旧系统，它撑不起新的 `/data`，
表现就是「第一屏 → 约 20 秒 → 黑屏重启」，此时刷什么内核都没用。恢复：

```sh
fastboot --set-active=b
fastboot flash boot_b <已知可启动的 boot.img>
fastboot reboot
```

### `Automatic_brick_rescue` 会放大故障

该模块（搞机助手生成）在 `post-fs-data` 计数启动次数：等于 2 时 `chmod 000` 掉
`post-fs-data.d`/`service.d` 并禁用所有模块 + `reboot`；**≥4 时每次开机无条件
`reboot`**。一次超时启动就能把设备推进无限重启，`chmod 000` 还会顺带废掉 Zygisk。

```sh
su -c 'touch /data/adb/modules/Automatic_brick_rescue/disable'
su -c 'echo 0 > /data/adb/modules/Automatic_brick_rescue/Number_of_starts.log'
```

建议排查完直接卸载。

### Zygisk 注入失败 / LSPosed 失效

症状：`/data/adb/zygisksu/.abort_msg` 是 `❌ Last injection failed!` 或
`❌ Module files corrupted`，无 `zn-*` 进程。先查脚本权限（上面的 `chmod 000` 后遗症）：

```sh
su -c 'chmod 755 /data/adb/post-fs-data.d/*.sh /data/adb/service.d/*.sh'
su -c 'mv /data/adb/modules/zygisksu/disable /data/local/tmp/ 2>/dev/null; reboot'
```

Tricky Store 报 `verify1 failed / unverified!` 时，用同版本官方包
`ksud module install Tricky-Store-*.zip` 干净重装。

### 开机脚本里改属性要注意阶段

- `persist.*` 必须用 `setprop`：`resetprop -n` 只写内存，属性服务随后会从
  `/data/property` 恢复旧值；
- `post-fs-data.d` 阶段属性服务可能还没就绪，`setprop` 会静默失败；需要早于应用启动
  又晚于属性服务时，用 `service.d`；
- `vendor.audio.*` 这类非 persist 属性用 `resetprop -n` 即可。

### 不要在启动早期改 `androidboot.verifiedbootstate`

试过在内核 `setup_arch` 里改写 `boot_command_line` 与 `/chosen/bootargs`，让 init 原生
设置 `ro.boot.*`，结果**卡第一屏**：这些参数决定 init 是否走 locked/AVB 校验流程，太早
改成 locked 会校验失败。只能在 init 之后用 `resetprop` 改。

同理，SUSFS 的 `spoof_cmdline=1` 会只改 `/proc/cmdline` 而改不到
`/proc/device-tree/chosen/bootargs`，两者不一致反而会被检测器抓到，建议保持关闭。

### SUSFS 版本说明

官方 4.19 分支停在 **v1.5.5**（2025-02），本仓库集成的 **v2.3.0** 更新。不要试图「升级」
到上游 4.19 分支；另外本 patch 里 `AUTO_ADD_SUS_*` 只有声明没有实现，打开会链接失败。

---

## OTA 之后

PixelOS 更新会覆盖 `boot` 分区，需要重新构建并刷入：

1. 用新 ROM 的 zip URL 重跑 workflow，并把 `kernel_src_url` 换成新提交；
2. 更新 `config/ksu.fragment` 的 `CONFIG_LOCALVERSION`、workflow 里的
   `localversion-*`、`kernel.release` 校验值和 `KBUILD_BUILD_TIMESTAMP`；
3. 如果 shipped `.config` 有变化，同步更新 `config/device.config`；
4. 安装 OTA 后（不要先重启），把新 `boot-ksu.img` 刷到**将要启动的槽**：

   ```sh
   adb reboot bootloader
   fastboot flash boot_a boot-ksu.img   # 槽位以 getvar current-slot 为准
   fastboot --set-active=a
   fastboot reboot
   ```

> KernelSU 管理器的 "install to inactive slot" 对内置 KSU 无效。

---

## 参考与致谢

- 内核源码：[PixelOS-Devices/android_kernel_xiaomi_sm8250](https://github.com/PixelOS-Devices/android_kernel_xiaomi_sm8250)
- Root：[KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next)
- 隐藏：[SUSFS](https://gitlab.com/simonpunk/susfs4ksu) / [susfs4ksu 模块](https://github.com/sidex15/ksu_module_susfs)
- 重打包：[payload-dumper-go](https://github.com/ssut/payload-dumper-go)、[mkbootimg](https://android.googlesource.com/platform/system/tools/mkbootimg)
- ROM：[PixelOS](https://pixelos.net/)（alioth 维护者 Tkiliay）
