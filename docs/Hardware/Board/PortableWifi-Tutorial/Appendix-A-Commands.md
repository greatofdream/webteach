# 附录 A 命令速查

本附录汇总本教材使用的命令。路径以本次实验主机为例，读者应替换为自己的工作目录。

> 破坏性命令（`edl w`、`fastboot flash`、`mkfs`、`resize2fs`、`e2fsck`）执行前必须确认设备节点和分区。

---

## A.1 主机与串口

### A.1.1 检查串口设备

```bash
dmesg | tail -30
ls -l /dev/ttyACM* /dev/ttyUSB* 2>/dev/null
```

### A.1.2 建立串口会话

```bash
tmux new -s board
picocom -b 115200 /dev/ttyACM0
```

### A.1.3 查看既有 pane

```bash
tmux capture-pane -p -t 0:1.0 -S -200
tmux capture-pane -p -t 0:1.0 -S -2000
```

### A.1.4 记录串口日志

```bash
tmux pipe-pane -o -t 0:1.0 \
  'cat >> /tmp/opencode/nokasan616/serial.log'
```

### A.1.5 发送输入

```bash
tmux send-keys -t 0:1.0 -l 'root'
tmux send-keys -t 0:1.0 C-m
```

---

## A.2 USB 模式检查

```bash
lsusb
lsusb -t
dmesg | tail -80
```

典型 ID：

```text
05c6:9008  EDL
18d1:d00d  lk2nd/lk1st fastboot
05c6:9091  Android diag
18d1:d001  Debian 启动后观察到，不能证明 RNDIS
```

---

## A.3 Fastboot

### A.3.1 查看设备

```bash
fastboot devices
```

### A.3.2 查看分区大小

```bash
fastboot getvar partition-size:boot
```

### A.3.3 刷写

```bash
fastboot flash boot /path/to/boot.img
fastboot reboot
```

### A.3.4 临时启动（仅验证）

```bash
fastboot boot /path/to/boot.img
```

临时启动不写入分区，不能替代 `flash boot`。

---

## A.4 EDL

> 需原生 Linux 和足够权限；WSL 通常不可用。

### A.4.1 读取 GPT

```bash
edl printgpt
edl printgpt > gpt-$(date +%Y%m%d-%H%M%S).txt
```

### A.4.2 读取分区

```bash
edl r boot boot-backup.img
edl r rootfs rootfs-backup.img
```

### A.4.3 写入分区

```bash
edl w boot boot.img
edl reset --resetmode=reset
```

### A.4.4 回读校验

```bash
cmp -n "$(stat -c %s source.img)" source.img readback.img
```

---

## A.5 分区与文件系统

### A.5.1 查看分区

```bash
lsblk -f
blkid
cat /proc/partitions
```

### A.5.2 查看文件系统

```bash
blkid /dev/mmcblk0p14
file -s /dev/mmcblk0p14
```

### A.5.3 挂载 rootfs

```bash
mkdir -p /mnt/rootfs
mount /dev/mmcblk0p14 /mnt/rootfs
cat /mnt/rootfs/etc/debian_version
```

### A.5.4 chroot 准备

```bash
mount --bind /dev  /mnt/rootfs/dev
mount --bind /proc /mnt/rootfs/proc
mount --bind /sys  /mnt/rootfs/sys
chroot /mnt/rootfs /bin/bash
```

退出后：

```bash
umount /mnt/rootfs/sys
umount /mnt/rootfs/proc
umount /mnt/rootfs/dev
umount /mnt/rootfs
```

### A.5.5 文件系统检查与扩容

```bash
e2fsck -f /dev/mmcblk0p14
resize2fs /dev/mmcblk0p14
```

必须在卸载或只读诊断环境中执行，且确认设备节点。

---

## A.6 内核构建

### A.6.1 设置变量

```bash
SRC=/home/aiqiang/msm8916/linux
O=/home/aiqiang/msm8916/build-linux_mf601/.build_kernel-msm8916-min-qcom-usb-pm-opp-rndis
CROSS=aarch64-linux-gnu-
```

### A.6.2 修改配置

```bash
$SRC/scripts/config --file "$O/.config" --enable MMC_SDHCI_MSM
$SRC/scripts/config --file "$O/.config" --enable EXT4_FS
$SRC/scripts/config --file "$O/.config" --enable PM_DEVFREQ
make -C "$SRC" O="$O" ARCH=arm64 CROSS_COMPILE="$CROSS" olddefconfig
```

### A.6.3 验证配置

```bash
grep -E '^CONFIG_(MMC|MMC_BLOCK|MMC_SDHCI|MMC_SDHCI_MSM|EXT4_FS|EFI_PARTITION|SERIAL_MSM|SERIAL_MSM_CONSOLE|USB_GADGET|USB_CONFIGFS|USB_CONFIGFS_RNDIS|USB_F_RNDIS|PM_OPP|CHARGER_PM8916_LBC)=' "$O/.config" | sort
```

### A.6.4 构建

```bash
make -C "$SRC" O="$O" ARCH=arm64 CROSS_COMPILE="$CROSS" -j"$(nproc)" Image.gz
make -C "$SRC" O="$O" ARCH=arm64 CROSS_COMPILE="$CROSS" -j"$(nproc)" dtbs
make -C "$SRC" O="$O" ARCH=arm64 CROSS_COMPILE="$CROSS" -j"$(nproc)" modules
```

### A.6.5 安装模块

```bash
make -C "$SRC" O="$O" ARCH=arm64 CROSS_COMPILE="$CROSS" \
  INSTALL_MOD_PATH=/mnt/rootfs modules_install
```

运行中的板端也可以只新增当前内核模块目录。Debian usrmerge 下应解到 `/usr`，不要解到 `/`：

```bash
KVER=6.18.60-dirty
xz -dc modules-${KVER}.tar.xz \
  | ssh root@10.42.0.1 "tar -xf - -C /usr"
ssh root@10.42.0.1 "depmod -a ${KVER}"
```

若把包含 `lib/modules/...` 的归档直接解到 `/`，可能替换 `/lib -> usr/lib` 符号链接，导致动态链接命令全部失败。修复步骤见 5.4.5。

### A.6.6 验证产物

```bash
file "$O/arch/arm64/boot/Image.gz"
ls -lh "$O/arch/arm64/boot/Image.gz"
ls -lh "$O/arch/arm64/boot/dts/qcom/msm8916-thwc-mf601sl.dtb"
sha256sum "$O/arch/arm64/boot/Image.gz"
```

---

## A.7 boot.img

### A.7.1 追加 DTB

```bash
D=/tmp/opencode/nokasan616/debian-kernel
cat "$O/arch/arm64/boot/Image.gz" \
    "$O/arch/arm64/boot/dts/qcom/msm8916-thwc-mf601sl.dtb" \
    > "$D/kernel_with_dtb.img"
```

### A.7.2 空 ramdisk

```bash
mkdir -p "$D/empty-root"
(cd "$D/empty-root" && find . -print0 | cpio --null -ov --format=newc) \
  | gzip -9 > "$D/empty.cpio.gz"
```

目录中不得包含 `init`。

### A.7.3 打包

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

### A.7.4 验证

```bash
unpack_bootimg --boot_img "$D/boot_debian_p14.img"
sha256sum "$D/boot_debian_p14.img"
grep -ac 'thwc,mf601sl' "$D/boot_debian_p14.img"
```

---

## A.8 串口登录与系统验证

### A.8.1 登录

```text
用户名：root
密码：实验设置的密码
```

分两步输入，等待密码提示。

### A.8.2 板端检查

```bash
uname -a
cat /proc/cmdline
findmnt /
lsblk -f
blkid
cat /proc/partitions
dmesg | grep -E 'mmc|sdhci|EXT4|VFS'
systemctl is-system-running
systemctl --failed
systemctl status serial-getty@ttyMSM0.service
systemctl status ssh.service
ip -br addr
ip route
```

### A.8.3 SSH

```bash
systemctl status ssh.service
sshd -t
ss -lntp | grep :22
```

主机：

```bash
ssh root@<board-ip>
```

---

## A.9 USB gadget/RNDIS

### A.9.1 板端

```bash
ls -l /sys/class/udc
ls -l /sys/kernel/config/usb_gadget
for u in /sys/class/udc/*; do
    echo "$u: $(cat "$u/state" 2>/dev/null)"
done
ip -br addr
dmesg | grep -i -E 'usb|udc|gadget|rndis|phy|extcon|charger'
```

### A.9.2 主机

```bash
lsusb
lsusb -t
dmesg | tail -100
ip -br addr
```

### A.9.3 连通性

```bash
ping <board-ip>
ssh root@<board-ip>
```

---

## A.10 日志与调试

### A.10.1 内核日志

```bash
dmesg
dmesg -w
journalctl -k -b
journalctl -u <service> -b
```

### A.10.2 符号化

```bash
scripts/decode_stacktrace.sh vmlinux < oops.log
aarch64-linux-gnu-addr2line -e vmlinux -f -i 0xffff...
scripts/faddr2line vmlinux function+0xoffset/0xsize
```

### A.10.3 诊断参数

```text
earlycon=msm_serial_dm,0x78b0000
keep_bootcon
ignore_loglevel
loglevel=8
initcall_debug
panic_on_warn=1
maxcpus=1
fw_devlink=off
```

这些参数用于观测/绕过，不是无条件修复。

---

## A.11 快速检查表

| 检查 | 命令 |
| --- | --- |
| 串口 | `dmesg`、`ls /dev/ttyACM*` |
| fastboot | `fastboot devices` |
| EDL | `lsusb`、`edl printgpt` |
| 分区 | `lsblk -f`、`blkid` |
| 根挂载 | `findmnt /` |
| 内核版本 | `uname -a` |
| 配置 | `grep ... .config` |
| 镜像 | `unpack_bootimg` |
| systemd | `systemctl is-system-running` |
| 服务 | `systemctl --failed` |
| 串口 getty | `systemctl status serial-getty@ttyMSM0` |
| SSH | `systemctl status ssh`、`sshd -t` |
| UDC | `ls /sys/class/udc` |
| 网络 | `ip -br addr`、`ping` |
