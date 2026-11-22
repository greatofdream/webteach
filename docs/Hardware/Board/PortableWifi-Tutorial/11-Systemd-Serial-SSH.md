# 第 11 章 systemd、串口 getty 与 SSH

## 本章目标

本章讨论内核启动后的用户空间入口。读者应理解：

1. 内核如何执行 `/sbin/init`，systemd 如何成为 PID 1；
2. `serial-getty@ttyMSM0` 如何提供串口登录；
3. `/etc/securetty`、PAM 和 root 密码之间的关系；
4. 如何启用并验证 SSH 服务；
5. 为什么系统到达 `multi-user.target` 但仍可能无法登录；
6. 如何区分密码错误、输入错位和服务未启动。

---

## 11.1 从内核到 systemd

内核挂载 rootfs 后，会执行：

```text
/sbin/init
```

Debian 12 的 `/sbin/init` 通常指向 systemd。systemd 成为 PID 1，负责：

- 挂载文件系统；
- 启动服务；
- 管理依赖；
- 启动 getty；
- 启动网络；
- 维护 target。

启动完成后，systemd 到达：

```text
multi-user.target
```

但这只表示“多用户目标已达成”，不表示所有服务都成功，也不表示串口或 SSH 一定可登录。

---

## 11.2 串口 getty

### 11.2.1 getty 的作用

getty 在终端上显示登录提示，并启动 `login` 程序：

```text
Debian GNU/Linux 12 4G-wifi ttyMSM0

4G-wifi login:
```

本平台的串口设备是 `ttyMSM0`。

### 11.2.2 启用服务

在 chroot 或已启动系统中：

```bash
systemctl enable serial-getty@ttyMSM0.service
```

如果系统尚未启动，可在 chroot 中：

```bash
chroot /mnt/rootfs systemctl enable serial-getty@ttyMSM0.service
```

### 11.2.3 检查状态

板端：

```bash
systemctl status serial-getty@ttyMSM0.service
systemctl is-enabled serial-getty@ttyMSM0.service
```

正常状态应包含：

```text
Active: active (running)
```

并且串口出现登录提示。

### 11.2.4 securetty

传统 `login`/PAM 可能检查 `/etc/securetty`，决定 root 可以在哪些终端登录。

若文件不存在或没有 `ttyMSM0`，root 可能被拒绝。可添加：

```bash
echo ttyMSM0 >> /etc/securetty
```

注意：

- 某些 Debian 版本默认不再使用 `securetty`；
- 修改前先确认系统实际使用的 PAM 配置；
- 不要为了“能登录”而随意放开所有终端。

### 11.2.5 console 与 getty 的区别

```text
console=ttyMSM0,115200
```

只是让内核把日志输出到串口；它不等于启动 getty。

getty 需要：

- 设备节点存在；
- systemd 服务启用；
- 登录程序可用；
- `securetty`/PAM 允许；
- 串口没有被其他程序占用。

---

## 11.3 root 密码与 PAM

### 11.3.1 设置密码

正常方式：

```bash
passwd root
```

或在 chroot 中：

```bash
chroot /mnt/rootfs passwd root
```

### 11.3.2 `chpasswd` 失败

本实验曾遇到：

```text
chpasswd: (user root) pam_chauthtok() failed, are you root?
Authentication token manipulation error
```

原因可能是：

- chroot 中 PAM 配置不完整；
- `/proc`、`/dev` 未挂载；
- PAM 模块路径不匹配；
- 目标 rootfs 与主机环境不一致。

这不是“root 不是 root”，而是 PAM 在 chroot 中无法完成认证令牌更新。

### 11.3.3 直接更新 shadow 的应急方法

在无法使用 `passwd`/`chpasswd` 时，可以生成哈希并替换 `/etc/shadow` 中的 root 条目。

生成 SHA-512 crypt 哈希：

```bash
HASH=$(openssl passwd -6 '临时密码')
```

备份：

```bash
cp /mnt/rootfs/etc/shadow /mnt/rootfs/etc/shadow.bak
```

替换 root 条目：

```bash
python3 - <<'PY'
import re
path = "/mnt/rootfs/etc/shadow"
hash_value = "__HASH__"
with open(path, "r", encoding="utf-8") as f:
    lines = f.readlines()
out = []
for line in lines:
    if line.startswith("root:"):
        parts = line.rstrip("\n").split(":")
        parts[1] = hash_value
        line = ":".join(parts) + "\n"
    out.append(line)
with open(path, "w", encoding="utf-8") as f:
    f.writelines(out)
PY
```

实际执行时，应把 `__HASH__` 替换为真实哈希，或使用环境变量传入。不要直接复制示例占位符。

检查：

```bash
grep '^root:' /mnt/rootfs/etc/shadow
```

应看到 `root:$6$...`。

### 11.3.4 验证密码状态

板端或 chroot：

```bash
passwd -S root
```

输出中的状态字段：

| 字段 | 含义 |
| --- | --- |
| `P` | 密码已设置 |
| `NP` | 无密码 |
| `L` | 锁定 |
| `PS` | 密码已设置但可能过期 |

只有 `P`/`PS` 才表示有可用密码。

### 11.3.5 安全要求

直接修改 shadow 是应急手段，不是推荐流程。完成后应：

- 尽快用 `passwd` 重新设置；
- 检查 `/etc/shadow` 权限；
- 确认没有留下备份中的旧哈希；
- 评估 SSH root 登录策略。

---

## 11.4 SSH 服务

### 11.4.1 安装与启用

Debian rootfs 应包含 OpenSSH server。检查：

```bash
systemctl status ssh.service
systemctl is-enabled ssh.service
```

启用：

```bash
systemctl enable ssh.service
```

### 11.4.2 配置

允许 root 密码登录的最小配置（仅实验环境）：

```text
PermitRootLogin yes
PasswordAuthentication yes
```

修改后检查语法：

```bash
sshd -t
```

若 `sshd -t` 报错，不要重启服务，先修复配置。

### 11.4.3 服务状态

板端：

```bash
systemctl status ssh.service
ss -lntp | grep :22
```

应看到 sshd 监听 22 端口。

### 11.4.4 主机验证

只有在主机获得板端 IP 后，才能测试：

```bash
ssh root@<board-ip>
```

首次连接会出现主机密钥确认，这是正常现象。

若失败，按层检查：

```text
主机是否有到板端的 IP/路由
  → 板端 sshd 是否监听
    → 防火墙是否放行
      → 用户名/密码/密钥
        → PAM/securetty/AllowUsers
```

### 11.4.5 当前状态

当前已验证：

- `ssh.service` 已启动；
- 串口 root 登录可用；
- 主机通过 RNDIS 获得地址（`enp0s20u2u4` = `10.42.0.97/24`）；
- 主机可通过 SSH 密钥登录（`ssh -i ~/.ssh/id_ed25519 root@10.42.0.1`）；
- ADB-over-TCP 也可登录（`adb connect 10.42.0.1:5555`）。

仍然成立的边界：

- “SSH 服务已启动”不等于“任何网络都能登录”；本次成功依赖 RNDIS 链路和已安装的公钥。
- 密码登录不是本次的主路径；公钥未安装时不要假设能直接登录。
- 防火墙/路由仍需在换网络环境时重新确认。

---

## 11.5 systemd 服务失败

Debian 启动日志中可能出现：

```text
Failed to start e2scrub_reap.service
Failed to start zramswap.service
Failed to start systemd-hostnamed.service
Failed to start qrtr-ns.service
Dependency failed for rmtfs.service
```

这些失败不一定阻止启动。

### 11.5.1 判断是否阻塞

查看：

```bash
systemctl --failed
systemctl status <service>
journalctl -u <service> -b
```

判断标准：

- 是否影响 `multi-user.target`；
- 是否影响登录；
- 是否影响存储/网络；
- 是否只是可选服务。

### 11.5.2 常见非阻塞项

| 服务 | 作用 | 失败影响 |
| --- | --- | --- |
| `e2scrub_reap` | ext4 在线检查 | 通常不影响启动 |
| `zramswap` | zram 交换 | 无交换，但可启动 |
| `systemd-hostnamed` | 主机名服务 | 可能影响 hostname 查询 |
| `qrtr-ns` | Qualcomm QRTR 名称服务 | 可能影响 modem/RPMSG |
| `rmtfs` | 远程文件系统服务 | 可能影响 modem 固件 |

不要因为看到 `FAILED` 就认为系统没启动。先看 target 和登录。

### 11.5.3 处理顺序

1. 确认系统是否到达 `multi-user.target`；
2. 确认串口 getty；
3. 确认 root 登录；
4. 再逐个处理失败服务；
5. 一次只修一个服务，并记录依赖。

---

## 11.6 串口登录输入错位

### 11.6.1 现象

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

> 示例中的密码已隐去；实际现象是密码只被读入末尾几位。

### 11.6.2 原因

- 用户名和密码发送过快；
- 上一次输入残留；
- 自动化脚本一次性发送整串字符；
- 登录提示尚未出现就发送。

### 11.6.3 正确处理

```text
等待 login:
输入 root
回车
等待 密码：
输入密码
回车
```

在 tmux 中分两步：

```bash
tmux send-keys -t 0:1.0 -l 'root'
tmux send-keys -t 0:1.0 C-m
# 等待密码提示
tmux send-keys -t 0:1.0 -l '密码'
tmux send-keys -t 0:1.0 C-m
```

若失败，等待新的 `login:`，不要连续快速重试。

### 11.6.4 与密码错误的区别

| 现象 | 含义 |
| --- | --- |
| 用户名显示为 `login` | 输入错位 |
| 密码只显示后几位 | 前面字符被吞/残留 |
| 用户名正确、密码错误 | 密码哈希/PAM |
| 提示 `Login incorrect` 后回到用户名 | 认证失败 |
| 提示 `Cannot open session` | PAM/会话配置 |
| 无提示、卡住 | getty/串口/服务问题 |

---

## 11.7 当前用户空间状态

| 项目 | 状态 | 证据 |
| --- | --- | --- |
| systemd PID 1 | 已验证 | 启动日志 |
| `multi-user.target` | 已验证 | 串口日志 |
| `serial-getty@ttyMSM0` | 已验证 | 登录提示 |
| root 串口登录 | 已验证 | 成功登录 |
| `ssh.service` | 已验证启动 | systemd 日志 |
| 主机 RNDIS 地址 | 已验证 | `enp0s20u2u4` = `10.42.0.97/24` |
| 板端 `usb0` 地址 | 已验证 | `10.42.0.1/24` |
| 双向 ping | 已验证 | 主机 ↔ 板端 |
| 主机 SSH 登录 | 已验证 | 公钥登录 `root@10.42.0.1` |
| ADB-over-TCP | 已验证 | `10.42.0.1:5555` |
| 失败服务 | 存在但非阻塞 | `systemctl --failed` |

---

## 11.8 常见故障

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 无 login 提示 | getty 未启用/串口未注册 | `systemctl status`、`dmesg` |
| login 提示但 root 被拒 | securetty/PAM/密码 | 检查 `/etc/securetty`、`passwd -S` |
| 输入错位 | 发送过快/残留 | 分步发送 |
| SSH 服务未启动 | 未 enable/配置错误 | `sshd -t`、`systemctl status` |
| SSH 拒绝 root | `PermitRootLogin` | 修改配置并 `sshd -t` |
| SSH 无路由 | RNDIS/IP | 检查 `ip`、`ping` |
| systemd 有 failed | 可选服务/依赖 | `systemctl --failed` |
| 系统只读 | ext4 错误 | `dmesg`、`mount` |

---

## 本章小结

1. 内核执行 `/sbin/init` 后，systemd 负责启动服务和 target。
2. `console=` 只输出内核日志；串口登录还需要 getty 和 `securetty`/PAM。
3. root 密码设置应优先使用 `passwd`；`chpasswd` 在 chroot 中可能因 PAM 失败。
4. 直接修改 shadow 是应急方案，必须验证并尽快改回正常流程。
5. SSH 服务启动不等于主机可登录；必须验证 IP、路由、端口和认证。
6. systemd 的 `FAILED` 服务不一定是启动阻塞项，应先看 target 和登录。

下一章把前述步骤组织成完整复现流程。
