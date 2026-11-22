# 第 4 章 Fastboot、EDL 与分区

## 本章目标

本章讨论 eMMC 的两种主要访问方式：fastboot 和 EDL。读者应理解：

1. fastboot 与 EDL 的适用场景和风险差异；
2. `fastboot flash boot` 与 `fastboot boot` 的本质区别；
3. EDL 的 GPT 读取、分区备份和整分区写入；
4. 为什么 eMMC 分区会出现两套编号；
5. 如何设计一次可回滚的刷写流程。

---

## 4.1 两种访问模式

### 4.1.1 Fastboot

fastboot 运行在引导器（aboot 或 lk2nd/lk1st）中，通过 USB 接收主机命令，对指定分区执行读写。

特点：

- 需要引导器正常工作；
- 通常按分区名访问，如 `boot`；
- 适合刷写内核、boot、rootfs；
- 分区名和大小由当前 GPT/引导器决定；
- 操作相对简单，但错误刷写仍会破坏系统。

主机侧检查：

```bash
fastboot devices
```

正常输出类似：

```text
32641e3e    fastboot
```

### 4.1.2 EDL

EDL（Emergency Download）运行在 SoC 的 Boot ROM 或低层固件中，通过 Qualcomm 9008 协议访问 eMMC。

特点：

- 不依赖 Android 或 Linux 系统；
- 可读写 GPT、aboot、boot、rootfs 等分区；
- 可用于设备“变砖”后的恢复；
- 需要 `edl` 工具和足够权限；
- 操作风险更高，错误写入关键分区可能导致设备无法启动。

主机侧检查：

```bash
lsusb | grep -i 05c6
```

典型 ID：

```text
05c6:9008  Qualcomm, Inc. Gobi Wireless Modem (QDL mode)
```

### 4.1.3 选择原则

| 任务 | 优先方式 |
| --- | --- |
| 刷写 boot.img | fastboot |
| 刷写 rootfs 分区 | fastboot 或 EDL |
| 备份/恢复 GPT | EDL |
| 引导器损坏、系统无法启动 | EDL |
| 读取完整分区镜像 | EDL |
| 临时验证 boot.img | 本实验禁用 `fastboot boot`，见 4.2.4 |

若 fastboot 可用，优先使用 fastboot，减少对低层协议的依赖。只有在 fastboot 不可用或需要底层备份时，才使用 EDL。

---

## 4.2 Fastboot 操作

### 4.2.1 进入 fastboot

常见方式：

- 上电时按住特定按键；
- 从 Android 执行 `adb reboot bootloader`；
- 从 EDL 写入 lk2nd/lk1st 后自动进入；
- 串口引导器菜单选择 fastboot。

本实验的 lk2nd/lk1st 通常直接提供 fastboot。进入后主机应看到 `18d1:d00d` 或类似 ID。

本平台的实测入口是**按住 RESET 再插 USB**：上电即停在 lk1st fastboot，
`fastboot devices` 显示 `32641e3e fastboot`。注意：

- 当前 lk1st **会忽略** `adb reboot bootloader`；不要把它当成进 fastboot 的手段；
- 系统还能运行时，`adb reboot edl` 可以进 EDL，但同样不是 fastboot；
- 内核 panic、USB 不枚举时，只有物理 RESET（或 EDL 测试点）可用。

### 4.2.2 查看设备

```bash
fastboot devices
```

若没有输出，检查：

1. USB 线是否支持数据传输；
2. 板子是否真的处于 fastboot；
3. 主机 `lsusb` 是否看到设备；
4. udev 权限是否允许访问 USB 设备；
5. 是否有其他进程占用设备。

### 4.2.3 刷写 boot

```bash
fastboot flash boot /path/to/boot.img
fastboot reboot
```

本实验使用：

```text
/tmp/opencode/nokasan616/debian-kernel/boot_debian_p14.img
SHA-256 4bff1a198e9703ed457d05f072d9acace3aa41a6b352d07e80d524f51047e7f4
```

刷写输出类似：

```text
Sending 'boot' (2938 KB)        OKAY
Writing 'boot'                  OKAY
Finished. Total time: 0.440s
```

`OKAY` 只表示传输和写入命令成功，不表示内核一定能启动。必须通过串口验证。

### 4.2.4 `flash boot` 与 `boot`

| 命令 | 行为 | 持久性 |
| --- | --- | --- |
| `fastboot flash boot boot.img` | 写入 boot 分区 | 持久 |
| `fastboot boot boot.img` | 下载并临时启动 | 不持久 |

`fastboot boot` 在原理上可以快速验证镜像，但：

- 重启后仍回到 boot 分区原内容；
- 可能绕过“刷写是否成功”的验证；
- 某些引导器对临时启动的地址/镜像大小支持不同；
- 不能用于最终安装；
- 在本平台上，`fastboot boot` 曾与 LK 的解压地址/镜像布局产生额外变量，难以区分是“镜像问题”还是“临时启动路径问题”。

**本实验的硬性规则：只用 `fastboot flash boot`，不用 `fastboot boot`。**
这里的 “boot” 指 boot 分区（内核 + DTB + 空 ramdisk + cmdline），不是 bootloader；
刷 boot 不会碰 `aboot`。

### 4.2.5 刷写前检查

刷写前至少确认：

```bash
sha256sum boot.img
fastboot getvar partition-size:boot
```

本机 boot 分区大小约为 64MB（`0x4000000`）。当前镜像远小于该值。

若镜像大小接近或超过分区大小，必须停止，重新设计镜像或分区。

### 4.2.6 刷写后验证

1. 串口是否出现引导器日志；
2. 串口是否出现内核日志；
3. 内核是否能挂载 rootfs；
4. 是否出现登录提示；
5. 是否能重复启动。

不要仅凭 fastboot 的 `OKAY` 判定成功。

---

## 4.3 EDL 操作

### 4.3.1 工具与权限

`edl` 工具需要访问 USB 设备，通常需要较高权限。不要在不可信环境中随意运行来源不明的 EDL 脚本。

EDL 在 WSL 中通常不可用，因为 WSL 的 USB 透传无法可靠处理 9008 模式。应使用原生 Linux 主机。

### 4.3.2 读取 GPT

```bash
edl printgpt
```

输出包含分区名、偏移和大小。应保存输出：

```bash
edl printgpt > gpt-$(date +%Y%m%d-%H%M%S).txt
```

分区表是后续所有 `root=`、`fastboot flash` 和恢复操作的基础。

### 4.3.3 备份

至少备份：

- GPT；
- aboot / abootbak；
- boot；
- rootfs；
- 其他被修改过的分区。

示意命令（具体参数以所用 `edl` 版本为准）：

```bash
edl r boot boot-backup.img
edl r rootfs rootfs-backup.img
```

注意：`edl r` 往往读取整个分区，而不是文件系统实际使用长度。回读校验时不能用“文件系统镜像的 SHA-256”直接比较整个分区，因为分区尾部可能包含未使用空间或旧数据。

正确做法：

1. 记录源镜像长度；
2. 回读后按源长度比较：

```bash
cmp -n "$(stat -c %s source.img)" source.img readback.img
```

3. 或比较文件系统超级块、UUID、关键文件。

### 4.3.4 写入

示意：

```bash
edl w boot boot.img
edl reset --resetmode=reset
```

写入前必须确认：

- 分区名正确；
- 镜像大小不超过分区；
- 镜像来源可信；
- 已有回滚镜像；
- 串口观测已就绪。

### 4.3.5 风险

EDL 可以救砖，也可以制造砖。高风险操作包括：

- 写错分区；
- 写入截断的镜像；
- 写坏 GPT；
- 写坏 aboot；
- 在供电不稳定时写入；
- 同时运行多个 EDL 实例。

不要在未确认分区表的情况下执行“一键刷机脚本”。

---

## 4.4 分区表与当前布局

### 4.4.1 GPT 的基本结构

GPT 包含：

- 保护性 MBR；
- 主 GPT 头；
- 分区表项；
- 备份 GPT 头。

每个分区有：

- 分区名；
- 起始 LBA；
- 结束 LBA；
- 类型 GUID；
- 唯一 GUID；
- 属性。

Linux 通过 `EFI_PARTITION` 解析 GPT。若内核没有该选项，可能看不到分区。

### 4.4.2 历史布局与当前布局

历史 Android 布局中，`boot` 可能是 p22，`system` 可能是 p23。当前 lk2nd/lk1st 布局中，串口显示：

```text
wrp0p11  boot     64 MiB
wrp0p12  devinfo  1 MiB
wrp0p13  rootfs   3405 MiB
```

Linux 侧最终 rootfs 为：

```text
/dev/mmcblk0p14
```

因此，必须区分：

| 名称 | 含义 |
| --- | --- |
| fastboot `boot` | 按分区名访问，最安全 |
| LK `wrp0p11` | 当前 boot 分区，0-based 视图 |
| Linux `mmcblk0p13` | 一个小分区，不是 rootfs |
| Linux `mmcblk0p14` | 当前 Debian rootfs |
| LK `wrp0p13` | 对应 Linux `mmcblk0p14` 的 rootfs |

### 4.4.3 为什么不能只看编号

编号受以下因素影响：

- GPT 表项顺序；
- 引导器是否使用 0-based；
- Linux 是否从 1 开始命名；
- 是否重新分区；
- 是否有隐藏分区。

因此，正确标识一个分区应同时使用：

```text
分区名 + 偏移 + 大小 + Linux 节点 + UUID + 文件系统类型
```

例如当前 rootfs：

```text
name:  rootfs
linux: /dev/mmcblk0p14
size:  约 3.3GB
fs:    ext4
uuid:  239798af-b82a-4547-b4d4-448ab8335552
```

---

## 4.5 安全刷写流程

### 4.5.1 刷写前

1. 确认串口唯一读者可用；
2. 记录当前 boot 分区镜像和哈希；
3. 记录当前 rootfs 分区、UUID、文件系统类型；
4. 确认目标镜像大小不超过分区；
5. 确认回滚镜像可获取；
6. 确认供电稳定，USB 线可靠。

### 4.5.2 刷写中

1. 只执行一个刷写命令；
2. 观察 fastboot/EDL 输出；
3. 不要在写入过程中拔线；
4. 不要同时执行第二个刷写工具。

### 4.5.3 刷写后

1. 先不要立即进行下一项修改；
2. 重启并观察串口；
3. 记录成功/失败点；
4. 若失败，回滚到上一镜像；
5. 保留日志和哈希。

---

## 4.6 常见故障

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| `fastboot devices` 无输出 | 未进入 fastboot、USB/udev | 检查模式、`lsusb`、权限 |
| `fastboot flash boot` 失败 | 镜像过大、分区名错误 | `getvar partition-size` |
| 刷写成功但启动旧系统 | 用了 `fastboot boot` 或刷错分区 | 确认使用 `flash boot` |
| EDL 无法识别 | WSL、权限、USB 模式 | 原生 Linux、检查 9008 |
| 回读校验失败 | 整分区读取/长度不同 | 按源长度 `cmp` |
| 写入后无法启动 | 镜像/分区/地址错误 | 用备份回滚，检查串口 |
| 每次启动结果不同 | 供电、DDR、地址重叠、随机 bug | 重复实验，控制变量 |

---

## 本章小结

1. fastboot 适合按分区名刷写，EDL 适合底层备份和恢复。
2. 持久安装必须使用 `fastboot flash boot`；本实验禁用 `fastboot boot`。
3. EDL 读取的是整个分区，回读校验必须考虑长度差异。
4. eMMC 分区存在 Linux 与 LK 两套编号；当前 rootfs 是 Linux `mmcblk0p14`，不是 p13。
5. 安全刷写的核心是可回滚、可观测、一次只改一个变量。

下一章进入内核构建与 Kconfig，解释配置项如何转化为驱动能力。
