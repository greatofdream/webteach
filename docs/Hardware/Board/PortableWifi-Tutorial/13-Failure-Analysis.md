# 第 13 章 失败档案与错误索引

## 本章目标

本章按启动阶段汇总本平台出现过的故障，提供“症状 → 证据 → 原因 → 处置”的索引。读者应理解：

1. 同一现象可能来自不同层次，不能凭经验直接下结论；
2. 哪些失败已经定位，哪些只是推断；
3. 哪些方案已经失败，不应重复；
4. 如何根据串口日志选择下一步实验。

本章不是“万能修复清单”。每个结论都附有证据等级；未定位的问题必须保持为未定位。

---

## 13.1 按阶段分类

```text
A. 电源与固件
B. 引导器与 DTB
C. 内核早期
D. 存储与 rootfs
E. 用户空间
F. USB/网络
```

| 阶段 | 典型日志 |
| --- | --- |
| A 电源/固件 | 无输出、反复枚举、SBL1 停止 |
| B 引导器/DTB | `DTB check: ret=-11`、`booting linux @ ...` |
| C 内核早期 | `Uncompressing Linux...`、Oops、panic |
| D 存储/rootfs | `mmc0`、`mmcblk0p14`、`EXT4-fs` |
| E 用户空间 | `systemd`、`login:`、`ssh.service` |
| F USB/网络 | `udc`、`rndis`、`usb0`、`lsusb` |

---

## 13.2 电源与固件

### 13.2.1 USB 设备反复枚举

**现象**

```text
USB 枚举 → 约 5 秒断开 → 约 20 秒重新枚举 → 循环
```

**证据**

- 主机 `lsusb` 看到 Qualcomm Android 设备反复出现；
- 串口显示设备进入 charger 模式；
- 无电池时更明显。

**原因**

原厂 aboot 在没有电池时进入 charger 模式，charger 程序找不到电池后关机，PMIC 再次上电。

**处置**

使用不带 charger mode 的 lk2nd/lk1st，替换原厂 aboot。

**状态**

已定位，已通过更换引导器解决。

---

### 13.2.2 32 位 TZ 与 64 位内核不兼容

**现象**

- 引导器跳转后内核早期卡住；
- 串口停在 `scm.c` 附近；
- 无完整 Linux 用户空间。

**原因**

原厂固件为 32 位，64 位内核通过 SCM 访问安全世界时接口不兼容。

**处置**

使用配套的 64 位 base 固件（64 位 TZ、qhypstub、匹配的 aboot）。

**状态**

已定位，属于固件基线问题，不是 Kconfig 能单独解决的。

---

## 13.3 引导器与 DTB

### 13.3.1 `DTB check: ret=-11`

**现象**

```text
DTB check: ret=-11
OF: fdt: Error -11 processing FDT
```

**可能原因**

- DTB 地址与内核/ramdisk 重叠；
- 内核镜像变大，覆盖 DTB；
- DTB 本身损坏；
- 引导器更新 DTB 失败；
- 加载地址配置错误。

**处置**

1. 查看串口实际加载地址；
2. 计算 kernel/tags/ramdisk 区间；
3. 检查 DTB 是否完整；
4. 必要时修改 lk2nd/lk1st 的地址并重刷 aboot；
5. 保留 EDL 恢复路径。

**状态**

历史上出现过；具体根因需按当次地址和镜像判断，不能一概归因于 DTB 文件。

---

### 13.3.2 `mkbootimg --dtb` 不生效

**现象**

- 打包时加了 `--dtb`，但引导器仍找不到 DTB；
- 启动日志显示 DTB 无效或使用默认 DTB。

**原因**

header v0 没有标准的独立 DTB 字段；本平台使用 appended DTB。

**处置**

```bash
cat Image.gz board.dtb > kernel_with_dtb.img
mkbootimg --kernel kernel_with_dtb.img ...
```

**状态**

已定位，已验证。

---

### 13.3.3 `fastboot boot` 后重启回到旧系统

**现象**

- `fastboot boot boot.img` 本次能启动；
- 重启后又回到原系统。

**原因**

`fastboot boot` 只临时下载并启动，不写 boot 分区。

**处置**

```bash
fastboot flash boot boot.img
fastboot reboot
```

**状态**

已定位。

---

## 13.4 内核早期

### 13.4.1 `fw_devlink` 依赖环导致 panic

**现象**

```text
refcount_t: saturated; leaking memory.
...
device_link_add
fw_devlink_create_devlink
Kernel panic - not syncing
```

DTB 中可能出现：

```text
Fixed dependency cycle(s) with .../ulpi/phy
Fixed dependency cycle(s) with itself
```

**原因**

设备树依赖关系形成环，`fw_devlink` 在早期建立设备链接时失败。

**处置**

诊断阶段可使用：

```text
fw_devlink=off
```

但这只是绕过，不是修复。最终应修正 DTB 依赖关系。

**状态**

已验证可绕过；根因在 DTB/依赖描述。

---

### 13.4.2 `parse_args` 空指针

**现象**

```text
Unable to handle kernel NULL pointer dereference
pc : parse_args+0xf4/0x400
Call trace:
 parse_args
```

**背景**

历史 6.16 + NUMA/48-bit 实验中，在关闭 `fw_devlink` 后出现。

**可能原因**

- cmdline/DTB 传参异常；
- 早期内存布局问题；
- 内核配置/编译器差异。

**状态**

历史故障，未作为当前稳定路径。

---

### 13.4.3 `PM_OPP` 缺失导致串口 `-95`

**现象**

```text
msm_serial ... failed with error -95
cx: error -95: Failed to add OPP table for index 0
```

**原因**

`CONFIG_PM_OPP` 未生效，UART 时钟/OPP 表无法建立。

**处置**

不要用 `clk_ignore_unused` 掩盖。应：

```bash
scripts/config --file "$O/.config" --enable PM_DEVFREQ
make ... olddefconfig
grep '^CONFIG_PM_OPP=' "$O/.config"
```

确认 `PM_OPP=y` 后重新构建。

**状态**

已定位，已验证。

---

### 13.4.4 `probe ... returned 517`

**现象**

```text
probe of 78d9000.usb returned 517
```

**含义**

`517 = -EPROBE_DEFER`，表示驱动等待依赖。

**可能原因**

- extcon provider 未就绪；
- regulator/时钟未就绪；
- 模块未加载；
- 设备树引用顺序不满足。

**处置**

检查 `pm8916_lbc`、USB role、DTB、模块/内建配置。不要直接把 517 当 USB 驱动 bug。

**状态**

已定位为 defer；具体依赖需按当次 DTB/config 判断。

---

### 13.4.5 社区 6.4 boot 早期失败

**现象**

- 社区 6.4 boot 可刷入，但在早期 DTB/Oops 阶段失败；
- 未到达稳定用户空间。

**原因**

未完全定位。可能涉及：

- 固件/内核/DTB 组合；
- 内存布局；
- 早期驱动；
- 社区 boot 与当前 base 不匹配。

**处置**

改用已知可启动的自制 6.16 内核路径；不要把社区 6.4 boot 当作当前基线。

**状态**

已失败，根因未定位。

---

### 13.4.6 6.16 + 社区 initramfs 早期 Oops

**现象**

- 使用社区 Debian initramfs 与 6.16 内核；
- 早期出现 `map_write` 相关 Oops；
- 发生在 `kthreadd`/内核线程创建附近；
- 未到达稳定 systemd。

**对照**

同一内核 + 空 ramdisk + p14 可启动。

**已排除**

- UUID 写错；
- initramfs 文件损坏（`zstd -t` 通过）；
- rootfs 损坏（p14 可直接挂载）。

**未定位**

- 大 initramfs 解压/内存布局；
- 6.16 配置中的核心内存破坏；
- LK 地址与 initramfs 大小重叠；
- 供电/DDR/随机问题。

**处置**

停止重复该组合；稳定方案回到 p14 直接启动。若继续研究，构建与 6.16 匹配的最小 initramfs，并一次只改一个变量。

**状态**

已失败，根因未定位。

---

### 13.4.7 Zstd/gzip/minimal initramfs 历史实验

历史记录中出现过：

| 实验 | 现象 |
| --- | --- |
| Zstd Debian initramfs | `HUF_readStats_body_default` 崩溃 |
| gzip 重打包 | 过 `Unpacking initramfs`，随后 VFS/UAF 崩溃 |
| `initramfs_async=0` | 崩溃点提前，不是修复 |
| 最小 initramfs | `alloc_vmap_area`/`kthreadd` 崩溃 |
| 最小内核 + 最小 initramfs | 成功到 `MINIINIT` |
| 全量配置减 `VMAP_STACK` | 仍崩溃或换点 |

**结论**

- 不是单一 initramfs 文件内容问题；
- gzip/async/最小 initramfs 只是改变崩溃点；
- 全量配置存在未定位的核心内存/驱动问题；
- 最小内核成功只证明 CPU/DDR/引导链能跑通，不代表完整系统可用。

**状态**

历史方案；不能作为当前稳定方案。

---

### 13.4.8 随机卡死与单次成功

**现象**

- 同一镜像有时卡在 `clocksource_done_booting`；
- 有时进入用户空间；
- 有时在其他 initcall 崩溃，例如 `devfreq_init`、`qcom_smem_probe`；
- 崩溃点每次不同，`Code:` 有时是不可读的 `????????`；
- 热重启（`reboot`、`fastboot reboot`）几乎必现，彻底断电后重上电成功率更高。

**已排除**

- 不是 KASLR：`# CONFIG_RANDOMIZE_BASE is not set`，不存在随机加载偏移；
- 不是 rootfs/模块：崩溃发生在 rootfs 挂载之前，模块尚未加载；
- 不是镜像布局：`Image.gz`、追加 DTB、空 ramdisk、cmdline 均已用 `unpack_bootimg` 核对；
- 不是单次偶发：同一镜像多次复现，且崩溃点随机漂移。

**最可能的根因：Cortex-A53 errata workaround 被关闭**

MSM8916 的 CPU 是 Cortex-A53。之前的内核配置把这些选项全部设成了 `n`：

```text
# CONFIG_ARM64_ERRATUM_826319 is not set
# CONFIG_ARM64_ERRATUM_827319 is not set
# CONFIG_ARM64_ERRATUM_824069 is not set
# CONFIG_ARM64_ERRATUM_819472 is not set
# CONFIG_ARM64_ERRATUM_843419 is not set
```

它们分别涉及：

| 选项 | 问题 |
| --- | --- |
| 826319 | 写操作等待读数据时可能死锁 |
| 827319 | 数据缓存 clean 可能与互联事务重叠 |
| 824069 | CleanShared snoop 后缓存行可能未被标记为 clean |
| 819472 | Store exclusive 可能造成数据损坏 |
| 843419 | load/store 可能访问错误地址 |

关闭这些 workaround 后，缓存维护和原子操作在特定时序下会破坏内存内容。
这能解释：

- 崩溃点在不同 initcall 之间漂移；
- 代码段/指针被写成异常值；
- 热重启时缓存状态更“脏”，更容易触发。

**修复与验证方法**

```text
CONFIG_ARM64_ERRATUM_826319=y
CONFIG_ARM64_ERRATUM_827319=y
CONFIG_ARM64_ERRATUM_824069=y
CONFIG_ARM64_ERRATUM_819472=y
CONFIG_ARM64_ERRATUM_843419=y
```

验证不能只看“这次起来了”，而要连续多次冷启动和热重启，统计成功率；
同时保留 `boot_wifi_qrtr.img` 作为对照镜像。

**操作建议（在根因完全确认前）**

- 优先**断电冷启动**：拔 USB、等待、再上电；
- 不要用 `fastboot reboot` 或系统内 `reboot` 作为常规启动方式；
- 需要重启时用 `poweroff`，再断电上电；
- 每次刷写前保留上一版 boot，失败可回滚。

**验证结果（内核 #13）**

打开 A53 errata workaround 后连续 5 次启动，仍有 4 次 panic，说明它不是唯一根因。
新的崩溃签名是早期 slab/timer 元数据被写成 `0x0101010101010101`、`0x1f8`
这类值，例如：

```text
__slab_alloc_node.isra.0
__mod_timer
idle_worker_timeout
```

这更像内存被覆盖，或者 DRAM/引导器缓存状态问题，而不是单个驱动。

**下一步（部分已执行，见 13.4.8.1）**

- 暂时移除 `drivers/base/bus.c`、`kernel/pid.c`、`kernel/workqueue.c` 里的调试打印，
  保留 `lib/klist.c` 的 `kref_get_unless_zero` 修复，做对照启动；
- 再评估 `/memory@80000000` 写死 512MB 是否与真实内存布局一致；
- 根因确认前继续用冷启动，并保留可回滚的 boot 镜像。

**后续观察（2026-10-29）**

未修改内核、未重新刷写的情况下，用户连续多次冷启动成功，当前运行的仍是 #13。
这说明崩溃是间歇性的，不能把“连续成功几次”当作根因已修复。

同一天从板端 `/dev/mmcblk0p12` 导出了精确 boot 镜像，SHA-256 与刷入版本一致：

```text
92976df4fa5eb1e6e9696ae6745b860dcb37600257f9d42cc3195094c79cc2bd
```

构建产物、日志和镜像已从易失的 `/tmp/opencode` 转到持久目录
`/home/aiqiang/msm8916/mf601-artifacts/`。教训是：**唯一的 boot 镜像不要只放在 `/tmp`**。

#### 13.4.8.1 内核 #14 对照实验（2026-10-29）

**为什么要再做一次对照**

之前的 `bus.c`、`pid.c`、`workqueue.c` 调试打印是为了追崩溃临时加的，其中
`BUSDUMP` 还会遍历 klist 并读取节点字段。它们本身可能改变时序或触发 UAF，
所以不能把“带调试代码的内核仍然崩”直接归因到原始内核。

这次只改一个变量：

- 移除上述三个文件的调试打印；
- 保留 `lib/klist.c` 的 `kref_get_unless_zero` 修复；
- 保留 FDT 日志和 DTS；
- 内核版本仍为 `6.16.0-rc5+`，boot 镜像为 `boot_wifi_no_debug.img`。

```text
大小      3,319,808 bytes
SHA-256   78ceecdbe7634319bed03dfdc81f3eb72a622b52afd474ea5191fa1a77f43ef7
```

**三次冷启动结果**

| 次数 | 结果 | 最后可见位置 |
| --- | --- | --- |
| 1 | panic | `seg6_init` 打印后，在 RCU softirq 中崩溃 |
| 2 | 早期复位 | 停在 `rcu: Hierarchical SRCU implementation.` |
| 3 | 成功 | 进入 Debian 登录，USB SSH 可用 |

结果是 **1 次成功 / 3 次尝试**。这说明移除调试打印并没有修复问题；
#13 和 #14 都表现为间歇性失败，不能再用“这次起来了”判断稳定。

**panic 现场**

```text
Unable to handle kernel NULL pointer dereference at virtual address 00000000000001d4
Internal error: Oops: 0000000086000004 [#1]  SMP
CPU: 0 UID: 0 PID: 1 Comm: swapper/0 Not tainted 6.16.0-rc5+ #14 NONE
pc : 0x1d4
lr : rcu_core+0x1f8/0x37c
...
Call trace:
 0x1d4 (P)
 rcu_core_si+0xc/0x14
 handle_softirqs+0x180/0x1c8
 ...
 console_unlock+0x5c/0xac
 vprintk_emit+0x1bc/0x1d0
 ...
 seg6_init+0x58/0x5c
 inet6_init+0x248/0x35c
 ...
Kernel panic - not syncing: Oops: Fatal exception in interrupt
```

`pc=0x1d4` 不是合法函数地址，`x28` 也是 `0x1d4`。它表示 RCU 回调的
`func` 指针被写坏，CPU 跳到了 `0x1d4`。崩溃发生在打印 IPv6 `seg6`
初始化日志时，但根因不是 `seg6` 本身；打印只是让已存在的内存破坏暴露出来。

同一份串口历史里还保留了 #13 的另一种失败：

```text
Unable to handle kernel paging request at virtual address 0000000010000011
pc : xas_create+0x1f8/0x298
...
Call trace:
 xas_create
 xas_store
 ida_alloc_range
 proc_alloc_inum
 proc_register
 _proc_mkdir
 init_irq_proc
 kernel_init_freeable
Kernel panic - not syncing: Attempted to kill init! exitcode=0x0000000b
```

`proc_inum_ida` 的 xarray 头变成了 `0x10000011`。两次失败点不同，但都属于
内核静态数据/指针被写坏，而不是某个固定驱动报错。

**内存测试**

先确认内核实际拿到的内存布局：

```bash
cat /proc/iomem | head -30
free -m
```

关键区域：

```text
80000000-85ffffff : System RAM
86000000-8bcfffff : reserved          # mpss/tz 等保留区
8bd00000-8e0fffff : System RAM
8e100000-8e7fffff : reserved          # wcnss/mba 等
8e800000-9fffffff : System RAM
```

`/sys/firmware/devicetree/base/memory@80000000/reg` 是
`0x80000000` + `0x20000000`，即 512MB；`MemTotal` 约 394MB，
差额主要是 modem/WCNSS/TZ 等保留区。当前没有证据表明 512MB 内存节点写错。

安装并运行：

```bash
apt-get install -y memtester
memtester 64M 1
```

结果是 18 项测试全部 `ok`，最后输出 `Done.`，没有 `FAILURE`。
但这只覆盖本次分配的 **64MB**，不能证明整块 512MB DRAM、保留区或
DMA 路径都健康。`memtester` 通过只能作为“暂未发现明显 DRAM 数据错误”的证据。

**记录串口时不要开第二个读者**

板子的 `/dev/ttyACM0` 只能有一个读者。用 tmux 里的 picocom，再用
`capture-pane` 读历史：

```bash
tmux capture-pane -p -t 0:1.0 -S -4000 > /tmp/opencode/serial_pane_after_14.txt
grep -nE 'Kernel panic|Unable to handle|pc :|Call trace|Booting Linux' \
  /tmp/opencode/serial_pane_after_14.txt
```

串口每行出现两次是 `earlycon` 和 `keep_bootcon` 同时输出，不是两个读者。

**这次实验的结论**

- 调试插桩不是根因；
- 失败点漂移，支持“随机内存破坏”，而不是单一驱动；
- 64MB `memtester` 通过，但覆盖不足；
- 512MB 内存节点与 `/proc/iomem` 一致，暂时不能把问题归到 DTS 内存大小；
- 下一步应做更大块内存测试、`slub_debug`/RCU 对象调试，以及未压缩 `Image`
  对照，再回到 LK/DDR 和硬件侧。

对照实验的价值不在于“这次是否启动成功”，而在于每一步只改一个变量，
并且保留可回滚镜像和完整串口证据。

---

### 13.4.9 `Unable to initialise architected timer`

**现象**

```text
Kernel panic - not syncing: Unable to initialise architected timer.
```

之后主机看不到 USB 设备，`adb devices` 显示 offline，`fastboot devices` 为空。

**含义**

内核在 ARM architected timer 初始化阶段就 panic，用户空间和 USB gadget 都还没有起来。
这不是 rootfs、SSH 或 RNDIS 配置问题；此时任何网络登录手段都不可用。

**恢复**

1. 按住 RESET 再插 USB，进入 lk1st fastboot（`18d1:d00d`）；
2. `fastboot devices` 确认能看到序列号；
3. 用已知可用的 boot 镜像 `fastboot flash boot` 回滚；
4. 系统若能起来，也可用 `adb reboot edl`，但不要指望 `adb reboot bootloader`。

**注意**

- 该 panic 发生在旧内核上，与“新 boot 镜像尚未刷入”无关；
- 不要用 `fastboot boot` 去“试试看”，它只会引入新的变量；
- panic 后 USB 不枚举是结果，不是原因，不要从 USB 侧开始排查；
- **fastboot 模式本身不会 panic**；panic 都发生在 `fastboot reboot` 之后的内核 init 阶段；
- 本平台多次出现 `fastboot reboot` 后必 panic、断电重上电才能正常启动的现象，
  所以刷写完成后优先“拔 USB 断电再上电”，不要依赖 `fastboot reboot`。

**状态**

已复现；通过物理 RESET 恢复。

---

### 13.4.10 没有 `wlan0`：`failed to initialize qmi handle`

**现象**

```text
qcom-wcnss-pil a204000.remoteproc: failed to initialize qmi handle
remoteproc remoteproc0: releasing a204000.remoteproc
platform a204000.remoteproc: deferred probe pending: (reason unknown)
```

`ip -br link` 没有 `wlan0`；`lsmod` 有 `qcom_wcnss_pil` 和 `cfg80211`，
但没有 `mac80211`/`wcn36xx`。

**根因**

`CONFIG_QRTR` 未启用。`qcom_sysmon` 初始化 QMI 时需要 `AF_QIPCRTR`
地址族，`sock_create_kern()` 返回 `-EAFNOSUPPORT`，被转换成 `-EPROBE_DEFER`，
WCNSS remoteproc 永远等不到依赖。

**修复**

```text
CONFIG_QRTR=y
CONFIG_QRTR_SMD=y
```

**注意**

- `deferred probe pending` 不一定是时序问题，也可能是依赖从未被编译；
- `qmi handle` 失败不是 modem 问题，不要先去开 modem/QMI 客户端；
- 详细定位过程见 [14.3.6](./14-Advanced-Topics.md#1436-案例failed-to-initialize-qmi-handle-的定位过程)。

**状态**

已定位并用新 boot 修复；6.18 下加载 `qcom_wcnss_pil` 后 `wlan0` 已出现并成功连接路由器。

---

## 13.5 存储与 rootfs

### 13.5.1 把 LK 的 p13 当 Linux 的 p13

**现象**

```text
root=/dev/mmcblk0p13
```

启动失败，找不到 ext4 或 rootfs。

**原因**

Linux p13 是约 512KB 的小分区；LK 的 `wrp0p13` 才是 0-based 的 rootfs，对应 Linux p14。

**处置**

```text
root=/dev/mmcblk0p14
```

并现场用 `lsblk`/`blkid` 确认。

**状态**

已定位。

---

### 13.5.2 `root=UUID` 无 initramfs

**现象**

```text
VFS: Cannot open root device "UUID=..." or unknown-block(0,0)
```

**原因**

内核没有 initramfs 用户空间来解析文件系统 UUID。

**处置**

- 使用 `root=/dev/mmcblk0p14`；或
- 提供可执行的 initramfs，由它解析 UUID 并 `switch_root`。

**状态**

已定位。

---

### 13.5.3 有 p14 但 ext4 挂载失败

**可能原因**

- p14 不是 ext4；
- 超级块损坏；
- 分区偏移错误；
- 写入了错误镜像；
- 文件系统特性不被内核支持。

**检查**

```bash
blkid /dev/mmcblk0p14
dmesg | grep -i ext4
e2fsck -f /dev/mmcblk0p14
```

**状态**

按现场证据判断。

---

### 13.5.4 挂载成功但无 init

**现象**

```text
VFS: Mounted root ...
但无 systemd / login
```

**原因**

不是存储层问题，可能是：

- `/sbin/init` 缺失；
- init 架构错误；
- 权限错误；
- console/getty 未配置；
- systemd 依赖失败。

**处置**

检查 rootfs 的 `/sbin/init`、`/etc/systemd/system`、getty。

**状态**

按现场证据判断。

---

## 13.6 用户空间

### 13.6.1 `chpasswd` PAM 失败

**现象**

```text
chpasswd: (user root) pam_chauthtok() failed
Authentication token manipulation error
```

**原因**

chroot 中 PAM 环境不完整，或 `/proc`/`/dev` 未挂载。

**处置**

- 优先 `chroot ... passwd root`；
- 必要时使用 shadow 哈希应急；
- 验证 `passwd -S root`。

**状态**

已遇到，已用应急方法完成。

---

### 13.6.2 串口登录输入错位

**现象**

```text
login: login
密码：********
登录错误
用户名：root
密码：****
登录错误
```

> 示例中的密码已隐去；实际现象是密码只被读入末尾几位。

**原因**

用户名/密码发送过快，或前一次输入残留。

**处置**

等待干净提示，分两步发送用户名和密码；必要时 `Ctrl-C` 清除。

**状态**

已定位，非密码错误。

---

### 13.6.3 systemd 服务失败

**现象**

```text
Failed to start e2scrub_reap.service
Failed to start zramswap.service
Failed to start systemd-hostnamed.service
Failed to start qrtr-ns.service
Dependency failed for rmtfs.service
```

**判断**

这些不一定是启动阻塞项。先检查：

```bash
systemctl is-system-running
systemctl --failed
systemctl status <service>
journalctl -u <service> -b
```

**状态**

存在但未阻止串口登录。

---

### 13.6.4 SSH 服务启动但无法登录

**可能原因**

- 主机无 RNDIS/IP；
- 路由/防火墙；
- `PermitRootLogin`；
- 密码/PAM；
- sshd 未监听；
- 主机密钥/known_hosts。

**处置**

按“IP → 路由 → 端口 → 认证”顺序检查。

**状态**

当前 SSH 服务已启动，主机经 RNDIS 用密钥登录已验证；换网络环境时仍需重查 IP/路由/端口。

---

### 13.6.5 大量 systemd 服务失败：内核配置缺口

**现象**

一次启动后 `systemctl --failed` 同时列出：

```text
apt-daily-upgrade.service    failed
systemd-sysusers.service     failed
systemd-update-utmp.service  failed
systemd-binfmt.service       failed
zramswap.service             failed
systemd-hostnamed.service    failed
```

单看每条日志像是不同问题，实际要先把它们归类，再找共同根因。

**逐条证据**

| 服务 | 关键日志 | 根因 |
| --- | --- | --- |
| `apt-daily-upgrade` | `E: Could not acquire lock` | `CONFIG_FILE_LOCKING=n` |
| `systemd-sysusers` | `Failed to take /etc/passwd lock: Permission denied` | 同上 |
| `systemd-update-utmp` | `Failed to write utmp record: Permission denied` | 同上 |
| `systemd-timesyncd` | `clock_adjtime(): Function not implemented` | `CONFIG_POSIX_TIMERS=n` |
| `systemd-binfmt` | `Failed to flush binfmt_misc rules` | `CONFIG_BINFMT_MISC=n` |
| `zramswap` | `Module zram not found` | `CONFIG_ZRAM=n` |
| `timedatectl` | `RTC time: n/a` | `CONFIG_RTC_CLASS=n` |

**如何确认锁的问题**

`usermod` 报“无法锁定 /etc/passwd”，但 `sed -i` 能改，说明不是权限或只读。
用 Python 直接测文件锁：

```python
import fcntl
f = open("/etc/passwd", "r+")
fcntl.lockf(f, fcntl.LOCK_EX | fcntl.LOCK_NB)
```

返回 `Permission denied`（`EACCES`），而 root 对文件本身有写权限，
于是怀疑内核没有编译文件锁支持：

```bash
grep CONFIG_FILE_LOCKING .config
# CONFIG_FILE_LOCKING is not set
```

**如何确认 `clock_adjtime` 的问题**

timesyncd 的日志只写 `Function not implemented`（`ENOSYS`）。用 `ctypes`
直接调系统调用可以排除 systemd 沙箱和 glibc：

```python
libc.syscall(266, 0, byref(tx))   # __NR_clock_adjtime
```

同样返回 `ENOSYS`，再查配置：

```bash
grep CONFIG_POSIX_TIMERS .config
# CONFIG_POSIX_TIMERS is not set
```

`CONFIG_POSIX_TIMERS` 不只影响 `timer_create`，也控制 `clock_adjtime`，
所以 NTP 客户端无法微调时钟。

**修复**

这些选项要在内核配置里一起打开，重新编译并刷 boot：

```text
CONFIG_FILE_LOCKING=y
CONFIG_POSIX_TIMERS=y
CONFIG_RTC_CLASS=y
CONFIG_RTC_DRV_PM8XXX=y
CONFIG_RTC_HCTOSYS=y
CONFIG_RTC_SYSTOHC=y
CONFIG_ZRAM=m
CONFIG_BINFMT_MISC=y
```

只改 rootfs 或重启服务没有用，因为缺的是内核能力。

**修复后的验证**

重新编译并刷入后逐项确认，而不是只看服务名：

```bash
python3 -c '
import fcntl
f = open("/etc/passwd", "r+")
fcntl.lockf(f, fcntl.LOCK_EX | fcntl.LOCK_NB)
print("FILE_LOCK_OK")'
```

```text
FILE_LOCK_OK
```

```bash
timedatectl | grep -E "RTC time|synchronized|NTP service"
```

```text
RTC time: 四 1970-01-01 00:07:32
System clock synchronized: yes
NTP service: active
```

`RTC time` 是 1970，因为这块板没有后备电池，属于预期；关键是
`System clock synchronized: yes`，说明 `clock_adjtime` 已经可用。

其余三项的修复细节：

| 项目 | 现象 | 处理 |
| --- | --- | --- |
| zram | `comp_algorithm` 只支持 `lzo-rle` / `lzo` | `/etc/default/zramswap` 设 `ALGO=lzo-rle` |
| binfmt | `/usr/lib/binfmt.d/python3.11.conf` 无效 | 删除该文件，服务不再失败 |
| rmtfs | 无 modem，仍反复重启 | `systemctl mask rmtfs` |

最后清理历史失败状态并复查：

```bash
systemctl reset-failed
systemctl --failed
```

```text
0 loaded units listed.
```

**排查原则**

1. `systemctl --failed` 不要逐条修，先按“锁 / 时间 / 模块 / 命名空间”归类；
2. 用户态报 `Permission denied` 时，root 仍失败要怀疑内核能力，而不是文件权限；
3. `Function not implemented` 优先查 syscall 对应的 `CONFIG_*`；
4. 用最小复现（Python `fcntl` / `syscall`）把 systemd、glibc 变量排除掉；
5. 一次内核构建修复一组配置，避免反复刷机。

---

## 13.7 USB 与网络

### 13.7.1 主机看不到 RNDIS

**可能原因**

- UDC 未出现；
- gadget 未创建/未绑定；
- extcon/role 未就绪；
- VBUS/线/端口；
- 主机 RNDIS 驱动；
- USB ID 不是网络配置。

**检查**

```bash
(板端) ls /sys/class/udc
(板端) ip -br addr
(主机) lsusb
(主机) dmesg | tail
(主机) ip -br addr
```

**状态**

当前未确认。

---

### 13.7.2 板端 `usb0` 配置成功但主机无设备

历史日志：

```text
RNDIS: configured usb0: 192.168.42.2/255.255.255.0 up
```

但主机仍无 `1d6b:0104`。

**含义**

板端用户空间配置完成，不等于 USB 枚举完成。

**可能方向**

- UDC 未 pull-up；
- VBUS 未检测；
- role 未切换；
- PHY/控制器未运行；
- USB 线/端口。

**状态**

未定位。

---

### 13.7.3 `18d1:d001` 误判

**现象**

主机 `lsusb` 看到：

```text
18d1:d001
```

**错误结论**

“RNDIS 已经可用。”

**正确结论**

只能说明某个 USB 设备/配置出现。必须继续验证：

```text
RNDIS 接口 → 主机网卡 → IP → ping → SSH
```

**状态**

已知误判风险。

---

## 13.8 诊断决策树

### 13.8.1 无串口输出

```text
检查电源/接线/共地
  → 检查串口设备节点
    → 检查波特率
      → 检查引导器是否运行
        → 检查 PBL/SBL1/TZ
```

### 13.8.2 有引导器，无内核

```text
检查 boot.img 格式
  → 检查 kernel/DTB 地址
    → 检查压缩格式
      → 检查 64 位固件
        → 检查串口 earlycon
```

### 13.8.3 内核启动，找不到 rootfs

```text
检查 MMC 日志
  → 检查 mmcblk0
    → 检查 GPT/分区
      → 检查 root=
        → 检查 ext4
          → 检查 initramfs/UUID
```

### 13.8.4 挂载 rootfs，无登录

```text
检查 /sbin/init
  → 检查 systemd target
    → 检查 getty
      → 检查 securetty/PAM
        → 检查串口占用/输入
```

### 13.8.5 登录成功，网络不通

```text
检查 UDC
  → 检查 gadget
    → 检查主机枚举
      → 检查 usb0/IP
        → 检查路由/防火墙
          → 检查 sshd
```

---

## 13.9 不应重复的方案

| 方案 | 原因 |
| --- | --- |
| 社区 6.4 initramfs + 6.16 内核 | 已失败，根因未定位 |
| 无 initramfs 时使用 `root=UUID` | 无法解析 |
| `root=/dev/mmcblk0p13` | 不是当前 rootfs |
| `fastboot boot` 作为持久安装 | 不写分区 |
| `mkbootimg --dtb` 依赖 header v0 | 可能不生效 |
| `clk_ignore_unused` 掩盖串口问题 | 隐藏真实时钟/OPP 故障 |
| 单次成功即宣布稳定 | 随机问题仍存在 |
| 64MB `memtester` 通过即判定整块 DRAM 健康 | 只覆盖分配到的 64MB，保留区/DMA 未测 |
| 用带调试插桩的内核判断原始内核 | 调试代码会改变时序，甚至自己触发 UAF |
| 把 `18d1:d001` 当 RNDIS 成功 | USB ID 不等于网络 |

---

## 本章小结

1. 故障应按电源/固件、引导器/DTB、内核、存储/rootfs、用户空间、USB/网络分层定位。
2. 已定位的问题包括 charger 循环、32 位 TZ、p13/p14、UUID 无 initramfs、PM_OPP、fastboot boot 等。
3. 未定位的问题包括 6.16 + 社区 initramfs 的 Oops、随机卡死、RNDIS 主机枚举。
4. 失败方案必须记录，不能包装成成功经验。
5. 诊断应以串口日志、分区信息、配置和重复实验为依据。
6. #14 对照表明调试插桩不是根因；64MB `memtester` 通过只排除一部分 DRAM 问题，
   仍需更大范围内存测试和 `slub`/RCU 对象调试。

下一章讨论当前未完成项的继续研究方向。
