# 第 5 章 内核构建与 Kconfig

## 本章目标

本章讨论 Linux 内核的配置、构建和依赖关系。读者应理解：

1. 内核源码树与独立构建目录（`O=`）的关系；
2. Kconfig 中 `=y`、`=m`、依赖、`select` 和隐藏符号的语义；
3. `scripts/config` 与 `olddefconfig` 的分工；
4. 为什么某些配置项“写了但没有生效”；
5. 如何为 MSM8916 的存储、串口、USB 和 systemd 选择必要选项；
6. 如何验证构建产物与配置一致。

---

## 5.1 源码树与构建目录

Linux 内核支持在源码树外构建：

```bash
SRC=/home/aiqiang/msm8916/linux
O=/home/aiqiang/msm8916/build-linux_mf601/.build_kernel-msm8916-min-qcom-usb-pm-opp-rndis
```

`SRC` 保存源码，`O` 保存：

- `.config`；
- 目标文件；
- `Image`、`Image.gz`；
- DTB；
- 模块；
- 构建日志。

优点：

- 不污染源码树；
- 可以保留多个配置；
- 便于比较不同实验。

缺点：

- 必须始终同时指定 `-C $SRC` 和 `O=$O`；
- 某些脚本默认在源码树中查找产物，容易混淆；
- 旧构建目录可能残留过期文件。

本实验使用了多个构建目录，例如：

```text
.build_kernel-msm8916-mainline
.build_kernel-msm8916-min
.build_kernel-msm8916-min-qcom-usb-pm-opp
.build_kernel-msm8916-min-qcom-usb-pm-opp-rndis
```

每个目录代表一组实验条件，不能混用。

---

## 5.2 Kconfig 的基本语义

### 5.2.1 三种状态

Kconfig 的 `tristate` 选项有三种状态：

| 值 | 含义 |
| --- | --- |
| `=y` | 编译进内核镜像 |
| `=m` | 编译为可加载模块 |
| `=n` | 不编译 |

`bool` 选项只有 `y/n`。

选择原则：

- 启动必需的驱动应设为 `=y`；
- 可选外设可以设为 `=m`；
- 模块必须与内核版本、配置和编译器匹配；
- 若没有模块加载器，`=m` 等价于“启动时不可用”。

### 5.2.2 依赖关系

一个选项只有在依赖满足时才可出现或生效。例如：

```text
USB_F_RNDIS 依赖 USB_CONFIGFS、USB_U_ETHER、USB_LIBCOMPOSITE
MMC_SDHCI_MSM 依赖 MMC_SDHCI、MMC
EXT4_FS 依赖块设备支持
```

`select` 会强制打开某些依赖，但不会解决所有运行时依赖。配置项存在，不等于驱动能 probe 成功。

### 5.2.3 隐藏符号

有些符号没有用户提示符，只能由其他选项带出。例如：

```text
CONFIG_PM_OPP
```

直接写：

```bash
scripts/config --file "$O/.config" --enable PM_OPP
```

可能在下一次 `olddefconfig` 时被丢弃。正确方式是打开一个可见的依赖项：

```bash
scripts/config --file "$O/.config" --enable PM_DEVFREQ
```

然后执行 `olddefconfig`，再检查：

```bash
grep '^CONFIG_PM_OPP=' "$O/.config"
```

本平台曾因缺少 `PM_OPP` 导致串口 probe 返回 `-95`。这不是串口驱动本身的问题，而是 OPP 表无法建立，UART 时钟无法正常工作。

### 5.2.4 `scripts/config` 与 `olddefconfig`

`scripts/config` 只修改 `.config` 中的字面值，不计算依赖。`olddefconfig` 会根据 Kconfig 依赖补全或删除选项。

标准流程：

```bash
$SRC/scripts/config --file "$O/.config" --enable MMC_SDHCI_MSM
$SRC/scripts/config --file "$O/.config" --enable MMC_BLOCK
$SRC/scripts/config --file "$O/.config" --enable EXT4_FS

make -C "$SRC" O="$O" ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- olddefconfig
```

修改后必须用 `grep` 验证最终值，而不是相信 `scripts/config` 的命令返回值。

### 5.2.5 配置的可复现性

建议保存：

```bash
cp "$O/.config" config-$(date +%Y%m%d-%H%M%S)
```

或生成精简配置：

```bash
make -C "$SRC" O="$O" ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- savedefconfig
```

`defconfig` 只保留非默认值，适合记录差异；`.config` 是完整构建配置，适合精确复现。

---

## 5.3 本平台的关键配置

以下值来自当前用于 Debian 启动的构建配置。它们是“当前基线”，不是所有 MSM8916 设备的通用答案。

### 5.3.1 串口与控制台

```text
CONFIG_SERIAL_MSM=y
CONFIG_SERIAL_MSM_CONSOLE=y
```

作用：

- `SERIAL_MSM` 提供 `ttyMSM0`；
- `SERIAL_MSM_CONSOLE` 允许它作为 console；
- 早期输出仍依赖 `earlycon=msm_serial_dm,0x78b0000`。

若串口驱动 probe 失败，`earlycon` 可能仍有输出，但普通 console 和 getty 不会出现。

### 5.3.2 存储与文件系统

```text
CONFIG_MMC=y
CONFIG_MMC_BLOCK=y
CONFIG_MMC_SDHCI=y
CONFIG_MMC_SDHCI_MSM=y
CONFIG_EXT4_FS=y
CONFIG_EFI_PARTITION=y
```

作用：

| 选项 | 作用 |
| --- | --- |
| `MMC` | MMC 子系统 |
| `MMC_BLOCK` | 将 MMC 设备暴露为块设备 |
| `MMC_SDHCI` | SDHCI 主机控制器框架 |
| `MMC_SDHCI_MSM` | MSM8916 的 SDHCI 控制器驱动 |
| `EXT4_FS` | 挂载 Debian rootfs |
| `EFI_PARTITION` | 解析 GPT 分区 |

这些选项在第一次 bring-up 时应内建为 `=y`。若设为 `=m`，而 rootfs 尚未挂载、initramfs 又没有模块加载器，内核无法取得 ext4 驱动。

### 5.3.3 设备与文件系统基础

```text
CONFIG_DEVTMPFS=y
CONFIG_DEVTMPFS_MOUNT=y
CONFIG_TMPFS=y
CONFIG_PROC_FS=y
CONFIG_SYSFS=y
```

作用：

- `devtmpfs` 提供 `/dev` 设备节点；
- `DEVTMPFS_MOUNT` 让内核自动挂载；
- `tmpfs` 供 systemd 和用户空间使用；
- `/proc`、`/sys` 是用户空间和驱动观测的基础。

### 5.3.4 systemd 相关基础

当前配置包含：

```text
CONFIG_MULTIUSER=y
CONFIG_CGROUPS=y
CONFIG_SECCOMP=y
CONFIG_TMPFS=y
```

这些选项支持多用户、控制组、安全计算和临时文件系统。不同 systemd 版本可能还要求其他选项；应以实际启动日志为准，不要只按清单勾选。

### 5.3.5 USB gadget 与 RNDIS

当前配置包含：

```text
CONFIG_USB_GADGET=y
CONFIG_USB_CONFIGFS=y
CONFIG_USB_CONFIGFS_RNDIS=y
CONFIG_USB_F_RNDIS=y
CONFIG_USB_U_ETHER=y
CONFIG_USB_LIBCOMPOSITE=y
CONFIG_USB_CHIPIDEA=y
CONFIG_USB_ULPI=y
CONFIG_PHY_QCOM_USB_HS=y
```

这些选项说明：

- 内核具备 USB 设备模式能力；
- configfs 可以创建 gadget；
- RNDIS 功能已内建；
- ChipIdea 控制器和 ULPI PHY 驱动已内建。

但“配置存在”不等于“UDC 已出现”。还需要：

- 设备树中的 USB 控制器/PHY 节点正确；
- extcon/role switch 依赖已满足；
- VBUS 和 USB 线状态正确；
- userspace 创建并绑定 gadget。

### 5.3.6 PMIC 与电源

```text
CONFIG_CHARGER_PM8916_LBC=y
CONFIG_PM=y
CONFIG_PM_GENERIC_DOMAINS=y
CONFIG_PM_DEVFREQ=y
CONFIG_PM_OPP=y
CONFIG_QCOM_SCM=y
CONFIG_QCOM_SMEM=y
```

其中：

- `CHARGER_PM8916_LBC=y` 让 PM8916 的 LBC/extcon provider 在内核启动时可用；
- `PM` 和 `PM_GENERIC_DOMAINS` 支持电源域；
- `PM_DEVFREQ` 带出隐藏的 `PM_OPP`；
- `QCOM_SCM`、`QCOM_SMEM` 提供安全调用和共享内存。

若 `CHARGER_PM8916_LBC=m`，而 minimal initramfs 没有模块加载器，USB/PHY 可能一直返回 `-EPROBE_DEFER`。

### 5.3.7 地址位宽

当前配置：

```text
CONFIG_ARM64_VA_BITS=48
CONFIG_ARM64_PA_BITS=48
```

历史实验曾使用其他位宽或 `CONFIG_NUMA`，导致页分配器/zonelist 早期崩溃。位宽和内存模型属于架构级配置，修改后必须重新验证整个启动链。

---

## 5.4 构建流程

### 5.4.1 生成配置

```bash
SRC=/home/aiqiang/msm8916/linux
O=/home/aiqiang/msm8916/build-linux_mf601/.build_kernel-msm8916-min-qcom-usb-pm-opp-rndis
CROSS=aarch64-linux-gnu-

make -C "$SRC" O="$O" ARCH=arm64 CROSS_COMPILE="$CROSS" olddefconfig
```

### 5.4.2 构建内核镜像

```bash
make -C "$SRC" O="$O" ARCH=arm64 CROSS_COMPILE="$CROSS" \
  -j"$(nproc)" Image
```

产物：

```text
$O/arch/arm64/boot/Image
```

若 boot.img 使用压缩内核，可构建：

```bash
make -C "$SRC" O="$O" ARCH=arm64 CROSS_COMPILE="$CROSS" \
  -j"$(nproc)" Image.gz
```

### 5.4.3 构建设备树

```bash
make -C "$SRC" O="$O" ARCH=arm64 CROSS_COMPILE="$CROSS" \
  -j"$(nproc)" dtbs
```

目标 DTB：

```text
$O/arch/arm64/boot/dts/qcom/msm8916-thwc-mf601sl.dtb
```

必须确认该文件存在且大于 0。

### 5.4.4 构建模块

```bash
make -C "$SRC" O="$O" ARCH=arm64 CROSS_COMPILE="$CROSS" \
  -j"$(nproc)" modules
```

模块输出位于各驱动目录。若使用模块，必须安装到 rootfs：

```bash
make -C "$SRC" O="$O" ARCH=arm64 CROSS_COMPILE="$CROSS" \
  INSTALL_MOD_PATH=/path/to/rootfs modules_install
```

模块必须与内核的 `vermagic` 匹配。仅替换 `Image` 而不更新模块，可能出现：

```text
module: version magic ... should be ...
```

若模块用于验证某个驱动，优先在板端手动加载并观察日志：

```bash
modprobe <module>
dmesg | tail -50
```

不要直接依赖 systemd 自动加载来“碰运气”；自动加载会掩盖模块顺序、依赖和 defer 问题。

### 5.4.5 安装模块与 usrmerge 陷阱

`=m` 的驱动不在 `Image` 内。只替换 boot 分区、不安装模块时，内核可以启动，但依赖模块的功能会缺失。例如本实验的 6.18.60 配置中：

```text
CONFIG_WCN36XX=m
CONFIG_CFG80211=m
CONFIG_MAC80211=m
CONFIG_QCOM_WCNSS_PIL=m
CONFIG_ZRAM=m
```

`usb0`、SSH 和 ext4 能工作，是因为它们对应的选项是 `=y`；WiFi 和 zram 则需要匹配当前内核的模块。

Debian 12 使用 usrmerge，`/lib` 通常是指向 `usr/lib` 的符号链接：

```bash
ls -ld /lib
# lrwxrwxrwx ... /lib -> usr/lib
```

**不要**把包含 `lib/modules/...` 的模块归档直接解到 `/`：

```bash
# 错误示例：可能把 /lib 符号链接替换成真实目录
tar -xJf modules-6.18.60-dirty.tar.xz -C /
```

这样会破坏 `/lib/ld-linux-aarch64.so.1` 的查找路径。表现不是“只少了模块”，而是所有动态链接命令都报：

```text
-bash: /usr/bin/ls: 无法执行：找不到需要的文件
```

本次实验确实遇到过这个问题，修复方式是恢复 `/lib -> usr/lib`，并把 6.18 模块放到 `/usr/lib/modules/`。因此安装模块时应使用 staging 目录，或把归档解到 `/usr`：

```bash
KVER=6.18.60-dirty

# 板端没有 xz 时，在主机解压后流式写入板端
xz -dc modules-${KVER}.tar.xz \
  | ssh root@10.42.0.1 "tar -xf - -C /usr"

ssh root@10.42.0.1 "depmod -a ${KVER}"
```

也可以先在主机解包，再复制单个内核目录：

```bash
mkdir -p /tmp/modules-stage
tar -xJf modules-${KVER}.tar.xz -C /tmp/modules-stage
scp -r /tmp/modules-stage/lib/modules/${KVER} \
  root@10.42.0.1:/usr/lib/modules/
ssh root@10.42.0.1 "depmod -a ${KVER}"
```

安装后检查：

```bash
ssh root@10.42.0.1 "
  uname -r
  ls -ld /lib
  ls /usr/lib/modules/${KVER}
  modinfo -F filename zram
  modinfo -F filename wcn36xx
"
```

WiFi 还依赖 WCNSS remoteproc 模块。只加载 `wcn36xx` 时，`wlan0` 可能不出现；应先加载 `qcom_wcnss_pil`：

```bash
ssh root@10.42.0.1 "
  modprobe qcom_wcnss_pil
  modprobe wcn36xx
  ip -brief link
"
```

若需要在每次启动时自动加载，可写入：

```bash
ssh root@10.42.0.1 '
  printf "%s\n" qcom_wcnss_pil wcn36xx \
    > /etc/modules-load.d/wcn36xx.conf
'
```

不需要删除或替换 rootfs 中旧内核的模块目录。它们只对各自的内核版本有效；6.18 只读取：

```text
/usr/lib/modules/6.18.60-dirty/
```

如果 `/lib` 已经被错误地替换成真实目录，可以在串口 shell 中用绝对路径的 loader 恢复：

```bash
/usr/lib/ld-linux-aarch64.so.1 /usr/bin/mv \
  /lib/modules/6.18.60-dirty /usr/lib/modules/6.18.60-dirty
/usr/lib/ld-linux-aarch64.so.1 /usr/bin/rmdir /lib/modules
/usr/lib/ld-linux-aarch64.so.1 /usr/bin/rmdir /lib
/usr/lib/ld-linux-aarch64.so.1 /usr/bin/ln -s usr/lib /lib
```

恢复后先验证 `test -L /lib` 和 `test -e /lib/ld-linux-aarch64.so.1`，再继续安装模块。

### 5.4.6 构建顺序

推荐顺序：

```text
olddefconfig
  → Image / Image.gz
  → dtbs
  → modules
  → modules_install
  → 打包 boot.img
  → 刷写
```

若先打包 boot.img，再修改配置或 DTB，最终镜像可能不包含最新产物。

---

## 5.5 源码状态与基线

本实验的内核源码树存在未提交的调试改动，涉及：

```text
arch/arm64/kernel/setup.c
drivers/base/bus.c
kernel/pid.c
kernel/workqueue.c
lib/klist.c
```

这些改动来自早期调试，不能视为最终修复。当前 Debian 启动主要依赖：

- Kconfig；
- DTB；
- boot.img 布局；
- cmdline；
- rootfs 配置。

而不是某一条内核源码补丁。

复现时建议：

1. 使用干净的源码树；
2. 记录并审阅所有本地补丁；
3. 若必须使用带补丁的树，保存 `git diff`；
4. 不要在不了解补丁作用的情况下把它们带入新内核。

---

## 5.6 验证构建产物

### 5.6.1 配置验证

```bash
grep -E '^CONFIG_(MMC|MMC_BLOCK|MMC_SDHCI|MMC_SDHCI_MSM|EXT4_FS|EFI_PARTITION|SERIAL_MSM|SERIAL_MSM_CONSOLE|USB_GADGET|USB_CONFIGFS|USB_CONFIGFS_RNDIS|USB_F_RNDIS|PM_OPP|CHARGER_PM8916_LBC)=' "$O/.config" | sort
```

期望看到的关键行包括：

```text
CONFIG_MMC=y
CONFIG_MMC_BLOCK=y
CONFIG_MMC_SDHCI=y
CONFIG_MMC_SDHCI_MSM=y
CONFIG_EXT4_FS=y
CONFIG_EFI_PARTITION=y
CONFIG_SERIAL_MSM=y
CONFIG_SERIAL_MSM_CONSOLE=y
CONFIG_USB_GADGET=y
CONFIG_USB_CONFIGFS=y
CONFIG_USB_CONFIGFS_RNDIS=y
CONFIG_USB_F_RNDIS=y
CONFIG_PM_OPP=y
CONFIG_CHARGER_PM8916_LBC=y
```

### 5.6.2 镜像验证

```bash
file "$O/arch/arm64/boot/Image"
ls -lh "$O/arch/arm64/boot/Image"
sha256sum "$O/arch/arm64/boot/Image"
```

`file` 应显示 ARM64 内核镜像。若显示为压缩数据，说明使用的是 `Image.gz`，需要相应打包。

### 5.6.3 模块验证

```bash
find "$O" -name '*.ko' | head
modinfo /path/to/module.ko
```

`modinfo` 中的 `vermagic` 应与目标内核一致。

### 5.6.4 版本验证

```bash
strings "$O/arch/arm64/boot/Image" | grep -m1 'Linux version'
```

或在板端执行：

```bash
uname -a
```

应确认实际启动的内核与构建日志一致。

---

## 5.7 常见故障

| 现象 | 可能原因 | 检查 |
| --- | --- | --- |
| `scripts/config` 改了但 `.config` 没变 | 依赖不满足 | `olddefconfig`、`grep` |
| `PM_OPP` 消失 | 隐藏符号未带出 | 打开 `PM_DEVFREQ` |
| 驱动 probe 返回 `-95` | OPP/时钟/regulator 缺失 | `dmesg`、设备树、config |
| 驱动 probe 返回 `-517` | provider 未就绪 | extcon、module、probe 顺序 |
| 模块加载失败 | vermagic 不匹配 | `modinfo`、`uname -r` |
| DTB 未生成 | 配置/路径错误 | `make dtbs`、`ls` |
| 启动后仍是旧内核 | 刷错分区/未更新 boot | `uname -a`、boot 哈希 |
| 早期随机崩溃 | 地址/内存/配置/供电 | 串口日志、控制变量 |

---

## 本章小结

1. 使用 `O=` 独立构建目录，保持源码树和构建产物分离。
2. Kconfig 是依赖图，不是简单清单；`scripts/config` 后必须 `olddefconfig`。
3. 启动必需驱动应内建；模块方案依赖 initramfs/rootfs 的模块加载能力。
4. `PM_OPP`、`PM`、`CHARGER_PM8916_LBC` 等电源/时钟依赖会直接影响串口和 USB。
5. 构建后必须用 `.config`、`file`、`modinfo` 和板端 `uname` 交叉验证。
6. 源码树中的调试补丁不能当作最终修复，复现时应使用干净基线或明确记录补丁。

下一章讨论设备树与 boot.img，说明内核如何获得硬件描述并被引导器加载。
