# 第 10 章 USB gadget、RNDIS、charger 与 extcon

## 本章目标

本章讨论 MSM8916 的 USB 设备模式。读者应理解：

1. USB 主机模式与设备模式的区别；
2. ChipIdea 控制器、ULPI PHY、UDC、gadget、configfs 和 RNDIS 的关系；
3. PM8916 LBC/extcon 如何影响 USB probe；
4. 为什么 `probe ... returned 517` 不等于驱动代码错误；
5. 如何验证 RNDIS 是否真的可用，而不是只看 `lsusb`；
6. 当前平台 USB 网络尚未确认的边界。

---

## 10.1 USB 角色

### 10.1.1 主机模式

主机模式（host）下，板子控制总线，可连接 U 盘、键盘、Hub 等。

### 10.1.2 设备模式

设备模式（peripheral/device）下，板子作为 USB 设备连接到主机，例如：

- USB 串口；
- RNDIS 网卡；
- ADB；
- MTP；
- 大容量存储。

本实验的目标是让板子通过 USB 设备模式提供 RNDIS 网络接口，使主机可以通过 SSH 访问板子。

### 10.1.3 双角色

部分平台支持 OTG/role switch，根据电缆和 ID 引脚切换主机/设备角色。角色切换通常涉及：

- USB 控制器；
- PHY；
- PMIC 的 VBUS/ID 检测；
- extcon；
- 设备树；
- userspace 配置。

---

## 10.2 硬件与驱动路径

### 10.2.1 控制器与 PHY

本平台的 USB 路径可抽象为：

```text
ChipIdea USB 控制器
  → ULPI 接口
    → Qualcomm USB HS PHY
      → USB D+/D-
        → 主机
```

Linux 侧：

```text
CONFIG_USB_CHIPIDEA=y
CONFIG_USB_ULPI=y
CONFIG_PHY_QCOM_USB_HS=y
```

缺少任意一项，UDC 都可能不出现。

### 10.2.2 UDC

UDC（USB Device Controller）是 gadget 框架使用的设备控制器抽象。用户空间通过：

```text
/sys/class/udc/
```

查看可用控制器。

如果目录为空，说明：

- 控制器未 probe；
- PHY 未就绪；
- 控制器未注册；
- 角色/供电条件不满足。

### 10.2.3 Gadget 与 configfs

Linux USB gadget 框架：

```text
UDC
  → gadget
    → configuration
      → function（RNDIS、ACM、mass storage 等）
```

configfs 路径：

```text
/sys/kernel/config/usb_gadget/
```

用户空间可以创建 gadget、配置 VID/PID、添加 function、绑定 UDC。

### 10.2.4 RNDIS

RNDIS（Remote NDIS）把 USB 设备模拟成以太网网卡。Linux 侧通常出现：

```text
usb0
```

RNDIS 需要：

- USB gadget 框架；
- RNDIS function；
- 以太网/网络协议栈；
- 主机侧 RNDIS 驱动；
- IP 配置。

RNDIS 不是 WiFi，也不是 modem。它只提供一条 USB 以太网链路。

---

## 10.3 extcon 与 PM8916 LBC

### 10.3.1 extcon 的作用

extcon（External Connector）框架用于报告外部连接器状态：

- USB 插入/拔出；
- 充电器类型；
- 角色切换；
- VBUS 状态。

设备树中常见：

```dts
usb@78d9000 {
    usb-role-switch;
    extcon = <&pm8916_lbc>;
};

ulpi {
    phy {
        extcon = <&pm8916_lbc>;
    };
};
```

### 10.3.2 LBC

PM8916 的 LBC（Linear Battery Charger）可以充当 extcon provider。若 LBC 驱动未就绪：

```text
extcon_find_edev_by_node() → -EPROBE_DEFER
```

USB/PHY probe 返回：

```text
probe of 78d9000.usb returned 517
```

`517` 即 `-EPROBE_DEFER`。

### 10.3.3 模块与内建

历史配置中：

```text
CONFIG_CHARGER_PM8916_LBC=m
```

若使用 minimal initramfs，没有模块加载器，LBC 不会加载，USB/PHY 会一直等待。

当前 Debian 配置中：

```text
CONFIG_CHARGER_PM8916_LBC=y
```

LBC 在内核启动时可用，减少了 defer 风险。

但这不保证 UDC 一定出现。仍可能受：

- DTB 引用；
- role switch；
- VBUS；
- PHY；
- 控制器 probe 顺序；
- 供电状态

影响。

### 10.3.4 处理原则

不要在不分析依赖的情况下删除所有 `extcon`。可选方案：

1. 确认 LBC 驱动已内建/加载；
2. 确认设备树引用正确；
3. 若只做设备模式，评估 `role-switch-default-mode = "peripheral"`；
4. 用串口确认 `probe returned 0`；
5. 确认 `/sys/class/udc` 非空；
6. 再创建 RNDIS gadget。

删除 extcon 可能让 probe 通过，但也可能丢失真实的电缆/角色检测能力。

---

## 10.4 当前 USB 配置

当前内核配置包含：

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
CONFIG_CHARGER_PM8916_LBC=y
```

这些选项说明内核具备 RNDIS 能力，但不等于 RNDIS 已经工作。

当前实际状态（2026-10-28）：

| 项目 | 状态 |
| --- | --- |
| USB 控制器驱动 | 已内建 |
| RNDIS function | 已内建 |
| PM8916 LBC | 已内建 |
| UDC 是否出现 | 已验证，`usb0` 存在 |
| 主机是否枚举 RNDIS | 已验证，主机出现 `enp0s20u2u4` |
| `usb0` 是否有 IP | 已验证，`10.42.0.1/24`；主机 `10.42.0.97/24` |
| 双向 ping | 已验证 |
| SSH over RNDIS | 已验证，密钥登录成功 |
| ADB over TCP | 已验证，`10.42.0.1:5555` |

关键前提是板端真正创建 gadget 并绑定 UDC。rootfs 里与本机相关的
`mobian-usb-gadget.service` / `mobian-setup-usb-network.service` 可能是悬空符号链接，
所以不要把“开机自动建 gadget”当成已知事实；本次是先确认 `usb0` 存在并拿到地址，再做 ADB/SSH。

---

## 10.5 主机侧 USB ID 的误判

本平台 Debian 启动后，主机曾看到：

```text
18d1:d001
```

该 ID 只能说明某个 USB 设备/配置出现。它不能证明：

- 该配置包含 RNDIS；
- 主机已加载 RNDIS 驱动；
- 板端 `usb0` 已 up；
- 主机已获得 IP；
- SSH 可达。

正确的验证链：

```text
板端 /sys/class/udc 非空
  → gadget 已创建
    → UDC 已绑定
      → 主机 dmesg 看到 RNDIS/网络设备
        → 主机 ip 有接口
          → 板端 usb0 有地址
            → 双向 ping
              → SSH 登录
```

缺少任何一步，都不能写“RNDIS 成功”。

---

## 10.6 历史 RNDIS 实验

### 10.6.1 minimal initramfs 阶段

历史实验使用最小 initramfs，在 `/init` 中等待 UDC，然后创建 RNDIS gadget。曾出现：

```text
RNDIS: configured usb0: 192.168.42.2/255.255.255.0 up
```

说明板端用户空间已经完成 RNDIS 配置。

但主机侧仍未枚举：

```text
1d6b:0104
```

因此：

```text
板端配置完成 ≠ 主机枚举成功
```

### 10.6.2 随机卡死

同一阶段还出现：

- 首次启动卡在 `clocksource_done_booting`；
- 同一镜像重启后进入用户空间；
- 另一个镜像在 `psmouse_init` 崩溃；
- 崩溃发生在 `/init` 之前。

这些现象说明：

- 启动链存在随机卡死；
- 不能把单次失败归因于 RNDIS init 代码；
- 也不能把一次成功当作稳定。

### 10.6.3 UDC/VBUS 推断

主机不枚举的最可能方向是：

- UDC 未 pull-up；
- VBUS 未检测；
- role 未切换到 peripheral；
- PHY/控制器未真正启动；
- USB 线/端口问题。

这些是 **推断**，尚未完成决定性实验。

### 10.6.4 当前 Debian 阶段

切换到 Debian rootfs 后，rootfs 中可能有 `mobian-usb-gadget` 或 NetworkManager 的 `usb0` 配置。是否实际创建 gadget，需要板端检查：

```bash
ls /sys/class/udc
ls /sys/kernel/config/usb_gadget
systemctl status | grep -i gadget
ip -br addr
```

不能仅凭 rootfs 中存在配置文件就判定服务已成功。

---

## 10.7 Charger 模式与启动循环

### 10.7.1 原厂行为

原厂 aboot 在没有电池、仅插 USB 时可能进入 charger 模式。charger 程序找不到电池，等待后关机，PMIC 再次上电，形成循环。

主机看到：

```text
USB 枚举 → 断开 → 重新枚举
```

### 10.7.2 解决

使用不带 charger mode 逻辑的 lk2nd/lk1st，让设备直接进入 fastboot 或 Linux。

这不是通过修改 USB gadget 配置解决的。

### 10.7.3 当前意义

当前平台已经使用 lk2nd/lk1st，理论上不再因 charger 模式循环关机。但 PMIC 的 LBC/extcon 仍参与 USB 角色和 VBUS 检测，不能完全忽略。

---

## 10.8 验证流程

### 10.8.1 板端

```bash
# UDC 是否存在
ls -l /sys/class/udc

# gadget 是否存在
ls -l /sys/kernel/config/usb_gadget

# UDC 状态
for u in /sys/class/udc/*; do
    echo "$u: $(cat "$u/state" 2>/dev/null)"
done

# 网络接口
ip -br addr
ip route

# 内核日志
dmesg | grep -i -E 'usb|udc|gadget|rndis|phy|extcon|charger'
```

### 10.8.2 主机端

```bash
lsusb
dmesg | tail -80
ip -br addr
```

应观察：

- 是否出现新的 USB 设备；
- 是否有 RNDIS/CDC 以太网接口；
- 是否加载 `rndis_host`/`cdc_ether`；
- 是否获得 IPv4 地址。

### 10.8.3 双向验证

```bash
# 主机 → 板端
ping <board-ip>

# 板端 → 主机
ping <host-ip>

# SSH
ssh root@<board-ip>
```

只有双向可达，才能认为 RNDIS 网络链路工作。

---

## 10.9 常见故障

| 现象 | 可能原因 | 检查 |
| --- | --- | --- |
| `/sys/class/udc` 为空 | 控制器/PHY 未 probe | `dmesg`、DTB、config |
| `probe ... 517` | extcon/regulator defer | LBC、模块、DTB |
| 主机无新 USB 设备 | UDC 未 pull-up、VBUS、线 | UDC state、供电、线 |
| 主机有设备但无网卡 | gadget 未含 RNDIS | configfs、`lsusb -v` |
| 有网卡但无 IP | DHCP/静态配置 | `ip`、NetworkManager |
| 板端 `usb0` up，主机无 | 枚举/驱动/线 | 主机 `dmesg` |
| 只能单向 ping | 路由/防火墙/IP | `ip route`、`nft` |
| SSH 拒绝 | sshd/密钥/密码/权限 | `systemctl status ssh` |
| 一次成功一次失败 | 启动链随机问题 | 重复实验、控制变量 |

---

## 10.10 当前结论

1. 当前内核配置具备 USB gadget 和 RNDIS 能力。
2. 当前板端已创建 `usb0`，地址 `10.42.0.1/24`；主机侧出现 `enp0s20u2u4`，地址 `10.42.0.97/24`。
3. 双向 ping、ADB-over-TCP（`10.42.0.1:5555`）和 SSH 密钥登录都已实测成功。
4. 主机看到 `18d1:d001` 仍然不能证明 RNDIS 可用；本次的成功证据是地址、ping 和登录，而不是 USB ID。
5. 历史 minimal initramfs 曾配置 `usb0` 但主机未枚举，说明 UDC/VBUS/role/PHY 都可能是变量；本次能工作不代表其他 rootfs 也能自动工作。
6. 只有完成板端 UDC、主机枚举、IP、双向网络和登录验证，才能将 USB 网络标记为成功；本次这五层都通过了。

---

## 本章小结

1. USB 设备模式需要控制器、PHY、UDC、gadget、function 和主机驱动共同工作。
2. `-EPROBE_DEFER` 表示依赖未就绪，不等于驱动代码错误。
3. PM8916 LBC/extcon 会影响 USB probe；内建 LBC 可以减少 defer，但不保证枚举。
4. RNDIS 是 USB 以太网，不是 WiFi/modem；必须验证完整链路。
5. `lsusb` 看到设备只是第一层证据，不能替代 IP、ping 和 SSH 验证。
6. 当前平台已通过地址、双向 ping、ADB 和 SSH 验证 USB 网络可用；但 USB ID 本身仍不是证据。

下一章讨论 systemd、串口 getty 与 SSH，完成从内核到用户登录的最后一段。
