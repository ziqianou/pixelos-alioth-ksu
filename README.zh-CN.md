# 给 PixelOS alioth 的 KernelSU-Next + SUSFS 内核

[English](README.md) | **简体中文**

为运行 **PixelOS 17** 的小米 Redmi K40 / POCO F3 / Mi 11X（`alioth`）构建
**KernelSU-Next + SUSFS** 内核，全程在 GitHub Actions 完成。

流水线使用与 PixelOS 发行内核相同的源码、配置和工具链编译内核，然后把新的
`Image` 重打包进 stock `boot.img`。产物是普通 boot 镜像，可直接
`fastboot flash boot`，本地不需要 Android 构建环境。

[![Build](https://github.com/ziqianou/pixelos-alioth-ksu/actions/workflows/build.yml/badge.svg)](https://github.com/ziqianou/pixelos-alioth-ksu/actions/workflows/build.yml)

## 特性

- **与官方内核对齐** —— 相同的 PixelOS 内核源码提交、从 stock `boot.img`
  提取的 `.config`，以及相同的 AOSP clang 预编译工具链。
- **KernelSU-Next 3.4.2**（手动 hook 模式）+ **SUSFS 2.3.0**。
- **f2fs checkpoint 修复** —— 清除 `checkpoint=disable` 失败后残留的内存态
  `SBI_CP_DISABLED`；否则删除文件后空间可能一直显示占用，直到重启。
- **重打包 stock boot 镜像** —— `mkbootimg` 只替换内核，boot 镜像头和
  vendor boot 保持不变。
- **无需本地工具链** —— 一次 workflow 运行约 **25–30 分钟**。
- **可复现的产物** —— `boot-ksu.img`、裸 `Image`、`System.map`、`.config`、
  KernelSU 管理器 APK 和 `SHA256SUMS`。

## 验证环境

| 组件 | 版本 |
| --- | --- |
| ROM | PixelOS 17.0 `20261208`（alioth） |
| 内核 | `4.19.325-cip136-st20-perf-gcffc64d0d561` |
| 工具链 | AOSP `clang-r596125`（clang 22.0.2） |
| KernelSU-Next | 3.4.2 |
| SUSFS | 2.3.0 |

## 前置条件

- 已解锁 bootloader、已安装 PixelOS 17 的 `alioth` 设备。
- 刷机电脑上有 `adb` 和 `fastboot`。
- GitHub 账号。fork 后需要打开一次 **Actions** 标签页以启用 workflow。
- 可选：[GitHub CLI](https://cli.github.com/)（`gh`）。

## 快速开始

### 1. 构建

fork 仓库，然后在你的 fork 里触发 workflow：

```sh
gh workflow run build.yml --repo <your-user>/pixelos-alioth-ksu --ref main
gh run watch --repo <your-user>/pixelos-alioth-ksu
```

输入通常不用改：

| 输入 | 默认值 | 说明 |
| --- | --- | --- |
| `rom_url` | `…/PixelOS_alioth-17.0-20261208-1433.zip` | 用于提取 stock `boot.img` 的 ROM zip |
| `kernel_src_url` | `…/archive/cffc64d0d561….tar.gz` | 内核源码 tarball，会剥掉顶层目录 |
| `jobs` | `4` | `make -j` 并行度 |
| `debug` | `false` | 应用临时的 f2fs inode 诊断（仅开发用） |

### 2. 下载

```sh
gh run download <run-id> --repo <your-user>/pixelos-alioth-ksu \
  -n pixelos-alioth-ksu-<run_number>
```

| 文件 | 内容 |
| --- | --- |
| `boot-ksu.img` | 重打包好的 boot 镜像，可直接刷入 |
| `kernel/out/arch/arm64/boot/Image` | 裸内核 |
| `kernel/out/System.map` / `.config` | 符号表 / 实际配置 |
| `KernelSU_Next_v3.4.2_33355-release.apk` | KernelSU 管理器 |
| `SHA256SUMS` | 校验和 |

### 3. 刷入

```sh
adb reboot bootloader
fastboot getvar current-slot
fastboot flash boot_b boot-ksu.img    # 用上面查到的槽位
fastboot --set-active=b               # 同时复位 retry 计数
fastboot reboot
```

> **`fastboot boot <img>` 在 alioth 上是空操作。** 它返回 `Booting OKAY`，
> 但启动的仍是分区里已有的内核；验证只能靠刷入。

> **刷完务必执行 `--set-active`。** 连续启动失败会把槽位标成
> `unbootable`，bootloader 随后回退到另一个槽；如果那个槽还是旧系统，
> 设备会陷入无限重启。实验前先保留当前槽的已知可启动 `boot.img`。

> KernelSU 管理器的 “install to inactive slot” 对内置 KSU 内核无效，
> 请直接用 fastboot 刷镜像。

### 4. 验证

```sh
adb shell 'cat /proc/version'                       # …-perf-gcffc64d0d561
adb shell 'su -v'                                   # 3.4.2:KernelSU
adb shell 'su -c "cat /proc/sys/kernel/tainted"'    # 0
adb shell 'su -c "stat -f /system | sed -n 2p"'     # 不是 overlay
adb shell 'getprop ro.custom.version'               # PixelOS 版本
```

## 实现原理

### 源码、配置与工具链

| 层 | 做法 |
| --- | --- |
| 源码 | 固定 `PixelOS-Devices/android_kernel_xiaomi_sm8250` @ `cffc64d0d561`；相对 `f914d0b` 只改了 `drivers/scsi/ufs/ufshcd.c`，重新禁用 UFS blk-mq 修随机卡死 |
| 配置 | `config/device.config`，用 `extract-ikconfig` 从 stock `boot.img` 提取，**不用** `build.sh` 的 defconfig 链 |
| 工具链 | AOSP 预编译 **`clang-r596125`**（clang 22.0.2，`main-kernel` 分支），与发行内核一致 |
| 重打包 | `payload-dumper-go` 提取 stock `boot.img`；`mkbootimg` 只把内核换成新编出的 `Image` |

`build.sh` 的 defconfig 链（`vendor/kona-perf_defconfig` 加
`vendor/xiaomi/*.config`）是**故意不用**的：它会打开
`CONFIG_CRYPTO_LZ4HC=y`，而 shipped 内核里这个选项是关闭的，并且它在这棵
4.19 树上编不过（`crypto/lz4hc.c` 用上游名 `LZ4HC_DEFAULT_CLEVEL`，
`lib/lz4/lz4hc.h` 只定义 `LZ4HC_CLEVEL_DEFAULT`）。

### vermagic 与 banner

stock 内核靠 `CONFIG_LOCALVERSION_AUTO` 得到 `-perf-g<sha>`。源码 tarball
没有 `.git`，所以构建时显式固定同一个字符串：

```conf
CONFIG_LOCALVERSION="-perf-gcffc64d0d561"
# CONFIG_LOCALVERSION_AUTO is not set
```

workflow 还会把 `localversion-cip` / `localversion-st` 写成 `-cip136` /
`-st20`，并设置 `KBUILD_BUILD_USER`、`KBUILD_BUILD_HOST` 和
`KBUILD_BUILD_TIMESTAMP`，使 `uname -v` 与发行内核一致。

### 配置 fragment

`config/device.config`（shipped 配置）与 `config/ksu.fragment` 合并：

```conf
CONFIG_KSU=y
CONFIG_KSU_MANUAL_HOOK=y
CONFIG_KSU_SUSFS=y
CONFIG_LOCALVERSION="-perf-gcffc64d0d561"
# CONFIG_LOCALVERSION_AUTO is not set
CONFIG_KSU_SUSFS_SUS_OVERLAYFS=y     # overlay 挂载对非 root 呈现底层 fs
```

LTO、CFI、SHADOW_CALL_STACK 和 `FRAME_WARN=4096` 全部沿用 shipped 值。

`SUS_OVERLAYFS` 的 Kconfig 项定义在 `ksu/drivers_kernelsu/Kconfig`：整合
patch 里只有 `#ifdef` 检查，没有这个 Kconfig 项时 `olddefconfig` 会静默
丢弃该选项。

### 补丁

| 文件 | 作用 |
| --- | --- |
| `patches/kernelsu-susfs.diff` | KernelSU-Next 手动 hook 整合：`fs/susfs.c`、`include/linux/susfs*.h`，以及 execve/open/stat/faccessat/reboot 等 hook |
| `patches/ksu-newfstat-hook.patch` | Android 17 libbase 会精确读取 `fstat(2)` 的 `st_size`；让 KSU 追加的 `init.rc` 长度可见 |
| `patches/memcg-lru-size-warn.patch` | 把 4.19 的 `lru_size` 调试检查改成 `pr_warn`，避免开机时内核被 taint |
| `patches/ksu-avc-spoof-hook.patch` | 把 `slow_avc_audit` 的 `tsid` 传给 KernelSU，使 `avc_spoof` 生效 |
| `patches/no-cpu-taint.patch` | 去掉 Qualcomm 大小核特性表引起的 `TAINT_CPU_OUT_OF_SPEC` 警告和 taint |
| `patches/nf-queue-skb-dev-ip-guard.patch` | 修网络切换后的 panic：CIP 的 `nf_queue` 回移在 IP `LOCAL_OUT` 路径会持有已失效的 `skb->dev`；只对 bridge 包持有 |
| `patches/f2fs-clear-cp-disabled-on-failure.patch` | `checkpoint=disable` 写 checkpoint 失败时清除失效的内存态 `SBI_CP_DISABLED`，并在 remount 时恢复 checkpoint；否则 `statfs()` 会一直把已删除的块当作占用，直到重启 |
| `patches/f2fs-inode-debug.patch` | 仅开发用的 f2fs inode 引用诊断；只有 `debug` 输入为 `true` 时才应用 |
| `patches/cap-checkpoint-restore.patch` | 历史补丁；stock 源码已自带，workflow **不应用** |

### 流水线

1. 清理磁盘、安装构建依赖。
2. 下载 AOSP `clang-r596125` 预编译工具链。
3. 下载并解压内核源码 tarball。
4. 拷入 `ksu/drivers_kernelsu`，应用全部补丁。
5. 合并 `device.config` 与 `ksu.fragment`，跑 `olddefconfig`，校验关键开关。
6. 用 `LLVM=1 LLVM_IAS=1` 和固定的 `KBUILD_BUILD_*` 编译 `Image`。
7. 从 ROM 提取 stock `boot.img`，换内核重打包。
8. 上传镜像、内核、符号表、配置、管理器 APK 和校验和。

## 适配新的 PixelOS 版本

1. 用新的 ROM zip URL 和对应的内核源码提交运行 workflow（或更新
   `.github/workflows/build.yml` 里的默认值）。
2. 把 `config/ksu.fragment` 里的 `CONFIG_LOCALVERSION` 改成
   `-perf-g<新 short sha>`。
3. 更新 workflow 里的 `localversion-cip` / `localversion-st`、
   `kernel.release` 断言和 `KBUILD_BUILD_TIMESTAMP`，使 vermagic 和
   `uname -v` 与新 stock 内核一致。
4. 如果 shipped `.config` 有变化，从新 `boot.img` 重新生成
   `config/device.config`：

   ```sh
   kernel/scripts/extract-ikconfig boot.img > config/device.config
   ```

5. 重新确认所有补丁仍能应用；已经进入上游的补丁要调整或删除。
6. 安装 OTA 后，把新镜像刷到**将要启动的槽**，然后再重启：

   ```sh
   adb reboot bootloader
   fastboot getvar current-slot
   fastboot flash boot_a boot-ksu.img   # 用上面查到的槽位
   fastboot --set-active=a
   fastboot reboot
   ```

OTA 会替换 `boot` 分区并切换槽位，但不会动 `modem` 固件和 `/data`，所以
用户数据会保留。不过 `modem` 分区是**按槽独立**的：切换槽位后要重新检查
ADSP hash（见下文“A2DP 无声”），需要时把固件修复写到新的当前槽。

## 仓库结构

```
.github/workflows/build.yml     # 构建、重打包、上传
config/device.config            # shipped 内核配置（extract-ikconfig）
config/ksu.fragment             # KernelSU / vermagic / SUSFS 覆盖
ksu/drivers_kernelsu/           # KernelSU-Next 3.4.2 legacy 源码
patches/                        # 内核补丁（见上）
docs/reports/                   # 分析报告与上游反馈
LICENSE                         # GPL-2.0
README.md                       # 英文
README.zh-CN.md                 # 本文件
```

## 说明与已知问题

### 1. vendor 模块 `module_layout` 不匹配

三个 vendor 模块加载失败：

```
rmnet_perf: disagrees about version of symbol module_layout
rmnet_shs:  disagrees about version of symbol module_layout
gspca_main: disagrees about version of symbol module_layout
```

`module_layout` 的 CRC 覆盖 `struct module`、`struct modversion_info`、
`struct kernel_param`、`struct kernel_symbol` 和 `struct tracepoint` 的布局
（`kernel/module.c:4543`）。针对发行版内核逐项核对过：

| 检查 | 结果 |
| --- | --- |
| 源码提交 | 与发行版一致（`cffc64d0d561`） |
| 工具链 | `clang-r547379`（20.0.0）和发行版 `clang-r596125`（22.0.2）都试过，仍不匹配 |
| vermagic | 完全一致（含 `-gcffc64d0d561`） |
| 影响 CRC 的配置 | `MODULE_UNLOAD`、`MODULE_SIG`、`KALLSYMS`、`TRACEPOINTS`、`JUMP_LABEL`、CFI、LTO 等全部一致 |
| KSU/SUSFS 补丁 | 不改 `kernel/module.c` 和 `include/linux/module.h` |

也就是说，发行构建时 `genksyms` 看到的头文件状态与公开提交不同（与
`techpack/audio` 三个文件的差异吻合），无法从公开树复现。

影响仅限网络性能模块和 UVC 摄像头驱动；开机、通话、移动数据不受影响。
如果确实需要，可以在 CI 里用 `make modules` 编出这些 `.ko`，再通过
KernelSU 模块覆盖。

### 2. alioth 的 A2DP 无声：ADSP 固件过旧

症状：A2DP 能连上但没声音，音频 HAL 报 `A2DP profile is not ready`，
ADSP 反复崩溃/重启：

```
adsp subsystem failure reason:
  err_qdi.c:1038:EX:audio_process:0x1:CC10:0xa4:PC=0xb08c04f4
```

根因是 **`modem` 分区**里的 ADSP 固件（`/vendor/firmware_mnt/image/adsp.*`），
它**不属于 ROM，也不在 OTA payload 里**。较旧的 MIUI/HyperOS 固件
（2023-06）带的 ADSP 有 bug；换成 HyperOS `OS1.0.6.0.TKHEUXM` 里的
2024-05 版本后恢复正常。

只需要替换 ADSP 文件，`modem.b*` 和基带保持不动。`modem` 分区是**按槽
独立**的（`modem_a` / `modem_b`），`/vendor/firmware_mnt` 始终是当前槽
的那一份。OTA 切换槽位后，新槽可能仍是 2023-06 旧 ADSP，即使另一个槽已经
修过；每次切换后都要检查 hash，必要时对当前槽重新写入。ADSP 文件在电脑上时：

```sh
adb push adsp_new/. /data/local/tmp/adsp_new/
adb shell su -c 'mount -o remount,rw /vendor/firmware_mnt'
adb shell su -c 'cp /data/local/tmp/adsp_new/adsp.* /vendor/firmware_mnt/image/ && sync'
adb shell su -c 'sha256sum /vendor/firmware_mnt/image/adsp.b11'   # 68de5983…
adb shell su -c 'mount -o remount,ro /vendor/firmware_mnt'
adb reboot
```

重启后确认：

```
subsys-pil-tz 17300000.qcom,lpass: adsp: Brought out of reset
```

完整分析、固件 hash、备份与还原步骤见
[`docs/reports/2026-12-04-a2dp-adsp-firmware.md`](docs/reports/2026-12-04-a2dp-adsp-firmware.md)。

### 3. SUSFS 版本

上游 4.19 的 SUSFS 已停更（v1.5.5，2025-02），本仓库集成的是 v2.3.0。
不要“升级”到上游 4.19 分支；另外本 patch 里的 `AUTO_ADD_SUS_*` 只有声明
没有实现，打开会链接失败。

### 4. AVB 与 `verifiedbootstate`

不要在启动早期从内核伪造 `androidboot.verifiedbootstate`（例如在
`setup_arch` 里改 `boot_command_line` 或 `/chosen/bootargs`）。这些值决定
init 是否走 locked/AVB 校验流程；太早设置会卡在第一屏。请在 init 之后从
用户空间改 `ro.boot.*`。

同理，SUSFS 的 `spoof_cmdline=1` 最好保持关闭：它只改 `/proc/cmdline`，
改不到 `/proc/device-tree/chosen/bootargs`，两者不一致反而会被检测到。

### 5. 删除文件后 f2fs 空间不回收

症状：删除文件后 `df` 不增长；`gc_urgent`、`fstrim`、`drop_caches` 都没用；
重启后空间才回来。

#### 已修复：SUSFS `vfs_statx()` 路径引用泄漏

20261208 上可稳定复现的根因是 SUSFS 集成里的引用泄漏：`vfs_statx()` 只在
`CONFIG_KSU_SUSFS_SUS_MOUNT` 的 `#else` 分支调用 `path_put(&path)`。
`SUS_MOUNT=y` 时，每次 `stat`/`fstatat`/`statx` 都会泄漏一个 mount + dentry
引用；泄漏的 dentry 让已 unlink 的 f2fs inode 无法 evict，块一直占着直到
重启。shell 和 root 删除都能复现，而 stock PixelOS 内核会立即回收同样的
256 MiB。workflow 的 `debug` 输入（`f2fs-inode-debug.patch`）显示了持久的
dentry 引用且没有 f2fs evict。修复方式是在 `#ifdef` 之后始终调用
`path_put()`（commit `dd55e7e`）；现在 shell 和 root 删除 256 MiB 都会立即
回收。

#### 仍存在：fs_mgr/vold checkpoint 状态

另外还有一个独立的用户空间 checkpoint 状态：`fs_mgr` 因为
`vdc checkpoint needsCheckpoint` 返回 true 而给 `/data` 加上
`checkpoint=disable`，但 `vold` 的 `cp_prepareCheckpoint` 并不总是把
`isCheckpointing` 置为 true，随后 `cp_commitChanges` 打印：

```text
Checkpoint: NOT COMMITTING CHECKPOINT BECAUSE isCheckpointing == false
```

内核可能接着打印 `checkpoint=enable has some unwritten data`，
`f2fs_statfs()` 会继续减去 `sbi->unusable_block_count`，删除的块要等到下次
checkpoint 或重启才释放。这不是上面的路径泄漏，修复应在用户空间
（fstab/`fs_mgr`/`vold`，例如去掉 `checkpoint=fs` 或等待 checkpoint
成功 prepare）。

检查状态：

```sh
adb shell su -c 'cat /sys/fs/f2fs/dm-45/stat/sb_status'
adb shell su -c 'cat /sys/fs/f2fs/dm-45/stat/cp_status'
adb shell su -c 'cat /sys/fs/f2fs/dm-45/unusable'
```

两个文件都是十六进制输出（`%lx`/`%x`）。按十六进制读：
`SBI_CP_DISABLED` 是 `0x100`，所以 `0x401`/`0x481` **没有**置这个位。
异常状态是 `0x100` 已置，但 `/proc/mounts` 里没有 `checkpoint=disable`，
`cp_status` 里也没有 `CP_DISABLED_FLAG`（`0x1000`）。未启用
`checkpoint=disable` 时，`unusable` 是另一套计算出来的估算值；GC 把它降下去
不会改变 statfs。

`patches/f2fs-clear-cp-disabled-on-failure.patch` 会在失败路径清掉
`SBI_CP_DISABLED` 和 unusable 计数，并在 remount 时如果挂载参数表示
checkpoint 应该开启，就重新开启。未打补丁的内核只能重启（或做一次重新开启
checkpoint 的 remount）来恢复这个失败状态。

完整调查与给开发者的报告：
[`docs/reports/2026-12-06-alioth-checkpoint-vold.md`](docs/reports/2026-12-06-alioth-checkpoint-vold.md)。

### 6. SUS_PATH 查找导致 dentry LRU 链表损坏（已修复）

SUSFS 的 `walk_component()` hook 在 `lookup_fast()` 赋值之前读取了
`path.dentry`。`lookup_fast()` 丢弃 SUS path dentry 时返回 0，但没有写入
`path`；栈上残留的非 NULL 值会跳过 `lookup_slow()`，随后野指针进入
`follow_managed()`/`dput()`，破坏 dentry LRU 链表：

```text
list_del corruption...
kernel BUG at lib/list_debug.c:61
__dentry_kill -> dentry_kill -> dput -> path_openat -> do_sys_open
```

修复：把 `walk_component()` 的局部 path 初始化为
`{ .dentry = NULL, .mnt = NULL }`（commit `fbeb4e1`），
`lookup_fast()` 没返回 dentry 时会走 slow lookup。已用 `/system`、
`/vendor`、`/product`、`/data/app` 和 GMS 数据路径反复压测，未再复现
panic。

## 排障

### 无限重启 / 槽位不可启动

```sh
fastboot getvar current-slot
fastboot getvar slot-unbootable:a
fastboot getvar slot-unbootable:b
```

槽位被标记 `unbootable` 后，bootloader 会回退到另一个槽。如果那个槽是旧
系统，它撑不起新的 `/data`，设备会卡在第一屏后反复重启。用已知可启动的
镜像恢复：

```sh
fastboot --set-active=b
fastboot flash boot_b <known-good-boot.img>
fastboot reboot
```

### 新源码树构建失败

先确认补丁仍能应用，再检查 workflow 里的 `kernel.release` 断言是否与新的
`CONFIG_LOCALVERSION` 匹配。如果新 shipped 配置多了选项，从新 `boot.img`
重新生成 `config/device.config`。

### 重复模块 daemon / `system_server` 崩溃

如果 `lspd` 或 `zn-daemon` 出现两份（第二个 `ppid=1`），并且 LSPosed 在开机
时报 `DeadObjectException` / `map::at: key not found`，先检查
`/data/adb/service.d`，不要先怀疑内核或 LSPosed。类似
`00-ksu-services.sh` 的脚本如果执行

```sh
setsid sh /data/adb/modules/zygisk_lsposed/service.sh
```

会和 KernelSU `on_services` 的启动重复，两个 daemon 竞争导致
`system_server` abort。删掉重复的 `setsid` 行并重启。不要在模块的
`service.sh` 里加锁：这个 ROM 上第二次执行可能才是环境可用的那次，挡住它
会导致完全没有 `lspd`。

HMA-OSS 显示 `Sick mode - Disabled hooks` 表示还装着旧 HMA/HMAL，卸载旧包
后重启即可。Play Integrity 和 keybox 不在本仓库范围内。

## 范围

本仓库只负责构建内核和 boot 镜像。Root 管理器模块、Play Integrity/keybox
配置以及其他设备特定调整属于用户配置，不在本仓库范围内。

## 参考与致谢

- 内核源码：[PixelOS-Devices/android_kernel_xiaomi_sm8250](https://github.com/PixelOS-Devices/android_kernel_xiaomi_sm8250)
- Root：[KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next)
- 隐藏：[SUSFS](https://gitlab.com/simonpunk/susfs4ksu) / [susfs4ksu 模块](https://github.com/sidex15/ksu_module_susfs)
- 重打包：[payload-dumper-go](https://github.com/ssut/payload-dumper-go)、[mkbootimg](https://android.googlesource.com/platform/system/tools/mkbootimg)
- ROM：[PixelOS](https://pixelos.net/)，alioth 维护者 Tkiliay

## 许可证

本仓库中的构建脚本、配置和内核补丁使用 **GNU General Public License
version 2** 许可证，详见 [LICENSE](LICENSE)。

Linux 内核源码和仓库内附带的 KernelSU-Next 内核驱动保留各自的上游许可证；
驱动许可证见 `ksu/drivers_kernelsu/LICENSE`。

## 联系方式

- Issues：<https://github.com/ziqianou/pixelos-alioth-ksu/issues>
- 邮箱：<Samuelziqianou@gmail.com>
- GitHub：[@ziqianou](https://github.com/ziqianou)
