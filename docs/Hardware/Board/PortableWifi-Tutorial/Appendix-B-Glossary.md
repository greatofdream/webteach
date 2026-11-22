# 附录 B 术语表

本附录按主题列出本教材使用的术语。定义以本平台语境为主，不追求覆盖所有 Linux 用法。

---

## B.1 启动与固件

### PBL（Primary Boot Loader）

SoC 上电后由 Boot ROM 执行的第一级引导程序，负责加载下一级镜像。通常不可修改。

### SBL1（Secondary Boot Loader）

第二级引导程序，负责 DDR 初始化、时钟/电源基础配置，并加载 TZ、RPM、aboot 等镜像。

### TZ / QSEE

TrustZone 与 Qualcomm Secure Execution Environment，提供安全世界和安全服务。Linux 通过 SCM 与其交互。

### RPM（Resource Power Manager）

Qualcomm 的资源电源管理器，负责部分时钟、regulator 和电源资源。

### aboot

应用引导程序，负责读取 boot 分区、加载内核/DTB/initramfs，并跳转到内核。

### lk2nd / lk1st

基于 LK（Little Kernel）的引导器，用于替代原厂 aboot，提供 fastboot 和简化的 Linux 启动流程。

### fastboot

运行在引导器中的 USB 协议，用于按分区名刷写镜像。

### EDL（Emergency Download）

Qualcomm 9008 模式，通过 Boot ROM/低层固件访问 eMMC，常用于备份和救砖。

### charger mode

原厂引导器在没有电池或仅接充电器时进入的模式。找不到电池时可能关机并导致 USB 反复枚举。

### SCM（Secure Channel Manager）

Linux 与 Qualcomm 安全世界之间的调用接口。32 位固件与 64 位内核不匹配时可能在此失败。

---

## B.2 硬件与存储

### eMMC

嵌入式多媒体卡，将 NAND 闪存和控制器封装在一起，通过 MMC 协议访问。

### SDHCI

SD Host Controller Interface，主机控制器标准。Linux 的 `sdhci` 框架负责命令、DMA、中断等。

### MMC core

Linux 的 MMC 子系统核心，负责枚举卡、设置总线、注册块设备。

### 块设备

以固定大小块为单位访问的设备，如 `mmcblk0`。分区显示为 `mmcblk0pN`。

### GPT

GUID Partition Table，eMMC 上的分区表格式。Linux 通过 `EFI_PARTITION` 解析。

### DDR

动态随机存取存储器。SBL1 完成初始化后，内核才能在 DRAM 中运行。

### PMIC

电源管理集成电路。本平台为 PM8916，提供 regulator、charger、LBC 等。

### LBC

Linear Battery Charger，PM8916 的线性充电器模块，也可提供 extcon 信息。

### VBUS

USB 总线供电电压。设备模式枚举与 VBUS 检测/角色切换相关。

### ULPI

USB Low Pin Interface，USB PHY 与控制器之间的接口。

### PHY

物理层收发器。USB HS PHY 负责 USB 电气层。

---

## B.3 内核与设备树

### Kconfig

Linux 内核的配置系统，定义选项、依赖、默认值和可见性。

### `.config`

一次内核构建的完整配置，包含所有 `CONFIG_*` 值。

### defconfig

精简配置，只保留非默认值，适合记录差异。

### `olddefconfig`

根据 Kconfig 依赖补全/修正 `.config`，保留已有选择并填入默认值。

### tristate

Kconfig 选项的三种状态：`y`（内建）、`m`（模块）、`n`（不编译）。

### select

Kconfig 中强制打开某个依赖的机制。`select` 不等于运行时依赖一定满足。

### 隐藏符号

没有用户提示符、只能由其他选项带出的配置项，例如 `PM_OPP`。

### DTS / DTB

Device Tree Source / Blob。DTS 是源文件，DTB 是编译后的二进制，由引导器传给内核。

### appended DTB

追加在内核镜像尾部的 DTB。header v0 的 boot.img 常用这种方式。

### boot.img

Android 启动镜像格式，包含 kernel、ramdisk、cmdline 等。本平台使用 header v0、page size 2048。

### cmdline

内核命令行，由引导器传递，包含 `root=`、`console=`、`earlycon=` 等。

### probe

驱动匹配设备后执行的初始化函数。成功返回 0，失败返回负 errno。

### `-EPROBE_DEFER`（-517）

表示驱动依赖尚未就绪，内核会在之后重试 probe。

### `-EOPNOTSUPP`（-95）

表示操作不支持。本平台串口 `-95` 与缺少 OPP 表有关。

### OPP

Operating Performance Point，描述频率/电压组合。`PM_OPP` 提供 OPP 框架。

### GDSC

Global Distributed Switch Controller，Qualcomm 的电源域控制。

### extcon

External Connector 框架，报告 USB/充电器等外部连接器状态。

### UDC

USB Device Controller，gadget 框架使用的设备控制器抽象。

### gadget

Linux USB 设备模式框架，通过 configfs 创建配置和 function。

### configfs

内核配置文件系统，USB gadget 通过 `/sys/kernel/config/usb_gadget` 配置。

### RNDIS

Remote NDIS，通过 USB 模拟以太网网卡。Linux 侧通常出现 `usb0`。

### vermagic

模块版本魔术字符串，必须与内核版本/配置匹配。

---

## B.4 文件系统与 rootfs

### rootfs

内核挂载的根文件系统，包含 `/bin`、`/etc`、`/usr` 等。

### initramfs

启动时的临时根文件系统，通常包含 `/init`、模块和挂载脚本。内核先执行它，再切换到真正 rootfs。

### ramdisk

boot.img 中的 ramdisk 内容。现代 Linux 通常是 initramfs（cpio）。

### UUID

文件系统唯一标识，位于超级块中。需要 initramfs/用户空间工具解析。

### ext4

Linux 常用日志文件系统。Debian rootfs 使用 ext4。

### 超级块

文件系统元数据入口，包含魔数、块大小、UUID、特性等。

### journal

ext4 日志，用于崩溃后恢复一致性。

### `root=`

内核命令行参数，指定根文件系统设备。无 initramfs 时通常使用设备节点。

### `rootwait`

让内核等待根设备出现，适合 eMMC 等探测较慢的设备。

### `rootfstype`

指定根文件系统类型，避免自动探测失败。

### GPT 分区

由 GPT 描述的分区。Linux 设备名如 `mmcblk0p14`，编号通常从 1 开始。

### LK 0-based 编号

lk2nd/lk1st 串口中的 `wrp0pN` 可能从 0 开始，不能直接与 Linux 的 `pN` 对应。

---

## B.5 内核日志与调试

### printk

内核日志输出函数。日志包含时间戳、级别和消息。

### earlycon

早期控制台，直接使用 UART 寄存器，在内核 console 初始化前提供输出。

### console

普通内核控制台，依赖串口驱动、时钟和注册。

### `keep_bootcon`

保留早期 console，避免切换时丢失日志。

### loglevel

内核日志级别。数值越大，输出越多。

### `initcall_debug`

输出 initcall 的耗时和返回值，用于定位启动卡点。

### Oops

内核检测到非法操作时输出的异常报告。可能致命，也可能继续运行。

### panic

内核认为无法继续时停止系统。

### BUG

内核主动触发的“不可能条件”异常。

### WARN

内核检测到异常但可继续运行，输出警告和调用栈。

### Call trace

崩溃时的调用栈。受优化、栈破坏和上下文影响，不一定完整可信。

### PC / LR

Program Counter / Link Register。PC 是出错指令地址，LR 是返回地址。

### KASAN

Kernel Address Sanitizer，用于检测越界、use-after-free 等内存错误。

### slub_debug

SLUB 分配器调试选项，可检测 redzone/poison 等。

### pstore

持久化存储崩溃日志的机制，是否可用取决于平台和配置。

### `vmlinux`

未压缩内核 ELF，包含符号和调试信息，用于 Oops 符号化。

### `System.map`

内核符号表，用于地址到符号的映射。

---

## B.6 用户空间

### systemd

Linux 的 init 系统和服务管理器，通常作为 PID 1。

### PID 1

第一个用户空间进程。systemd 作为 PID 1 负责启动和管理服务。

### target

systemd 的目标单元，例如 `multi-user.target`。

### getty

在终端上提供登录提示的程序。串口 getty 服务为 `serial-getty@ttyMSM0`。

### securetty

传统上限制 root 可登录终端的配置文件。

### PAM

Pluggable Authentication Modules，Linux 认证框架。`chpasswd` 失败可能与 PAM 环境有关。

### SSH

Secure Shell，远程登录协议。`sshd` 是服务端。

### `PermitRootLogin`

sshd 配置项，控制 root 是否允许远程登录。

### NetworkManager

Linux 网络管理服务，可配置 `usb0`、WiFi 等。

### wpa_supplicant

WiFi 认证/关联工具，通常与 `wpa_cli` 配合。

### udev

用户空间设备管理器，负责设备节点和事件。initramfs 中常用于解析 UUID。

---

## B.7 其他

### 交叉编译

在一种架构的主机上构建另一种架构的程序。本平台使用 `aarch64-linux-gnu-`。

### 根分区

存放 rootfs 的 eMMC 分区。当前为 Linux `mmcblk0p14`。

### 诊断参数

用于扩大观测或绕过依赖的内核参数，如 `maxcpus=1`、`fw_devlink=off`。不应无条件作为最终配置。

### 回滚

恢复到已知可用镜像/配置的过程。刷写前必须准备。

### 控制变量

一次只改变一个因素，以确定因果关系。

---

## B.8 eUICC 与 eSIM

### eUICC

嵌入式 UICC，设备内的 SIM 安全芯片。保存 EID、profile 容器、证书和密钥，不等同于普通存储设备。

### eSIM

日常可指 eUICC 硬件，也可指基于 eUICC 的远程 profile 配置体系。严格说，eUICC 是芯片，eSIM 更偏向使用方式。

### eSIM profile

运营商下发的订阅配置，包含 IMSI、认证参数和网络配置等。profile 与 EID 绑定，不能当作普通文件复制。

### EID

eUICC 的唯一标识，通常为 32 位数字。不是 ICCID，也不是 IMEI。

### LPA

Local Profile Assistant，负责与 eUICC、SM-DP+ 交互，完成 profile 下载、启用、禁用和删除。

### SM-DP+

Subscription Manager Data Preparation Plus，生成、保护并下发 profile 的服务器。

详见 [附录 E](./Appendix-E-eUICC-eSIM.md)。
