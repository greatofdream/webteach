# 第 6 章 设备树与 boot.img

## 本章目标

本章讨论 Linux 如何获得硬件描述，以及引导器如何加载内核镜像。读者应理解：

1. 设备树源文件（DTS）、设备树二进制（DTB）和内核的关系；
2. 设备树中的内存、串口、USB、PMIC 节点如何影响驱动 probe；
3. boot.img 的基本结构，以及 header v0 的限制；
4. 为什么 `mkbootimg --dtb` 可能无效，而必须把 DTB 追加到内核镜像；
5. lk2nd/lk1st 为什么可能忽略 boot.img 头中的加载地址；
6. 如何验证 DTB 与 cmdline 是否真的进入启动镜像。

---

## 6.1 设备树的职责

设备树用于描述“内核无法自动发现的硬件”。它不包含驱动代码，而是提供：

- CPU 和内存布局；
- 总线与设备地址；
- 中断号；
- 时钟、复位、regulator；
- GPIO；
- 串口别名；
- USB 控制器与 PHY 的连接；
- 电源域和 OPP 引用。

内核启动时：

```text
引导器将 DTB 地址传给内核
  → 内核解析 FDT
    → 创建 platform_device
      → 驱动匹配 compatible
        → probe
```

如果 DTB 描述错误，驱动可能：

- 不匹配；
- 匹配但 probe 返回错误；
- 访问错误地址；
- 等待不存在的 provider；
- 申请错误中断。

因此，DTB 不是“附带文件”，而是内核硬件模型的一部分。

---

## 6.2 本平台的设备树要点

### 6.2.1 内存

MSM8916 的 DTB 必须正确描述 DRAM 大小。512MB 设备不能使用 1GB/2GB 设备的内存节点。

内存节点错误会导致：

- 内核可用内存异常；
- 高地址访问越界；
- 页分配器早期崩溃；
- initramfs 解压或页表建立失败。

### 6.2.2 串口别名

本平台使用 UART2，Linux 设备名为 `ttyMSM0`。设备树中通常通过 alias 指定：

```dts
aliases {
    serial0 = &blsp_uart2;
};
```

`serial0` 的顺序会影响 `ttyMSM0` 的编号。若换用 UART1，需要同时修改：

- alias；
- UART 节点状态；
- pinctrl；
- cmdline 中的 `console=`；
- rootfs 中的 getty 配置。

### 6.2.3 USB 控制器、PHY 与 extcon

USB 设备模式涉及：

```text
USB 控制器（ChipIdea）
  → ULPI PHY
    → PM8916 LBC/extcon
      → USB role / VBUS
```

设备树中常见引用：

```dts
usb@78d9000 {
    usb-role-switch;
    extcon = <&pm8916_lbc>;
};

ulpi {
    phy {
        extcon = <&pm8916_lbc>;
    };
};
```

如果 `pm8916_lbc` 驱动未就绪，`extcon_find_edev_by_node()` 可能返回 `-EPROBE_DEFER`，USB/PHY probe 返回 `-517`。

解决方向不是盲目删除所有 extcon，而是：

1. 确认 LBC 驱动已内建或已加载；
2. 确认设备树引用正确；
3. 在只做 peripheral 的调试镜像中，评估是否设置 `role-switch-default-mode = "peripheral"`；
4. 通过串口确认 `probe of ... returned 0` 和 `/sys/class/udc` 出现。

### 6.2.4 PMIC 与 regulator

PM8916 提供多路 regulator。设备树必须为 UART、USB PHY、eMMC 等提供正确的 supply 引用。

若 regulator 名称或引用错误，驱动可能返回：

```text
-EPROBE_DEFER
-ENODEV
-EINVAL
```

这类错误应结合 `dmesg` 和设备树节点检查，而不是只改 Kconfig。

---

## 6.3 DTB 的生成

### 6.3.1 从 DTS 到 DTB

设备树源文件通常位于：

```text
arch/arm64/boot/dts/qcom/
```

构建：

```bash
make -C "$SRC" O="$O" ARCH=arm64 CROSS_COMPILE="$CROSS" dtbs
```

目标文件：

```text
$O/arch/arm64/boot/dts/qcom/msm8916-thwc-mf601sl.dtb
```

也可用 `dtc` 反编译检查：

```bash
dtc -I dtb -O dts -o /tmp/board.dts board.dtb
```

### 6.3.2 检查 DTB 内容

至少确认：

```bash
grep -n 'model\|compatible\|memory\|serial0\|usb@78d9000\|pm8916_lbc' /tmp/board.dts
```

检查重点：

- `model`/`compatible` 是否为目标板；
- `memory` 大小是否为 512MB；
- `serial0` 是否指向正确 UART；
- USB 节点是否存在；
- extcon/regulator 引用是否存在；
- 是否有明显的 `status = "disabled"`。

### 6.3.3 DTB 来源

本次实验使用与自定义内核匹配的 DTB：

```text
msm8916-thwc-mf601sl.dtb
```

社区 6.4 boot 包中的 DTB 可以用于对照，但不能假定它与 6.16 内核完全兼容。混合 DTB 与内核时，必须记录来源。

---

## 6.4 boot.img 的结构

### 6.4.1 header v0

Android boot.img 的 header v0 主要包含：

| 字段 | 含义 |
| --- | --- |
| kernel_size / kernel_addr | 内核大小与加载地址 |
| ramdisk_size / ramdisk_addr | initramfs 大小与地址 |
| second_size / second_addr | 第二阶段镜像 |
| tags_addr | ATAGS/DTB 地址 |
| page_size | 页大小 |
| cmdline | 内核命令行 |

本平台使用：

```text
page_size = 2048
header_version = 0
```

### 6.4.2 为什么 `--dtb` 可能无效

在 header v0 中，DTB 没有独立的标准字段。某些 `mkbootimg` 版本支持 `--dtb`，但引导器或内核可能不会按预期读取。

本平台采用 **appended DTB**：

```text
kernel 镜像（可压缩）
  + DTB 二进制
= kernel_with_dtb.img
```

打包时把这个组合文件作为 `--kernel`：

```bash
cat Image.gz msm8916-thwc-mf601sl.dtb > kernel_with_dtb.img
mkbootimg --kernel kernel_with_dtb.img ...
```

串口或镜像检查应能看到 DTB 内容，例如：

```bash
grep -ac 'thwc,mf601sl' boot.img
```

### 6.4.3 内核压缩

是否压缩取决于镜像和引导器支持：

```bash
# 未压缩
kernel=arch/arm64/boot/Image

# gzip 压缩
gzip -9 -c arch/arm64/boot/Image > Image.gz
```

压缩后内核体积更小，但内核需要具备对应的解压支持。当前配置包含：

```text
CONFIG_RD_GZIP=y
CONFIG_RD_ZSTD=y
```

这些选项主要影响 initramfs 解压；内核自身压缩格式还需与构建方式匹配。

---

## 6.5 lk2nd/lk1st 的地址处理

### 6.5.1 头地址不一定生效

标准 boot.img 头包含 kernel/ramdisk/tags 地址。但 lk2nd/lk1st 可能编译了：

```c
ABOOT_IGNORE_BOOT_HEADER_ADDRS=1
```

此时引导器会忽略头中的地址，改用自身平台代码中的强制地址，例如：

```c
#define ABOOT_FORCE_RAMDISK_ADDR  (DDR_START + 0x05800000)
#define ABOOT_FORCE_TAGS_ADDR     (DDR_START + 0x05000000)
```

因此：

```text
mkbootimg 头地址正确 ≠ 引导器实际加载地址正确
```

### 6.5.2 实际加载地址

本机串口曾打印：

```text
booting linux @ 0x80000000, ramdisk @ 0x85800000, tags/device tree @ 0x85000000
```

这说明：

- 内核实际从 `0x80000000` 开始；
- ramdisk 在 `0x85800000`；
- DTB/tags 在 `0x85000000`；
- `mkbootimg` 头中的地址可能与实际值不同，应以串口为准。

### 6.5.3 地址约束

加载布局必须满足：

```text
kernel_start + kernel_size < tags_addr
tags_addr + dtb_size + padding < ramdisk_addr
ramdisk_addr + ramdisk_size < 引导器映射上限
```

若内核变大或 initramfs 变大，可能发生覆盖：

- DTB 被内核镜像覆盖；
- initramfs 被 DTB 覆盖；
- 内核解压输出覆盖自身；
- 页表/保留区与镜像重叠。

历史实验中曾出现：

```text
DTB check: ret=-11
OF: fdt: Error -11 processing FDT
```

其背景之一就是镜像/地址布局问题。不能简单归因于“DTB 文件损坏”。

### 6.5.4 修改地址的代价

如果必须修改 lk2nd/lk1st 的强制地址，需要：

1. 修改平台 `iomap.h` 或对应配置；
2. 重新构建引导器；
3. 签名；
4. 刷写 aboot；
5. 用串口确认实际地址。

只修改 `mkbootimg` 参数通常不够。修改引导器风险更高，必须保留 EDL 恢复路径。

---

## 6.6 当前稳定镜像的构造

### 6.6.1 当前产物

```text
boot_debian_p14.img
大小约 2.9MB
SHA-256 4bff1a198e9703ed457d05f072d9acace3aa41a6b352d07e80d524f51047e7f4
```

组成：

```text
kernel_with_dtb.img  （Linux Image.gz + DTB）
empty.cpio.gz        （无 /init 的空 ramdisk）
cmdline              （直接 root=/dev/mmcblk0p14）
```

### 6.6.2 打包示例

以下命令中的地址以本机 LK 实际布局为准；不同固件必须重新确认。

```bash
D=/tmp/opencode/nokasan616/debian-kernel
K="$D/kernel_with_dtb.img"
R="$D/empty.cpio.gz"

mkbootimg \
  --base 0x80000000 \
  --kernel_offset 0x00080000 \
  --ramdisk_offset 0x05800000 \
  --tags_offset 0x05000000 \
  --pagesize 2048 \
  --header_version 0 \
  --kernel "$K" \
  --ramdisk "$R" \
  --cmdline 'earlycon=msm_serial_dm,0x78b0000 root=/dev/mmcblk0p14 rootfstype=ext4 console=ttyMSM0,115200 no_framebuffer=true rw rootwait ignore_loglevel keep_bootcon loglevel=8 maxcpus=1 fw_devlink=off' \
  -o "$D/boot_debian_p14.img"
```

### 6.6.3 空 ramdisk

空 ramdisk 表示“没有可执行的 `/init`”。它不是“空文件”，而是合法的空 cpio 或空 gzip 流。

当前 `empty.cpio.gz` 大小为 91 字节。无论使用空 cpio 还是空 gzip 流，关键都是：

```text
ramdisk 中没有 /init
```

这样内核不会执行 initramfs 用户空间，而是直接尝试 `root=`。

### 6.6.4 UUID 镜像

曾构建：

```text
boot_debian_uuid.img
大小约 9.1MB
SHA-256 9dfff6a074aff9c17173dacc57c6012b5b4b9daa03ddbf45ca8be5afb83bf251
```

该镜像包含社区 Debian initramfs，cmdline 使用：

```text
root=UUID=239798af-b82a-4547-b4d4-448ab8335552
```

实际启动时，6.16 内核在早期 Oops，未到达稳定用户空间。该镜像 **不作为当前推荐方案**。其分析见第 7、8、13 章。

---

## 6.7 cmdline 的含义

当前稳定 cmdline：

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

| 参数 | 作用 | 备注 |
| --- | --- | --- |
| `earlycon=msm_serial_dm,0x78b0000` | 早期串口输出 | 内核 console 初始化前使用 |
| `root=/dev/mmcblk0p14` | 根分区 | 当前 Debian rootfs |
| `rootfstype=ext4` | 指定文件系统 | 避免自动探测失败 |
| `console=ttyMSM0,115200` | 普通控制台 | 依赖串口驱动 |
| `no_framebuffer=true` | 不使用 framebuffer | 无显示需求 |
| `rw` | 读写挂载 | 便于修改系统 |
| `rootwait` | 等待根设备 | eMMC 探测可能较慢 |
| `ignore_loglevel` | 输出所有级别日志 | 调试用 |
| `keep_bootcon` | 保留早期 console | 防止切换时丢失日志 |
| `loglevel=8` | 最高日志级别 | 调试用 |
| `maxcpus=1` | 只启用一个 CPU | 诊断用，非最终性能配置 |
| `fw_devlink=off` | 关闭 fw_devlink | 绕过依赖环，诊断用 |

注意：

- `maxcpus=1` 会降低性能，不应无条件作为最终配置；
- `fw_devlink=off` 可能掩盖设备依赖问题；
- `ignore_loglevel`/`loglevel=8` 会增加日志量；
- `no_framebuffer=true` 只适用于无显示或不需要 fb 的场景。

---

## 6.8 验证

### 6.8.1 解包检查

```bash
unpack_bootimg --boot_img boot_debian_p14.img
```

检查：

- magic 是否为 `ANDROID!`；
- kernel size 是否非零；
- ramdisk size 是否符合预期；
- cmdline 是否完整；
- page size 是否为 2048。

### 6.8.2 DTB 检查

```bash
grep -ac 'thwc,mf601sl' boot_debian_p14.img
```

返回值应大于 0。也可解包后提取内核尾部，用 `dtc` 检查。

### 6.8.3 串口检查

启动时应看到：

```text
booting linux @ ...
ramdisk @ ...
tags/device tree @ ...
```

并应看到内核识别：

- 内存大小；
- `ttyMSM0`；
- `mmcblk0`；
- `mmcblk0p14`；
- ext4 rootfs。

### 6.8.4 版本检查

板端：

```bash
uname -a
```

应显示与构建日志一致的内核版本。

---

## 6.9 常见故障

| 现象 | 可能原因 | 检查 |
| --- | --- | --- |
| 引导器报 DTB 错误 | DTB 损坏/地址重叠 | 串口地址、DTB 大小、`dtc` |
| 内核无输出 | 镜像格式/地址/TZ | boot.img、串口、固件 |
| 内核启动但无串口 console | DTB/时钟/OPP | `dmesg`、`probe` 返回值 |
| 找不到 eMMC | DTB/驱动/config | MMC 日志、`.config` |
| 刷写后仍旧内核 | 刷错分区/未持久化 | `uname`、`flash boot` |
| USB probe 517 | extcon/provider 未就绪 | DTB、LBC、模块 |
| 随机 Oops | 地址/内存/供电/驱动 | 控制变量、重复启动 |

---

## 本章小结

1. DTB 是内核硬件模型的一部分，影响驱动匹配、probe 和资源分配。
2. header v0 的 DTB 处理不可依赖 `mkbootimg --dtb`；本平台使用 appended DTB。
3. lk2nd/lk1st 可能忽略 boot.img 头中的加载地址，实际地址以串口为准。
4. 镜像变大时必须重新检查 kernel/tags/ramdisk 的地址约束。
5. 空 ramdisk 表示没有 `/init`，与“rootfs 分区”是两件事。
6. 当前稳定镜像使用 `root=/dev/mmcblk0p14`，不使用 initramfs；UUID 镜像已失败，不能作为推荐方案。

下一章讨论 rootfs、initramfs 与 UUID，解释内核如何从块设备走到用户空间。
