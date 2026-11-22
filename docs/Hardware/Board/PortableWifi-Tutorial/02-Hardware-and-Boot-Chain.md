# 第 2 章 硬件、电源与启动链

## 本章目标

本章从计算机组成原理的角度描述 MSM8916 平台的硬件组成和启动过程。读者应理解：

1. MSM8916 的 CPU、内存、存储、串口和电源管理单元如何构成最小系统；
2. PBL、SBL1、TZ/QSEE、RPM、aboot/lk2nd 和 Linux 内核之间的交接关系；
3. 为什么 32 位可信固件会阻止 64 位内核启动；
4. eMMC 分区表为什么会出现两套编号；
5. 原厂 charger 模式如何造成“USB 设备反复枚举”的现象。

---

## 2.1 最小硬件系统

MSM8916 平台可以抽象为以下组成：

```text
┌────────────────────────────────────────────────────┐
│                    MSM8916 SoC                     │
│                                                    │
│  ┌──────────┐   ┌──────────┐   ┌──────────────┐   │
│  │ 4×A53    │   │ DDR      │   │ eMMC 控制器   │   │
│  │ CPU      │   │ 控制器    │   │ (SDHCI)      │   │
│  └──────────┘   └──────────┘   └──────────────┘   │
│  ┌──────────┐   ┌──────────┐   ┌──────────────┐   │
│  │ UART2    │   │ USB HS   │   │ 中断控制器    │   │
│  │ 调试串口  │   │ 控制器/PHY│   │ (GIC)        │   │
│  └──────────┘   └──────────┘   └──────────────┘   │
└────────────────────────────────────────────────────┘
          │               │               │
          │               │               │
     ┌────▼────┐     ┌────▼────┐     ┌────▼─────┐
     │ UART    │     │ USB     │     │ eMMC     │
     │ 115200  │     │ 设备模式 │     │ 4GB      │
     └─────────┘     └─────────┘     └──────────┘

          ┌──────────────────────────────┐
          │ PM8916 PMIC                  │
          │  regulator / charger / LBC   │
          └──────────────────────────────┘
```

### 2.1.1 处理器与内存

MSM8916 集成 4 个 Cortex-A53 核心，支持 ARMv8-A AArch64。实验板配置 512MB DRAM。

内存容量较小会带来两个后果：

1. 内核镜像、DTB、initramfs 和用户空间的地址空间更紧张；
2. 大尺寸 initramfs 的解压和页表建立更容易暴露地址重叠或内存破坏问题。

因此，本平台不适合直接照搬大内存设备的镜像布局。

### 2.1.2 存储

存储介质为 4GB eMMC。Linux 通过 SDHCI 主机控制器访问它，形成：

```text
eMMC → SDHCI → MMC core → block layer → GPT → ext4
```

eMMC 上存在 GPT 分区表。原厂 Android 布局和后续 Linux 布局可能不同，必须现场确认。

### 2.1.3 调试串口

调试串口为 UART2：

| 项目 | 参数 |
| --- | --- |
| 设备名（Linux） | `ttyMSM0` |
| 波特率 | 115200 |
| 数据位/校验/停止位 | 8N1 |
| TX | GPIO4 |
| RX | GPIO5 |
| 早期控制台 | `earlycon=msm_serial_dm,0x78b0000` |

UART 是启动早期唯一稳定的输出通道。内核尚未初始化 console 时，依赖 `earlycon`；console 初始化后，依赖 `ttyMSM0`。

### 2.1.4 电源管理

PM8916 提供：

- 多路 regulator；
- 充电器（LBC，Linear Battery Charger）；
- USB 角色/电缆检测相关信号；
- 与 RPM 的 SPMI 通信。

原厂 charger 模式、USB role switch 和 extcon 都依赖 PMIC。若 PMIC 驱动或设备树描述不完整，USB 控制器可能一直处于 `-EPROBE_DEFER`。

---

## 2.2 启动链

### 2.2.1 PBL

PBL（Primary Boot Loader）位于 Boot ROM，是 SoC 上电后执行的第一段固件。它负责：

- 从启动介质读取下一级镜像；
- 完成最基础的硬件初始化；
- 验证并跳转到 SBL1。

PBL 不可修改。若 PBL 无法找到有效引导镜像，设备会进入 EDL（Emergency Download）模式或停止启动。

### 2.2.2 SBL1

SBL1（Secondary Boot Loader）继续完成：

- DDR 初始化；
- 时钟和电源的基础配置；
- 加载 TZ/QSEE、RPM、aboot 等镜像；
- 建立最初的异常/安全环境。

SBL1 是“内存可用”的关键节点。DDR 初始化失败时，后续镜像无法在 DRAM 中运行。

### 2.2.3 TZ/QSEE

TZ（TrustZone）和 QSEE（Qualcomm Secure Execution Environment）提供安全世界。它们负责：

- 安全启动；
- 受保护的服务调用；
- 与 SCM（Secure Channel Manager）相关的接口。

Linux 内核通过 SCM 调用与安全世界交互，例如设置某些受保护寄存器或获取硬件信息。

本平台的一个关键限制是：**原厂固件是纯 32 位的**。32 位 TZ 与 64 位 Linux 内核之间的 SCM 交互可能失败，表现为内核在 `scm.c` 中卡住。解决方案不是修改 Linux 内核，而是使用配套的 64 位 base 固件（例如带 `TZ.BF.3.0` 和 qhypstub 的组合）。

### 2.2.4 RPM

RPM（Resource Power Manager）负责部分时钟、regulator 和电源资源管理。Linux 通过 SMD/RPM 协议访问它。

如果 RPM 通信或 regulator 驱动不完整，外设 probe 可能返回错误，UART、USB、eMMC 等都可能受影响。

### 2.2.5 aboot 与 lk2nd/lk1st

aboot 是应用引导程序，负责：

- 读取 boot 分区；
- 解析 boot.img；
- 加载内核、DTB 和 initramfs；
- 准备 cmdline；
- 跳转到内核入口。

原厂 aboot 带有 Android 的 charger mode、fastboot 和分区逻辑。对于 Linux 移植，通常会替换为 lk2nd/lk1st。它基于 LK（Little Kernel），提供：

- fastboot 接口；
- 设备树选择；
- 简化的启动流程；
- 可配置的加载地址。

> 本教材将当前使用的 LK 引导器统一写作 `lk2nd/lk1st`；具体仓库、版本和命名以现场为准。

本平台使用 lk2nd/lk1st 后，避开了原厂 charger mode 导致的反复关机问题。

### 2.2.6 Linux 内核

内核被加载到 DRAM 后，完成：

- 解压（若镜像是压缩格式）；
- 建立页表；
- 解析 DTB；
- 初始化架构相关代码；
- 探测平台设备；
- 挂载 rootfs；
- 启动 `init`/systemd。

内核启动的早期输出依赖 `earlycon`。当 `ttyMSM0` 驱动 probe 成功后，普通 console 才可用。

---

## 2.3 启动链与镜像的对应关系

```text
PBL
 └─ SBL1
     ├─ TZ/QSEE
     ├─ RPM
     └─ aboot / lk2nd
         └─ boot 分区
             ├─ 内核镜像（可压缩）
             ├─ 追加的 DTB
             └─ 可选 initramfs
                 └─ 根文件系统分区
                     └─ /sbin/init → systemd
```

各镜像的职责：

| 镜像 | 位置 | 职责 |
| --- | --- | --- |
| PBL | Boot ROM | 初始启动 |
| SBL1 | eMMC 分区 | DDR/时钟初始化 |
| TZ/QSEE | eMMC 分区 | 安全环境 |
| RPM | eMMC 分区 | 电源/时钟资源 |
| aboot/lk2nd | eMMC 分区 | 加载 Linux |
| boot.img | boot 分区 | 内核 + DTB + ramdisk |
| rootfs | 根分区 | 用户空间 |

---

## 2.4 eMMC 分区与两套编号

### 2.4.1 历史 Android 布局

早期记录中的原厂 GPT 如下（节选）：

| 分区 | 节点 | 偏移 | 大小 |
| --- | --- | --- | --- |
| modem | p1 | `0x04000000` | 64MB |
| sbl1 | p2 | `0x08000000` | 512KB |
| aboot | p4 | `0x08100000` | 1MB |
| rpm | p6 | `0x08300000` | 512KB |
| tz | p8 | `0x08400000` | 512KB |
| hyp | p10 | `0x08500000` | 512KB |
| modemst1 | p13 | `0x08700000` | 1.5MB |
| modemst2 | p14 | `0x08880000` | 1.5MB |
| boot | p22 | `0x0c18c000` | 16MB |
| system | p23 | `0x0d18c000` | 800MB |
| userdata | p27 | `0x4a18c000` | 约 2.48GB |

该表只描述历史 Android 布局，不能直接用于当前 Linux 启动。

### 2.4.2 当前 Linux/LK 视图

当前板子在 lk2nd/lk1st 下的分区视图与历史布局不同。串口曾输出：

```text
| wrp0p13 | rootfs  | 3405 MiB | Yes |
| wrp0p12 | devinfo | 1024 KiB | Yes |
| wrp0p11 | boot    |   64 MiB | Yes |
```

Linux 侧最终使用的 rootfs 是：

```text
/dev/mmcblk0p14
UUID 239798af-b82a-4547-b4d4-448ab8335552
ext4
约 3.3GB
```

关键事实：

- Linux 的 `/dev/mmcblk0p14` 是 Debian rootfs；
- Linux 的 `/dev/mmcblk0p13` 是另一个很小的分区，不能当 rootfs；
- LK 串口中的 `wrp0p13` 采用 0-based 命名，对应 Linux 的 `mmcblk0p14`；
- fastboot 的 `boot` 分区在当前 LK 输出中显示为 `wrp0p11`，大小为 64MiB。

### 2.4.3 编号基准

不同工具的编号规则：

| 工具/视角 | 典型编号 | 说明 |
| --- | --- | --- |
| Linux `mmcblk0pN` | 从 1 开始 | 以 Linux 块设备命名为准 |
| lk2nd/lk1st 串口 | `wrp0pN`，可能从 0 开始 | 不能直接与 Linux 的 pN 对应 |
| `edl printgpt` | 按 GPT 表顺序 | 用于确认偏移和大小 |
| `fastboot` | 按分区名 | 用 `boot` 等名字，不依赖编号 |

因此，正确的做法是同时记录：

```text
分区名 + 偏移 + 大小 + Linux 设备节点 + 文件系统 UUID
```

只记“p14”或只记“rootfs”都不够。

### 2.4.4 常见错误：把 LK 的 p13 当 Linux 的 p13

若在 cmdline 中写：

```text
root=/dev/mmcblk0p13
```

内核会尝试挂载 Linux 的 p13（约 512KB 的小分区），而不是 LK 输出中的 `wrp0p13` rootfs。结果通常是：

```text
VFS: Cannot open root device "mmcblk0p13" or unknown-block(179,13)
```

或者 ext4 超级块校验失败。

正确的当前值是：

```text
root=/dev/mmcblk0p14
```

但必须强调：该值只对当前分区布局有效。换板、重刷分区表或更换 rootfs 后必须重新确认。

---

## 2.5 电源与 charger 模式

### 2.5.1 现象

原厂系统在没有电池、仅插 USB 时，可能出现：

```text
USB 枚举 → 约 5 秒后断开 → 约 20 秒后重新枚举 → 循环
```

主机侧看到 Qualcomm Android 设备反复出现和消失。

### 2.5.2 原因

原厂 aboot 在没有电池时判断为“仅充电器”，进入 charger 模式。charger 程序找不到电池，等待一段时间后主动关机。USB 仍供电，PMIC 再次上电，形成循环。

这不是 USB 线故障，也不是简单的“变砖”。

### 2.5.3 解决思路

替换原厂 aboot，使用不带 charger mode 逻辑的 lk2nd/lk1st。这样设备可以直接进入 fastboot 或 Linux，不再因“无电池”反复关机。

该案例说明：**电源状态机也是启动链的一部分**。仅从 USB 枚举现象无法判断问题在 USB 驱动；必须结合串口和 PMIC 行为。

---

## 2.6 64 位内核与 32 位固件

### 2.6.1 问题

MSM8916 支持 AArch64，但原厂固件是 32 位的。直接将 64 位 Linux 内核交给 32 位 aboot/TZ 可能失败。

典型现象：

- 引导器成功跳转；
- 内核早期输出很少或没有；
- 卡在 SCM 相关代码；
- 串口最后一行停在 `scm.c` 附近。

### 2.6.2 解决路径

使用配套的 64 位 base 固件：

- 64 位 TZ；
- 配套的 qhypstub；
- 与 lk2nd/lk1st 匹配的 aboot。

这不是内核配置能解决的问题。内核配置只能影响内核自身，无法改变安全世界固件的位数和接口。

### 2.6.3 教学意义

该问题体现了“软件层次边界”：

```text
Linux 内核不能绕过不兼容的 Secure Monitor 接口。
```

排障时必须先确认固件基线，再讨论内核选项。

---

## 2.7 启动镜像的组成

当前 boot 分区中的镜像由以下部分组成：

```text
boot.img
├─ kernel：Linux Image（可压缩）
├─ appended DTB：msm8916-thwc-mf601sl.dtb
├─ ramdisk：空 cpio / 空 gzip 流（当前稳定方案）
└─ cmdline：earlycon、root=、console= 等
```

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

这些参数的用途将在第 6、7 章展开。此处只需建立整体认识：

- `earlycon`：早期串口输出；
- `root=`：根文件系统位置；
- `console=`：普通控制台；
- `rootwait`：等待存储设备出现；
- `maxcpus=1`：诊断用限制；
- `fw_devlink=off`：绕过设备依赖环的诊断参数。

---

## 2.8 当前启动链状态

| 阶段 | 状态 | 证据 |
| --- | --- | --- |
| PBL/SBL1 | 已验证 | 串口有 SBL1 日志 |
| TZ/QSEE | 已验证 | 64 位 base 可继续启动 |
| lk2nd/lk1st | 已验证 | 出现 fastboot、分区列表 |
| 内核加载 | 已验证 | 串口出现 Linux 内核日志 |
| DTB 解析 | 已验证 | 内核识别平台设备 |
| eMMC/SDHCI | 已验证 | 出现 `mmcblk0p14` |
| ext4/rootfs | 已验证 | 出现 ext4 挂载日志 |
| systemd | 已验证 | 到达 `multi-user.target` |
| 串口登录 | 已验证 | getty 提供 root 登录 |
| USB RNDIS | 已验证 | `usb0` `10.42.0.1/24` ↔ 主机 `10.42.0.97/24`，双向 ping 通 |
| USB 登录 | 已验证 | ADB-over-TCP `5555` 与 SSH 密钥登录均成功 |
| WiFi 驱动 | 已验证 | WCNSS 固件加载、`wlan0` 出现、STA 连接成功 |

---

## 本章小结

1. MSM8916 平台由 SoC、DRAM、eMMC、UART、USB 和 PM8916 构成最小系统。
2. 启动链为 PBL → SBL1 → TZ/QSEE/RPM → aboot/lk2nd → Linux 内核 → rootfs → systemd。
3. 32 位原厂 TZ 与 64 位内核不兼容，必须使用匹配的 64 位 base 固件。
4. eMMC 分区存在 Linux 与 LK 两套编号基准；当前 rootfs 是 Linux `mmcblk0p14`，不是 p13。
5. 原厂 charger 模式会造成 USB 反复枚举；替换引导器是根本解决方式。
6. 镜像地址、电源状态和固件位数都属于启动链约束，不能只用内核配置解释。

下一章建立主机环境与串口观测通道，这是后续所有实验的前提。
