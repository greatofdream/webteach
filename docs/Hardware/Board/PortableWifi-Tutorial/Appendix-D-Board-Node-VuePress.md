# 附录 D 板端 Node.js 与 VuePress 构建环境

本附录记录 2026-10-30 在 MF601SL 板端准备 VuePress 构建环境的过程。目标是让板子自己完成依赖安装和构建，主机只负责同步源码。

> 板端只有 1 个可用 CPU 核，`MemTotal` 约 394MiB，构建速度和内存都比主机紧张。若只是发布站点，仍然推荐在构建机完成构建后同步静态文件；本附录记录的是“必须在板端构建”时的可复现步骤。

---

## D.1 环境基线

| 项目 | 值 |
| --- | --- |
| 设备 | MF601SL |
| SoC | Qualcomm MSM8916 |
| 内核 | `6.16.0-rc5+` |
| 发行版 | Debian 12.1 |
| CPU | 当前启动参数为 `maxcpus=1`，`nproc` 为 1 |
| 物理内存 | 512MiB |
| `MemTotal` | 403576kB，约 394MiB |
| 交换分区 | zram，197MiB |
| rootfs | `/dev/mmcblk0p14`，ext4 |
| 源码目录 | `/home/user/webteach` |
| 构建输出 | `/home/user/webteach-dist` |
| nginx 站点 | `/var/www/webteach` |

源码和构建目录放在普通用户 `user` 下，nginx 站点目录单独放在 `/var/www/webteach`。不要把源码放在 `/root`：`/root` 是 root 专用目录，容易出现工作区与 `.git` 所有权不一致，Git 会报 `suspicious ownership`。

先确认板子确实已经进入正常网络状态：

```bash
uname -r
ip -br link
ip route
free -h
```

正常状态应至少看到：

```text
wlan0    UP    192.168.251.244/24
default via 192.168.251.195 dev wlan0
```

如果只有 `usb0`、没有 `wlan0`，说明这次启动没有把 WiFi 子系统拉起来。此时不要用主机代理绕路；应先确认启动的是之前能产生 `wlan0` 的镜像，再继续安装。

---

## D.2 安装 Node.js、npm、git 和 rsync

```bash
apt-get update
DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
  nodejs npm git rsync
```

本次安装结果：

```text
node -v            v18.20.4
npm -v             9.2.0
git --version      git version 2.39.5
rsync --version    rsync  version 3.2.7  protocol version 32
```

这里使用 Debian 12 自带的 Node.js 18，没有额外安装 NodeSource 仓库。VuePress 2 的当前依赖可以在 Node.js 18 上运行。

检查安装结果：

```bash
node -v
npm -v
git --version
rsync --version | head -1
```

---

## D.3 从主机同步源码

主机工作区里可能有未提交的文档修改，因此本次不直接 `git clone`，而是把当前工作区同步到板端。`node_modules`、`.git` 和旧的构建产物不同步。

```bash
rsync -a --delete \
  --exclude '/node_modules' \
  --exclude '/.git' \
  --exclude '/docs/.vuepress/dist' \
  --exclude '/docs/.vuepress/dist_bak' \
  --exclude '/out' \
  -e 'ssh -i ~/.ssh/id_ed25519' \
  /home/aiqiang/Website/webteach/ \
  root@10.42.0.1:/home/user/webteach/
```

> `--delete` 只能用于专用的源码目录，不能直接指向 `/var/www/webteach`。  
> 这里特意排除 `docs/.vuepress/dist`，因为主机上的这个路径是指向 `/usr/share/nginx/test` 的符号链接，不能让它被带到板端后误写主机目录。

如果板端目录是从 `/root` 迁移过来的，统一所有权并配置 Git 安全目录：

```bash
chown -R user:user /home/user/webteach
su - user -c 'git config --global --add safe.directory /home/user/webteach'
```

同步后检查：

```bash
ls -la /home/user/webteach
stat -c '%U:%G %a %n' /home/user/webteach /home/user/webteach/.git
su - user -c 'cd /home/user/webteach && git status --short'
```

---

## D.4 在板端安装依赖并构建

用普通用户 `user` 构建，不要用 root：

```bash
su - user
cd ~/webteach
npm ci --no-audit --no-fund
```

依赖装完后构建到独立目录，不要直接覆盖正在被 nginx 提供的站点：

```bash
npm run docs:build -- -d /home/user/webteach-dist
```

构建产物检查：

```bash
ls -la /home/user/webteach-dist | head
grep -R "PMIC" /home/user/webteach-dist --include='*.html' -l | head
grep -R "nginx" /home/user/webteach-dist --include='*.html' -l | head
```

如果 `npm ci` 或构建阶段出现 OOM，再临时增加交换空间；不要在没有记录的情况下直接改内核参数：

```bash
fallocate -l 768M /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
free -h
```

构建完成后再按第 14.11 节的方式替换 `/var/www/webteach`，并验证：

```bash
nginx -t
systemctl reload nginx
curl -I http://127.0.0.1/
```

---

## D.5 为什么 `htop` 只显示约 394M

这不是 `htop` 少算，也不是内存条故障。当前内核看到的是 512MiB 物理内存，但其中一部分被固件、远程处理器和内核自身保留，剩下的才是 Linux 可管理的 `MemTotal`。

板端证据：

```text
dmesg:
Memory: 401804K/524288K available
        (4544K kernel code, 864K rwdata, 1528K rodata,
         704K init, 393K bss, 121416K reserved, 0K cma-reserved)

/proc/meminfo:
MemTotal: 403576 kB
```

换算关系：

| 项目 | 数值 |
| --- | --- |
| 物理 DRAM | 524288kB = 512MiB |
| 内核报告保留 | 121416kB ≈ 118.6MiB |
| `MemTotal` | 403576kB ≈ 394MiB |
| 当前交换 | 197MiB zram |

被保留的区域包括 modem、WCNSS/WiFi、Venus、TZ、hypervisor、SMEM、rmtfs 等远程处理器/固件共享内存，以及内核代码、页表等运行开销。设备树中的 `reserved-memory` 节点可以看到这些名字：

```text
hypervisor@86400000
mpss@86800000
wcnss
venus
tz@86500000
tz-apps@86000000
smem@86300000
rmtfs@86700000
rfsa@867e0000
```

这些保留区本身不是 Linux 进程，也不由内核调度。它们是给固件、远程处理器或安全世界使用的物理内存；对应固件是否在运行，要看设备有没有把远程处理器启动起来。本次板端的实际状态是：

```text
/sys/class/remoteproc/remoteproc0/name:  a204000.remoteproc
/sys/class/remoteproc/remoteproc0/state: running
/sys/class/remoteproc/remoteproc0/firmware: wcnss.mdt

dmesg:
remoteproc0: Booting fw image wcnss.mdt
remoteproc0: remote processor a204000.remoteproc is now up
```

也就是说：

- **WCNSS/WiFi 固件确实在运行**，使用保留的 6MiB 区域；
- `mpss`（modem）保留了约 87MiB，但本次启动没有看到对应的 modem remoteproc 处于运行状态，4G 也没有启用；
- `venus` 的状态是 `disabled`，当前没有运行；
- TZ/安全世界和 hypervisor 不对应普通 Linux 进程，是否活动不能只靠 `ps` 判断；
- `smem`、`rmtfs`、`rfsa` 是共享内存/通信区，不是可执行程序，但会被相关固件或服务读写。

所以不能把保留内存直接拿给普通进程使用：一旦内核把它分配给其他内容，正在使用该区域的固件就可能被破坏。`MemTotal` 因此小于 512MiB 是设计结果，不是漏识别内存。

因此：

- `htop` 顶部的 `394M` 是 `MemTotal`，表示 Linux 可用内存总量，不是物理颗粒容量；
- `MemAvailable` 才是当前还能给新进程使用的估计值；
- `maxcpus=1` 只限制 CPU 核数，不会改变内存总量；
- 在这块板子上看到约 394MiB 是正常现象。

---

## D.6 安全与清理

- 不在文档、Git 或命令历史中写入 WiFi 密码、Cloudflare Tunnel token 或 SSH 私钥；
- 同步源码时排除 `.git` 和 `node_modules`，避免把主机私有元数据带到板端；
- 构建输出放在独立目录，确认后再替换 nginx 的站点根目录；
- 临时 swapfile 和 `/home/user/webteach-dist` 在构建完成后可以删除；
- 板端安装的 `nodejs`、`npm`、`git`、`rsync` 可以保留，便于后续复现。

---

## D.7 本次状态

| 项目 | 状态 |
| --- | --- |
| 板端网络 | `wlan0` 正常，有默认路由 |
| Node.js | 已安装 `v18.20.4` |
| npm | 已安装 `9.2.0` |
| git / rsync | 已安装 |
| 源码目录 | `/home/user/webteach`，所有权 `user:user` |
| Git 安全目录 | 已配置 `/home/user/webteach` |
| 源码同步 | 已完成 |
| `npm ci` | 待执行 |
| VuePress 构建 | 待执行 |
| 站点替换 | 待执行 |
