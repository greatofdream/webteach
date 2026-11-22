# 第 14 章 进阶主题：initramfs、RNDIS、WiFi 与上游化

## 本章目标

本章讨论当前平台尚未完成或尚未稳定的方向，给出可验证的研究路径。读者应理解：

1. 如何为当前内核构建匹配的最小 initramfs；
2. 如何系统验证 RNDIS，而不是只看 USB 枚举；
3. WiFi/modem 需要哪些额外组件；
4. 如何移除诊断参数并评估稳定性；
5. 如何整理 DTS、配置和补丁，向上游或长期维护靠近；
6. 理解 PMIC、电源键和 GPIO 按键在冷启动中的不同角色；
7. 如何在板端部署 nginx，并通过 Cloudflare Tunnel 暴露静态站点。

本章的多数内容属于“研究方向”，不是当前稳定方案；其中 RNDIS/USB 登录和
WiFi STA 连接已经验证，PMIC 冷启动仍需电池实测；nginx 与 cloudflared 已安装，
但命名 Tunnel 尚未完成配置。

---

## 14.1 与当前内核匹配的 initramfs

### 14.1.1 目标

当前稳定方案不使用 initramfs，直接挂载 p14。若需要：

- 使用 `root=UUID`；
- 支持复杂存储；
- 在挂载 rootfs 前加载模块；
- 提供恢复 shell；

则需要构建与当前 6.16 内核匹配的 initramfs。

### 14.1.2 设计原则

1. 不直接复用社区 6.4 initramfs；
2. 只包含当前内核需要的模块和工具；
3. 先做最小 init，再到完整 initramfs；
4. 每次只增加一个功能；
5. 保留空 ramdisk 作为回滚基线。

### 14.1.3 最小 init 的验收条件

最小 initramfs 应证明：

```text
内核执行 /init
  → /dev、/proc、/sys 可用
    → mmcblk0p14 出现
      → ext4 挂载成功
        → switch_root 成功
          → systemd 启动
```

每一步都应有串口输出或日志。

### 14.1.4 UUID 解析

最小 init 可以用固定设备节点启动，再逐步加入 UUID 解析：

```text
阶段 1：mount /dev/mmcblk0p14
阶段 2：blkid 读取 UUID
阶段 3：按 UUID 查找设备
阶段 4：switch_root
```

不要一开始就引入完整 udev 和大量模块，否则无法区分“UUID 解析失败”和“其他初始化失败”。

### 14.1.5 可能的风险

- initramfs 解压占用内存；
- 地址布局与 LK 加载区间冲突；
- 模块 vermagic 不匹配；
- `/init` 静态/动态链接错误；
- switch_root 清理不完整；
- 与 `fw_devlink`/DTB 依赖交互。

当前 6.16 + 社区 initramfs 的 Oops 尚未定位，因此任何新 initramfs 都必须先做最小化实验。

---

## 14.2 RNDIS 的系统验证

### 14.2.1 验收层次

RNDIS 成功应至少满足：

| 层 | 证据 |
| --- | --- |
| UDC | `/sys/class/udc` 非空 |
| gadget | configfs 中存在 gadget 并绑定 UDC |
| 主机枚举 | 主机出现新的 USB 网络设备 |
| 主机驱动 | `rndis_host`/`cdc_ether` 加载 |
| 板端接口 | `usb0` 存在并 up |
| 地址 | 双方有同网段 IP |
| 连通性 | 双向 ping |
| SSH | 主机可登录 |

只满足前两层，不能称为“网络可用”。

### 14.2.2 角色与 VBUS

若 UDC 为空或主机不枚举，优先检查：

- USB role 是否切到 peripheral；
- VBUS 是否被检测；
- UDC 是否 pull-up；
- PHY 是否 probe；
- 设备树 extcon/role 配置；
- USB 线/端口。

这些检查需要结合：

```bash
dmesg | grep -i -E 'usb|phy|extcon|role|vbus|udc'
cat /sys/class/udc/*/state
```

### 14.2.3 configfs 实验

在确认 UDC 后，可以用 configfs 创建最小 RNDIS gadget。实验应记录：

- VID/PID；
- configuration；
- function；
- UDC 绑定；
- 主机 `lsusb -v`；
- 主机 `dmesg`；
- 板端 `ip`。

如果板端 `usb0` 已 up 但主机无设备，问题在 USB 枚举/角色/PHY，不在 IP 配置。

### 14.2.4 当前状态

当前已确认：

- 内核具备 RNDIS 配置；
- UDC 出现，`usb0` = `10.42.0.1/24`；
- 主机枚举出 `enp0s20u2u4` = `10.42.0.97/24`；
- 双向 ping 通；
- ADB-over-TCP 和 SSH 密钥登录均可用。

RNDIS 已从“未验证”升级为“已验证”，但证据是地址、ping 和登录，不是 USB ID。
换内核或换 rootfs 后仍需重新验证这四层。

---

## 14.3 WiFi

### 14.3.1 硬件与驱动

MSM8916 平台通常使用 WCN36xx/WCNSS 系列 WiFi。Linux 侧可能需要：

```text
CONFIG_CFG80211
CONFIG_MAC80211
CONFIG_WCN36XX
CONFIG_QCOM_WCNSS_PIL
CONFIG_QCOM_WCNSS_CTRL
```

以及：

- WCNSS 固件；
- PIL（Peripheral Image Loader）；
- firmware 路径；
- regulatory 数据库；
- wpa_supplicant/NetworkManager。

### 14.3.2 与 RNDIS 的区别

RNDIS 是 USB 以太网，不需要 WiFi 固件。WiFi 需要：

- 无线固件；
- 校准数据；
- MAC 地址；
- 监管域；
- 驱动/固件协议匹配。

因此“USB 网络能用”不代表“WiFi 能用”。

### 14.3.3 研究顺序

1. 确认 WCNSS 硬件和固件；
2. 确认内核配置；
3. 确认设备树节点；
4. 检查 PIL 加载日志；
5. 检查 `wlan0` 是否出现；
6. 配置 wpa_supplicant；
7. 验证扫描/连接；
8. 评估功耗和稳定性。

### 14.3.4 当前状态

WiFi 的驱动、固件和 STA 连接均已在本机验证。

- 内核 `CONFIG_MODULES=y`；
- `CFG80211`、`MAC80211`、`WCN36XX`、`QCOM_WCNSS_PIL`、`QCOM_WCNSS_CTRL` 均以 `=m` 构建；
- `CONFIG_QRTR=y`、`CONFIG_QRTR_SMD=y`（sysmon/QMI 的前提，缺失时 WCNSS probe 会一直 deferred）；
- 模块已放入板端 `/lib/modules/6.16.0-rc5+`，`depmod -a` 成功；
- `modprobe -S 6.16.0-rc5+ --show-depends wcn36xx` 能解析出
  `cfg80211 → mac80211 → wcnss_ctrl → wcn36xx`；
- `regulatory.db` 与 `regulatory.db.p7s` 已放入 `/lib/firmware/`；
- `boot_wifi_qrtr.img` 已刷入并启动，`wcnss.mdt` 固件加载成功；
- `wlan0` 已出现，MAC `02:00:32:64:1e:3e`；
- STA 已连路由器：`192.168.251.244/24`，默认路由 `192.168.251.195`，ping IP/域名均通。

仍然需要注意：

- 单块网卡同一时刻只能 AP 或 STA；
- WCN3620 只支持 2.4GHz；
- 断开重连、长时间稳定性尚未验证。

“模块存在”“依赖能解析”仍然不能替代固件加载日志和 `wlan0`。

### 14.3.5 内核缺口、加载时序与本次方案

原配置除了缺少 `CFG80211`、`MAC80211`、`WCN36XX`、`QCOM_WCNSS_PIL`、`QCOM_WCNSS_CTRL`，还缺少 WCNSS 运行所依赖的：

```text
CONFIG_REMOTEPROC
CONFIG_QCOM_SYSMON
CONFIG_QCOM_SMP2P
CONFIG_QCOM_SMSM
CONFIG_RFKILL
CONFIG_FW_LOADER
```

本次已全部打开，并把 WiFi 驱动按模块构建：

```text
CONFIG_MODULES=y
CONFIG_CFG80211=m
CONFIG_MAC80211=m
CONFIG_WCN36XX=m
CONFIG_QCOM_WCNSS_PIL=m
CONFIG_QCOM_WCNSS_CTRL=m
CONFIG_REMOTEPROC=y
CONFIG_QCOM_SYSMON=y
CONFIG_QCOM_SMP2P=y
CONFIG_QCOM_SMSM=y
CONFIG_RFKILL=y
CONFIG_FW_LOADER=y
CONFIG_QRTR=y
CONFIG_QRTR_SMD=y
```

其中 `QCOM_WCNSS_PIL` 会 select `QCOM_MDT_LOADER`、`QCOM_PIL_INFO`、`QCOM_RPROC_COMMON`、`QCOM_SCM`；
`WCN36XX` 依赖 `MAC80211`、`QCOM_WCNSS_CTRL`、`RPMSG`；`SMP2P`/`SMSM` 提供 WCNSS 的中断与共享内存状态。
`MAC80211` 会 select `CRYPTO`、`AES`、`CCM`、`CMAC` 等，不需要手工逐个列。

另一个容易被忽略的约束是加载时序。原内核是 `CONFIG_MODULES=n` 的单体内核。
若把 WCNSS 驱动直接编成 `=y`，驱动会在 rootfs 挂载之前 probe；此时 `request_firmware()` 还看不到
`/lib/firmware`，固件加载会失败。可行方案有两类：

1. 打开 `CONFIG_MODULES=y`，WiFi 相关驱动编成 `=m`，rootfs 起来后再 `modprobe`；
2. 保持单体内核，用 `CONFIG_EXTRA_FIRMWARE` 把 WCNSS 固件编进内核。

**本次采用方案 1**：模块安装到 rootfs 的 `/lib/modules/6.16.0-rc5+`，boot 起来后手动加载。
方案 2 仍需实测固件压缩后的大小；本平台 boot 分区约 64MB，当前镜像约 3.2MB，空间不是问题，
但把固件编进内核会让更新固件必须重刷 boot，不如模块方案灵活。
无论采用哪种方案，`CONFIG_FW_LOADER=y` 都是前提。

固件路径由驱动源码决定：

```text
wcnss.mdt                  → /lib/firmware/wcnss.mdt
wcnss.b00 ... b11          → /lib/firmware/
WCNSS_qcom_wlan_nv.bin     → /lib/firmware/wlan/prima/
```

`qcom_mdt_load()` 使用 `.mdt` 加分段 `.bXX` 的 Android 格式；当前 rootfs 中的布局与它一致。
主线 `wcnss_ctrl` 只请求 NV bin，`WCNSS_cfg.dat` 不是必需文件。

### 14.3.6 案例：`failed to initialize qmi handle` 的定位过程

这是一次真实的“没有 `wlan0`”排查，过程比结论更有教学价值。目标不是背下
`CONFIG_QRTR=y`，而是学会从一条日志反推到配置项。

#### 第一步：确认目标接口真的不存在

```bash
ip -br link
```

输出只有：

```text
lo      UNKNOWN  ...
sit0@NONE DOWN ...
usb0    UP       ...
```

没有 `wlan0`。这一步排除了“接口改名”“IP 没配”之类的误判：WiFi 接口根本没被创建。

#### 第二步：看驱动加载到哪一层

```bash
lsmod | grep -E 'wcn|cfg80211|mac80211'
```

输出：

```text
qcom_wcnss_pil   16384  0
mdt_loader       12288  1 qcom_wcnss_pil
qcom_pil_info    12288  1 qcom_wcnss_pil
qcom_common      12288  1 qcom_wcnss_pil
cfg80211        270336  0
```

可以读出：

- `qcom_wcnss_pil` 已加载，说明模块依赖和 autoload 没问题；
- `cfg80211` 已加载；
- `mac80211`、`wcn36xx` 没有加载，说明 WiFi 驱动链在更前面就断了；
- `cfg80211` 的引用计数是 0，说明没有任何无线驱动在用它。

#### 第三步：读 probe 日志，而不是猜

```bash
dmesg | grep -i -E 'wcn|wlan|remoteproc|qmi'
```

关键输出：

```text
qcom-wcnss-pil a204000.remoteproc: failed to initialize qmi handle
remoteproc remoteproc0: releasing a204000.remoteproc
platform a204000.remoteproc: deferred probe pending: (reason unknown)
```

这三行合起来说明：

1. WCNSS remoteproc 的 probe 失败；
2. 失败点是 QMI handle 初始化；
3. 内核还在 deferred probe 队列里重试，但一直没有成功。

#### 第四步：用日志字符串定位源码

```bash
grep -rn "failed to initialize qmi handle" linux/
```

只命中 `drivers/remoteproc/qcom_sysmon.c`。查看上下文：

```c
ret = qmi_handle_init(&sysmon->qmi, SSCTL_MAX_MSG_LEN, &ssctl_ops,
                      qmi_indication_handler);
if (ret < 0) {
        dev_err(sysmon->dev, "failed to initialize qmi handle\n");
        kfree(sysmon);
        return ERR_PTR(ret);
}
```

#### 第五步：判断这个失败是否致命

`qcom_sysmon` 是 WCNSS remoteproc 的子设备。回到 `qcom_wcnss.c`：

```c
wcnss->sysmon = qcom_add_sysmon_subdev(rproc, "wcnss", WCNSS_SSCTL_ID);
if (IS_ERR(wcnss->sysmon)) {
        ret = PTR_ERR(wcnss->sysmon);
        goto detach_pds;
}
```

`sysmon` 失败会直接跳错误路径，整个 WCNSS remoteproc 不会启动。
所以这不是“少一个可选功能”，而是 **WiFi 完全起不来** 的直接原因。
如果这里只是打印警告、继续 probe，排查方向就会完全不同。

#### 第六步：追到最底层的返回码

继续看 `qmi_handle_init()` 的实现（`drivers/soc/qcom/qmi_interface.c`）：

```c
qmi->sock = qmi_sock_create(qmi, &qmi->sq);
if (IS_ERR(qmi->sock)) {
        if (PTR_ERR(qmi->sock) == -EAFNOSUPPORT) {
                ret = -EPROBE_DEFER;
        } else {
                pr_err("failed to create QMI socket\n");
                ret = PTR_ERR(qmi->sock);
        }
        goto err_destroy_wq;
}
```

再往下：

```c
ret = sock_create_kern(&init_net, AF_QIPCRTR, SOCK_DGRAM,
                       PF_QIPCRTR, &sock);
if (ret < 0)
        return ERR_PTR(ret);
```

结论：内核里没有注册 `AF_QIPCRTR` 地址族，`sock_create_kern()` 返回
`-EAFNOSUPPORT`，`qmi_handle_init()` 把它转成 `-EPROBE_DEFER`，
于是 WCNSS 一直“等待依赖”，但那个依赖永远不会出现。

这一步也解释了两个容易误判的现象：

- 日志里没有 `failed to create QMI socket`，因为 `-EAFNOSUPPORT` 被特意转成了 defer；
- 系统看起来“还在重试”，容易让人以为是时序问题，而不是配置缺失。

#### 第七步：把返回码映射到配置

`AF_QIPCRTR` 由 QRTR 子系统注册：

```bash
grep -E "QRTR" .config
```

输出：

```text
# CONFIG_QRTR is not set
```

根因确定：**`CONFIG_QRTR` 未启用**，所以 QMI 无法创建 socket，sysmon 失败，
WCNSS remoteproc 不启动，固件不加载，最终没有 `wlan0`。

#### 第八步：修复要考虑传输层

只开 `CONFIG_QRTR` 还不够。MSM8916 的 WCNSS 通过 SMD 与 AP 通信，
还需要 SMD 传输：

```text
CONFIG_QRTR=y
CONFIG_QRTR_SMD=y
```

这里选择 `=y` 而不是 `=m`，原因是 `QCOM_SYSMON=y` 在启动早期就会 probe；
如果 QRTR 是模块，早期 probe 只能反复 deferred，直到用户空间加载模块，
行为依赖 rootfs 的模块加载时机，不如内建确定。

#### 第九步：验证要看“能区分假设”的证据

刷入新 boot 后，不能只看 `lsmod` 里有 `wcn36xx` 就宣布成功。至少要有：

```bash
ip -br link                 # 出现 wlan0
dmesg | grep -i wcn         # 固件加载、remoteproc 启动
lsmod | grep -E 'wcn|mac80211'
```

如果 `wlan0` 出现但扫描不到网络，问题已经转移到固件/NV/监管域，
不再是 QRTR。

#### 方法总结

这条链可以抽象成一张排查表：

| 步骤 | 问题 | 命令/证据 |
| --- | --- | --- |
| 1 | 目标接口存在吗 | `ip -br link` |
| 2 | 驱动加载到哪层 | `lsmod` |
| 3 | probe 报了什么 | `dmesg` 关键字 |
| 4 | 报错在哪段代码 | `grep -rn "日志字符串"` |
| 5 | 失败是否致命 | 看是否 `goto error` |
| 6 | 底层返回码是什么 | 读函数调用链 |
| 7 | 返回码对应哪个配置 | `grep CONFIG_` |
| 8 | 修复是否有时序问题 | 内建还是模块 |
| 9 | 如何证明修好了 | 选能推翻假设的证据 |

核心原则：**日志字符串是入口，调用链是路径，配置是终点**。
不要看到 `qmi` 就去开 modem，也不要看到 `deferred probe` 就认定是时序问题。

---

### 14.3.7 连接路由器（STA 模式）

`wlan0` 出现只说明驱动和固件正常，离“能上网”还差关联、DHCP、路由和 DNS。
本节记录一次完整的 STA 配置流程。**文档中不写真实 SSID 密码**，统一用
`<SSID>`、`<PASSWORD>` 占位。

#### 第一步：看现状，先处理 AP 配置

社区 rootfs 常自带一个 AP 模式的 `WIFI` 配置，开机会把 `wlan0` 变成热点：

```bash
nmcli device status
nmcli -t -f NAME,DEVICE,TYPE connection show
```

若看到 `wlan0 wifi 已连接 WIFI`，且 `wlan0` 地址是 `10.42.1.1/24` 这类网段，
说明它在做 AP。单块无线网卡同一时刻只能工作在一种模式，先停掉：

```bash
nmcli connection modify WIFI connection.autoconnect no
nmcli connection down WIFI
```

只关 `autoconnect` 不够，必须 `down`，否则接口仍被 AP 占用。

#### 第二步：扫描

```bash
nmcli device wifi list --rescan yes
```

输出里要关注：

- SSID 是否出现；
- 信号强度；
- 安全类型（WPA2/WPA3/开放）。

本平台的 WCN3620 是 **2.4GHz** 模块。手机热点如果开在 5GHz，扫描列表里不会出现；
这不是驱动问题，需要把热点切到 2.4GHz。同名多个条目通常对应多个 BSSID，属正常现象。

#### 第三步：连接

```bash
nmcli device wifi connect "<SSID>" password "<PASSWORD>"
```

NetworkManager 会新建一个以 SSID 命名的连接配置，并默认 `autoconnect yes`。
隐藏网络需要加 `hidden yes`。

连接过程中 `dmesg` 可以看到：

```text
wlan0: authenticate with ...
wlan0: associate with ... (try 1/3)
wlan0: RX AssocResp ... status=0 aid=...
wlan0: associated
```

`status=0` 表示关联成功，但这只是第二层，还没有 IP。

#### 第四步：分层验证

```bash
nmcli -f GENERAL.STATE,IP4.ADDRESS,IP4.GATEWAY device show wlan0
ip route
ping -c2 223.5.5.5
ping -c1 www.baidu.com
```

四层证据缺一不可：

| 层 | 期望 |
| --- | --- |
| 关联 | `GENERAL.STATE: 100 (connected)` |
| DHCP | `IP4.ADDRESS` 是路由器网段 |
| 路由 | `default via <网关> dev wlan0` |
| 连通/DNS | ping IP 与域名都成功 |

本次实测结果：

```text
wlan0: 192.168.251.244/24
default via 192.168.251.195 dev wlan0
ping 223.5.5.5       0% packet loss
ping www.baidu.com   成功（DNS 正常）
```

#### 第五步：常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 扫描不到 SSID | 5GHz、距离远、隐藏网络 | 切 2.4GHz；靠近；`hidden yes` |
| 关联成功但无 IP | DHCP 失败 | `nmcli device show wlan0`，重连 |
| ping IP 通、域名不通 | DNS | 检查 `/etc/resolv.conf`、`nmcli` DNS |
| `apt` 报证书时间错误 | 无 RTC，系统时间回到过去 | 先校时，见下 |
| 密码错误 | 配置里存了旧密码 | `nmcli connection delete <name>` 后重连 |

#### 无 RTC 带来的时间问题

这块板子没有后备电池，断电后时钟会回到旧日期（本次是 2023 年）。
`ping` 不受影响，但 HTTPS、`apt`、证书校验会失败。联网后先校时：

```bash
timedatectl set-ntp true
# 或临时手动设置
date -s "2026-10-28 12:00:00"
```

时间不对时不要先怀疑网络或镜像源。

**为什么 NTP 没把时间写进去**

如果 `timedatectl` 显示 `NTP service: active`、`System clock synchronized: no`，
而日志反复出现：

```text
Failed to call clock_adjtime(): Function not implemented
```

说明 `clock_adjtime` 返回了 `ENOSYS`。先确认内核配置：

```bash
grep CONFIG_POSIX_TIMERS .config
# CONFIG_POSIX_TIMERS is not set
```

`CONFIG_POSIX_TIMERS` 也控制 `clock_adjtime`，缺它时 NTP 客户端只能“算出时间”，
无法校准系统时钟。打开后 timesyncd 才能正常工作。

**没有 RTC 时的兜底**

即使 NTP 暂时不可用，也可以用 HTTP 响应头校时（明文 HTTP 不依赖证书）：

```bash
date -s "$(curl -sI http://connectivitycheck.gstatic.com/generate_204 \
    | sed -n 's/^[Dd]ate: //p' | tr -d '\r' | head -1)"
```

本次把这段逻辑做成 `set-time-from-http.service`：开机后重试若干次，拿到
`Date` 头就设置时间。它只是兜底，不替代 NTP；有 RTC 或 NTP 可用时应优先用它们。

正常系统的流程是：

```text
上电 → bootloader/kernel 从 RTC 读时间（hctosys）
     → 用户空间启动 NTP，联网后校准
     → 关机前把系统时间写回 RTC（systohc）
```

没有 RTC 或没有备电时，第一步和最后一步都不成立，只能依赖联网校时。

#### 凭据管理

- 真实密码只应存在于板端
  `/etc/NetworkManager/system-connections/*.nmconnection`（权限 `0600`）
  和必要的本地记录中；
- 不要写进教程、Git 仓库、截图或提交信息；
- 板子要暴露到公网前，先改默认 root 密码、限制 SSH，并评估热点/局域网的访问控制。

### 14.3.8 关闭 WiFi 省电（BMPS 报错）

**现象**

连接成功后串口反复输出：

```text
wcn36xx: ERROR hal_enter_bmps response failed err=1
wcn36xx: ERROR Can not enter BMPS!
```

**原因**

关联后 mac80211 允许省电（`IEEE80211_CONF_PS`），wcn36xx 会请求固件进入
BMPS（Beacon Miss Power Save）。刚关联、还没收到第一个 beacon 时，固件会拒绝，
驱动于是打印上面的错误。连续失败达到阈值后，驱动甚至可能调用
`ieee80211_connection_loss()` 主动断开。

对一直插 USB 供电的板子，省电没有收益，直接关掉最稳。

**用 NetworkManager 关闭**

```bash
nmcli connection modify "Redmi K40" 802-11-wireless.powersave 2
nmcli connection up "Redmi K40"
```

然后确认实际值：

```bash
nmcli -f 802-11-wireless.powersave connection show "Redmi K40"
```

```text
802-11-wireless.powersave:              2（disable）
```

**注意枚举值**：这台机器上 `2` 是 `disable`，`3` 是 `enable`。
不要凭记忆填数字，改完一定看 nmcli 输出的括号里是 `disable` 还是 `enable`。
本次就先误设成 `3（enable）`，导致 BMPS 继续出现。

**全局默认**

只改一个连接不够，新建的连接还会回到默认值。可以加全局配置：

```bash
cat >/etc/NetworkManager/conf.d/wifi-powersave-off.conf <<'EOF'
[connection]
wifi.powersave = 2
EOF
systemctl reload NetworkManager
```

**不用 NetworkManager 时**

```bash
iw dev wlan0 set power_save off
iw dev wlan0 get power_save
```

**验证**

重连后等半分钟，再看日志时间戳：

```bash
dmesg | grep -i bmps | tail
```

如果最后一条仍是重连之前的旧时间戳，说明关闭已生效；重连过程中偶发一条
不影响使用。省电关闭后功耗会略高，但对 USB 供电设备不是问题。

---

## 14.4 Modem 与 rmtfs

### 14.4.1 组件

Modem 相关功能可能涉及：

- `qrtr-ns`；
- `rmtfs`；
- modem 固件；
- QMI；
- SIM/射频；
- 运营商配置。

### 14.4.2 与启动的关系

`rmtfs`/`qrtr-ns` 失败不一定会阻止 Linux 启动，但可能影响 modem 功能。

本平台日志中曾出现：

```text
Failed to start qrtr-ns.service
Dependency failed for rmtfs.service
```

这不等于系统无法启动。应单独评估 modem 功能。

### 14.4.3 风险

- modem 固件可能涉及法律/认证；
- 修改 modemst 分区可能影响 IMEI；
- 射频参数错误可能导致无法注册网络；
- 不应把 modem 实验与 rootfs/boot 实验混在一起。

### 14.4.4 MF601SL 的 4G 现状

这台机器的 4G 不是外挂 USB 模块，而是 MSM8916 内置的 LTE modem（MSS）。
设备树和硬件已经具备条件，但当前系统没有启用。

**已经具备**

| 项目 | 证据 |
| --- | --- |
| MSS 设备树节点 | `remoteproc@4080000`，`status = "okay"` |
| modem 内存 | `mpss_mem`、`mba_mem` 已在 common dtsi 中启用 |
| 数据通道 | `bam_dmux`、`bam_dmux_dma` 已启用 |
| SIM 控制 | `sim_ctrl_default`（`sim-en`、`sim-sel`、`esim-sel`） |
| 固件备份 | 主机 `backup/modem_image/image/` 内有 `modem.mdt`、`modem.b*`、`mba.mbn` |
| 用户态工具 | `ModemManager`、`libqmi`、`libmbim`、`rmtfs`、`qrtr` 已安装 |

**当前缺少**

| 项目 | 状态 |
| --- | --- |
| `CONFIG_QCOM_Q6V5_MSS` | 未编译，modem remoteproc 不会 probe |
| `CONFIG_QCOM_BAM_DMUX` / `CONFIG_WWAN` | 未编译，没有数据通道 |
| `CONFIG_QCOM_BAM_DMA` | 未编译，BAM 不可用 |
| `CONFIG_QCOM_RMTFS_MEM` | 未编译，rmtfs 无法共享分区 |
| modem 固件 | 板端 `/lib/firmware` 只有 `mba.mbn`，没有 `modem.mdt` |
| `rmtfs` / `qrtr-ns` | 为了减少无 modem 时的报错被 mask |

MSM8916 这一代用 **BAM DMUX** 做数据通道，不需要 `CONFIG_QCOM_IPA`；
IPA 是更新一代 SoC 的方案，不要照搬。

**启用顺序**

1. 内核打开 `QCOM_Q6V5_MSS`、`QCOM_BAM_DMA`、`QCOM_BAM_DMUX`、`WWAN`、`QCOM_RMTFS_MEM`；
2. 把备份里的 `modem.mdt`、`modem.b*`、`mba.mbn` 放到 `/lib/firmware`；
3. 重新启用 `rmtfs` 和 `qrtr-ns`；
4. 冷启动后看 `dmesg | grep -i "remote processor"`、`mmcli -L`、`ip link`；
5. 再处理 SIM 卡识别和运营商注册。

在完成之前，`mmcli -L` 显示 `No modems were found` 是正常的，不代表硬件坏了。

### 14.4.5 eUICC 与 eSIM

eUICC 是设备内的 SIM 安全芯片，eSIM 通常指基于 eUICC 的远程 profile 配置体系。  
它们不是“有个芯片就自动有网”：还要 modem 能通过 APDU 访问 eUICC，并且运营商给该 EID 下发 profile。

本机设备树已经有 `sim-en`、`sim-sel`、`esim-sel`，GPIO 中也能看到 `SIM_EN`、`SIM_SEL`、`ESIM_SEL`、`ESIM2_SEL`；但这些只说明有 SIM/eSIM 切换控制，不能证明 eUICC 已安装、已有 profile，或 modem 固件支持 eSIM。

当前更前置的阻塞是 MSS modem 尚未启用：

- `remoteproc0` 是 WCNSS/WiFi，不是 modem；
- 内核缺 `QCOM_Q6V5_MSS`、BAM、WWAN、RMTFS 等配置；
- 板端缺 `modem.mdt`/`modem.b*`；
- `rmtfs`/`qrtr-ns` 被 mask；
- `mmcli -L` 仍是 `No modems were found`。

因此排查顺序应是“modem → SIM/eSIM 通道 → eUICC → profile → 运营商注册”，而不是先运行 `lpac`。

eUICC、EID、profile、LPA、SM-DP+ 的完整说明和识别顺序见 [附录 E](./Appendix-E-eUICC-eSIM.md)。

---

## 14.5 诊断参数的退出

当前 cmdline 包含：

```text
maxcpus=1
fw_devlink=off
ignore_loglevel
loglevel=8
keep_bootcon
no_framebuffer=true
```

这些参数在 bring-up 阶段有用，但不适合作为最终配置。

### 14.5.1 `maxcpus=1`

作用：限制为单 CPU，减少并发/时序问题。

退出条件：

- 多 CPU 启动稳定；
- 重复启动无随机崩溃；
- 中断/调度正常；
- 性能满足需求。

### 14.5.2 `fw_devlink=off`

作用：绕过设备依赖环。

退出条件：

- DTB 依赖关系修正；
- 不再出现 `Fixed dependency cycle`；
- 设备 probe 顺序正确；
- 移除后系统稳定。

### 14.5.3 日志参数

`ignore_loglevel`/`loglevel=8` 会增加日志量，影响性能和时序。生产配置应恢复合理日志级别。

### 14.5.4 `no_framebuffer=true`

仅在无显示需求时使用。若后续接屏幕，需要重新评估 framebuffer/DRM。

### 14.5.5 退出方法

一次移除一个参数，重复启动并记录：

- 是否启动；
- 是否出现 WARN/Oops；
- 设备是否 probe；
- 网络/存储是否正常。

不要一次移除全部诊断参数。

---

## 14.6 稳定性与性能

### 14.6.1 重复启动

至少进行：

- 10 次冷启动；
- 10 次热重启；
- 不同 USB 插拔顺序；
- 不同供电条件。

记录每次的最后日志和失败点。

### 14.6.2 压力测试

在系统稳定后，可进行：

- 内存压力；
- 存储读写；
- 网络吞吐；
- 长时间运行；
- 温度监测。

512MB 内存设备不适合直接套用大内存设备的压力参数。

### 14.6.3 性能评估

关注：

- 启动时间；
- 内存占用；
- CPU 频率/热；
- eMMC 吞吐；
- USB 网络吞吐；
- systemd 服务数量。

`maxcpus=1` 会显著影响性能，移除前应做基准对比。

---

## 14.7 上游化与长期维护

### 14.7.1 整理 DTS

将板级 DTS 整理为：

- 通用 SoC DTSI；
- 板级差异；
- 清晰注释；
- 可编译的最小配置；
- 与 upstream 命名一致。

### 14.7.2 整理配置

保存：

- 完整 `.config`；
- `savedefconfig`；
- 关键选项说明；
- 编译器版本；
- 构建命令。

不要只保留“某个构建目录”。

### 14.7.3 整理补丁

若有内核源码修改：

- 生成 `git format-patch`；
- 每个补丁只做一件事；
- 写清问题、证据和测试方法；
- 区分调试补丁和最终修复。

当前源码树中的未提交调试改动不能直接作为上游补丁。

### 14.7.4 文档

至少记录：

- 硬件版本；
- 分区表；
- 串口参数；
- boot 镜像布局；
- cmdline；
- 已知问题；
- 回滚方法；
- 失败实验。

本教材和原始 `PortableWifi` 记录可以作为文档基础。

---

## 14.8 安全边界

当前实验环境：

- root 串口登录；
- 可能启用 root SSH；
- 临时密码；
- 网络配置未最终验证。

在接入不可信网络前，应：

1. 修改密码；
2. 禁用不必要的 root 远程登录；
3. 配置防火墙；
4. 更新软件包；
5. 限制串口物理访问；
6. 评估 RNDIS 网段的访问控制。

嵌入式设备常被默认放在可信内网，但这不应成为省略安全配置的理由。

---

## 14.9 研究优先级

按“风险/收益”排序：

| 优先级 | 方向 | 理由 |
| --- | --- | --- |
| 高 | 稳定复现 p14 启动 | 当前唯一已验证基线 |
| 高 | 确认 RNDIS/SSH | 影响远程维护 |
| 中 | 构建匹配的最小 initramfs | 支持 UUID/复杂存储 |
| 中 | 移除 `maxcpus=1`/`fw_devlink=off` | 恢复性能与正确依赖 |
| 中 | 重复启动/压力测试 | 区分偶然成功与稳定 |
| 低 | WiFi/modem | 依赖固件和额外组件 |
| 低 | 上游化 | 需要稳定基线和干净补丁 |

---

## 14.10 PMIC、电源键与冷启动

这一节解释一个容易混淆的问题：为什么 Linux 里按电源键没有事件，板子却可能仍然能开机；以及为什么 reset 键有事件，却不能给板子冷启动或硬件复位。

### 14.10.1 PMIC 是什么

**PMIC** 是 Power Management IC，电源管理芯片。MF601SL 使用的高通 PM8916 就是这类芯片。它不是 CPU，而是整块板的电源总控：

- 接收电池和 USB/充电器输入；
- 给电池充电，并报告充电状态；
- 产生 SoC、内存和外设需要的多路电压；
- 管理电源键、复位输入、RTC、看门狗等电源相关功能；
- 决定什么时候给 SoC 上电、什么时候切断电源。

可以把 SoC 想成电脑，把 PMIC 想成配电箱和总开关：

```text
电池/充电器
      │
      ▼
   PM8916 PMIC ────► 各路 regulator ────► MSM8916 SoC
      ▲
      │
   电源键（KPDPWR）
```

电源键通常接在 PMIC 上，而不是接在 SoC 的普通 GPIO 上。

### 14.10.2 冷启动链路

一次典型的 PMIC 冷启动大致是：

1. 电池接入后，PMIC 的 PON（Power-On）模块由电池供电，处于待机状态；
2. 按下电源键，PMIC 的 **KPDPWR** 输入被拉低；
3. PMIC 去抖后启动电源时序，打开 SoC、内存等需要的 regulator；
4. PMIC 释放 SoC 复位，SoC 的 BootROM 开始执行；
5. Bootloader/内核启动后，通过 **PS_HOLD** 让 PMIC 保持供电；
6. 松开电源键后，电源仍然保持，系统继续启动；
7. 关机时，Linux 请求 PMIC 断电，或长按电源键由 PMIC 强制断电。

关键点：

- 这条链路的主体是 **PMIC 的硬件状态机**，不需要 Linux 参与；
- DTB 描述的是“Linux 如何看待按键”，不控制 PMIC 的 KPDPWR 硬件开机；
- 如果引导在 PS_HOLD 建立前失败，PMIC 可能断电或重新上电，表现为启动循环。

### 14.10.3 为什么 GPIO 键不能冷启动

SoC 的 GPIO 属于 SoC 电源域。PMIC 没上电时，SoC 的 GPIO 模块也没有电：

```text
电源键 ────► PMIC KPDPWR     ← PMIC 待机时仍然有效，可冷启动
reset 键 ───► SoC GPIO34     ← 只有 SoC 已经通电时才有效
```

所以：

- 接 PMIC KPDPWR 的键可以在完全断电时开机；
- 接 SoC GPIO 的键只能在系统已经运行时产生输入事件，不能给 PMIC 上电；
- 除非某个 GPIO 位于 always-on 域并直接参与 PMIC 使能，普通 GPIO 按键不具备冷启动能力。

### 14.10.4 本板实测：电源键与 reset 的映射

当前这块 MF601SL 的实测结果：

| 物理按键 | 实测结果 | 说明 |
| --- | --- | --- |
| 电源键 | `/dev/input/event0` 无事件，GPIO34 中断计数保持 0 | 最可能直接接 PMIC KPDPWR |
| reset 键 | GPIO34 产生 `KEY_POWER`，板子不重启 | GPIO 输入，不是 PMIC RESIN |

只按 reset 时记录到的输入事件：

```text
1793208192.131499 EV_KEY KEY_POWER value=1
1793208195.211500 EV_KEY KEY_POWER value=0
```

按住约 3.08 秒，GPIO34 中断计数从 2 增至 4，但 uptime 没有重置，说明它没有触发硬件复位。

因此，当前小写 DTS 里的这段定义与实际按键语义不一致：

```dts
&power_key {
    gpios = <&tlmm 34 GPIO_ACTIVE_LOW>;
};
```

GPIO34 实际是 reset 输入，却被标成了 `power_key`。按 reset 时内核会发出 `KEY_POWER`，而 `HandlePowerKey=ignore` 又忽略它，所以表现为“按了没反应”。

> 仓库里存在多个板型/版本的 DTS，键位互相矛盾；这里的结论以实际按键测试为准，不能只根据节点名字推断硬件。

### 14.10.5 PMIC 电源键为什么在 Linux 里看不到

`pm8916.dtsi` 里已经有 PMIC 电源键节点：

```dts
pon@800 {
    compatible = "qcom,pm8916-pon";

    pwrkey {
        compatible = "qcom,pm8941-pwrkey";
        interrupts = <0 8 0 IRQ_TYPE_EDGE_BOTH>;
        linux,code = <KEY_POWER>;
    };
};
```

但当前内核配置是：

```text
CONFIG_POWER_RESET_QCOM_PON is not set
CONFIG_INPUT_PM8941_PWRKEY=y
```

`pm8941-pwrkey` 是子驱动；父驱动 `qcom-pon` 没启用，子设备就不会被创建。因此：

- PMIC 硬件仍可响应 KPDPWR 并完成冷启动；
- Linux 不会出现 `pm8941_pwrkey` 输入设备；
- 短按电源键在运行中的 Linux 里没有可见事件；
- 长按仍可能由 PMIC 自己执行强制断电。

如果希望 Linux 也能看到 PMIC 电源键，需要重新构建内核并启用：

```text
CONFIG_POWER_RESET_QCOM_PON=y
CONFIG_INPUT_PM8941_PWRKEY=y
```

这个改动不需要新增 DTB 节点；`pwrkey` 节点已经存在。构建和刷写仍沿用本书的 boot 镜像流程。

### 14.10.6 电池冷启动验证

在确认电池、极性和串口连接安全后，按以下步骤验证：

1. 使用带保护板的 3.7V 锂电，确认电压在 3.7–4.2V、极性正确；
2. 串口只接 GND/TX/RX，不接 USB-TTL 的 VCC，避免倒灌供电；
3. 拔掉 USB/充电器，只保留电池；
4. 按电源键 1–2 秒后松开，不要长按超过 5 秒；
5. 观察 LED 和串口输出；
6. 如果失败，再插 USB 对照：插电才能启动说明问题在电池/PMIC 供电路径；插电也不能启动则继续查电池座、极性和 PMIC。

结果解释：

| 现象 | 结论 |
| --- | --- |
| 电池 + 电源键能启动 | PMIC 电源键路径正常，电源键有硬件作用 |
| 只能插 USB 启动 | 检查电池、极性、PMIC 供电路径或 KPDPWR 接线 |
| 电池和 USB 都不能启动 | 先查电池/PMIC/供电，DTB 不是首要方向 |

**不要为了冷启动去重构 DTB。** DTB 只能改变 Linux 对 GPIO 按键的解释，不能把普通 GPIO 变成 PMIC 的 KPDPWR 开机信号。

### 14.10.7 reset 键的边界

当前 reset 键接在 GPIO34 上，不是 PMIC RESIN。因此：

- 系统运行时按 reset，只会产生一个 GPIO 输入事件；
- 它不会在硬件层复位 SoC；
- 系统死机、内核挂死或 PMIC 已经断电时，不能依赖这个 reset 键恢复；
- 恢复仍应使用冷断电、重新插 USB、EDL 或电源键强制断电。

如果要让 reset 键真正复位，需要确认它是否还连接到 PMIC RESIN；如果只接 GPIO，则只能在 Linux 运行且驱动/用户态服务正常时做软件重启。

### 14.10.8 本节结论

1. PMIC 是独立于 SoC 的电源管理芯片，负责冷启动、供电时序和电源键检测。
2. 电源键接 PMIC KPDPWR 时，完全断电也能开机；接普通 SoC GPIO 时不能。
3. 本板实测电源键没有 GPIO 事件，最可能走 PMIC；reset 键是 GPIO34，当前被 DTB 误标成电源键。
4. Linux 看不到 PMIC 电源键，是 `CONFIG_POWER_RESET_QCOM_PON` 未启用的驱动问题，不是 DTB 缺节点。
5. 冷启动必须用电池实测；DTB 重构不能替代 PMIC/电池/接线的硬件验证。

---

## 14.11 在板端部署 nginx 与 Cloudflare Tunnel

### 14.11.1 目标与边界

这一节把已经构建好的 VuePress 静态站点放到 MF601SL 的 Debian 根文件系统中，
由板端 nginx 提供 HTTP 服务，再由 cloudflared 建立到 Cloudflare 的出站隧道：

```text
浏览器
  │ HTTPS
  ▼
Cloudflare 边缘
  │ 隧道
  ▼
cloudflared（板端，主动出站）
  │ HTTP
  ▼
nginx（127.0.0.1:80）
  │
  ▼
/var/www/webteach
```

这种结构的特点是：

- 板子不需要公网 IP，也不需要路由器端口映射；
- Cloudflare 边缘负责 TLS 证书和公网入口；
- nginx 只在板子本地监听 80，源站不直接暴露；
- cloudflared 必须能主动访问 Cloudflare 的隧道端点。

边界也要说清楚：

- 这不是修复启动稳定性的手段；系统仍然可能冷启动失败；
- 静态站点是已有构建产物，板端不运行 Node/VuePress；
- 命名 Tunnel 需要 Cloudflare 账号、域名和隧道 token；
- token 是密钥，不能写进仓库、教程或聊天记录。

### 14.11.2 安装 nginx

在板端执行：

```bash
apt-get update
apt-get install -y nginx
```

本次安装到的是 Debian 12 的 nginx 1.22.1。安装完成后检查：

```bash
nginx -v
systemctl is-enabled nginx
systemctl is-active nginx
ss -ltnp | grep ':80'
```

正常情况下应看到 nginx 监听 `0.0.0.0:80` 和 `[::]:80`。

> 本次 `apt-get update` 还出现了 `repo.mobian.org` 的 GPG 过期警告。
> nginx 实际来自 `security.debian.org`，安装成功；这个警告与 nginx 无关，
> 不要为了消除它而删除 Debian 安全源。

### 14.11.3 部署静态站点

把构建机上的静态目录复制到板端。使用 tar 管道可以保留目录结构，也不依赖板端安装 rsync：

```bash
tar -C /path/to/dist -czf - . | \
  ssh root@<board-ip> \
    'mkdir -p /var/www/webteach && tar -C /var/www/webteach -xzf -'
```

然后在板端修正权限并确认文件：

```bash
chown -R www-data:www-data /var/www/webteach
find /var/www/webteach -maxdepth 1 -type f | wc -l
du -sh /var/www/webteach
```

本次复制的是 `9.3 MB`、`266` 个文件的已有静态构建。站点入口仍是
`index.html`，板端没有重新执行 VuePress 构建。

### 14.11.4 配置 nginx 站点

新建 `/etc/nginx/sites-available/webteach`：

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;

    root /var/www/webteach;
    index index.html index.htm;

    location / {
        try_files $uri $uri/ =404;
    }

    error_page 404 /404.html;
    location = /404.html {
        internal;
    }
}
```

说明：

- `server_name _;` 接受任意 Host，具体公网域名由 Cloudflare Tunnel 的
  public hostname 决定；如果希望 nginx 也校验域名，可改成实际域名；
- 源站只提供 HTTP，TLS 在 Cloudflare 边缘终止；
- `try_files` 让静态文件和目录索引都能正常工作；
- `default_server` 不能和 Debian 默认站点同时占用，否则 nginx 会报重复监听。

启用站点并移除默认站点：

```bash
ln -sf /etc/nginx/sites-available/webteach \
  /etc/nginx/sites-enabled/webteach
rm -f /etc/nginx/sites-enabled/default
nginx -t
systemctl reload nginx
```

验证：

```bash
curl -I http://127.0.0.1/
curl -I -H 'Host: web.example.com' http://127.0.0.1/
curl -s http://127.0.0.1/ | grep -o '<title>[^<]*' | head -1
```

本次验证返回 `HTTP/1.1 200 OK`，页面标题来自站点自身的 `index.html`。

### 14.11.5 安装 cloudflared

板子是 `aarch64`，使用 Cloudflare 官方发布的 arm64 `.deb`：

```bash
cd /tmp
curl -L --fail -o cloudflared-linux-arm64.deb \
  https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-arm64.deb
dpkg -i cloudflared-linux-arm64.deb
cloudflared --version
```

如果是 amd64 主机，应换成 `cloudflared-linux-amd64.deb`。安装后先确认二进制可执行：

```bash
cloudflared --version
```

本次安装版本为 `2026.10.5`，二进制可以正常启动。

### 14.11.6 先做 Quick Tunnel 连通性测试

在创建命名 Tunnel 之前，可以用 Quick Tunnel 验证“板子能否主动连上 Cloudflare”：

```bash
timeout 35 cloudflared tunnel \
  --url http://127.0.0.1:80 \
  --no-autoupdate --protocol http2
```

如果成功，日志中会出现一个临时的 `https://....trycloudflare.com` 地址。
它适合验证链路，不适合作为正式站点：

- URL 是随机的，进程退出后失效；
- 不绑定自己的域名；
- 不提供稳定的服务管理。

本次板端测试能建立连接，说明 WiFi、DNS、出站访问和 nginx 基本正常。
测试完成后不要把这个临时进程当作正式服务。

### 14.11.7 创建命名 Tunnel

在 Cloudflare Zero Trust 控制台中：

1. 进入 **Networks → Tunnels**；
2. 选择 **Create a tunnel**，类型选 **Cloudflared**；
3. 给隧道起一个明确的名字，例如 `mf601sl-webteach`；
4. 选择 Debian/64-bit 环境，复制安装命令和 token；
5. 在 **Public Hostname** 中添加：
   - 子域名：例如 `web`
   - 域名：你的 Cloudflare 托管域名
   - Service：`HTTP://localhost:80`
6. 保存后，Cloudflare 会自动创建对应的 DNS 记录。

token 只在板端使用，建议用不回显的方式输入：

```bash
read -rsp 'Tunnel token: ' TUNNEL_TOKEN; echo
cloudflared service install "$TUNNEL_TOKEN"
unset TUNNEL_TOKEN
systemctl enable --now cloudflared
```

检查服务：

```bash
systemctl status cloudflared --no-pager
journalctl -u cloudflared -n 50 --no-pager
```

不要把 token 写进 shell 脚本、Git、教程正文或公开日志。若使用自定义
systemd 单元，应把 token 放在权限为 `600` 的环境文件中，并限制目录权限。

### 14.11.8 协议选择与网络限制

cloudflared 默认会尝试 QUIC（UDP）。如果所在网络对 UDP 不稳定，可以强制 HTTP/2：

```bash
cloudflared tunnel --protocol http2 \
  --url http://127.0.0.1:80
```

本次板端 Quick Tunnel 使用 `--protocol http2` 建立连接。命名 Tunnel 的
systemd 服务如果也需要 HTTP/2，可在服务启动参数中加入 `--protocol http2`，
或者在 systemd 覆盖片段中修改 `ExecStart`；不要修改 token 文件本身。

判断方向：

| 现象 | 优先检查 |
| --- | --- |
| Quick Tunnel 也连不上 | WiFi、DNS、出站 7844、系统时间 |
| Quick Tunnel 能连，命名 Tunnel 不能 | token、隧道状态、public hostname |
| Cloudflare 返回 502/1033 | nginx 是否监听 80、`curl 127.0.0.1` 是否 200 |
| 返回 404 | nginx `root`、`try_files`、站点文件权限 |
| 服务反复重启 | `journalctl -u cloudflared`、协议、token 是否失效 |

### 14.11.9 验证与日常维护

板端检查：

```bash
systemctl is-active nginx
systemctl is-active cloudflared
ss -ltnp | grep ':80'
curl -I http://127.0.0.1/
```

外部检查：

```bash
curl -I https://web.example.com/
```

更新静态内容时，仍然在构建机生成新的静态目录，再同步到
`/var/www/webteach`；板端不安装 Node，也不在板端构建 VuePress。

板子只有 512MB 内存，nginx 和 cloudflared 本身占用不大，但仍应避免在板端
同时运行不必要的服务。Cloudflare Tunnel 只建立出站连接，不需要在路由器上
开放 80/443。

### 14.11.10 本次部署状态

| 项目 | 状态 |
| --- | --- |
| 板端 nginx | 已安装并运行，监听 80 |
| 静态站点 | 已复制到 `/var/www/webteach`，约 9.3MB |
| cloudflared | 已安装，Quick Tunnel 连通性测试通过 |
| 命名 Tunnel | 未完成：缺少 token |
| 公网 hostname | 未配置 |
| cloudflared systemd 服务 | 未安装 |
| 站点内容 | 仍是旧构建，PMIC/nginx 章节尚未进入 HTML |

下一步需要用户提供 Cloudflare Tunnel token 和要使用的域名，然后完成
`cloudflared service install`、public hostname 和外部 HTTPS 验证。站点内容
要等下一次 VuePress 构建后才会更新；构建不属于本节步骤。板端 Node.js、
npm 和 VuePress 构建环境的准备过程见
[附录 D](./Appendix-D-Board-Node-VuePress.md)。

---

## 本章小结

1. 新 initramfs 必须与当前内核匹配，并从最小 init 开始验证。
2. RNDIS 成功需要 UDC、gadget、主机枚举、IP、ping 和 SSH 全链路证据。
3. WiFi/modem 依赖固件和额外服务，不能由 rootfs 中存在文件推断可用。
4. `maxcpus=1`、`fw_devlink=off` 等是诊断参数，应在稳定后逐项移除。
5. 长期维护需要整理 DTS、配置、补丁和失败记录。
6. 当前最高优先级仍是稳定基线和网络验证，而不是继续增加功能。
7. PMIC 负责冷启动和供电时序；电源键与 GPIO 按键的角色不能混为一谈，冷启动结论必须来自电池实测。
8. 板端 nginx 提供本地静态站点，Cloudflare Tunnel 负责出站公网接入；命名 Tunnel 仍需 token、域名和 systemd 服务才能完成。
