# 附录 E eUICC 与 eSIM

本附录解释 eUICC、eSIM、profile 和 Linux 侧识别流程。重点是区分三个层次：

1. **硬件层**：设备里有没有 eUICC；
2. **通信层**：modem 能不能通过 APDU 访问 eUICC；
3. **业务层**：运营商有没有给这个 EID 下发可用 profile。

这三层任意一层缺失，表现都可能是“eSIM 用不了”，但排查方向完全不同。

---

## E.1 术语

### eUICC

**嵌入式 UICC**（embedded UICC），是焊接在设备上的安全芯片，也可能是 modem 内部集成的一部分。

它和传统 SIM 卡一样通过 ISO/IEC 7816 APDU 接口通信，但外形不是可插拔塑料卡。eUICC 内部保存：

- eUICC 身份标识 EID；
- profile 容器；
- 运营商安全域；
- 证书和密钥；
- profile 管理逻辑。

eUICC 不是普通存储器，不能当作 U 盘或 ext4 分区读写。

### eSIM

“eSIM”在日常语境中有两种含义：

1. **eSIM 硬件**：常被用来指 eUICC；
2. **eSIM 体系**：基于 eUICC 的远程配置系统，包括 profile 下载、安装、启用和删除。

严格说，**eUICC 是芯片/安全单元，eSIM 更像是一套远程 SIM 配置方式**。  
本教程后面说到“eSIM”时，通常指“eUICC + profile + 运营商配置”的整体。

### eSIM profile

运营商的一份订阅配置，包含 IMSI、认证参数、运营商应用和网络配置等。

profile 不是普通文本文件，不能直接复制到另一张卡；它和 eUICC 的 EID、证书体系绑定。一个 eUICC 可以保存多个 profile，但通常同一时间只启用一个。

### EID

**eUICC Identifier**，eUICC 的唯一标识，通常为 32 位数字。

EID 不是 ICCID，也不是 IMEI。运营商下发 profile 时通常需要 EID。

### ICCID

SIM 卡/profile 的集成电路卡标识，通常为 19～20 位数字。

ICCID 标识的是一份 SIM 订阅，不是设备本身。一个 eUICC 安装不同 profile 后，ICCID 会变化。

### IMEI

移动设备的国际标识，通常为 15 位数字，标识 modem/设备。

运营商可能同时校验 IMEI 和 EID。不要修改 IMEI 或 `modemst1/2` 分区；这些分区还包含射频校准。

### LPA

**Local Profile Assistant**，本地 profile 助手。

LPA 负责和 eUICC、SM-DP+ 交互，完成 profile 下载、启用、禁用和删除。LPA 可能在 modem 固件里，也可能由 Linux 用户态程序实现。

Linux 上常见的用户态工具是 `lpac`，但它能不能工作取决于：

- modem 是否暴露 APDU 通道；
- 使用 QMI、MBIM、AT 还是 PC/SC；
- eUICC 是否被正确选中和供电；
- 运营商是否允许该 EID。

### SM-DP+

**Subscription Manager Data Preparation Plus**，负责生成、保护和下发 profile 的服务器。

运营商或 eSIM 供应商通常通过二维码/激活码给出：

```text
LPA:1$<SM-DP+ 地址>$<matching ID>
```

这只是激活信息，不是可以直接复制的 profile 本体。

### SM-DS

**Subscription Manager Discovery Service**，用于发现待下载的 profile。部分运营商使用 SM-DP+ 直接激活，不一定需要 SM-DS。

### MNO / MVNO

移动网络运营商/虚拟运营商。它们决定是否给某个 EID/IMEI 开通套餐，以及支持哪些网络频段。

### eIM

**eSIM IoT Manager**，面向 IoT eSIM 的管理实体，常见于 GSMA SGP.32 体系。消费级设备更常见的是 SGP.22。

---

## E.2 常见混淆

| 说法 | 实际含义 |
| --- | --- |
| “eSIM 就是一张虚拟卡” | eUICC 是实体安全芯片，profile 才是订阅数据 |
| “有 eUICC 就有网” | 还需要 modem、profile、运营商注册 |
| “EID 就是手机号/ICCID” | EID 标识 eUICC，ICCID 标识 profile，IMEI 标识设备 |
| “profile 装上就能用” | 还要启用 profile、选对 SIM 通道、注册网络 |
| “把手机 eSIM 复制到板子” | profile 通常与 EID 绑定，不能随意迁移 |
| “Linux 里应该有个 /dev/eSIM” | eUICC 通常挂在 modem 的 SIM 接口后面，不是独立块设备 |

---

## E.3 系统结构

```text
运营商 / MNO / MVNO
        │
        │ 生成并授权 profile
        ▼
     SM-DP+  ──────  SM-DS（可选发现）
        │
        │ RSP / HTTPS
        ▼
       LPA
        │
        │ APDU
        ▼
      eUICC
        │
        │ SIM 电气接口
        ▼
      modem（MSS）
        │
        │ QMI UIM / MBIM / AT
        ▼
   Linux 用户态
   ModemManager / lpac
```

关键点：

- Linux 通常不直接访问 eUICC，而是通过 modem 转发 APDU；
- eUICC 是否可见，首先取决于 modem 是否启动；
- profile 是否可下载，取决于运营商和 EID；
- profile 是否可上网，还取决于频段、APN、注册和资费状态。

---

## E.4 Linux 侧访问路径

常见组件：

| 组件 | 作用 |
| --- | --- |
| `ModemManager` | 管理 modem、SIM、网络注册 |
| `libqmi` / `qmicli` | 通过 QMI 访问 modem，包括 UIM/SIM 服务 |
| `libmbim` / `mbimcli` | 通过 MBIM 访问 modem |
| `qrtr` / `qrtr-ns` | Qualcomm QRTR/QMI 服务发现 |
| `rmtfs` | 与 modem 共享分区/文件服务 |
| `lpac` | 用户态 LPA，管理 eUICC profile |
| `pcscd` | 外部 PC/SC 读卡器时使用 |

eUICC 不是 `/dev/mmcblk*` 或 `/dev/ttyUSB*` 这样的普通设备。  
如果 modem 没有启动，`lpac` 也无法凭空找到 eUICC。

在 modem 正常后，常见观察入口包括：

```bash
mmcli -L
mmcli -m any
qmicli -d /dev/cdc-wdm0 --uim-get-card-status
lpac info
lpac profile list
```

具体命令和参数取决于 modem 驱动、`lpac` 编译选项和固件能力，不应把某一条命令当成所有平台通用。

---

## E.5 MF601SL 当前状态

这台机器的设备树里有 SIM/eSIM 选择控制：

```text
sim_ctrl_default
  sim-en
  sim-sel
  esim-sel
```

GPIO 中也能看到：

```text
SIM_EN
SIM_SEL
ESIM_SEL
ESIM2_SEL
```

这些只能证明**板子有 SIM/eSIM mux 控制线**，不能证明：

- eUICC 一定已焊接；
- eUICC 里一定有 profile；
- modem 固件一定支持 eSIM；
- 运营商一定允许这个 EID 入网。

当前 Linux 侧的实际状态是：

| 层 | 状态 |
| --- | --- |
| WCNSS/WiFi remoteproc | `remoteproc0` 正在运行，固件为 `wcnss.mdt` |
| MSS/modem remoteproc | 没有运行 |
| `CONFIG_QCOM_Q6V5_MSS` | 未启用 |
| `CONFIG_QCOM_BAM_DMA` / `CONFIG_QCOM_BAM_DMUX` | 未启用 |
| `CONFIG_WWAN` | 未启用 |
| `CONFIG_QCOM_RMTFS_MEM` | 未启用 |
| modem 固件 | `/lib/firmware` 只有 `mba.mbn`，缺 `modem.mdt`/`modem.b*` |
| `rmtfs` / `qrtr-ns` | 被 mask |
| `mmcli -L` | `No modems were found` |

因此，现在的问题不是“`lpac` 不会读 eSIM”，而是 **MSS modem 还没有进入 Linux 的管理范围**。

---

## E.6 识别顺序

### 1. 先让 MSS modem 启动

需要内核支持 MSS remoteproc，并提供匹配的 modem 固件。成功后应能看到类似：

```text
remoteproc@4080000
state = running
firmware = qcom/.../modem.mdt
```

同时 `dmesg` 应出现 modem remoteproc 启动、firmware 加载和 QMI/QRTR 相关日志。

### 2. 启动 rmtfs 和 qrtr-ns

`rmtfs` 和 `qrtr-ns` 是 modem 用户态链路的一部分。它们被 mask 时，即使 modem 固件启动，也可能无法完成 QMI 服务发现。

### 3. 让 ModemManager 看到 modem

```bash
mmcli -L
mmcli -m any
```

如果这里仍然是 `No modems were found`，不要继续折腾 `lpac`，先回到 modem/kernel/firmware 层。

### 4. 选择 SIM 或 eSIM 通道

检查设备树的 `sim-en`、`sim-sel`、`esim-sel` 和实际 GPIO 状态。

注意：GPIO 高低电平的语义由板级设计决定，不能只凭名字判断“当前一定选中了 eSIM”。应以原理图、DTS 和 modem 的 UIM 状态为准。

### 5. 检查 eUICC 是否可见

modem 正常后，通过 QMI UIM 或 `lpac` 查看卡状态：

- 是否检测到 UICC；
- 是否返回 EID；
- 是否有 profile；
- profile 是 enabled 还是 disabled。

### 6. 再处理运营商 profile

如果 eUICC 可见但没有 profile，需要运营商/供应商提供激活码，并把 profile 下载到该 EID。  
如果 eUICC 可见且 profile 已存在，但无法上网，则继续检查：

- profile 是否启用；
- APN；
- 频段；
- 网络注册；
- 资费/套餐状态。

---

## E.7 现象对照

| 现象 | 优先检查 |
| --- | --- |
| `mmcli -L` 为空 | 内核 MSS、modem 固件、`rmtfs`/`qrtr` |
| 有 modem，但看不到 SIM | SIM/eSIM mux、供电、GPIO、UIM 服务 |
| 能看到 UICC，但没有 EID | 当前选中的可能是物理 SIM，或 eUICC 未响应 |
| 有 EID，但没有 profile | 需要运营商激活码/套餐 |
| 有 profile，但不能上网 | profile 未启用、APN、频段、注册或资费 |
| 换到另一台设备不能用 | profile 与 EID/设备绑定，不能随意迁移 |

---

## E.8 安全与边界

- eUICC 的证书和密钥由安全单元保护，不应尝试提取或克隆；
- profile 与 EID 绑定，不能把别人的 eSIM 复制到自己的设备；
- 修改 `modemst1`/`modemst2` 可能破坏 IMEI 和射频校准；
- 合法使用应通过运营商/供应商的正式激活流程；
- 教程和仓库中不要写入真实 EID、ICCID、激活码、WiFi 密码或 Tunnel token。

---

## E.9 与主教程的关系

- modem 总体状态见 [14.4 Modem 与 rmtfs](./14-Advanced-Topics.md)；
- MF601SL 的 4G 现状见同一章的 14.4.4；
- 术语简表见 [附录 B](./Appendix-B-Glossary.md)。
