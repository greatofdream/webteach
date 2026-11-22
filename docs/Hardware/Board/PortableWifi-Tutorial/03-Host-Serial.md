# 第 3 章 主机环境、串口与第一次接触

## 本章目标

本章建立后续所有实验所需的观测环境。读者应理解：

1. 主机需要哪些工具，交叉编译器如何参与内核构建；
2. USB 转串口设备在 Linux 中如何被识别；
3. 为什么同一串口只能有一个读者；
4. 如何用 tmux 记录串口输出而不干扰交互；
5. 如何从第一行引导日志判断当前启动阶段；
6. 串口登录输入错位的原因和处理方法。

---

## 3.1 主机环境

### 3.1.1 操作系统与基本工具

实验主机为 Linux。需要的基础工具包括：

| 工具 | 用途 |
| --- | --- |
| `git` | 获取内核、lk2nd 和辅助仓库 |
| `make` | 构建内核和引导程序 |
| `gcc` / `g++` | 主机侧工具 |
| `aarch64-linux-gnu-*` | ARM64 交叉编译 |
| `arm-none-eabi-*` | 引导程序/裸机工具链 |
| `fastboot` | 刷写 boot 分区 |
| `edl` | 9008 模式读写 eMMC |
| `picocom` | 串口终端 |
| `tmux` | 保持串口会话并捕获输出 |
| `mkbootimg` / `unpack_bootimg` | 打包和检查 boot.img |
| `device-tree-compiler` | 编译/反编译 DTB |
| `e2fsprogs` | 创建、检查和调整 ext4 |
| `zstd` / `gzip` | initramfs 压缩与解压 |

检查交叉编译器：

```bash
aarch64-linux-gnu-gcc --version
```

应确认其目标架构为 AArch64。编译器版本会影响内核二进制，出现难以解释的早期崩溃时，应把编译器版本作为实验变量记录。

### 3.1.2 工作目录

本次实验的关键路径包括：

```text
/home/aiqiang/msm8916/linux
    内核源码树

/home/aiqiang/msm8916/build-linux_mf601/
    内核构建目录

/home/aiqiang/msm8916/lk2nd/
    lk2nd/lk1st 源码

/tmp/opencode/nokasan616/debian-kernel/
    Debian 启动镜像、社区 initramfs、日志
```

读者应建立自己的目录约定，并在每份日志中记录路径。教材后续使用这些路径时，读者应替换为自己的路径。

---

## 3.2 串口硬件与设备识别

### 3.2.1 接线

调试串口使用 UART2：

| 板端 | 主机侧 |
| --- | --- |
| TX（GPIO4） | USB 转串口 RX |
| RX（GPIO5） | USB 转串口 TX |
| GND | GND |

必须共地。只接 TX/RX 而不接 GND，可能出现乱码或完全无输出。

### 3.2.2 设备节点

USB 转串口通常枚举为：

```text
/dev/ttyACM0
```

也可能出现：

```text
/dev/ttyUSB0
```

具体名称取决于转换芯片和驱动。插入设备后检查：

```bash
dmesg | tail -30
ls -l /dev/ttyACM* /dev/ttyUSB* 2>/dev/null
```

内核日志中应出现类似：

```text
usb 1-2: new full-speed USB device
cdc_acm 1-2:1.0: ttyACM0: USB ACM device
```

### 3.2.3 权限

串口设备通常只允许特定用户或组访问。本实验不通过修改用户组来扩大权限，而应采用最小权限原则：

- 使用管理员预先配置的 udev 规则；
- 或为该设备配置 ACL；
- 或在受控环境中由授权用户运行串口程序。

不要为了让普通用户访问串口而随意执行：

```bash
chmod 666 /dev/ttyACM0
```

这会扩大权限。权限问题应通过 udev/ACL 解决，而不是长期放宽设备权限。

### 3.2.4 唯一读者原则

串口是字符设备，多个读者会竞争同一字节流。以下行为都属于“多个读者”：

- 一个 tmux pane 里运行 `picocom`；
- 另一个终端运行 `minicom`；
- 后台脚本执行 `cat /dev/ttyACM0`；
- IDE 的串口监视器同时打开；
- 另一个用户登录后打开同一设备。

多读者会导致：

- 登录用户名/密码被截断；
- 内核日志缺行；
- 交互输入与输出错位；
- 误判为“板子卡死”或“串口损坏”。

**本实验只保留一个读者：tmux pane `0:1.0` 中的 `picocom`。**

---

## 3.3 使用 picocom 与 tmux

### 3.3.1 建立会话

```bash
tmux new -s board
picocom -b 115200 /dev/ttyACM0
```

退出 picocom 的常用组合键是：

```text
Ctrl-A Ctrl-X
```

在 tmux 中，`Ctrl-A` 可能被 tmux 自身占用。应先确认 tmux 前缀键，或使用 picocom 的 `--escape` 指定其他转义字符。不要反复按组合键导致串口状态混乱。

### 3.3.2 观测既有 pane

不要新开串口。直接捕获现有 pane：

```bash
tmux capture-pane -p -t 0:1.0 -S -200
```

参数含义：

| 参数 | 含义 |
| --- | --- |
| `-p` | 输出到标准输出 |
| `-t 0:1.0` | 目标 pane |
| `-S -200` | 从历史缓冲区向上 200 行 |

需要查看更早内容时增大数值：

```bash
tmux capture-pane -p -t 0:1.0 -S -2000
```

### 3.3.3 持续记录

使用 tmux 将 pane 输出追加到日志：

```bash
tmux pipe-pane -o -t 0:1.0 \
  'cat >> /tmp/opencode/nokasan616/serial.log'
```

注意：

- `-o` 表示切换 pipe；再次执行同一命令可能关闭管道；
- 管道只复制 pane 输出，不会额外打开串口；
- 日志路径应固定，并在实验记录中注明；
- 记录前先确认磁盘空间。

### 3.3.4 向串口发送输入

在自动化调试中，可以向 pane 发送按键：

```bash
tmux send-keys -t 0:1.0 -l 'root'
tmux send-keys -t 0:1.0 C-m
```

`C-m` 表示回车（Carriage Return）。不要用 `C-j` 代替，除非确认终端设置允许。

登录时应分两步发送：

1. 发送用户名并回车；
2. 等待出现 `密码：` 或 `Password:`，再发送密码。

如果一次性发送用户名和密码，`login` 程序可能在读取用户名时吞掉密码的前几个字符，表现为“密码错误”。

---

## 3.4 第一次上电观测

### 3.4.1 引导器阶段

正常上电后，串口应出现类似：

```text
Android Bootloader - UART_DM Initialized!!!
[0] welcome to lk
[0] [Author] ...
[10] platform_init()
[10] target_init()
```

随后可能出现 eMMC 初始化、分区表和 fastboot 信息：

```text
MMC card: ...
SDHC Running in HS200 mode
Done initialization of the card
```

如果设备进入 fastboot，主机侧可看到：

```text
18d1:d00d  fastboot
```

具体 USB ID 依引导器版本而定。

### 3.4.2 内核阶段

引导器跳转内核后，应出现：

```text
Booting Linux on physical CPU 0x0000000000
Linux version 6.16.0-rc5+ ...
...
booting linux @ 0x80000000, ramdisk @ 0x..., tags/device tree @ 0x...
```

如果只有引导器日志，没有内核日志，优先检查：

1. 内核镜像格式是否正确；
2. DTB 是否被正确追加/加载；
3. 内核加载地址是否与镜像大小冲突；
4. 安全固件是否支持 64 位；
5. 串口是否仍由 `earlycon` 输出。

### 3.4.3 用户空间阶段

内核挂载 rootfs 后，systemd 输出：

```text
Welcome to Debian GNU/Linux 12 (bookworm)!
...
Reached target multi-user.target
```

最终串口出现：

```text
Debian GNU/Linux 12 4G-wifi ttyMSM0

4G-wifi login:
```

此时才可以认为“用户空间登录入口”已经建立。

---

## 3.5 串口登录输入错位

### 3.5.1 现象

实际调试中出现过：

```text
4G-wifi login: login
密码：
********
登录错误
4G-wifi 用户名：root
密码：
****
登录错误
```

用户名被输入成 `login`，密码只被读入了末尾几位。示例中的密码已隐去。

### 3.5.2 原因

不是密码哈希错误，而是输入时序问题：

- 用户名和密码发送过快；
- 登录提示出现前已有残留字符；
- 前一次失败输入仍留在终端缓冲区；
- 自动化脚本一次性发送整串字符。

### 3.5.3 处理方法

1. 等待出现干净的 `login:` 提示；
2. 发送 `root`，回车；
3. 等待 `密码：`；
4. 再发送密码，回车；
5. 若失败，等待新的用户名提示，不要连续重试；
6. 必要时发送 `Ctrl-C` 清除当前行，再重新开始。

登录成功后可执行：

```bash
passwd -S root
```

确认 root 密码状态。不要用“能看见密码提示符”推断密码正确。

### 3.5.4 安全提示

串口 root console 是最高权限入口。实验结束后应：

- 修改临时密码；
- 评估是否保留 `PermitRootLogin yes`；
- 避免把串口 console 暴露在不可信环境中。

---

## 3.6 USB 识别与误判

主机侧常用命令：

```bash
lsusb
dmesg | tail -50
```

典型 USB ID：

| 模式 | ID | 说明 |
| --- | --- | --- |
| EDL | `05c6:9008` | Qualcomm 9008 下载模式 |
| lk2nd/lk1st fastboot | `18d1:d00d` | fastboot 接口 |
| Android diag | `05c6:9091` | 原厂诊断模式 |
| Debian 启动后 | `18d1:d001` | 本次观察到，但不能证明 RNDIS 可用 |

必须区分：

```text
主机枚举到 USB 设备 ≠ 主机获得网络接口 ≠ SSH 可登录
```

`18d1:d001` 只能说明设备以某个 USB 配置出现。要证明 RNDIS 可用，至少需要：

```text
(板端) ip -br addr
(主机) ip -br addr
(主机) ping <板端地址>
(主机) ssh root@<板端地址>
```

缺少任何一步，都不能宣称网络成功。

---

## 3.7 常见故障

| 现象 | 可能原因 | 检查 |
| --- | --- | --- |
| 无 `/dev/ttyACM0` | USB 线/驱动/供电 | `dmesg`、`lsusb` |
| 有设备节点但无输出 | TX/RX 接反、未共地 | 交换 TX/RX、检查 GND |
| 输出乱码 | 波特率/数据位错误 | 115200 8N1 |
| 输出缺行 | 多读者争抢 | 关闭其他串口程序 |
| 登录输入错位 | 发送过快/残留字符 | 等待提示、分步发送 |
| 登录失败但密码正确 | 用户名错误、PAM、shadow | 检查提示、`passwd -S` |
| 串口在启动后无输出 | console/getty 未配置 | 检查 cmdline、getty |
| 串口只在 earlycon 有输出 | `ttyMSM0` probe 失败 | 检查时钟/OPP/驱动 |

---

## 本章小结

1. 串口是嵌入式启动早期唯一可靠的观测通道，必须保证接线、共地和正确波特率。
2. 同一串口只能有一个读者；使用 tmux `capture-pane` 和 `pipe-pane` 观测，不要再次打开设备。
3. 登录输入必须分步进行，用户名和密码不能一次性发送。
4. `lsusb` 看到设备只证明 USB 枚举，不证明网络或 SSH 可用。
5. 实验记录应包含串口日志、设备节点、USB ID 和登录验证结果。

下一章讨论 fastboot、EDL 与分区读写，建立对 eMMC 的安全操作规范。
