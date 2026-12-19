# KEARS ZWRT 定制固件与批量刷机包（中兴 ZXHN G7615AV5）

基于 [`fxfall/ZWRT@next`](https://github.com/fxfall/ZWRT) 的自动化云编译仓库，内置 G7615AV5 生产默认配置、默认开启的稳态 Wi-Fi 6、离线 Prism 组件、脱敏分流规则模板及 Windows / macOS / Linux 一键备份刷机脚本。

- **最新成品 Release**：请前往 [Releases](https://github.com/oxkearss/my-zwrt-build/releases) 下载最新构建（新版固件已默认开启稳定 Wi-Fi 6：`KEARS-2.4G` / `KEARS-5G`，默认密码 `12345678`）
- **iPhone 小火箭一键导入配置（零节点纯规则）**：[`rules/kears-shadowrocket.conf`](https://raw.githubusercontent.com/oxkearss/my-zwrt-build/main/rules/kears-shadowrocket.conf)（复制 Raw 链接进小火箭「配置 → 右上角 `+` → 下载 → 使用配置」直接生效）
- **Prism / Mihomo / FlClash 规则模板（零节点）**：[`rules/kears-rules-template.yaml`](https://raw.githubusercontent.com/oxkearss/my-zwrt-build/main/rules/kears-rules-template.yaml)（下载后替换示例节点即可导入）
- **适用定位**：挂在主光猫/主路由下做高性能二级分流路由（2.5G 口 `lan1` 做 WAN），开箱即连已修复丢包问题的自带 Wi-Fi 6。

---

## 一、开箱默认配置

> 公开仓库及固件镜像内**不包含任何个人订阅链接、节点信息或密钥**，刷完按需自行填写。

| 项目 | 默认值 / 说明 |
| --- | --- |
| 主机名 / 备注 | `KEARS` / `KEARS出品` |
| 后台地址 / 账号 | `http://192.168.10.1` · 用户 `root` · 密码空（刻意避开移动/电信/联通主光猫 `192.168.1.1` 及华为 `3.1` / 小米 `31.1` / 中兴零售 `5.1` / 华硕 `50.1` 常见网段；`initramfs.itb` 刷机镜像保持 `192.168.1.1`） |
| 时区 | `Asia/Shanghai` (`CST-8`) |
| WAN 口 | 2.5G 网口（`lan1`）默认作为 DHCP 客户端 WAN，插上级光猫/主路由即通 |
| IPv6 策略 | 默认移除 `wan6`、清空 ULA 前缀，并关闭 LAN IPv6（RA / DHCPv6 / NDP），避免二级路由无公网 IPv6 时出现黑洞卡顿 |
| Wi-Fi 6 无线 | **首次刷机默认开启并预调稳态参数**：热点 `KEARS-2.4G` / `KEARS-5G`，默认密码 `12345678`（国家代码 `CN`、纯 `WPA2-PSK`（`psk2`）、5G `HE80` 信道 36 / 2.4G `HE20` 信道 6、禁用覆盖密度、默认写入 `mt7915e zte_woe_en=0`）。仅首次初始化一次，后续改名改密或保留配置升级均不覆盖，**首次登录请及时修改密码** |
| 预装软件包 | `luci-app-prism`、`tailscale`、`luci-app-zte-sqm`、`luci-app-fwupdate`（更新源已指向本仓库） |
| 出厂离线内置 Prism 三件套 | 最新中兴 BTTL SEC 硬件加速版 **Mihomo ARM64 内核**（`/etc/prism/core/mihomo`）· **MetaCubeXD 面板**（`:9090`，已精简字体）· 精简 **GeoIP (`geoip.metadb`) & GeoSite (`GeoSite.dat`)** |
| Prism 默认参数 | 关闭 Prism IPv6、勾选「抑制 UDP 443 (QUIC) 协议」、开启订阅每日自动更新；订阅 URL 与 Tailscale 密钥全空 |
| 分流规则与小火箭直链 | **小火箭一键导入 `.conf`**：[`kears-shadowrocket.conf`](https://raw.githubusercontent.com/oxkearss/my-zwrt-build/main/rules/kears-shadowrocket.conf)（零节点，走用户首页节点）<br>**Prism / Mihomo / FlClash `.yaml`**：[`kears-rules-template.yaml`](https://raw.githubusercontent.com/oxkearss/my-zwrt-build/main/rules/kears-rules-template.yaml)（626 条脱敏规则，含国内银行/`Apple` 直连、Tailscale 直连、81 域一键开关 `AdBlock` 及 `support-x25519mlkem768: true` 示例） |

---

## 二、硬件机型与免焊接 TTL 核对

| 型号 | 芯片方案 | 兼容性 |
| --- | --- | --- |
| ZTE ZXHN G7615AV5（移动 FTTR Wi-Fi 6） | ZX279133 | ✅ 已实刷验证通过 |
| ZTE ZXHN G7611V2 | 非目标方案 | ❌ 本仓库固件未适配，请勿混刷 |
| ZTE ZXHN E2633 | ZX279128R | ❌ 不兼容 |

**G7615AV5 免焊接 TTL 4 针位置与线序**：
- 打开散热片旁预留的 4 针开孔，无需焊接。
- 黄色 RJ45 网口朝上时，从上到下依次为：`GND`、`RXD`、`TXD`、最底方孔 Pin 1 `VCC`（**不接！**）。
- 串口参数：3.3V USB-TTL（CH340），`115200 8N1 None`（无流控）。

---

## 三、快速刷机与上手指南

### A. 首次从原厂固件刷机（TTL + 一键脚本）
1. 下载最新 Release 的 3 个文件放进同一纯英文目录（如 `E:\zwrt\`）：
   - `zwrt-zte-zx279133-zte_g7615av5-initramfs.itb`
   - `zwrt-zte-zx279133-zte_g7615av5-squashfs-sysupgrade.bin`
   - `flash_g7615av5.bat`（Windows）或 `flash_g7615av5.sh`（macOS / Linux），附 `flash-kit-README.md` 速查手册
2. **先关闭电脑 Wi-Fi**（避免 `initramfs.itb` 的 `192.168.1.1` 与主光猫 `192.168.1.1` 冲突），通过 TTL + TFTP 引导 `initramfs.itb` 进入内存系统（`192.168.1.1`）。
3. **运行一键脚本**：Windows 双击 `flash_g7615av5.bat`，macOS / Linux 终端执行 `chmod +x flash_g7615av5.sh && ./flash_g7615av5.sh`——自动检测 `scp -O` 兼容模式、校验 `mtd7=ubi`、按设备 MAC 备份 `mtd0`–`mtd5` 原厂关键分区、上传并刷入正式版固件，并自动复制 U-Boot `bootcmd` 到剪贴板。

### B. 已刷 ZWRT 的设备升级新版（免拆机免 TTL）
- 直接在路由器后台 **`系统 -> 固件在线更新`** 拉取本仓库最新 Release；
- 或下载 `squashfs-sysupgrade.bin` 到 **`系统 -> 备份与升级`** 上传（大版本切换建议**取消勾选保留配置**）。

### C. 刷完启用 Prism（只需 3 步）
1. 主光猫/主路由网线插到 **2.5G 口（`lan1`）**，有线接入千兆 LAN 口，或直接用手机/电脑连接默认 Wi-Fi **`KEARS-5G` / `KEARS-2.4G`（密码 `12345678`）** 打开 `http://192.168.10.1`（**进后台记得顺手修改默认 Wi-Fi 密码**）。
2. 进入 **`服务 -> Prism -> 配置文件`**，填入自己的 Mihomo/Clash 订阅链接（可参考 [`rules/kears-rules-template.yaml`](rules/kears-rules-template.yaml)）并点击 **「更新订阅」**。
3. 回到 **`服务 -> Prism -> 基本设置`**，勾选 **「启用服务」** 并点 **「保存并应用」**。

---

## 四、实战踩坑与问题排查总汇

以下 9 个问题全部为 G7615AV5 实机从零刷机、云编译、批量脚本到 Prism 调优过程中**真实踩到并逐一验证解决**的坑点：

| # | 问题现象 | 真实根因 | 解决方案 | 新版固件是否已内置 |
| --- | --- | --- | --- | --- |
| 1 | 选型迷茫 / 担心拆机焊线 | 不同中兴光猫芯片不同（如 E2633 为 ZX279128R）；G7615AV5 自带 4 针开孔可免焊 | 先核对芯片型号再刷；黄口朝上接 `GND/RXD/TXD`，方孔 `VCC` 悬空不接 | 文档已固化 |
| 2 | GitHub Actions 编译 `tailscale` 失败 | 工作流旧命令 `find dl -size -1024c -exec rm -f {} \;` 递归误删了 `dl/go-mod-cache` 中的小 `.go`/`go.mod` 文件 | 在 `make download` 前 `rm -rf dl/go-mod-cache`，清理命令加上 `-maxdepth 1 -type f` | ✅ 已修复 |
| 3 | Windows 批量刷机脚本 `scp` 报错（`unknown option -- O` / 路径末尾多引号） | Win10 旧版 OpenSSH 8.x 不支持 `-O` 参数（Win11 9+ 需要）；批处理 `"%BACKUP_DIR%\"` 结尾反斜杠转义了引号 | 自动检测 `scp -O` 支持；移除 `for /f` 内嵌 SSH 的冲突参数；去掉路径尾部反斜杠 | ✅ 已修复（`flash_g7615av5.bat`） |
| 4 | LuCI 在线下载 Mihomo 内核 / MetaCubeXD 面板 / 地理库报超时（`XHR request timed out`） | 路由器本机发起的 `OUTPUT` 下载默认绕过代理，国内直连 GitHub 或 jsdelivr 极易超时；全量 `geosite.dat` 达 4.36 MB 超出浏览器 XHR 等待时间 | 在 GitHub Actions 编译阶段直接预打包离线内核、精简字体后的 MetaCubeXD 面板与精简版 `geoip-lite.metadb`（~400 KB）+ `geosite-lite.dat`（~176 KB，已核实含完整 `CN` 与国内主流域名） | ✅ 已内置 |
| 5 | 挂主光猫下看国内直播/App 发呆转圈 | 上级无公网 IPv6 时，路由器默认仍给局域网下发假 ULA IPv6（`fd36:...`），国内 App 优先连接 IPv6 会卡在 `0 B/s` 黑洞 | 移除 `wan6`、清空 `network.globals.ula_prefix`、关闭 `dhcp.lan` 的 RA/DHCPv6/NDP，并关闭 Prism `ipv6` | ✅ 已内置 |
| 6 | 国内 `.com` 域名（如抖音直播 CDN）未走 NPU 硬件直连 | Prism 源码在本地缺少 `GeoSite.dat` 时，不会把 `geosite:cn` 注入 `fake-ip-filter`；结果 `.com` 域名被分配 Fake-IP（`198.18.x.x`），绕不开 TUN 内核 | 预置 `GeoSite.dat`（精简版即可）并开启「抑制 UDP 443 (QUIC) 协议」，让国内域名正常解析真实 IP 并直走 NPU 硬件加速 | ✅ 已内置 |
| 7 | G7615AV5 挂二级路由开 Wi-Fi 后严重丢包、掉速甚至彻底断网 | ZWRT `#255` / `#297` 已知问题：`mt7915e` 默认开启 `zte_woe_en=1`（WOE 0-CPU 卸载），非主光猫场景下容易造成无线 RX/上行队列假死 | 写入 `/etc/modules.d/mt7915e`（`mt7915e zte_woe_en=0`）与 `/etc/modprobe.d/99-kears-mt7915e.conf` 并在 `99z-kears-defaults` 兜底（保留有线 NPU 与 BTTL SEC 硬件加速） | ✅ 已内置 |
| 8 | Wi-Fi 列表搜得到名字但手机就是连不上 / 偶发断流 | 默认 `mixed WPA2/WPA3 PSK, SAE` 混合加密对部分手机兼容性差；5G `160 MHz` 易跨 DFS 雷达信道；无线与防火墙 `flow_offloading_hw=1` 同时开容易掉线 | 无线加密改纯 **`WPA2-PSK`**、5G 频宽设 **`80 MHz`**、国家代码 **`CN`**、保持「无线信号覆盖密度」禁用、防火墙**不要开** `flow_offloading_hw` | ✅ 已内置（默认开启 `KEARS-2.4G`/`KEARS-5G`，密码 `12345678`） |
| 9 | 订阅正常更新但节点全部超时，日志报 `REALITY authentication failed` | 服务端若升级到较新的 **Xray `26.9.8+` / `26.10.21`**，Reality 握手会强制校验 `X25519MLKEM768` 后量子密钥交换；而 Mihomo 默认关闭该选项（老版本如 `26.7.28` 不强制校验，容易误判为节点或线路问题） | 在客户端订阅 YAML 的 `reality-opts:` 下显式添加 `support-x25519mlkem768: true`（同时兼容新旧 Xray 服务端） | 订阅端配置（模板已附示例） |

---

## 五、额外使用避雷

1. **切勿点击 MetaCubeXD 左下角内核旁的小蓝点更新**：预置的 `v1.19.34-zxsec.5` 是面向中兴 ZX279133 **BTTL SEC 硬件加解密**的定制内核，面板只认官方原版版本号会误报更新；点覆盖会丢失硬件加速或更新失败。
2. **排查网络卡顿时先做单一变量对照**：确认手机**没有同时开着 VPN/小火箭**（避免「手机代理套娃路由器代理」），以及用有线/其他运营商流量做 10 秒对照，避免误判是路由器还是上游宽带凌晨抽风。
3. **长期运行观察项**：在 `状态 -> 概览` 偶尔看一眼运行时间与剩余内存；如多设备并发 4K 代理时 CPU 偏高，可在 `Prism -> 基本设置` 将数据面模式切换至「混合零拷贝模式（TPROXY + TUN）」。

---

## 六、目录结构

```text
.
├── .github/workflows/build-zwrt.yml   # GitHub Actions 云编译 + 预打包 Prism 三件套
├── configs/my.config                  # G7615AV5 目标配置与预装插件
├── files/
│   ├── etc/modprobe.d/99-kears-mt7915e.conf
│   ├── etc/modules.d/mt7915e          # 默认关闭 WOE 无线卸载 (zte_woe_en=0)
│   ├── etc/hotplug.d/ieee80211/95-kears-wifi-init  # 首次刷机默认开启稳态 Wi-Fi 6
│   └── etc/uci-defaults/99z-kears-defaults
├── rules/
│   ├── kears-shadowrocket.conf        # iPhone 小火箭一键导入纯规则配置（零节点）
│   └── kears-rules-template.yaml      # 626 条 Prism/Mihomo 脱敏规则模板（零节点零密钥）
└── flash-kit/
    ├── flash_g7615av5.bat             # Windows 一键备份原厂分区 + 刷机脚本
    ├── flash_g7615av5.sh              # macOS / Linux 一键备份原厂分区 + 刷机脚本
    └── README.md                      # 刷机速查手册
```
