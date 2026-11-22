# 第 12 章 完整复现：从 Debian rootfs 到登录

## 本章目标

本章把前文的原理组织成一条可复现的实验流程。读者应能够：

1. 确认并保护现有 Debian rootfs；
2. 配置 root 密码、串口 getty 和 SSH；
3. 使用当前内核配置构建 `Image.gz` 与 DTB；
4. 构造不带 initramfs 的稳定 boot 镜像；
5. 使用 fastboot 刷写并验证；
6. 在失败时回滚到已知可用镜像。

本章描述的是 **当前已验证的 p14 直接启动方案**，不是社区 initramfs + UUID 方案。后者已经失败，不能混入本流程。

---

## 12.1 实验前提

### 12.1.1 硬件与连接

- 板子：`MF601SL_CT_V07` / MSM8916 / 512MB / 4GB eMMC；
- 串口：UART2，115200 8N1；
- 主机：Linux，具备 fastboot、交叉编译器和串口工具；
- USB 线：支持数据传输；
- 供电稳定。

### 12.1.2 软件前提

- 已有可用的 lk2nd/lk1st 引导器；
- eMMC 上已有 Debian 12.1 rootfs；
- 已有可启动的内核/DTB 基线；
- 已确认 fastboot 可用；
- 已保留原始 boot 和 rootfs 备份。

### 12.1.3 当前已验证产物

```text
稳定 boot：
/tmp/opencode/nokasan616/debian-kernel/boot_debian_p14.img
SHA-256 4bff1a198e9703ed457d05f072d9acace3aa41a6b352d07e80d524f51047e7f4

内核 + DTB：
/tmp/opencode/nokasan616/debian-kernel/kernel_with_dtb.img
SHA-256 28e345f1eec8e46bac2413d2f8817d8ca6771590596dd81d7a8735bd947b4824

空 ramdisk：
/tmp/opencode/nokasan616/debian-kernel/empty.cpio.gz
大小 91 字节

失败对照：
/tmp/opencode/nokasan616/debian-kernel/boot_debian_uuid.img
SHA-256 9dfff6a074aff9c17173dacc57c6012b5b4b9daa03ddbf45ca8be5afb83bf251
```

### 12.1.4 风险声明

本流程涉及：

- 刷写 boot 分区；
- 修改 rootfs 的认证配置；
- 可能修改分区/文件系统；
- 可能使系统暂时无法启动。

必须保留回滚路径。首次执行时，应假设每一步都可能失败。

---

## 12.2 建立观测与备份

### 12.2.1 串口

确认唯一串口读者：

```bash
tmux capture-pane -p -t 0:1.0 -S -100
```

记录日志：

```bash
tmux pipe-pane -o -t 0:1.0 \
  'cat >> /tmp/opencode/nokasan616/serial-repro.log'
```

不要同时打开第二个串口程序。

### 12.2.2 进入 fastboot

按板子要求进入 fastboot，主机检查：

```bash
fastboot devices
```

应看到设备。若没有，先返回第 4 章排查。

### 12.2.3 备份

至少备份：

```bash
# 当前 boot 分区
fastboot getvar partition-size:boot
# 若工具支持，读取 boot 分区；否则保留已知可用镜像

# rootfs 关键文件
mkdir -p /tmp/rootfs-backup
cp /mnt/rootfs/etc/shadow /tmp/rootfs-backup/shadow
cp /mnt/rootfs/etc/securetty /tmp/rootfs-backup/securetty 2>/dev/null || true
cp /mnt/rootfs/etc/ssh/sshd_config /tmp/rootfs-backup/sshd_config
```

若当前系统能启动，先在板端保存：

```bash
dmesg > /root/dmesg-before-repro.log
journalctl -b > /root/journal-before-repro.log
```

---

## 12.3 确认 rootfs 与分区

### 12.3.1 当前分区

目标：

```text
Linux 设备：/dev/mmcblk0p14
文件系统：ext4
UUID：239798af-b82a-4547-b4d4-448ab8335552
大小：约 3.3GB
```

检查：

```bash
lsblk -f
blkid /dev/mmcblk0p14
```

必须确认：

- 设备节点是 p14；
- 类型是 ext4；
- UUID 与预期一致；
- 大小足够容纳 Debian rootfs。

### 12.3.2 不要使用 p13

Linux 的 p13 不是 rootfs。LK 串口中的 `wrp0p13` 才是 0-based 的 rootfs 名称，对应 Linux p14。

错误 cmdline：

```text
root=/dev/mmcblk0p13
```

会导致找不到文件系统或 panic。

### 12.3.3 挂载 rootfs

在主机或诊断环境：

```bash
mkdir -p /mnt/rootfs
mount /dev/mmcblk0p14 /mnt/rootfs
ls /mnt/rootfs
cat /mnt/rootfs/etc/debian_version
```

应看到 Debian 12.1 文件系统。

若需要 chroot，挂载伪文件系统：

```bash
mount --bind /dev  /mnt/rootfs/dev
mount --bind /proc /mnt/rootfs/proc
mount --bind /sys  /mnt/rootfs/sys
```

完成后退出的顺序相反。

---

## 12.4 配置 Debian rootfs

### 12.4.1 root 密码

优先：

```bash
chroot /mnt/rootfs passwd root
```

若 `chpasswd`/`passwd` 因 PAM 失败，可使用第 11 章的 shadow 应急方法。完成后验证：

```bash
grep '^root:' /mnt/rootfs/etc/shadow
```

### 12.4.2 串口 getty

```bash
chroot /mnt/rootfs systemctl enable serial-getty@ttyMSM0.service
```

确认：

```bash
ls -l /mnt/rootfs/etc/systemd/system/getty.target.wants/
```

应看到 `serial-getty@ttyMSM0.service` 的链接。

### 12.4.3 securetty

如系统使用 `securetty`：

```bash
grep -q '^ttyMSM0$' /mnt/rootfs/etc/securetty 2>/dev/null || \
  echo ttyMSM0 >> /mnt/rootfs/etc/securetty
```

### 12.4.4 SSH

编辑：

```text
/mnt/rootfs/etc/ssh/sshd_config
```

实验环境可设置：

```text
PermitRootLogin yes
PasswordAuthentication yes
```

检查：

```bash
chroot /mnt/rootfs sshd -t
chroot /mnt/rootfs systemctl enable ssh.service
```

### 12.4.5 模块

若内核使用模块，安装到 rootfs：

```bash
make -C "$SRC" O="$O" ARCH=arm64 CROSS_COMPILE="$CROSS" \
  INSTALL_MOD_PATH=/mnt/rootfs modules_install
```

这种方式会把模块放到：

```text
/mnt/rootfs/usr/lib/modules/$(uname -r)/
```

当前稳定方案的关键存储/串口/USB 选项均内建，首次启动不依赖模块加载器。

#### 运行中的板端安装

如果板子已经启动，也可以只新增当前内核的模块目录，不需要重写 rootfs。6.18.60 的实测记录如下：

```bash
KVER=6.18.60-dirty

# 主机端解压，避免板端缺少 xz
xz -dc modules-${KVER}.tar.xz \
  | ssh root@10.42.0.1 "tar -xf - -C /usr"

ssh root@10.42.0.1 "depmod -a ${KVER}"

ssh root@10.42.0.1 "
  uname -r
  modinfo -F filename zram
  modinfo -F filename wcn36xx
"
```

这里使用 `-C /usr`，是因为模块归档中的路径是 `lib/modules/...`，最终应落到：

```text
/usr/lib/modules/6.18.60-dirty/
```

**不要**使用：

```bash
# 错误：可能替换 Debian 的 /lib -> usr/lib 符号链接
tar -xJf modules-${KVER}.tar.xz -C /
```

一旦 `/lib` 被替换成真实目录，`/lib/ld-linux-aarch64.so.1` 会不可见，`ls`、`grep`、`systemctl` 等动态链接命令都会报“找不到需要的文件”。修复方法见 5.4.5。

安装后验证：

```bash
ssh root@10.42.0.1 "ls /usr/lib/modules/${KVER}; lsmod | head -20"

ssh root@10.42.0.1 "modprobe zram; systemctl restart zramswap.service"
ssh root@10.42.0.1 "modprobe wcn36xx"
```

本次 6.18.60 的结果是：

- `zram` 加载成功，`zramswap.service` 变为 `active`；
- `qcom_wcnss_pil` 加载后，`a204000.remoteproc` 成功启动 WCNSS 固件；
- `wcn36xx`、`mac80211`、`cfg80211` 等模块加载成功；
- `wlan0` 出现并成功连接路由器。

WiFi 需要按顺序加载 WCNSS remoteproc 和 WLAN 驱动：

```bash
ssh root@10.42.0.1 "
  modprobe qcom_wcnss_pil
  modprobe wcn36xx
"
```

为了让冷启动后自动加载，可以写入：

```bash
ssh root@10.42.0.1 '
  printf "%s\n" qcom_wcnss_pil wcn36xx \
    > /etc/modules-load.d/wcn36xx.conf
  systemctl restart systemd-modules-load.service
'
```

这里不需要额外补 DTS。6.16 和 6.18 的 `msm8916-thwc-common.dtsi` 都包含：

```text
&wcnss { status = "okay"; };
&wcnss_iris { compatible = "qcom,wcn3620"; };
&wcnss_mem { status = "okay"; };
```

构建出的 6.18 DTB 中 `wcnss` 和 `wcnss_mem` 也确实是 `status = "okay"`。之前只检查板级 `.dts` 而没有检查它 include 的 common dtsi，才误判为“DTS 未启用”。实际问题是 `CONFIG_QCOM_WCNSS_PIL=m` 对应的 `qcom_wcnss_pil.ko` 没有在启动时加载。

旧内核的模块目录（例如 6.16、6.4）可以保留，`6.18.60-dirty` 只会读取自己的 `/usr/lib/modules/6.18.60-dirty/`。不要把旧内核模块当作当前内核模块使用。

### 12.4.6 卸载

```bash
umount /mnt/rootfs/sys
umount /mnt/rootfs/proc
umount /mnt/rootfs/dev
umount /mnt/rootfs
```

若提示 busy，使用 `lsof`/`fuser` 查找占用，不要强制卸载导致文件系统损坏。

---

## 12.5 构建内核与 DTB

### 12.5.1 选择源码与配置

```bash
SRC=/home/aiqiang/msm8916/linux
O=/home/aiqiang/msm8916/build-linux_mf601/.build_kernel-msm8916-min-qcom-usb-pm-opp-rndis
CROSS=aarch64-linux-gnu-
```

当前源码树可能包含未提交调试改动。复现时应：

- 使用干净源码；或
- 明确记录并审查本地补丁。

### 12.5.2 生成配置

```bash
make -C "$SRC" O="$O" ARCH=arm64 CROSS_COMPILE="$CROSS" olddefconfig
```

检查关键项：

```bash
grep -E '^CONFIG_(MMC|MMC_BLOCK|MMC_SDHCI|MMC_SDHCI_MSM|EXT4_FS|EFI_PARTITION|SERIAL_MSM|SERIAL_MSM_CONSOLE|DEVTMPFS|DEVTMPFS_MOUNT|USB_GADGET|USB_CONFIGFS|USB_CONFIGFS_RNDIS|USB_F_RNDIS|PM_OPP|CHARGER_PM8916_LBC)=' "$O/.config" | sort
```

### 12.5.3 构建

```bash
make -C "$SRC" O="$O" ARCH=arm64 CROSS_COMPILE="$CROSS" \
  -j"$(nproc)" Image.gz

make -C "$SRC" O="$O" ARCH=arm64 CROSS_COMPILE="$CROSS" \
  -j"$(nproc)" dtbs
```

产物：

```text
$O/arch/arm64/boot/Image.gz
$O/arch/arm64/boot/dts/qcom/msm8916-thwc-mf601sl.dtb
```

### 12.5.4 验证

```bash
file "$O/arch/arm64/boot/Image.gz"
ls -lh "$O/arch/arm64/boot/Image.gz"
ls -lh "$O/arch/arm64/boot/dts/qcom/msm8916-thwc-mf601sl.dtb"
sha256sum "$O/arch/arm64/boot/Image.gz"
```

### 12.5.5 追加 DTB

```bash
D=/tmp/opencode/nokasan616/debian-kernel
cat "$O/arch/arm64/boot/Image.gz" \
    "$O/arch/arm64/boot/dts/qcom/msm8916-thwc-mf601sl.dtb" \
    > "$D/kernel_with_dtb.img"
```

检查 DTB 字符串：

```bash
grep -ac 'thwc,mf601sl' "$D/kernel_with_dtb.img"
```

应大于 0。

---

## 12.6 构造 boot.img

### 12.6.1 空 ramdisk

当前稳定方案不使用 initramfs：

```text
empty.cpio.gz
```

如果已有该文件，直接使用。若需要重新生成空 cpio：

```bash
mkdir -p "$D/empty-root"
(cd "$D/empty-root" && find . -print0 | cpio --null -ov --format=newc) \
  | gzip -9 > "$D/empty.cpio.gz"
```

注意：该目录中不应包含 `init`。

### 12.6.2 cmdline

```text
earlycon=msm_serial_dm,0x78b0000 root=/dev/mmcblk0p14 rootfstype=ext4 console=ttyMSM0,115200 no_framebuffer=true rw rootwait ignore_loglevel keep_bootcon loglevel=8 maxcpus=1 fw_devlink=off
```

### 12.6.3 打包

以下地址以本机实际布局为准：

```bash
mkbootimg \
  --base 0x80000000 \
  --kernel_offset 0x00080000 \
  --ramdisk_offset 0x05800000 \
  --tags_offset 0x05000000 \
  --pagesize 2048 \
  --header_version 0 \
  --kernel "$D/kernel_with_dtb.img" \
  --ramdisk "$D/empty.cpio.gz" \
  --cmdline 'earlycon=msm_serial_dm,0x78b0000 root=/dev/mmcblk0p14 rootfstype=ext4 console=ttyMSM0,115200 no_framebuffer=true rw rootwait ignore_loglevel keep_bootcon loglevel=8 maxcpus=1 fw_devlink=off' \
  -o "$D/boot_debian_p14.img"
```

### 12.6.4 验证镜像

```bash
unpack_bootimg --boot_img "$D/boot_debian_p14.img"
sha256sum "$D/boot_debian_p14.img"
```

检查：

- `ANDROID!`；
- kernel size 非零；
- ramdisk size 为 91 字节左右；
- cmdline 完整；
- page size 2048；
- DTB 字符串存在。

当前参考哈希：

```text
4bff1a198e9703ed457d05f072d9acace3aa41a6b352d07e80d524f51047e7f4
```

构建产物哈希可能因内核/DTB 变化而不同；不要只比较哈希，必须确认内容。

---

## 12.7 刷写与启动

### 12.7.1 刷写

```bash
fastboot devices
fastboot flash boot "$D/boot_debian_p14.img"
fastboot reboot
```

不要使用：

```text
fastboot boot ...
```

除非只是临时验证。

### 12.7.2 观察串口

启动过程应依次出现：

```text
引导器
  → 内核版本
  → earlycon 输出
  → mmc0 / mmcblk0
  → mmcblk0p14
  → EXT4-fs mounted
  → systemd
  → multi-user.target
  → login:
```

### 12.7.3 停止条件

出现以下任一情况应停止并回滚：

- 引导器报 DTB 错误；
- 内核无输出；
- 内核 panic；
- 找不到 MMC；
- 找不到 rootfs；
- 挂载后无 init；
- 串口无 getty；
- 系统反复重启。

不要在没有新证据的情况下连续重刷同一镜像。

---

## 12.8 登录与验证

### 12.8.1 串口登录

等待：

```text
4G-wifi login:
```

输入：

```text
用户名：root
密码：实验设置的密码
```

分两步输入，避免字符被吞。

### 12.8.2 板端验证

```bash
uname -a
cat /proc/cmdline
findmnt /
lsblk -f
blkid
systemctl is-system-running
systemctl status serial-getty@ttyMSM0.service
systemctl status ssh.service
ip -br addr
```

期望：

- `uname` 显示目标内核；
- `findmnt /` 显示 `/dev/mmcblk0p14`；
- `blkid` 显示 rootfs UUID；
- systemd 到达 running/degraded（取决于失败服务）；
- getty 为 active；
- ssh 为 active；
- `ip` 至少显示 lo，可能显示 usb0。

### 12.8.3 SSH 验证

只有主机获得板端 IP 后才执行：

```bash
ssh root@<board-ip>
```

若失败，回到第 10、11 章检查：

- UDC/gadget；
- 主机 RNDIS；
- IP/路由；
- sshd 配置；
- 防火墙/PAM。

---

## 12.9 当前方案的边界

### 12.9.1 已验证

- 内核启动；
- eMMC/GPT/ext4；
- p14 挂载；
- systemd；
- 串口 getty；
- root 串口登录；
- SSH 服务启动。

### 12.9.2 未验证

- 主机 RNDIS 地址；
- 主机 SSH 登录；
- WiFi/modem；
- USB 稳定性；
- 长期运行稳定性。

### 12.9.3 已失败

- 社区 6.4 boot 的早期启动路径；
- 6.16 + 社区 initramfs 的 UUID 启动；
- 若干 minimal initramfs/RNDIS 实验中的随机卡死。

失败路径不能写入“成功复现”章节，只能放在失败档案中。

---

## 12.10 回滚

### 12.10.1 回滚 boot

```bash
fastboot flash boot /path/to/known-good-boot.img
fastboot reboot
```

已知可用镜像包括：

```text
boot_debian_p14.img
boot_rndis_charger-backup.img
```

具体选择取决于当前系统状态。

### 12.10.2 回滚 rootfs 配置

恢复：

```text
/etc/shadow
/etc/securetty
/etc/ssh/sshd_config
/etc/systemd/system/getty.target.wants/
```

如果修改了模块或文件系统，使用备份或重新写入 rootfs 镜像。

### 12.10.3 回滚引导器

若修改过 lk2nd/lk1st 地址或 aboot：

- 使用 EDL 写回原始 aboot；
- 确认签名和分区；
- 保留串口日志。

引导器回滚风险最高，必须提前备份。

---

## 12.11 复现检查表

| 阶段 | 检查项 | 证据 |
| --- | --- | --- |
| 串口 | 唯一读者、115200 | 有引导器输出 |
| 分区 | p14、ext4、UUID | `blkid` |
| rootfs | Debian 版本 | `/etc/debian_version` |
| 认证 | root 密码状态 | `passwd -S root` |
| getty | 服务启用 | `systemctl is-enabled` |
| SSH | 服务启用/语法 | `sshd -t` |
| 内核 | 关键配置 | `.config` |
| DTB | 目标板、内存 | `dtc`/字符串 |
| 镜像 | 格式、cmdline | `unpack_bootimg` |
| 刷写 | `flash boot` | fastboot 输出 |
| 启动 | p14 挂载 | `findmnt /` |
| 登录 | 串口 root | login 成功 |
| 网络 | RNDIS 地址/双向 ping | 已验证 |
| 网络登录 | ADB-over-TCP / SSH 密钥 | 已验证 |

---

## 本章小结

1. 当前稳定复现方案是：Debian p14 rootfs + 内建 MMC/ext4/GPT 的内核 + 空 ramdisk + 直接 `root=/dev/mmcblk0p14`。
2. rootfs 配置的核心是 root 密码、串口 getty、SSH 和必要的模块。
3. boot.img 必须包含正确的内核、DTB、cmdline 和空 ramdisk；地址以实际 LK 布局为准。
4. 刷写使用 `fastboot flash boot`，失败时按阶段回滚。
5. 串口登录已验证；主机经 RNDIS 的 ADB/SSH 登录也已验证。
6. 社区 initramfs + UUID 是失败路径，不属于本章稳定流程。

下一章汇总失败案例和错误索引，提供按症状定位的方法。
