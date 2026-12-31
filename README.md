# ZWRT U-Boot 五机型云端编译（D847N / F7615MV30 / G7615 / D849N-CM / D849N-CU）

基于上游 [fxfall/zwrt-uboot](https://github.com/fxfall/zwrt-uboot)（**U-Boot 2026.10**，GPL-2.0+）的 **第二阶段链式引导程序** 云端编译仓库，源码完全跟随上游 `main`；额外注入移动版 SK-D849N（CM）的 DTS 适配，并在云编译阶段动态打入两个补丁：`patches/g7615-wifi-3v3-gpio54.patch`（G7615 V1 移动版 CM 冷启动 Wi-Fi 3.3V 供电，来自 PR #22，尚未合入上游主线）与 `patches/f7615mv30-factory-bootweb.patch`（F7615MV30 原厂 `F7615MV30 BootWeb` uImage 识别为只读保留区，放行安装器 guard1 并断言逐字节不变）。产出五机型的 `.uimg` 与零依赖静态单文件安装器。

> 本仓库只放「移动版 D849N-CM DTS + 云编译补丁 + GitHub Actions 工作流」，运行时拉取上游 `zwrt-uboot` 并自动生成对应机型配置、应用补丁后编译，保证始终跟随上游修复；上游变更导致补丁失效时工作流会直接失败提醒同步。

---

## 一、产物与机型

从 [Releases](https://github.com/nianqing126/zwrt-uboot-build/releases) 下载（同一 Release 内含 `.uimg`、`.sym` 与安装器）：

| 机型 | 安装器（静态 ARM64 ELF，内嵌 `.uimg`） | 说明 |
| :--- | :--- | :--- |
| Skyworth SK-D847N | `zwrt-uboot-install-sk_d847n` | 正式版，作者已内置现成配置，**待真机首测** |
| ZTE F7615MV30 | `zwrt-uboot-install-f7615mv30` | 正式版 + BootWeb 保留区补丁，原厂未改 U-Boot 可直接 `--check` / `--flash`，原厂 `F7615MV30 BootWeb` 恢复镜像原样保留；内存版已真机验证正常 |
| ZTE G7615 V1 移动版（CM） | `zwrt-uboot-install-g7615` | 上游主线 `g7615` 配置（compatible `zte,g7615`）+ 云编译 GPIO54 补丁，冷启动 Wi-Fi 正常；分区 12M kernel + 229M UBI |
| Skyworth SK-D849N 移动版（CM） | `zwrt-uboot-install-d849n` | **正式版**：与已验证探针版同一套注入 DTS，compatible `skyworth,sk-d849n`（与大分区仓 849n-cm 固件一致）；另提供 `zwrt-uboot-install-d849n_probe` 只读探针版 |
| Skyworth SK-D849N 联通版（CU） | `zwrt-uboot-install-d849n_cu` | 正式版，上游原生 `d849n_cu`（`skyworth,sk-d849n-cu`），分区与 `sk-d849n-cu-zwrt-next` 固件仓一致；另提供 `zwrt-uboot-install-d849n_cu_probe` 只读探针版 |

> 联通版 `849n-cu` 的 ZWRT **固件**仍走独立的 `sk-d849n-cu-zwrt-next` 仓库；本仓只负责其链式引导 U-Boot。

---

## 二、工作原理与兼容性

这是**第二阶段链式引导**，不是替换原厂 U-Boot：

- 原厂 Stage-1 / Stage-2 引导代码、原厂 Env、MAC / SN、光模块与 Wi-Fi 校准分区**全部不动**；
- 二段 U-Boot 写入 `mtd0` 尾部全 `0xFF` 空闲区（双槽 Slot A/B，严格禁止擦写原厂区），并把启动命令改为 `bootcmd=run ub_boot;<原bootcmd>`，安装时自动把原厂 `bootcmd` 备份到 Env 变量 `ub_orig_bootcmd`；
- 内置 HTTP + DHCP + DNS + Telnet 恢复界面，支持双槽失效自动回退原厂系统。

因此**兼容两种不同的系统刷机方式**：

| 现有刷机方式 | 机型 | 兼容性 |
| :--- | :--- | :--- |
| 保留原厂固件的无损双系统（`kgapyfwy08/sk-d847n-immortalwrt`） | SK-D847N-CM / SK-D849N-CM | 链式引导只动 `mtd0` 尾部与 `bootcmd`，不碰 `kernel` / `ubi`，原厂与 ZWRT 双系统均照常启动 |
| 替换原厂系统的单系统 | F7615MV30 | 同样只挂接在启动链前端，不影响现有 kernel/UBI 布局 |

---

## 三、如何进入 U-Boot / 恢复模式

先分清**三个「U-Boot 入口」**，各自的进入方式不同：

| 入口 | 何时存在 | 用途 | 进入方式 |
| :--- | :--- | :--- | :--- |
| **原厂 U-Boot** | 装二段 U-Boot **之前** / 救砖时 | 纯内存试跑 `.uimg`、紧急还原 Env | **TTL 串口打断**（见 3.1） |
| **ZWRT U-Boot WebUI 恢复模式** | 装好二段 U-Boot 后 | 刷 `sysupgrade` / `kernel` / `ubi`、改恢复 IP | 5 种免拆机方式（见 3.2） |
| **ZWRT U-Boot CLI** | 装好二段 U-Boot 后 | `httpd` / `zwrtboot` / `zwrtled` / `reset` 等命令 | 恢复模式内 `telnet` 或 TTL `Ctrl-C`（见 3.2 / 3.3） |

### 3.1 进入「原厂 U-Boot」（TTL 串口打断）

尚未安装二段 U-Boot、或需要救砖时，只能靠串口打断原厂启动倒计时：

- 用 **3.3V USB-TTL**（**严禁 5V**），只接 **`GND` / `TX` / `RX`** 三线，**不要接 `VCC` 供电脚**；
- 串口参数：**`115200` 波特率、`8N1`、无硬件/软件流控**；
- 通电瞬间在串口工具里**狂按 Enter / 空格**打断原厂倒计时，出现原厂 U-Boot 提示符即成功。随后可按下节做纯内存试跑，或按「救砖」章节还原 Env。

### 3.2 进入「ZWRT U-Boot WebUI 恢复模式」（5 种方式，免拆机）

装好二段 U-Boot 后，开机时会先有 **5 秒 LOS 红灯规律闪烁窗口（`250ms` 周期）**；若 5 秒内不触发，则自动链式引导 ZWRT / 原厂系统。窗口内支持以下 **5 种触发方式**：

1. **机身按键（最常用）**：5 秒内轻按面板恢复键（`Reset` / `WPS` / `WLAN` 等，视机型而定，仅 15ms 防抖），看到 **LOS 灯转为 `80ms` 快速急闪**即松手，立刻进 WebUI；通电前按住按键同样有效，急闪松手即可。
2. **网络远程拦截（免起身按键）**：5 秒窗口内 LAN 网线在线时，U-Boot 自动监听 **UDP `:37541`** 拦截包，发包即可触发。
3. **零磨损 Warm-Cookie 热重启**：Linux 下向 `/chosen/zwrt,warm-cookie` 对应的保留物理地址写入 `"SYZH"` 标记后 `reboot`，下次重启**零 Flash 写入**直进 WebUI（`ZX279133`：`0x8f9fff80`；`ZX279132`：`0x9fffff80`）。
4. **TTL 串口打断**：5 秒窗口内串口按 **Enter / 空格**（或任意可见字符）直接进 WebUI Failsafe；按 **`Ctrl-C`** 则退回 U-Boot CLI。
5. **只读探针版（`*_probe`）**：`100%` 锁死 Flash 写操作，且**开机无条件自动进 WebUI**，专用于新机型上电摸底（本仓 `zwrt-uboot-install-d849n_probe`、`d849n_cu_probe` 即为此类）。

### 3.3 进入恢复模式后的连接与常用命令

- **内置服务**：HTTP `:80` + DHCP `:67` + DNS `:53` + Telnet `:23`。电脑网线直连任意 LAN 口（含 2.5G LAN1 与千兆 LAN2~4），自动获取地址后浏览器打开 **`http://192.168.1.1`** 或 **`http://failsafe.lan`**；未拿到 DHCP 时把电脑网卡设同网段静态 IP（如 `192.168.1.2/24`）。
- **进 U-Boot CLI**：`telnet 192.168.1.1`（免拆机），或 TTL 串口在 5 秒窗口按 `Ctrl-C`。常用命令：
  ```text
  httpd            # 手动启动 WebUI + DHCP + Telnet + DNS 恢复服务
  zwrtboot auto    # 执行标准 5 秒窗口 + 自动引导 ZWRT 内核
  zwrtled          # 测试面板 LED / 移位寄存器指示灯
  reset            # 软重启
  ```
- **永久改恢复 IP**：重新运行安装器加 `--ip 192.168.<0..254>.1`（幂等更新，不动原厂 Env）。

---

## 四、推荐上机流程（先探针、后正式）

四机型均属「推演适配、待真机首测」，**务必按风险从低到高推进**：

1. **纯内存试跑（0 写 Flash）**：按 3.1 用 TTL 打断原厂 U-Boot，用 `.uimg` 起一次二段 U-Boot（`.uimg` 可从安装器 `--export-uimg` 抽出，电脑设静态 IP `192.168.1.100` 并架 TFTP）：
   ```text
   setenv ipaddr 192.168.1.1; setenv serverip 192.168.1.100
   # 注意：.uimg 入口为 0x81000000，必须下载到 0x89200000 避免内存自覆盖！
   tftpboot 0x89200000 u-boot-zwrt-<board>.uimg
   bootm start 0x89200000; bootm loados; dcache flush; icache flush
   # 新版原厂 U-Boot (V3.0.6+) 任选其一：bootm go httpd / bootm go wps / bootm go
   bootm go httpd
   # 旧版 V2.0.x 若不支持 bootm go：go 81000000 httpd
   ```
   确认 SPI-NAND 识别、网口 / WebUI、内核引导正常；断点电即恢复，不写 Flash。
2. **`--check` 只读体检（0 写入）**：把对应安装器传到设备 `/tmp`，检查分区布局、Stage-1/2 边界、Slot A/B 空闲区与原厂 Env CRC32 是否全部 `PASS`：
   ```bash
   chmod +x /tmp/zwrt-uboot-install-<board>
   /tmp/zwrt-uboot-install-<board> --check
   ```
3. **`--flash` 持久化安装**：体检全绿后再写入，保留备份：
   ```bash
   /tmp/zwrt-uboot-install-<board> --flash --backup /tmp/orig.bin
   ```
   首次可加 `--ip 192.168.40.1` 自定义恢复 WebUI IP（范围 `192.168.<0..254>.1`）；加 `--reboot` 仅在 100% 读回校验通过后重启。

安装器按 `/proc/device-tree/compatible` 做防误刷校验，不建议交叉混刷机型。

### 常用参数

| 动作 | 命令 | 说明 |
| :--- | :--- | :--- |
| 只读体检 | `--check` | 默认动作，不写 Flash |
| 安装 / 幂等升级 | `--flash` | 自动跳过未变化块，减少 NAND 磨损 |
| 自定义恢复 IP | `--flash --ip 192.168.40.1` | 修改内嵌 `.uimg` 的 `ZWRTIP0` 并重算 CRC32 |
| 卸载还原原厂 | `--uninstall` | 还原 `ub_orig_bootcmd`，擦回 Slot A/B，保留原厂 Env |
| 从备份回滚 | `--rollback /tmp/orig.bin` | 核验 Stage-1/2 一致后仅恢复 Slot A/B 与 Env |

---

## 五、免拆机 Telnet 下刷入教程

上游 README **没有单独命名「Telnet 刷入」的章节**（它用 `scp`/SSH 演示），但整条链路完全支持 Telnet。先分清两个「Telnet」，别混淆：

| 场景 | Telnet 到哪 | 能做什么 | 能否装 U-Boot 本体 |
| :--- | :--- | :--- | :--- |
| **A. 当前 Linux 系统的 Telnet** | 原厂固件 / 已刷 ZWRT 的 Linux shell（`:23`） | 上传并运行安装器 `--check` / `--flash` | ✅ **可以，免拆机免 TTL** |
| **B. U-Boot 恢复模式的 Telnet** | 二段 U-Boot `httpd` 恢复模式（`:23`） | 进交互式 U-Boot CLI 刷 `kernel`/`ubi` 固件、改 `zwrtip`、维护 | ❌ 这是 U-Boot CLI，不能跑安装器 ELF |

### 场景 A：Telnet 进现有系统，直接刷入 U-Boot（推荐，免拆机）

**前提**：当前系统已开启 Telnet（原厂固件通常需先用开 Telnet 工具/超密开启；已刷 ZWRT 则默认开 dropbear SSH，也可自行 `telnetd`）。网线与电脑同网段，电脑开 TFTP 或 HTTP 服务存放对应机型的 `zwrt-uboot-install-<board>`。

1. **Telnet 登录设备**（拿 root shell）：
   ```text
   telnet 192.168.1.1
   ```
2. **把安装器传到 `/tmp`**（按设备自带的客户端二选一）：
   ```sh
   # 设备有 busybox tftp 客户端：
   cd /tmp && tftp -g -r zwrt-uboot-install-sk_d847n -l zwrt-uboot-install-sk_d847n 192.168.1.100
   # 或设备有 wget（电脑开 HTTP 服务）：
   cd /tmp && wget http://192.168.1.100/zwrt-uboot-install-sk_d847n
   chmod +x /tmp/zwrt-uboot-install-sk_d847n
   ```
3. **只读体检**（0 写入，确认布局/坏块/Env 全 PASS）：
   ```sh
   /tmp/zwrt-uboot-install-sk_d847n --check
   ```
4. **写入**：
   ```sh
   # 原厂系统下 boot 分区通常可写，直接执行：
   /tmp/zwrt-uboot-install-sk_d847n --flash --backup /tmp/orig.bin
   # 若报 mtd 只读（ZWRT/OpenWrt 的 DTS 对 u-boot/boot 设了 read-only），先解锁：
   insmod mtd-rw i_want_a_brick=1
   /tmp/zwrt-uboot-install-sk_d847n --flash --backup /tmp/orig.bin
   rmmod mtd-rw
   ```
5. **把备份传回电脑留底**（`tftp -p -l /tmp/orig.bin 192.168.1.100` 或 `scp`），重启即链式进入二段 U-Boot。
   - 首次可加 `--ip 192.168.40.1` 自定义恢复 WebUI IP。

> 四机型仍是「推演适配、待真机首测」，能接 TTL 时仍建议先按上一节做纯内存试跑；若 Telnet 刷入后卡死，见下一节救砖。

### 场景 B：装好二段 U-Boot 后，恢复模式 Telnet 刷固件

按 3.2 任一方式进入 `httpd` 恢复模式，然后：

```text
telnet 192.168.1.1        # 或 http://failsafe.lan 对应的恢复 IP
```

- 这是**交互式 U-Boot CLI**：可 `zwrtip 192.168.40.1` 改恢复 IP、`httpd` 重启恢复服务、`reset` 重启；
- **刷固件更推荐 WebUI**：浏览器打开 `http://192.168.1.1`（或 `http://failsafe.lan`），直接上传 ZWRT `sysupgrade` / `kernel` / `ubi` 镜像，受写栅栏保护，严禁覆写原厂只读分区；
- 未获取 DHCP 时，把电脑网卡设同网段静态 IP（如 `192.168.1.2/24`）。

---

## 六、救砖（原厂一阶段 U-Boot 无损还原）

安装器**从不修改原厂 Stage-1 / Stage-2**，且已将原厂 `bootcmd` 备份在 `ub_orig_bootcmd`。若刷入后无法进入 WebUI 或卡死，接 TTL 进原厂一阶段 U-Boot：

```text
printenv ub_orig_bootcmd
setenv bootcmd 'run ub_orig_bootcmd'
saveenv
reset
```

绕过二段直启进入系统后，再执行 `--uninstall` 或 `--rollback /tmp/zwrt-boot-backup-*.bin` 彻底还原；详细步骤见上游 README 的「刷入后无法进入 Web 时的 TTL 原厂 Env 紧急还原教程」。

---

## 七、触发编译

在 `Actions → 编译 ZWRT U-Boot（D847N / F7615MV30 / D849N-CM / D849N-CU）→ Run workflow` 手动触发：

- `boards`：默认 `sk_d847n f7615mv30 g7615 d849n d849n_probe d849n_cu d849n_cu_probe`（`d849n` 为 849 移动版正式版，`_probe` 为只读探针版；只编译 849 移动版正式版可填 `d849n`）
- `uboot_ref`：上游分支/标签，默认 `main`
- `note`：可选的 Release 备注

本地复现需交叉编译器 `aarch64-linux-gnu-*` 与 `dtc`，详见上游 `fxfall/zwrt-uboot` 的构建说明。

---

## 致谢

- [fxfall/zwrt-uboot](https://github.com/fxfall/zwrt-uboot) — U-Boot 2026.10 链式引导、单文件安装器、L2 透传 PPU 微码与恢复 WebUI
- [U-Boot](https://www.denx.de/wiki/U-Boot) / [OpenWrt](https://openwrt.org/)
