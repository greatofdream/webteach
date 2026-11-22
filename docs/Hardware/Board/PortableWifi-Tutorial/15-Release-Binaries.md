# 第 15 章 发布镜像、二进制清单与生成步骤

本章对应“烧写篇”视频中实际使用的镜像和产物，回答三个问题：

1. 视频里到底需要哪些二进制文件？
2. 每个文件刷到哪个分区，什么时候才需要它？
3. 这些文件从哪里来、怎么生成、当前本机路径是什么？

[镜像文件云盘](https://pan.baidu.com/s/5qHejf-BngvjVb7GibaehvA)

---

## 15.1 先分清三种包

| 包 | 文件 | 适用场景 |
| --- | --- | --- |
| 最小升级包 | `boot.img` + `rootfs.img` | 对方已经刷好 `lk2nd/lk1st`，分区不变，只升级系统 |
| 首次刷机包 | `lk1st` + `boot.img` + `rootfs.img` + `gpt_both0.bin` | 原厂状态、重新分区、第一次安装 |
| 带模块的首次刷机包 | 首次刷机包 + `modules.tar.xz` | 内核模块没有编进内核，或 rootfs 里没有对应模块 |
| 救砖包 | 首次刷机包 + EDL loader/rawprogram + 备份 | fastboot 进不去，只能走 EDL |

所以“3 个文件”指的是：

```text
lk1st / lk2nd 引导器   → aboot 分区（Linux p11）
boot.img               → boot 分区（Linux p12）
rootfs.img             → rootfs 分区（Linux p14）
```

但如果是第一次刷机，通常还要加 GPT；如果 rootfs 里没有 6.18 模块，还要加模块包。不要把这三种包混成一个“万能包”。

---

## 15.2 视频所需二进制清单

### 15.2.1 刷机核心文件

| 文件 | 目标 | 何时必须 | 大小 |
| --- | --- | --- | --- |
| `emmc_appsboot-test-signed.mbn` | `aboot` / p11 | 首次刷机、换引导器 | 259,444 B |
| `boot_6.18.60.img` | `boot` / p12 | 每次更新内核 | 3,405,824 B |
| `rootfs.img` | `rootfs` / p14 | 重装 Debian、换 rootfs | 842,057,592 B |
| `modules-6.18.60-dirty.tar.xz` | `/usr/lib/modules` | rootfs 中没有 6.18 模块时 | 413,904 B |
| `gpt_both0.bin` | `partition` | 首次刷机、换 eMMC/重新分区 | 34,304 B |

说明：

- `emmc_appsboot-test-signed.mbn` 是 **lk1st 引导器**，不是原厂 `aboot.bin`；
- `boot_6.18.60.img` 是 Android boot 镜像，`unpack_bootimg` 可见 kernel + 20 字节空 ramdisk；
- `rootfs.img` 是社区 Debian 12.1 的 **Android sparse 镜像**，`fastboot` 可以直接写；
- `gpt_both0.bin` 是 4GB eMMC 的 14 分区表，**不要直接用于 16G eMCP**；
- 模块包内部路径是 `lib/modules/6.18.60-dirty/`，解压目标是 `/usr`，不是 `/`。

### 15.2.2 构建产物与复现材料

这些文件不直接刷入，但建议和 Release 一起提供，方便别人复现和校验：

| 文件 | 用途 | 大小 |
| --- | --- | --- |
| `Image.gz-6.18.60` | 压缩内核 | 3,348,719 B |
| `msm8916-thwc-mf601sl-6.18.60.dtb` | 板级设备树 | 51,332 B |
| `kernel_with_dtb-6.18.60.img` | 内核 + DTB | 3,400,051 B |
| `config-6.18.60` | 内核配置 | 86,233 B |
| `System.map-6.18.60` | 符号表，调试用 | 1,945,521 B |
| `ramdisk_empty.cpio.gz` | 空 ramdisk 占位 | 20 B |

### 15.2.3 当前 SHA-256

```text
b59146b418f635a66f14b7905ec495fe35450d42217fde5d9e3c6be04511976e  emmc_appsboot-test-signed.mbn
218add74e78cd92359817df21b3e0fc74e3437a9a591ad4e3312bc41f5071f15  boot_6.18.60.img
9d8ba302f5a717b5e7423987930c984a0c776e9382b7a035c7526a8d35c2f505  rootfs.img
577b5671d64d5d28fad69710bf830cc01360887961ff81254d46d1096c32107f  modules-6.18.60-dirty.tar.xz
fd046fb9171493e46e15fa3b8fdfdaa8ec6233b19b7e5151e5e166bcf425cc0f  gpt_both0.bin
dce4ff134bb61a28dcf9034a7a8c469217fa24b95acfae41780086686304afd7  Image.gz-6.18.60
ae351e41e77ff3b93a3bd12c9b7a2bb9289fdc60392225b4ce111e0b9ba27500  msm8916-thwc-mf601sl-6.18.60.dtb
0a88c6fd0598268f6b9524804dc736c690cfb19565a329cec38af1a4d45f8264  kernel_with_dtb-6.18.60.img
8e464e26d20fe16040bd1e8c345b5b74f4ee31203ea91097ab140f3a8943777f  config-6.18.60
89b3a51d8ca430ba738d01eef038cc516bd4d37a9673cf1e456106282760dc42  System.map-6.18.60
59869db34853933b239f1e2219cf7d431da006aa919635478511fabbfc8849d2  ramdisk_empty.cpio.gz
```

发布前重新执行：

```bash
sha256sum \
  emmc_appsboot-test-signed.mbn \
  boot_6.18.60.img \
  rootfs.img \
  modules-6.18.60-dirty.tar.xz \
  gpt_both0.bin
```

---

## 15.3 生成步骤

### 15.3.1 生成 lk1st（刷 aboot / p11）

依赖：

```bash
# 以发行版实际包名为准
arm-none-eabi-gcc
python3
python3-cryptography
git
```

获取源码：

```bash
git clone https://github.com/msm8916-mainline/lk2nd.git
cd lk2nd
```

修改 `platform/msm8916/include/platform/iomap.h`，把强制地址改到 64 位内核不会覆盖 DTB 的位置：

```c
#define ABOOT_FORCE_RAMDISK_ADDR (DDR_START + 0x3800000)
#define ABOOT_FORCE_TAGS_ADDR    (DDR_START + 0x3000000)
```

构建 lk1st，并固定 512MB MTP 的 LK 设备树：

```bash
make TOOLCHAIN_PREFIX=arm-none-eabi- \
  LK2ND_BUNDLE_DTB="msm8916-512mb-mtp.dtb" \
  LK2ND_COMPATIBLE="zhihe,various" \
  lk1st-msm8916
```

> MF601 走 `msm8916-512mb-mtp.dts` 里的通用 `zhihe-various` 节点。  
> 如果你的板子被识别成具体变体，按 DTS 注释替换 `LK2ND_COMPATIBLE`。

用 `qtestsign` 生成可刷写的测试签名镜像：

```bash
python3 ../qtestsign/qtestsign.py -v3 aboot \
  build-lk1st-msm8916/emmc_appsboot.mbn
```

产物：

```text
build-lk1st-msm8916/emmc_appsboot.mbn
build-lk1st-msm8916/emmc_appsboot-test-signed.mbn
```

校验：

```bash
file build-lk1st-msm8916/emmc_appsboot-test-signed.mbn
sha256sum build-lk1st-msm8916/emmc_appsboot-test-signed.mbn
```

刷写前必须先备份原厂 `aboot`。`p11` 写坏可能连 fastboot 都进不去：

```bash
# fastboot 可用时
fastboot flash aboot build-lk1st-msm8916/emmc_appsboot-test-signed.mbn

# 或走 EDL
edl w aboot build-lk1st-msm8916/emmc_appsboot-test-signed.mbn
```

> 当前本机 `build-lk1st-msm8916/build.log` 显示当时构建没有 bundle DTB；  
> 重新构建时建议按上面的命令补上 `LK2ND_BUNDLE_DTB`，否则显示、按键和自动 DTB 选择能力会缺失。

### 15.3.2 生成 boot.img（刷 boot / p12）

准备源码和配置：

```bash
SRC=~/msm8916/linux-6.18.60
BOARD=~/Website/webteach/video/mf601sl/board
BUILD=~/mf601sl/build-6.18
OUT=~/mf601sl/out
CROSS=aarch64-linux-gnu-
```

复制板级文件：

```bash
cp "$BOARD"/msm8916-thwc-*.dts* \
  "$SRC/arch/arm64/boot/dts/qcom/"
cp "$BOARD/mf601sl_defconfig" \
  "$SRC/arch/arm64/configs/"
```

确认 DTB 已注册：

```bash
grep -n 'msm8916-thwc-mf601sl' \
  "$SRC/arch/arm64/boot/dts/qcom/Makefile"
```

构建：

```bash
make -C "$SRC" O="$BUILD" ARCH=arm64 CROSS_COMPILE="$CROSS" \
  mf601sl_defconfig
make -C "$SRC" O="$BUILD" ARCH=arm64 CROSS_COMPILE="$CROSS" \
  -j"$(nproc)" Image.gz dtbs modules
```

产物：

```text
$BUILD/arch/arm64/boot/Image.gz
$BUILD/arch/arm64/boot/dts/qcom/msm8916-thwc-mf601sl.dtb
```

追加 DTB 并打包：

```bash
mkdir -p "$OUT"
cat "$BUILD/arch/arm64/boot/Image.gz" \
    "$BUILD/arch/arm64/boot/dts/qcom/msm8916-thwc-mf601sl.dtb" \
    > "$OUT/kernel_with_dtb.img"

printf '' | gzip -n > "$OUT/ramdisk_empty.cpio.gz"

mkbootimg --header_version 0 \
  --kernel "$OUT/kernel_with_dtb.img" \
  --ramdisk "$OUT/ramdisk_empty.cpio.gz" \
  --pagesize 0x800 \
  --base 0x0 \
  --kernel_offset 0x80080000 \
  --ramdisk_offset 0x85800000 \
  --second_offset 0x0 \
  --tags_offset 0x85000000 \
  --cmdline 'earlycon=msm_serial_dm,0x78b0000 root=/dev/mmcblk0p14 rootfstype=ext4 console=ttyMSM0,115200 no_framebuffer=true rw rootwait ignore_loglevel keep_bootcon loglevel=8 maxcpus=4 fw_devlink=off' \
  --output "$OUT/boot_6.18.60.img"
```

校验：

```bash
unpack_bootimg --boot_img "$OUT/boot_6.18.60.img"
sha256sum "$OUT/boot_6.18.60.img"
```

必须看到：

```text
ramdisk size: 20
page size: 2048
command line args: ... root=/dev/mmcblk0p14 ...
```

说明：

- `ramdisk size: 20` 是空 ramdisk，不是错误；
- 启动时出现 `Initramfs unpacking failed` 是空占位导致的正常警告；
- `boot_6.18.60.img` 是已验证的发布镜像，内容和校验和见上表；发布时只使用这个文件名。

### 15.3.3 生成模块包

安装到临时目录：

```bash
make -C "$SRC" O="$BUILD" ARCH=arm64 CROSS_COMPILE="$CROSS" \
  INSTALL_MOD_PATH="$OUT/modules" modules_install
```

打包：

```bash
tar -C "$OUT/modules" -cJf \
  "$OUT/modules-6.18.60-dirty.tar.xz" \
  lib/modules/6.18.60-dirty
```

板端安装：

```bash
mkdir -p /usr/lib/modules
tar -C /usr -xJf /tmp/modules-6.18.60-dirty.tar.xz
depmod -a 6.18.60-dirty
```

注意：

- 模块目录必须等于板端 `uname -r`；
- 当前内核是 `6.18.60-dirty`，所以目录是 `6.18.60-dirty`；
- 不要把模块直接解到 `/`，否则可能破坏 `/lib` 符号链接；
- WiFi 需要 `qcom_wcnss_pil` 先加载，再加载 `wcn36xx`。

### 15.3.4 rootfs.img

视频使用的是社区 Debian 12.1 包中的 `rootfs.img`。文件名保持为 `rootfs.img`，不要改成 `debian12.img` 之类的名字，便于和视频、脚本对应。

校验：

```bash
file rootfs.img
sha256sum rootfs.img
simg2img rootfs.img rootfs.ext4
dumpe2fs -h rootfs.ext4 | grep UUID
```

期望：

```text
Android sparse image, version: 1.0, Total of 256000 4096-byte output blocks in 3353 input chunks.
9d8ba302f5a717b5e7423987930c984a0c776e9382b7a035c7526a8d35c2f505  rootfs.img
Filesystem UUID: 239798af-b82a-4547-b4d4-448ab8335552
```

刷写：

```bash
fastboot getvar partition-size:rootfs
fastboot getvar partition-type:rootfs
fastboot flash rootfs rootfs.img
fastboot reboot
```

如果当前 lk1st 不提供 `rootfs` 分区名，改用 EDL：

```bash
# EDL 工具若不支持 sparse，先展开
simg2img rootfs.img rootfs.ext4
edl w rootfs rootfs.ext4
edl reset --resetmode=reset
```

首次启动后扩容：

```bash
df -h /
resize2fs /dev/mmcblk0p14
df -h /
```

关键事实：

- 这个 rootfs 自带的是 `6.4.0-rc4-jsbsbxjxh66-compile+` 模块；
- 它自带 WCNSS 固件（`/lib/firmware/wcnss.*`、`mba.mbn`）；
- 它**不带** 6.18.60 模块，所以配 6.18 内核时必须另外安装模块包；
- 如果要发布“单文件 rootfs”，需要把 6.18 模块和 overlay 装进 rootfs 后重新生成镜像；否则建议发布 `rootfs.img` + `modules.tar.xz` 两个文件。

> 这个 rootfs 来自社区作者 `jsbsbxjxh66` 的 Debian 12 包。  
> 公开发布前请确认原作者许可，或改为提供来源链接/哈希，让用户自行下载。  
> 镜像中还包含 WCNSS 等厂商固件，不能默认认为可以无条件再分发。

### 15.3.5 gpt_both0.bin

这个文件不是自己生成的，而是来自 DragonBoard 410c / OpenStick 的 14 分区布局。发布时使用固定文件名 `gpt_both0.bin`。

校验：

```bash
stat -c '%s' gpt_both0.bin
sha256sum gpt_both0.bin
```

期望：

```text
34304
fd046fb9171493e46e15fa3b8fdfdaa8ec6233b19b7e5151e5e166bcf425cc0f
```

刷写：

```bash
fastboot flash partition gpt_both0.bin
fastboot getvar partition-size:boot
```

说明：

- `partition` 是 fastboot 的特殊目标，不是普通分区；
- 这会把主 GPT 和备份 GPT 一起写入；
- 这个表对应 4GB eMMC、14 分区、rootfs 约 3405MiB；
- 换 16G eMCP 或改分区大小时，不要直接套用这个表；
- 刷 GPT 前必须先用 EDL 备份原厂 GPT。

---

## 15.4 发布资产清单

按下面顺序上传，先核心、后构建材料、最后校验和。这里的文件名就是发布名；本机实际路径由维护者单独保存，不写进文档。

```text
# 1. 首次刷机三件套
emmc_appsboot-test-signed.mbn
boot_6.18.60.img
rootfs.img

# 2. 模块和分区表
modules-6.18.60-dirty.tar.xz
gpt_both0.bin

# 3. 复现材料
Image.gz-6.18.60
msm8916-thwc-mf601sl-6.18.60.dtb
kernel_with_dtb-6.18.60.img
config-6.18.60
System.map-6.18.60
ramdisk_empty.cpio.gz

# 4. 校验和
SHA256SUMS
```

`boot_6.18.60.img` 是最终发布名；不要再上传其他同内容的旧文件名，避免混淆。

`rootfs.img` 约 842MB，`boot` 只有 3.4MB。不要把 842MB 文件提交到 Git；GitHub/GitCode 的普通仓库不适合存这种大文件，放 Release 或网盘。

---

## 15.5 许可证与来源

| 产物 | 许可证/来源 | 发布时要做什么 |
| --- | --- | --- |
| `Image.gz`、`boot.img`、`modules.tar.xz` | Linux 内核，GPLv2 | 提供对应源码 commit、补丁、`.config` 和构建脚本 |
| `emmc_appsboot-test-signed.mbn` | lk2nd，MIT/BSD-3-Clause；qtestsign 为 GPLv2 | 附 lk2nd LICENSE、源码版本；qtestsign 给源码链接 |
| `rootfs.img` | Debian 包各自许可证 + 社区作者打包 | 确认 `jsbsbxjxh66` 的再分发许可，保留版权/包清单 |
| `gpt_both0.bin` | DragonBoard 410c / OpenStick 底包 | 注明来源和 SHA-256，不要声称是自己生成 |
| WCNSS/modem 固件 | 厂商专有 | 不单独再分发；随社区 rootfs 分发前先确认许可 |

内核二进制即使只放 Release，也属于分发，仍然需要提供对应源码。不要在 Release 里只放一个带 `dirty` 的二进制而没有补丁说明。

---

## 15.6 不要上传的文件

以下文件继续留在本机或私有备份中，不进入公开仓库：

```text
backup/boot_p12_before_6.18.img
backup/
backup/modem.bin
backup/modem_image/
backup/firmware_stock/
backup/modemst1.bin
backup/modemst2.bin
backup/fsg.bin
backup/fsc.bin
backup/sec.bin
backup/DDR.bin
backup/aboot.bin
backup/boot.bin
backup/gpt_stock/
backup/getprop.txt
```

`getprop.txt` 里能看到 IMEI、MAC、序列号和 WiFi 密码；串口日志也可能包含设备序列号。公开前必须脱敏。

---

## 15.7 发布前检查表

| 检查项 | 命令/证据 |
| --- | --- |
| boot.img 是 Android boot 镜像 | `file boot_6.18.60.img` |
| kernel/ramdisk/cmdline 正确 | `unpack_bootimg --boot_img boot.img` |
| ramdisk 是空占位 | `ramdisk size: 20` |
| rootfs 是 sparse 镜像 | `file rootfs.img` |
| rootfs UUID 正确 | `dumpe2fs -h rootfs.ext4`，看 `Filesystem UUID` |
| 模块版本匹配 | 目录名等于 `uname -r` |
| GPT 大小和哈希正确 | `34304`、`fd046fb9...` |
| lk1st 已签名 | `file emmc_appsboot-test-signed.mbn` |
| 所有文件有 SHA-256 | `sha256sum ... > SHA256SUMS` |
| 没有隐私/专有文件 | 不上传 `backup/`、`getprop.txt`、串口原始日志 |

---

## 本章小结

1. 视频最小刷机集是 `lk1st + boot.img + rootfs.img`；首次刷机再加 GPT，模块缺失时再加 `modules.tar.xz`。
2. `boot.img` 只含 kernel、DTB、cmdline 和空 ramdisk，不含 aboot，也不含 rootfs。
3. `rootfs.img` 是社区 Debian 12.1 的 sparse 镜像，自带 6.4 模块和 WCNSS 固件，但不带 6.18 模块。
4. `gpt_both0.bin` 是 4GB eMMC 的 14 分区表，换 16G eMCP 时不能直接复用。
5. 大文件放 Release；Git 只放脚本、清单、校验和与构建说明。
6. 内核二进制按 GPLv2 提供对应源码/补丁/config；lk1st 按 MIT/BSD 附 LICENSE；社区 rootfs 先确认再分发许可。
