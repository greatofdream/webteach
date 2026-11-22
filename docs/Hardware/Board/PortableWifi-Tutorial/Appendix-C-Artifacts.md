# 附录 C 产物、配置与证据索引

本附录记录 2026-10-27 实验状态下的关键产物、配置和证据。路径为主机路径；读者应替换为自己的环境。

---

## C.1 实验平台

| 项目 | 值 |
| --- | --- |
| 设备 | `MF601SL_CT_V07` |
| SoC | Qualcomm MSM8916 |
| CPU | 4×Cortex-A53 |
| 内存 | 512MB |
| 存储 | 4GB eMMC |
| 串口 | UART2，`ttyMSM0`，115200 8N1 |
| 引导器 | lk2nd/lk1st |
| 内核 | Linux `6.16.0-rc5+` |
| 内核构建时间 | 2026-10-27 01:19 CST |
| rootfs | Debian 12.1 |
| rootfs 分区 | Linux `/dev/mmcblk0p14` |
| rootfs UUID | `239798af-b82a-4547-b4d4-448ab8335552` |
| 文件系统 | ext4，4096 字节块 |
| 启动方式 | 空 ramdisk，直接 `root=/dev/mmcblk0p14` |

---

## C.2 关键镜像

目录：

```text
/tmp/opencode/nokasan616/debian-kernel/
```

| 文件 | 大小 | SHA-256 | 状态 |
| --- | --- | --- | --- |
| `boot_debian_p14.img` | 2.9MB | `4bff1a198e9703ed457d05f072d9acace3aa41a6b352d07e80d524f51047e7f4` | 当前稳定 boot |
| `boot_debian_uuid.img` | 9.1MB | `9dfff6a074aff9c17173dacc57c6012b5b4b9daa03ddbf45ca8be5afb83bf251` | 已失败，UUID+社区 initramfs |
| `kernel_with_dtb.img` | 2.9MB | `28e345f1eec8e46bac2413d2f8817d8ca6771590596dd81d7a8735bd947b4824` | 内核 + DTB |
| `empty.cpio.gz` | 91B | 未记录 | 空 ramdisk |
| `Image.gz` | 2.9MB | 未记录 | 压缩内核 |
| `community-initramfs.cpio` | 18MB | 未记录 | 社区 initramfs 解压后 |
| `community-initramfs.cpio.gz` | 6.2MB | 未记录 | 重打包 gzip |
| `debian-rootfs.raw` | 1000MB | 未记录 | 社区 rootfs 的本地工作镜像（写入 p14 前） |
| `boot_rndis_charger-backup.img` | 2.5MB | 未记录 | 历史回滚镜像 |
| `config-v1-rndis-backup` | 64KB | 未记录 | 历史配置备份 |

2026-10-28 的 WiFi 构建产物在另一个目录：

```text
/tmp/opencode/mf601-wifi/
```

| 文件 | 大小 | SHA-256 | 状态 |
| --- | --- | --- | --- |
| `boot_wifi.img` | 3,258,368B | `407b39c3186c09b1a7a758ed682257427030f7e59f143195b2c453862c7de9c3` | 第一次 WiFi 尝试，已刷入，无 `wlan0`（缺 QRTR） |
| `boot_wifi_qrtr.img` | 3,264,512B | `cee99c991902100e5e2f07e7c228c671ef47a0abe660a08939a0d84b52442892` | 当前使用，已验证 `wlan0` 与 STA |
| `boot_current.img` | 64MB | `2658cb352cd246ed99c386e7dc364865709cc376d5e2d886bd975c5dc51d4bb8` | boot 分区完整备份 |
| `boot_current_3008512.img` | 3,008,512B | `4bff1a198e9703ed457d05f072d9acace3aa41a6b352d07e80d524f51047e7f4` | 已知可用 boot，回滚用 |
| `config-6.16.0-rc5-wifi` | 82,639B | 未记录 | WiFi 版内核配置 |
| `config-6.16.0-rc5-before-wifi` | 69,408B | 未记录 | 改动前配置 |
| `modules-root/` | — | — | 22 个模块，对应板端 `/lib/modules/6.16.0-rc5+` |

> `boot_wifi.img` 与 `boot_current_3008512.img` 的哈希不同，但 `unpack_bootimg` 显示
> 两者的 ramdisk 和 cmdline 布局一致；区别在内核镜像和追加的 DTB。

> `boot_debian_p14.img` 是当前稳定启动镜像；`boot_debian_uuid.img` 只作为失败对照保留，不应再次作为推荐方案刷入。

---

## C.3 关键路径

### C.3.1 内核源码与构建

```text
/home/aiqiang/msm8916/linux
    内核源码树（存在未提交调试改动）

/home/aiqiang/msm8916/build-linux_mf601/.build_kernel-msm8916-min-qcom-usb-pm-opp-rndis
    当前 Debian 启动配置与构建目录
```

关键配置：

```text
/home/aiqiang/msm8916/build-linux_mf601/.build_kernel-msm8916-min-qcom-usb-pm-opp-rndis/.config
```

### C.3.2 DTB

```text
/home/aiqiang/msm8916/build-linux_mf601/.build_kernel-msm8916-min-qcom-usb-pm-opp-rndis/arch/arm64/boot/dts/qcom/msm8916-thwc-mf601sl.dtb
```

### C.3.3 社区 Debian 包

```text
/home/aiqiang/PortbleWiFi/debian12/jsbsbxjxh66/rootfs.img
    社区 Debian 12.1 rootfs

/home/aiqiang/PortbleWiFi/debian12/jsbsbxjxh66-boot/msm8916-jsbsbxjxh66-MF601SL_CT_V07-1.0.dtb-boot.img
    社区 6.4 boot 源

/home/aiqiang/PortbleWiFi/debian12/说明.txt
    包说明
```

### C.3.4 串口与日志

```text
/tmp/opencode/nokasan616/serial.log
    串口记录

/tmp/opencode/nokasan616/community-boot/ramdisk
    社区 initramfs 原始 zstd
```

串口设备：

```text
/dev/ttyACM0
```

当前约束：只保留 tmux pane `0:1.0` 中的 `picocom` 一个读者。

---

## C.4 关键配置

以下值来自当前 `.config`，均已现场 `grep` 确认。

### C.4.1 存储

```text
CONFIG_MMC=y
CONFIG_MMC_BLOCK=y
CONFIG_MMC_SDHCI=y
CONFIG_MMC_SDHCI_MSM=y
CONFIG_EXT4_FS=y
CONFIG_EFI_PARTITION=y
```

### C.4.2 串口与控制台

```text
CONFIG_SERIAL_MSM=y
CONFIG_SERIAL_MSM_CONSOLE=y
CONFIG_DEVTMPFS=y
CONFIG_DEVTMPFS_MOUNT=y
```

### C.4.3 systemd 基础

```text
CONFIG_MULTIUSER=y
CONFIG_CGROUPS=y
CONFIG_SECCOMP=y
CONFIG_TMPFS=y
```

### C.4.4 USB gadget/RNDIS

```text
CONFIG_USB_GADGET=y
CONFIG_USB_CONFIGFS=y
CONFIG_USB_CONFIGFS_RNDIS=y
CONFIG_USB_F_RNDIS=y
CONFIG_USB_U_ETHER=y
CONFIG_USB_LIBCOMPOSITE=y
CONFIG_USB_CHIPIDEA=y
CONFIG_USB_ULPI=y
CONFIG_PHY_QCOM_USB_HS=y
```

### C.4.5 电源/PMIC

```text
CONFIG_CHARGER_PM8916_LBC=y
CONFIG_PM_DEVFREQ=y
CONFIG_PM_OPP=y
CONFIG_QCOM_SCM=y
CONFIG_QCOM_SMEM=y
```

### C.4.6 地址位宽

```text
CONFIG_ARM64_VA_BITS=48
CONFIG_ARM64_PA_BITS=48
```

---

## C.5 当前状态矩阵

| 项目 | 状态 | 证据 |
| --- | --- | --- |
| 串口引导器 | 已验证 | 串口日志 |
| lk2nd/lk1st | 已验证 | fastboot/分区列表 |
| 内核加载 | 已验证 | 内核版本日志 |
| DTB 解析 | 已验证 | 平台设备 probe |
| eMMC/SDHCI | 已验证 | `mmc0`、`mmcblk0` |
| GPT | 已验证 | `mmcblk0p14` |
| ext4 | 已验证 | `EXT4-fs mounted` |
| p14 rootfs | 已验证 | `findmnt /` |
| systemd | 已验证 | `multi-user.target` |
| 串口 getty | 已验证 | `login:` |
| root 串口登录 | 已验证 | 登录成功 |
| ssh.service | 已验证启动 | systemd 日志 |
| 主机 RNDIS | 未验证 | 未确认 |
| 主机 SSH | 未验证 | 未确认 |
| WiFi | 未接入 | 无最终方案 |
| modem | 未接入 | 无最终方案 |
| 6.16 + 社区 initramfs | 已失败 | 早期 Oops |
| 社区 6.4 boot | 已失败 | 早期 DTB/Oops |

---

## C.6 已验证与未验证的边界

### C.6.1 已验证

- `boot_debian_p14.img` 可启动；
- 内核可挂载 `/dev/mmcblk0p14`；
- Debian 12.1 rootfs 可用；
- systemd 到达 `multi-user.target`；
- `serial-getty@ttyMSM0` 提供登录；
- root 串口登录成功；
- `ssh.service` 启动。

### C.6.2 未验证

- 主机 RNDIS 网卡；
- 板端 `usb0` 地址；
- 主机/板端双向 ping；
- 主机 SSH 登录；
- USB 长时间稳定性；
- WiFi/modem。

### C.6.3 已失败

- 社区 6.4 boot 与当前平台；
- 6.16 + 社区 initramfs 的 UUID 启动；
- 部分 minimal initramfs/RNDIS 实验；
- 若干随机卡死/早期 Oops 路径。

---

## C.7 源码状态

内核源码树存在未提交调试改动，至少涉及：

```text
arch/arm64/kernel/setup.c
drivers/base/bus.c
kernel/pid.c
kernel/workqueue.c
lib/klist.c
```

这些改动来自早期调试，不能直接视为最终修复。复现时应：

- 使用干净源码；或
- 保存 `git diff`，逐个审查并说明作用；
- 不要把“能启动”简单归因于某个补丁。

---

## C.8 证据日志索引

| 主题 | 参考 |
| --- | --- |
| 原始决策与进度 | `../PortableWifi.md` |
| 操作记录与日志 | `../PortableWifi-Operation.md` |
| 串口日志 | `/tmp/opencode/nokasan616/serial.log` |
| 构建日志 | `/tmp/opencode/nokasan616/debian-kernel/build.log` |
| 社区 initramfs 解压 | `/tmp/opencode/nokasan616/debian-kernel/zstd-decompress.log` |
| 当前配置 | `.build_kernel-msm8916-min-qcom-usb-pm-opp-rndis/.config` |

---

## C.9 复现注意事项

1. 不要直接复制本附录中的哈希到其他镜像；哈希只对应本次产物。
2. 不要使用 `boot_debian_uuid.img` 作为稳定方案。
3. 不要使用 Linux `mmcblk0p13` 作为 rootfs。
4. 不要在无 initramfs 时使用 `root=UUID`。
5. 不要将 `18d1:d001` 当作 RNDIS 成功证据。
6. 不要在没有备份的情况下刷写 aboot 或修改 GPT。
7. 不要把单次成功当作稳定基线。

---

## C.10 版本

```text
教材版本：2026-10-28
内核：6.16.0-rc5+（WiFi 模块版 boot_wifi.img 已生成，待刷入）
Debian：12.1
引导器：lk2nd/lk1st
rootfs UUID：239798af-b82a-4547-b4d4-448ab8335552
稳定 boot：boot_debian_p14.img
USB 登录：RNDIS 10.42.0.1/24 ↔ 10.42.0.97/24，ADB 5555 + SSH 公钥
```
