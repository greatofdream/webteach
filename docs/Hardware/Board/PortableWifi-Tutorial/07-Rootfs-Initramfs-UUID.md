# 第 7 章 rootfs、initramfs 与 UUID

## 本章目标

本章讨论 Linux 根文件系统的挂载过程。读者应理解：

1. rootfs、initramfs 和根分区的区别；
2. 内核在没有 initramfs 时如何挂载 `root=`；
3. 为什么 `root=UUID=...` 在无 initramfs 时会失败；
4. 当前 Debian rootfs 为什么使用 `/dev/mmcblk0p14`；
5. 社区 Debian initramfs 与自制内核组合失败的原因边界；
6. 如何设计未来的最小 initramfs 方案。

---

## 7.1 三个容易混淆的概念

### 7.1.1 rootfs

rootfs 是内核启动后挂载的根文件系统，包含：

```text
/bin /sbin /etc /lib /usr /var /dev /proc /sys ...
```

当前实验的 rootfs 是 Debian 12.1，位于 eMMC 分区：

```text
/dev/mmcblk0p14
ext4
UUID 239798af-b82a-4547-b4d4-448ab8335552
```

### 7.1.2 initramfs

initramfs 是一个在内存中展开的临时根文件系统。它通常包含：

- `/init`；
- 存储、文件系统、加密等模块；
- `udev`/`blkid`；
- 挂载根分区并 `switch_root` 的脚本。

内核先执行 initramfs 的 `/init`，由它找到并挂载真正的 rootfs，然后切换到真正的根。

### 7.1.3 ramdisk

“ramdisk”在 boot.img 语境中通常指 initramfs 镜像。严格来说，现代 Linux 使用 initramfs（cpio 归档），不是老式的块设备 ramdisk。

本教材统一使用“initramfs”指代 boot.img 中的 ramdisk 内容。

---

## 7.2 内核如何找到根文件系统

### 7.2.1 没有 initramfs

如果 boot.img 的 ramdisk 中没有 `/init`，内核不会执行 initramfs 用户空间，而是直接根据 cmdline 的 `root=` 挂载根分区。

流程：

```text
内核初始化
  → 探测存储控制器
    → 识别块设备
      → 解析分区表
        → 根据 root= 找到分区
          → 挂载文件系统
            → 执行 /sbin/init
```

当前稳定方案就是这条路径：

```text
root=/dev/mmcblk0p14
rootfstype=ext4
rootwait
```

### 7.2.2 有 initramfs

如果 ramdisk 中存在可执行的 `/init`，内核先执行它。典型 initramfs 脚本会：

```text
加载存储/文件系统模块
  → 等待设备
    → 用 blkid 解析 UUID
      → 挂载真实 rootfs
        → switch_root
          → 执行真实 rootfs 的 /sbin/init
```

因此，UUID 解析通常发生在 initramfs 的用户空间，而不是内核的 `root=` 解析阶段。

### 7.2.3 两种路径的对比

| 项目 | 无 initramfs | 有 initramfs |
| --- | --- | --- |
| 根设备 | 内核直接解析 `root=` | initramfs 脚本解析 |
| UUID | 通常不支持 | 支持 |
| 必需驱动 | 必须内建 | 可放在 initramfs |
| 复杂度 | 低 | 高 |
| 适用场景 | 存储驱动内建、分区固定 | 复杂存储、加密、LVM、UUID |

---

## 7.3 为什么 `root=UUID` 会失败

### 7.3.1 失败日志

在没有可执行 initramfs 的情况下使用：

```text
root=UUID=239798af-b82a-4547-b4d4-448ab8335552
```

内核可能报：

```text
VFS: Cannot open root device "UUID=239798af-b82a-4547-b4d4-448ab8335552"
or unknown-block(0,0)
```

随后 panic。

### 7.3.2 原因

内核的 `root=` 解析主要面向设备节点或可识别的设备标识。文件系统 UUID 位于 ext4 超级块中，内核在“尚未挂载文件系统”时无法通过 UUID 直接定位块设备。

在本实验的内核/配置下，`root=UUID=...` 没有被直接解析。必须由 initramfs 中的 `blkid`、udev 或类似工具完成：

```text
读取分区
  → 读取文件系统超级块
    → 比较 UUID
      → 得到 /dev/mmcblk0pX
        → mount
```

### 7.3.3 结论

```text
root=UUID=... 需要 initramfs 或等价的用户空间解析。
```

这不是“UUID 写错了”，也不是“ext4 驱动缺失”。即使 UUID 完全正确，没有解析者也无法挂载。

---

## 7.4 当前稳定方案：直接挂载 p14

### 7.4.1 当前 cmdline

```text
earlycon=msm_serial_dm,0x78b0000
root=/dev/mmcblk0p14
rootfstype=ext4
console=ttyMSM0,115200
no_framebuffer=true
rw
rootwait
ignore_loglevel
keep_bootcon
loglevel=8
maxcpus=1
fw_devlink=off
```

### 7.4.2 为什么能用

因为当前内核已内建：

```text
CONFIG_MMC=y
CONFIG_MMC_BLOCK=y
CONFIG_MMC_SDHCI=y
CONFIG_MMC_SDHCI_MSM=y
CONFIG_EXT4_FS=y
CONFIG_EFI_PARTITION=y
```

内核无需加载模块即可识别 eMMC、解析 GPT、挂载 ext4。

### 7.4.3 为什么用 p14

当前 Linux 分区视图中：

```text
/dev/mmcblk0p14  → Debian rootfs，ext4，约 3.3GB
```

注意：

- Linux 的 `/dev/mmcblk0p13` 不是这个 rootfs；
- LK 串口的 `wrp0p13` 是 0-based 名称，对应 Linux 的 `mmcblk0p14`；
- 其他设备的 p14 可能是完全不同的分区。

因此，p14 只对当前 GPT 有效。

### 7.4.4 rootfstype 与 rootwait

```text
rootfstype=ext4
```

明确指定文件系统类型，避免内核自动探测失败。

```text
rootwait
```

让内核等待根设备出现。eMMC 探测可能晚于 VFS 初始化，没有 `rootwait` 时可能过早报“找不到 root”。

---

## 7.5 空 ramdisk 的含义

当前 `boot_debian_p14.img` 的 ramdisk 是空 cpio/gzip 流：

```text
empty.cpio.gz
大小 91 字节
```

它不包含 `/init`，因此：

- 内核不会执行 initramfs 用户空间；
- 内核直接按 `root=` 挂载；
- UUID 无法被解析；
- 但 `/dev/mmcblk0p14` 可以直接使用。

空 ramdisk 不是错误配置，而是“无 initramfs”的明确表达。

---

## 7.6 社区 Debian initramfs 实验

### 7.6.1 来源与尺寸

社区 Debian boot 包中包含 initramfs：

```text
压缩：zstd
压缩大小：6,223,838 字节
解压后 cpio：18,663,424 字节
```

主机上验证：

```bash
zstd -t ramdisk
zstd -d ramdisk -o initramfs.cpio
file initramfs.cpio
```

结果为合法的 cpio 归档，包含 `/init`。

### 7.6.2 重打包

为使内核支持更广泛的压缩格式，曾将 cpio 重新 gzip：

```bash
gzip -9 -c initramfs.cpio > community-initramfs.cpio.gz
```

生成：

```text
community-initramfs.cpio.gz  约 6.2MB
```

再与自定义内核、DTB 打包：

```text
boot_debian_uuid.img
大小约 9.1MB
cmdline: root=UUID=239798af-b82a-4547-b4d4-448ab8335552
```

### 7.6.3 结果

该镜像在 6.16 内核上启动时，在早期阶段触发 Oops。观察到的问题包括：

- `map_write` 相关异常；
- 发生在 `kthreadd`/内核线程创建附近；
- 未到达稳定的 systemd 用户空间；
- 同一内核使用空 ramdisk、直接挂载 p14 时可以启动。

因此：

```text
rootfs 和 UUID 本身仍是好的；
失败发生在“6.16 内核 + 社区 initramfs”这条启动路径。
```

### 7.6.4 不能直接归因的因素

以下解释都不充分：

| 解释 | 为什么不充分 |
| --- | --- |
| “UUID 写错了” | 同一 UUID 在 p14 上正确；失败发生在挂载前 |
| “initramfs 文件损坏” | `zstd -t` 通过，cpio 合法，`/init` 存在 |
| “rootfs 坏了” | 空 ramdisk 直接挂载 p14 成功 |
| “缺少 6.4 模块” | 缺模块通常产生用户空间错误，不会直接造成内核 Oops |
| “Debian 版本不兼容” | 失败在内核空间，早于 Debian 用户空间 |

### 7.6.5 可能的根因范围

目前只能把根因限定在以下范围：

1. 大尺寸 initramfs 解压/页表/内存布局问题；
2. 6.16 内核配置中的某个选项触发核心内存破坏；
3. lk2nd 加载地址与 initramfs 大小之间的重叠；
4. 早期实验中的随机内存/供电/DDR 问题；
5. `fw_devlink`/DTB 依赖环与 initramfs 路径的交互。

这些是 **推断**，不是已验证结论。

### 7.6.6 当前处置

- 不重复“社区 6.4 initramfs + 6.16 内核”组合；
- 稳定方案使用空 ramdisk + p14；
- 若继续研究，必须一次只改一个变量，并保留串口日志；
- 优先构建与当前内核匹配的最小 initramfs，而不是复用 6.4 用户空间。

---

## 7.7 最小 initramfs 的设计

### 7.7.1 目标

最小 initramfs 只完成：

```text
挂载 /proc、/sys、/dev
  → 等待 mmcblk0p14
    → 挂载 ext4
      → switch_root
```

它不包含完整 Debian 用户空间，因此体积小、依赖少、便于定位问题。

### 7.7.2 目录结构

```text
/
├─ init
├─ dev/
│  ├─ console
│  └─ null
├─ proc/
├─ sys/
└─ mnt/
```

`init` 必须是静态链接的 AArch64 可执行文件，或在 initramfs 中放入所需动态库。

### 7.7.3 简化 init 逻辑

```c
#define _GNU_SOURCE
#include <fcntl.h>
#include <sys/mount.h>
#include <sys/reboot.h>
#include <sys/stat.h>
#include <unistd.h>

int main(void)
{
    mkdir("/proc", 0755);
    mkdir("/sys", 0755);
    mkdir("/dev", 0755);
    mkdir("/mnt", 0755);

    mount("proc", "/proc", "proc", 0, NULL);
    mount("sysfs", "/sys", "sysfs", 0, NULL);
    mount("devtmpfs", "/dev", "devtmpfs", 0, NULL);

    /* 等待设备出现；实际实现应带超时和错误处理 */
    while (access("/dev/mmcblk0p14", F_OK) != 0)
        sleep(1);

    if (mount("/dev/mmcblk0p14", "/mnt", "ext4", 0, NULL) != 0)
        reboot(RB_HALT_SYSTEM);

    chdir("/mnt");
    mount(".", "/", NULL, MS_MOVE, NULL);
    chroot(".");
    execv("/sbin/init", (char *[]){ "/sbin/init", NULL });

    reboot(RB_HALT_SYSTEM);
    return 0;
}
```

实际实现还需要：

- 错误日志；
- 超时；
- `switch_root` 而不是简单 `MS_MOVE`；
- `/dev/console`；
- 必要的模块加载；
- 安全清理。

### 7.7.4 构建 cpio

```bash
find . -print0 | cpio --null -ov --format=newc | gzip -9 > initramfs.cpio.gz
```

注意 cpio 的所有者、权限和设备节点。`/dev/console` 需要正确的字符设备号。

### 7.7.5 适用边界

最小 initramfs 适合：

- 验证 UUID 解析；
- 验证存储驱动；
- 隔离用户空间问题；
- 作为完整 initramfs 的基线。

它不适合直接作为生产系统，除非补齐：

- 模块；
- udev；
- 文件系统检查；
- 恢复 shell；
- 错误处理。

---

## 7.8 rootfs 准备与检查

### 7.8.1 确认分区

```bash
lsblk -f
blkid /dev/mmcblk0p14
```

应看到：

```text
UUID="239798af-b82a-4547-b4d4-448ab8335552"
TYPE="ext4"
```

### 7.8.2 挂载检查

在主机或诊断环境中：

```bash
mkdir -p /mnt/rootfs
mount /dev/mmcblk0p14 /mnt/rootfs
ls /mnt/rootfs
cat /mnt/rootfs/etc/debian_version
```

应看到 Debian 12.1 的文件系统。

### 7.8.3 文件系统扩容

若 rootfs 镜像小于分区，可能需要：

```bash
e2fsck -f /dev/mmcblk0p14
resize2fs /dev/mmcblk0p14
```

执行前必须确认分区和文件系统，避免误操作其他分区。

### 7.8.4 模块

若内核使用模块，必须安装到 rootfs：

```bash
make -C "$SRC" O="$O" ARCH=arm64 CROSS_COMPILE="$CROSS" \
  INSTALL_MOD_PATH=/mnt/rootfs modules_install
```

模块版本必须与内核一致。当前 Debian 启动所需的关键存储、串口、USB 选项均已内建，因此首次启动不依赖模块加载器。

### 7.8.5 rootfs 的其它制作方式

当前实验使用的是一份社区 Debian 12.1 rootfs，再从另一台设备/镜像复制到 p14。它适合 bring-up，因为可以快速得到完整的 systemd、APT、SSH 和 Python 环境；但它不是从零可复现的构建产物，里面可能带有旧内核模块、旧 SSH host key、`machine-id` 和不需要的服务。

常见制作方式对比如下：

| 方式 | 产物 | 优点 | 代价/限制 |
| --- | --- | --- | --- |
| 社区预构建 rootfs | Debian/Alpine 等 | 最快，适合首次点亮 | 来源和内容不透明，残留多，不利于复现 |
| `debootstrap` | Debian | 官方工具，流程直观 | 跨架构需要 `qemu-user-static`/binfmt，速度较慢 |
| `mmdebstrap` | Debian | 更快、更适合最小化构建，支持多种变体 | 仍需处理 arm64 二进制的执行环境 |
| Buildroot | 自定义嵌入式系统 | 体积小，启动快，完全可控 | 不是 Debian 用户空间；软件包和 systemd 需要自行配置 |
| Alpine | Alpine Linux | 体积小，资源占用低 | musl libc，部分预编译软件/脚本需要适配 |
| postmarketOS | Alpine + 设备适配 | 对 MSM8916 等设备有现成支持 | 不是 Debian；软件生态和本教程不完全一致 |

如果目的是**可复现的 Debian 基线**，推荐用 `mmdebstrap` 生成最小 rootfs。示意流程（在能执行 arm64 二进制的构建机上；x86 主机需要 `qemu-user-static` 和 binfmt）：

```bash
sudo apt install mmdebstrap qemu-user-static binfmt-support

mmdebstrap \
  --arch=arm64 \
  --variant=minbase \
  --include=systemd,systemd-sysv,openssh-server,kmod,iproute2,iputils-ping,python3 \
  bookworm rootfs.tar
```

`debootstrap` 的等价思路是先用 `--foreign` 生成 rootfs，再放入 `qemu-aarch64-static`，最后执行 `--second-stage`：

```bash
debootstrap --arch=arm64 --foreign bookworm rootfs \
  http://deb.debian.org/debian

cp /usr/bin/qemu-aarch64-static rootfs/usr/bin/
chroot rootfs /debootstrap/debootstrap --second-stage
```

无论使用哪种方式，rootfs 都必须补齐本板需要的内容：

- `/usr/lib/modules/$(uname -r)/`：与当前内核完全匹配的模块；
- WCNSS/WiFi 固件；
- `/etc/fstab` 或正确的 `root=` 启动参数；
- 串口 `serial-getty@ttyMSM0`；
- SSH 服务、root 登录策略和主机密钥；
- 网络配置（USB RNDIS、WiFi）；
- 时区、主机名、`machine-id` 等每台设备应独立生成的内容。

不要把另一台设备的 `/etc/machine-id`、SSH host key、旧内核模块目录原样带到最终系统。可以保留作 bring-up，但正式系统应重新生成或清理。

### 7.8.6 Debian 12 是否合适

对这块 **MSM8916 / 512MB RAM / 4GB eMMC** 的板子，Debian 12 arm64 是一个合理基线：

- systemd、APT、Python 3、SSH 和网络工具齐全；
- 交叉架构生态成熟，遇到问题容易查；
- 512MB 内存可以运行最小化 Debian，但不适合完整桌面；
- 4GB eMMC 足够容纳最小系统；当前这份 rootfs 已用约 2.3GB，剩余约 888MB，偏重但还能用。

需要注意：

- Debian 12 在 2026 年已经是 oldstable，但仍处于支持周期；新项目可以评估 Debian 13。
- 对这台板子，**发行版版本不是主要瓶颈**，内核、DTS、固件、供电和内存稳定性更重要。
- 如果重新制作，优先选 `minbase`，不安装推荐包、文档、桌面和无关服务；需要时再补 Python、SSH、网络工具。
- 如果追求更小体积，可以考虑 Alpine；如果做专用设备而不是通用 Linux，可以考虑 Buildroot。对当前教程，Debian 12 最小系统仍是较平衡的选择。

因此结论是：

> **当前这份 Debian 12.1 可以作为 bring-up 和教程基线，但不应当作“最终可复现镜像”直接复制。**  
> 正式复现建议用 `mmdebstrap`/`debootstrap` 重新生成最小 Debian，再安装本板内核模块和固件。

---

## 7.9 验证

### 7.9.1 板端

```bash
cat /proc/cmdline
findmnt /
lsblk -f
blkid
```

`findmnt /` 应显示：

```text
/dev/mmcblk0p14  ext4  /
```

### 7.9.2 内核日志

```bash
dmesg | grep -E 'mmc|sdhci|EXT4|VFS|root'
```

应看到：

```text
mmc0: SDHCI controller
mmcblk0: ...
mmcblk0p14: ...
EXT4-fs (mmcblk0p14): mounted filesystem
VFS: Mounted root (ext4 filesystem) on device ...
```

### 7.9.3 失败判定

| 日志 | 含义 |
| --- | --- |
| `unknown-block(0,0)` | 根设备未找到 |
| `VFS: Cannot open root device` | `root=` 无效 |
| `EXT4-fs ... bad superblock` | 文件系统损坏/分区错误 |
| `mmcblk0p14` 不存在 | 分区/驱动问题 |
| 无 MMC 日志 | 控制器/DTB/config 问题 |
| 挂载成功但无 init | init 路径/权限/架构问题 |

---

## 7.10 常见故障

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| `root=UUID` panic | 无 initramfs | 改 `root=/dev/mmcblk0p14` 或提供 initramfs |
| p13 挂载失败 | 把 LK p13 当 Linux p13 | 用 p14 |
| 找不到 MMC | 驱动未内建/DTB 错误 | 检查 config、DTB、日志 |
| ext4 超级块错误 | 分区/文件系统不匹配 | `blkid`、`fsck` |
| 挂载只读 | cmdline 无 `rw` 或文件系统错误 | 检查 cmdline、dmesg |
| 卡在 waiting for root | 设备未出现/rootwait | 检查 MMC probe |
| initramfs 启动 Oops | 内核/内存/地址问题 | 回到空 ramdisk 基线，控制变量 |
| 模块版本不匹配 | vermagic | 重新 `modules_install` |

---

## 本章小结

1. rootfs 是最终根文件系统，initramfs 是启动时的临时根文件系统。
2. 无 initramfs 时，内核直接按 `root=` 挂载；`root=UUID` 通常需要 initramfs 解析。
3. 当前稳定方案是空 ramdisk + `root=/dev/mmcblk0p14` + 内建 MMC/ext4/GPT。
4. 社区 initramfs 与 6.16 内核组合已失败，根因未定位；不能把 UUID 或 rootfs 当作唯一原因。
5. 最小 initramfs 可以作为后续研究路径，但必须与当前内核匹配并控制变量。
6. p14 只对当前 GPT 有效，换分区后必须重新确认。

下一章讨论内核日志和 Oops，建立从崩溃现场反推故障层次的方法。
