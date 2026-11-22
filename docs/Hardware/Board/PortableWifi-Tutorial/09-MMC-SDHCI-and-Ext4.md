# 第 9 章 MMC、SDHCI、块设备与 ext4

## 本章目标

本章分析 Linux 存储链，从 eMMC 控制器一直到 Debian rootfs。读者应理解：

1. eMMC、SDHCI、MMC core、块设备层和文件系统之间的关系；
2. 内核如何识别 `mmcblk0` 和 GPT 分区；
3. 为什么启动早期必须内建 MMC、GPT 和 ext4 驱动；
4. 如何用日志和命令验证每一层；
5. 如何区分“没有设备”“没有分区”“文件系统错误”和“root= 写错”。

---

## 9.1 存储层次

Linux 的存储路径可以抽象为：

```text
物理 eMMC
  ↓
SDHCI 主机控制器
  ↓
MMC core
  ↓
块设备层（block layer）
  ↓
分区解析（GPT）
  ↓
ext4 文件系统
  ↓
VFS / rootfs
  ↓
/sbin/init
```

每一层都有独立的失败模式：

| 层 | 失败现象 |
| --- | --- |
| eMMC/硬件 | 无卡、超时、CRC 错误 |
| SDHCI 控制器 | 无 `mmc0`、probe 失败 |
| MMC core | 设备存在但无块设备 |
| 块设备层 | 无 `mmcblk0` |
| GPT | 有 `mmcblk0` 但无 `mmcblk0p14` |
| ext4 | 有分区但超级块/日志错误 |
| VFS/root | 文件系统正常但 `root=` 错误 |

排障时必须先确定失败层。

---

## 9.2 eMMC 与 SDHCI

### 9.2.1 eMMC

eMMC 将 NAND 闪存和控制器封装在一起，通过 MMC 协议访问。它提供：

- 块读写；
- 分区/擦除；
- 可靠的命令/响应机制；
- 高速模式（如 HS200）。

本平台的串口曾显示：

```text
MMC card: H4G2a ...
SDHC Running in HS200 mode
Done initialization of the card
```

说明引导器已经完成 eMMC 初始化。

### 9.2.2 SDHCI

SDHCI 是主机控制器接口标准。Linux 的 `sdhci` 框架负责：

- 命令/数据传输；
- DMA；
- 中断；
- 时钟和电源控制；
- 卡检测。

MSM8916 使用：

```text
CONFIG_MMC_SDHCI_MSM=y
```

该驱动把 SoC 的 SDHCI 控制器注册到 MMC core。

### 9.2.3 设备树

SDHCI 节点需要描述：

- 寄存器地址；
- 中断；
- 时钟；
- 电源；
- 总线宽度；
- 非可移除非检测属性（non-removable）；
- 最大频率。

设备树错误可能导致：

- 控制器 probe 失败；
- 识别不到 eMMC；
- 传输超时；
- 分区不可见。

### 9.2.4 时钟与电源

eMMC 需要：

- 控制器时钟；
- 卡时钟；
- regulator；
- 复位；
- 电源域。

若时钟/电源依赖不满足，可能出现：

```text
mmc0: Timeout waiting for hardware interrupt
mmc0: error -110 whilst initialising MMC card
```

这类错误不能只靠“换文件系统”解决。

---

## 9.3 从 MMC 设备到块设备

### 9.3.1 MMC core

MMC core 负责：

- 枚举卡；
- 读取 CID/CSD/EXT_CSD；
- 设置总线宽度和速度；
- 注册块设备；
- 处理分区。

成功后，日志应出现：

```text
mmc0: new HS200 MMC card at address ...
mmcblk0: mmc0:... 3.64 GiB
```

### 9.3.2 块设备

`mmcblk0` 是整块 eMMC 的块设备。分区显示为：

```text
mmcblk0p1
mmcblk0p2
...
mmcblk0p14
```

Linux 的 `pN` 编号从 1 开始。LK 串口中的 `wrp0pN` 可能从 0 开始，不能直接对应。

### 9.3.3 GPT 解析

GPT 解析依赖：

```text
CONFIG_EFI_PARTITION=y
```

如果缺少该选项，内核可能看到 `mmcblk0`，但看不到 `mmcblk0p14`。

检查：

```bash
cat /proc/partitions
lsblk
```

### 9.3.4 分区表损坏

GPT 损坏可能表现为：

- 分区缺失；
- 分区大小错误；
- `blkid` 找不到 UUID；
- 内核报 GPT 校验错误。

此时不要直接 `mkfs`。应先备份/恢复 GPT，确认分区偏移和大小。

---

## 9.4 ext4 挂载

### 9.4.1 ext4 的作用

ext4 负责：

- 文件和目录；
- inode；
- 块分配；
- 日志（journal）；
- 扩展属性；
- 大文件支持。

Debian rootfs 使用 ext4：

```text
/dev/mmcblk0p14
UUID 239798af-b82a-4547-b4d4-448ab8335552
```

### 9.4.2 挂载流程

内核根据 cmdline：

```text
root=/dev/mmcblk0p14
rootfstype=ext4
rootwait
```

执行：

```text
等待设备
  → 打开块设备
    → 读取 ext4 超级块
      → 检查魔数/特性
        → 恢复日志（如需）
          → 挂载
            → 执行 /sbin/init
```

### 9.4.3 只读与读写

cmdline 中：

```text
rw
```

表示以读写方式挂载。若文件系统有错误，内核可能强制只读，日志出现：

```text
EXT4-fs (mmcblk0p14): remounting filesystem read-only
```

此时应检查：

- 文件系统一致性；
- 存储错误；
- 供电；
- 内核日志中的 I/O error。

### 9.4.4 文件系统检查

在主机或诊断环境中：

```bash
e2fsck -f /dev/mmcblk0p14
```

注意：

- 不要对已挂载的读写文件系统直接运行 `e2fsck`；
- 先卸载或进入只读诊断环境；
- 确认设备节点正确，避免误操作其他分区。

### 9.4.5 扩容

若 rootfs 镜像小于分区：

```bash
resize2fs /dev/mmcblk0p14
```

执行前确认文件系统类型和分区大小。扩容不会自动修复 GPT 或分区表问题。

---

## 9.5 配置与构建

### 9.5.1 当前关键配置

```text
CONFIG_MMC=y
CONFIG_MMC_BLOCK=y
CONFIG_MMC_SDHCI=y
CONFIG_MMC_SDHCI_MSM=y
CONFIG_EXT4_FS=y
CONFIG_EFI_PARTITION=y
```

这些选项均为内建。

### 9.5.2 为什么第一次 bring-up 不用模块

如果设为 `=m`：

- 内核启动时没有 MMC 驱动；
- 看不到 eMMC；
- 无法挂载 rootfs；
- initramfs 必须提供模块和加载器；
- 模块还必须与内核 vermagic 匹配。

因此，第一次 bring-up 应内建。系统稳定后，再评估是否改为模块化。

### 9.5.3 设备树与驱动匹配

SDHCI 节点必须与驱动 `compatible` 匹配。若设备树缺失或 `status = "disabled"`，驱动不会 probe。

检查：

```bash
dmesg | grep -i -E 'mmc|sdhci'
```

---

## 9.6 启动日志验证

### 9.6.1 控制器

正常日志：

```text
mmc0: SDHCI controller on ...
```

如果没有：

- 检查 SDHCI 驱动；
- 检查设备树节点；
- 检查时钟/电源；
- 检查 probe 返回值。

### 9.6.2 卡

```text
mmc0: new HS200 MMC card at address ...
```

如果没有：

- 检查 eMMC 供电；
- 检查总线宽度/频率；
- 检查复位；
- 检查硬件连接。

### 9.6.3 块设备与分区

```text
mmcblk0: mmc0:... 3.64 GiB
mmcblk0p14: ...
```

如果没有 `mmcblk0`：

- MMC core/块设备层问题。

如果有 `mmcblk0` 但没有 p14：

- GPT 解析问题；
- 分区表损坏；
- 看错设备。

### 9.6.4 ext4

```text
EXT4-fs (mmcblk0p14): mounted filesystem ...
VFS: Mounted root (ext4 filesystem) on device ...
```

如果没有：

- `root=` 错误；
- ext4 驱动缺失；
- 超级块损坏；
- 分区不是 ext4；
- 设备尚未出现。

### 9.6.5 板端检查

```bash
cat /proc/cmdline
cat /proc/partitions
lsblk -f
blkid
findmnt /
dmesg | grep -E 'mmc|sdhci|EXT4|VFS'
```

---

## 9.7 故障分类

### 9.7.1 没有 MMC 控制器

现象：

```text
dmesg 中没有 mmc0
```

可能原因：

- `MMC_SDHCI_MSM` 未启用；
- 设备树节点缺失/禁用；
- 时钟/电源/复位未就绪；
- probe 返回 `-EPROBE_DEFER`。

### 9.7.2 有控制器，没有卡

现象：

```text
mmc0: Timeout waiting for hardware interrupt
```

可能原因：

- eMMC 供电；
- 总线宽度/频率；
- 复位；
- 硬件连接；
- 引导器未正确初始化。

### 9.7.3 有卡，没有分区

现象：

```text
mmcblk0 存在，mmcblk0p14 不存在
```

可能原因：

- `EFI_PARTITION` 未启用；
- GPT 损坏；
- 分区表被覆盖；
- 看错设备。

### 9.7.4 有分区，无法挂载

现象：

```text
EXT4-fs (mmcblk0p14): VFS: Can't find ext4 filesystem
```

可能原因：

- 分区不是 ext4；
- 超级块损坏；
- 分区偏移错误；
- 写入了错误的镜像；
- UUID/分区号写错。

### 9.7.5 挂载成功但系统不进用户空间

现象：

```text
VFS: Mounted root ...
但无 systemd / login
```

这不是存储层问题，应检查：

- `/sbin/init` 是否存在；
- init 架构是否正确；
- rootfs 权限；
- 控制台/getty；
- systemd 依赖。

---

## 9.8 本平台实例

当前 Debian rootfs：

```text
Linux 设备：/dev/mmcblk0p14
类型：ext4
UUID：239798af-b82a-4547-b4d4-448ab8335552
大小：约 3.3GB
```

当前 boot cmdline：

```text
root=/dev/mmcblk0p14
rootfstype=ext4
rootwait
rw
```

当前配置：

```text
CONFIG_MMC=y
CONFIG_MMC_BLOCK=y
CONFIG_MMC_SDHCI=y
CONFIG_MMC_SDHCI_MSM=y
CONFIG_EXT4_FS=y
CONFIG_EFI_PARTITION=y
```

这套组合已验证可以挂载 Debian rootfs 并启动 systemd。

需要特别区分：

- Linux 的 `mmcblk0p13` 不是 rootfs；
- LK 的 `wrp0p13` 才对应 Linux 的 `mmcblk0p14`；
- 换板/换 GPT 后，p14 可能完全改变。

---

## 本章小结

1. 存储链为 eMMC → SDHCI → MMC core → 块设备 → GPT → ext4 → rootfs。
2. 第一次 bring-up 应内建 MMC、SDHCI、GPT 和 ext4，避免依赖 initramfs 模块。
3. `mmcblk0p14` 可用不代表 GPT 一定正确；必须用 `lsblk`、`blkid`、`findmnt` 交叉验证。
4. 没有 MMC、没有分区、没有文件系统、没有 init 是四类不同故障。
5. 当前 p14 是 Debian rootfs；p13 是另一个小分区，不能混用。

下一章讨论 USB gadget、RNDIS、charger 与 extcon，分析设备模式 USB 的枚举条件。
