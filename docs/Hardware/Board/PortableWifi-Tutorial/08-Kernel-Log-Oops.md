# 第 8 章 内核日志、Oops 与调试方法

## 本章目标

本章讨论内核启动日志和异常现场的分析方法。读者应理解：

1. `printk`、`earlycon`、`console` 和 `dmesg` 的关系；
2. 内核日志的级别、格式和时间戳；
3. Oops、panic、BUG、WARN 的区别；
4. 如何从 PC、LR、Call trace 和寄存器定位故障；
5. 如何使用 `initcall_debug`、KASAN、`slub_debug` 和符号化工具；
6. 如何设计可重复的崩溃实验，而不是根据单次现象下结论。

---

## 8.1 内核日志的来源

### 8.1.1 printk

内核通过 `printk()` 输出日志。每条日志包含：

```text
[时间戳] 级别/设施: 消息
```

例如：

```text
[    0.000000] Booting Linux on physical CPU 0x0000000000
[    1.234567] mmc0: SDHCI controller on ...
```

时间戳从内核启动开始计算，单位通常为秒。

### 8.1.2 earlycon

在内核 console 初始化之前，普通 `printk` 无法输出到串口。`earlycon` 提供早期控制台：

```text
earlycon=msm_serial_dm,0x78b0000
```

它直接使用 UART 寄存器地址，不依赖完整的串口驱动、时钟或中断。

作用：

- 观察内核最早期的启动；
- 定位页表、DTB、时钟初始化阶段的崩溃；
- 在 `ttyMSM0` probe 失败时仍能看到部分日志。

### 8.1.3 console

普通控制台：

```text
console=ttyMSM0,115200
```

依赖：

- 串口驱动 probe 成功；
- UART 时钟和引脚正确；
- console 注册成功。

如果 `earlycon` 有输出而 `console` 没有，说明内核已经跑到串口驱动附近，但 `ttyMSM0` 没有正常工作。

### 8.1.4 keep_bootcon

```text
keep_bootcon
```

保留早期 console，不因注册新 console 而注销它。这样可以避免在 console 切换时丢失日志。

### 8.1.5 日志级别

```text
loglevel=8
ignore_loglevel
```

- `loglevel=8` 输出所有级别（0–7）的日志；
- `ignore_loglevel` 忽略每条日志的级别，全部输出。

调试时会显著增加日志量，也可能改变时序。它们不是修复手段。

### 8.1.6 读取日志

板端：

```bash
dmesg
dmesg -w
journalctl -k -b
```

`dmesg` 读取内核环形缓冲区；缓冲区满后旧日志会被覆盖。早期日志应在启动后尽快保存。

主机侧通过串口捕获的日志不受内核环形缓冲区限制，但可能受 tmux 历史长度限制。

---

## 8.2 启动日志的分层

一次正常启动的日志大致按以下顺序出现：

```text
引导器
  → 内核解压/入口
    → 早期架构初始化
      → 内存/页表
        → DTB 解析
          → 时钟/电源/中断
            → 平台设备 probe
              → 存储控制器
                → 分区
                  → 文件系统
                    → init/systemd
```

排障时，先找“最后一条成功日志”和“第一条失败日志”：

```text
[ok] 某阶段完成
[??] 下一条异常/缺失
```

不要只看最后一行。最后一行可能只是崩溃后的次生输出。

---

## 8.3 Oops、panic、BUG、WARN

### 8.3.1 Oops

Oops 表示内核检测到非法操作，例如：

- 空指针解引用；
- 非法地址访问；
- 未定义指令；
- 对齐错误；
- 栈溢出。

典型开头：

```text
Unable to handle kernel NULL pointer dereference at virtual address 0000000000000000
Unable to handle kernel paging request at virtual address ...
Internal error: Oops: ...
```

Oops 不一定会立即停止系统；如果发生在关键路径（如 `kthreadd`、调度器、VFS），系统可能无法继续。

### 8.3.2 panic

panic 表示内核认为系统无法继续运行：

```text
Kernel panic - not syncing: ...
```

常见原因：

- 根文件系统无法挂载；
- init 无法执行；
- 关键内核线程死亡；
- `panic_on_warn=1` 时将 WARN 升级为 panic；
- 内存严重损坏。

### 8.3.3 BUG

`BUG()` 表示内核主动触发异常，通常用于“不可能发生”的条件。它会打印文件、行号和调用栈。

### 8.3.4 WARN

`WARN()` 表示检测到异常但系统还能继续。典型输出：

```text
WARNING: CPU: 0 PID: 11 at fs/dcache.c:828 dput+0x198/0x1a8
```

WARN 可能是严重问题的早期信号，也可能只是边界条件。不能因为“系统还在运行”就忽略。

### 8.3.5 区别

| 类型 | 是否主动 | 是否致命 | 典型用途 |
| --- | --- | --- | --- |
| Oops | 异常触发 | 取决于上下文 | 非法内存/指令 |
| panic | 主动或异常升级 | 是 | 无法继续 |
| BUG | 主动 | 通常是 | 不可能条件 |
| WARN | 主动 | 否 | 异常但可继续 |

---

## 8.4 Oops 的结构

### 8.4.1 头部

示例：

```text
Unable to handle kernel paging request at virtual address ffff...
Mem abort info:
  ESR = ...
  EC = ...
  FSC = ...
pc : some_function+0x.../0x...
lr : caller+0x.../0x...
```

关键字段：

| 字段 | 含义 |
| --- | --- |
| fault address | 访问失败的虚拟地址 |
| `pc` | 出错指令地址 |
| `lr` | 返回地址 |
| `ESR` | 异常综合征寄存器 |
| `EC` | 异常类别 |
| `FSC` | 故障状态码 |
| `sp` | 栈指针 |
| `x0`–`x30` | 通用寄存器 |

### 8.4.2 Call trace

```text
Call trace:
  function_a
  function_b
  function_c
```

调用栈帮助判断代码路径。但要注意：

- 编译器优化可能内联函数；
- 栈被破坏时调用栈不可信；
- 中断/工作队列上下文与进程上下文不同；
- 最后一行不一定是根因函数。

### 8.4.3 Code

```text
Code: ... (f9000013)
```

反汇编片段用于确认出错指令。例如：

```text
str x19, [x0]
```

若 `x0 = 0`，则是对空指针写入。需要结合寄存器值判断 `x0` 为什么为 0。

### 8.4.4 寄存器

寄存器值可以揭示：

- 指针是否为空；
- 指针是否指向非法区域；
- 数据是否像 ASCII 字符串；
- 栈是否越界。

例如历史日志中出现：

```text
0x73676572
```

其 ASCII 为 `"regs"`。这说明某个指针字段被字符串内容覆盖，而不是普通的空指针。

### 8.4.5 上下文

注意日志中的：

```text
CPU: 0 PID: 2 Comm: kthreadd
Workqueue: events ...
```

- `PID 2` 通常是 `kthreadd`；
- `Workqueue` 表示工作队列上下文；
- `Comm` 是进程名；
- 同一函数在不同上下文中的根因可能不同。

---

## 8.5 符号化与辅助工具

### 8.5.1 保留构建产物

要解析地址，需要：

- `vmlinux`；
- `System.map`；
- 内核源码；
- 与镜像完全匹配的 `.config`。

没有这些，`pc : function+0x...` 只能看到函数名，无法定位行号。

### 8.5.2 `decode_stacktrace.sh`

内核源码：

```text
scripts/decode_stacktrace.sh
```

使用示例：

```bash
scripts/decode_stacktrace.sh vmlinux < oops.log
```

它可以把栈地址转换为函数和行号。

### 8.5.3 `addr2line`

```bash
aarch64-linux-gnu-addr2line -e vmlinux -f -i 0xffff...
```

或使用内核脚本：

```text
scripts/faddr2line vmlinux function+0xoffset/0xsize
```

### 8.5.4 KASAN

KASAN 用于检测：

- 越界访问；
- use-after-free；
- 栈/全局变量越界。

启用代价：

- 内核体积显著增大；
- 内存占用增加；
- 启动变慢；
- 地址布局改变。

在本平台 512MB 内存下，KASAN 可能引入新的布局问题，必须区分“KASAN 报告的真实 bug”和“KASAN 配置导致的资源问题”。

### 8.5.5 slub_debug

`slub_debug` 可以检测：

- redzone 越界；
- poison 覆盖；
- 部分分配/释放错误。

但它不能检测“正在使用的对象中的指针被字符串覆盖”。历史日志中 `"regs"` 覆盖指针的情况，`slub_debug` 不一定能抓到。

### 8.5.6 initcall_debug

```text
initcall_debug
```

输出每个 initcall 的耗时和返回值。适合定位“启动卡在哪个初始化函数”。

注意：

- 改变时序，可能让随机 bug 移动；
- 日志量很大；
- 只用于诊断，不是修复。

### 8.5.7 panic_on_warn

```text
panic_on_warn=1
```

把 WARN 升级为 panic，便于在第一次异常时停机并保留现场。

代价：

- 一些非致命 WARN 会导致系统无法启动；
- 需要配合串口日志和 `panic=0` 使用。

---

## 8.6 调试方法

### 8.6.1 先确定失败阶段

将日志分为：

```text
引导器
内核入口
内存/页表
DTB
时钟/电源
存储
文件系统
init/systemd
网络
```

先判断失败发生在哪一段，再选择工具。

### 8.6.2 找到最后成功点

例如：

```text
[ok] mmc0: SDHCI controller
[ok] mmcblk0: ...
[??] 没有 mmcblk0p14
```

问题可能在 GPT 解析或分区驱动，而不是 ext4。

### 8.6.3 重复实验

随机崩溃至少重复三次。记录：

- 每次崩溃时间；
- 崩溃函数；
- 是否同一镜像；
- 是否同一起始条件；
- 是否与温度/供电/USB 插拔相关。

单次崩溃不能证明某个配置有罪。

### 8.6.4 控制变量

一次只改一个：

- 只替换 ramdisk；
- 只改一个 Kconfig；
- 只改一个 cmdline；
- 只改 DTB 的一个节点。

保留 A/B 两组镜像和日志。

### 8.6.5 从配置二分

若怀疑某个 Kconfig 选项：

1. 保留能启动的最小配置；
2. 逐步加入目标功能；
3. 每次只加一组相关选项；
4. 记录第一次出现故障的步骤；
5. 再在该组内二分。

不要一次打开几十个选项。

---

## 8.7 本平台的故障案例

### 8.7.1 `root=UUID` 无 initramfs

日志：

```text
VFS: Cannot open root device "UUID=..." or unknown-block(0,0)
```

这不是 Oops，而是根设备解析失败。根因是缺少 initramfs 解析者。

### 8.7.2 `probe ... returned 517`

日志：

```text
probe of 78d9000.usb returned 517
```

`517` 是 `-EPROBE_DEFER`，表示驱动主动等待依赖。常见原因：

- extcon provider 未就绪；
- regulator 未就绪；
- 模块未加载；
- 设备树引用顺序不满足。

这不是“USB 驱动代码错误”的同义词。

### 8.7.3 `-95` 与 PM_OPP

日志：

```text
msm_serial ... failed with error -95
cx: error -95: Failed to add OPP table for index 0
```

`-95` 是 `-EOPNOTSUPP`。在本平台，它与缺少 `PM_OPP`/OPP 表有关。修复方向是补齐电源/OPP 依赖，而不是用 `clk_ignore_unused` 掩盖。

### 8.7.4 `map_write` 与 `kthreadd`

在“6.16 内核 + 社区 initramfs”实验中，出现过 `map_write` 相关 Oops，发生在 `kthreadd` 附近。

当前只能确认：

- 同一内核 + 空 ramdisk + p14 可启动；
- 该组合失败；
- 根因未定位。

不能据此断言“initramfs 文件损坏”或“UUID 错误”。

### 8.7.5 `alloc_vmap_area` 与 vmap 链表

历史最小 initramfs 实验中，出现过：

```text
insert_vmap_area
alloc_vmap_area
copy_process
kthreadd
```

坏指针形如：

```text
f0ffff0000028fa1
```

这类地址不是合法内核指针，提示 vmap 区域链表被破坏。它发生在 `kthreadd` 创建阶段，不能简单归因于 Debian initramfs 的内容。

### 8.7.6 `"regs"` 字符串覆盖指针

历史日志中出现：

```text
0x73676572
```

对应 ASCII `"regs"`。这说明某个指针字段被字符串内容覆盖，属于内存破坏，而不是普通空指针。

这类问题需要：

- KASAN；
- 内存布局检查；
- 驱动/固件/供电排查；
- 控制变量重复实验。

---

## 8.8 日志捕获与保存

### 8.8.1 串口日志

优点：

- 能捕获引导器和内核最早输出；
- 不依赖内核环形缓冲区；
- 适合崩溃现场。

缺点：

- 需要唯一读者；
- tmux 历史有限；
- 需要手动保存。

### 8.8.2 板端日志

启动成功后：

```bash
dmesg > /root/dmesg-$(date +%Y%m%d-%H%M%S).log
journalctl -k -b > /root/journal-kernel.log
```

若系统已经无法启动，只能依赖串口。

### 8.8.3 pstore

部分平台支持 pstore，可在重启后保留崩溃日志。但是否可用取决于：

- 内核配置；
- 存储后端；
- 平台支持；
- 崩溃类型。

不能假定 pstore 一定可用。

---

## 8.9 常见误区

| 误区 | 问题 |
| --- | --- |
| 只看最后一行 | 最后一行常是次生错误 |
| 把 `517` 当驱动 bug | 它通常是 defer |
| 把 `WARN` 当无关 | 可能是内存破坏前兆 |
| 一次改多个配置 | 无法定位因果 |
| 单次成功就宣布稳定 | 随机问题仍可能存在 |
| 用 `clk_ignore_unused` 掩盖 | 隐藏真实电源/时钟问题 |
| 没有 `vmlinux` 就分析地址 | 无法符号化 |
| 把 `18d1:d001` 当 RNDIS 成功 | USB ID 不等于网络可用 |

---

## 本章小结

1. `earlycon`、`console`、`keep_bootcon` 和日志级别共同决定能看到多少启动信息。
2. Oops、panic、BUG、WARN 的严重性和处理方式不同，不能混用。
3. Oops 分析应结合 fault address、PC、LR、Call trace、寄存器和上下文。
4. 符号化需要匹配的 `vmlinux`、`System.map` 和源码。
5. 随机崩溃必须重复实验和控制变量，单次现象不能作为结论。
6. 本平台当前仍有未定位的早期 Oops；必须明确标注为失败/推断，而不是成功经验。

下一章进入 MMC、SDHCI、块设备和 ext4，分析存储链如何支撑 rootfs。
