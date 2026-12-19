# ZTE ZXHN G7615AV5 标准刷机 SOP（KEARS 定制版）

> **注意**：本流程包**仅限 ZTE ZXHN G7615AV5** 使用，严禁用于 G7611V2、E2633 或其他型号！

---

## 一、开工前准备（核对清单与目录）

- **硬件清单**：中兴 **G7615AV5** 光猫 + 电源 + 网线 1 根 + 3.3V **CH340 USB-TTL**（跳线帽插 `3.3V` 和 `VCC`）+ 3 根母对公杜邦线（**macOS / Linux 另备 USB-C 转有线网卡**）。
- **下载 3 个核心文件**（从 [最新 Release](https://github.com/oxkearss/my-zwrt-build/releases/latest) 获取）：
  1. `zwrt-zte-zx279133-zte_g7615av5-initramfs.itb`（内存引导版）
  2. `zwrt-zte-zx279133-zte_g7615av5-squashfs-sysupgrade.bin`（正式持久化版）
  3. `flash_g7615av5.bat`（Windows 一键脚本）或 `flash_g7615av5.sh`（macOS / Linux 一键脚本）
- **目录要求**：把以上 3 个文件放进**纯英文根目录文件夹**（例如 Windows `E:\zwrt\`，macOS `~/zwrt/`）——文件夹名、上级目录和磁盘路径都不能含中文或空格，不要放桌面。
- **TTL 串口线序**（黑色散热板右侧小窗内 4 个竖排孔，4 个黄色网口朝上，**从上往下**）：
  - 第 1 孔（圆孔）：`GND` → 接 CH340 `GND`
  - 第 2 孔（圆孔）：`RXD` → 接 CH340 `TXD`
  - 第 3 孔（圆孔）：`TXD` → 接 CH340 `RXD`
  - 第 4 孔（方孔，`VCC`）：**留空！严禁接线！**
  - 不要折断旁边白色细光纤，插针别碰黑色铁板。

---

## 二、阶段 1｜配好电脑环境（此时光猫保持断电）

### 通用准备（Win / Mac 都要做）
1. **关闭电脑 Wi-Fi**，并**临时关闭系统防火墙**（内存版固定为 `192.168.1.1`，易与三大运营商主光猫 `192.168.1.1` 冲突；防火墙易拦 TFTP 的 UDP 69 端口）。
2. 网线直连电脑和光猫的 **千兆口（LAN2~LAN4 任意一个，刷机阶段先别插 2.5G 口）**，把电脑有线网卡 IPv4 设为静态 IP：**`192.168.1.100`** / 子网掩码 `255.255.255.0` / 网关 `192.168.1.1`。

### Windows 端（用 MobaXterm）
1. 插入 CH340 USB-TTL，打开 **设备管理器 → 端口 (COM 和 LPT)**，记下 `USB-SERIAL CH340 (COMx)` 端口号。
2. 下载免费版 **MobaXterm Home Edition (Portable edition)** 绿色便携版，解压到纯英文目录（如 `E:\MobaXterm_Portable_v26.7`）双击运行。
3. 新建 **Serial** 会话：选中 `COMx`、波特率 **`115200`**、流控 **`None`**。
4. 开启内置 TFTP：顶部 **Servers → TFTP server**，根目录选 `E:\zwrt`（选完路径后**先点 `▶` 启动服务，再点 `OK` 关闭窗口**）。

### macOS / Linux 端（系统自带工具，无需 MobaXterm）
1. 新版 macOS 对 CH340 原生免驱，插入后终端执行 `ls /dev/cu.usb*` 记下串口名（如 `/dev/cu.usbserial-xxx`）。
2. 终端执行 `screen /dev/cu.usbserial-xxx 115200` 进入串口监听（退出快捷键：`Ctrl+A` → 松开按 `K` → 按 `Y`）。
3. 再新开一个终端窗口，启动 macOS 内置 TFTP 服务：
   ```bash
   sudo cp ~/zwrt/zwrt-zte-zx279133-zte_g7615av5-initramfs.itb /private/tftpboot/
   sudo chmod 644 /private/tftpboot/zwrt-zte-zx279133-zte_g7615av5-initramfs.itb
   sudo launchctl load -F /System/Library/LaunchDaemons/tftp.plist
   ```

---

## 三、阶段 2｜接 TTL 进 U-Boot，引导内存版（`initramfs`）

1. 确认光猫**断电**，接好 `GND / RXD / TXD` 3 根线（**最底方孔 VCC 绝对不接**）。
2. 给光猫插电，**通电瞬间在串口窗口狂按回车**，直到画面停在 `=>` 提示符。
3. 依次粘贴下面 **5 行命令**并回车（**本阶段严禁敲 `saveenv`！**）：
   ```text
   setenv ipaddr 192.168.1.1
   setenv serverip 192.168.1.100
   setenv initrd_high 0x8f800000
   tftpboot 0x88000000 zwrt-zte-zx279133-zte_g7615av5-initramfs.itb
   bootm 0x88000000#config-1
   ```

- **✅ 本阶段成功标志**：串口快速刷出满屏绿色 `####` 进度条并显示 `done`（`Bytes transferred`），约 30 秒后看到 `lan3: Link is Up`（或轻敲回车出现 `root@ZWRT:/#`）即成功进入内存版（`192.168.1.1`）。

---

## 四、阶段 3｜运行一键脚本（自动备份原厂 + 刷入正式固件）

**保持光猫通电、网线与串口窗口不动**，切回 `zwrt` 目录执行对应系统的脚本：
- **Windows**：双击运行 `flash_g7615av5.bat`
- **macOS / Linux**：终端进入该目录执行：
  ```bash
  chmod +x flash_g7615av5.sh && ./flash_g7615av5.sh
  ```

脚本会自动完成 5 步：
1. 清理旧 `192.168.1.1` SSH 指纹；
2. 校验 `mtd7=ubi` 防误刷；
3. 按设备 MAC 创建 `backup/G7615AV5_<MAC>/`，备份并校验 6 个原厂分区（`mtd0`–`mtd5`，均须 ≥1MB）；
4. 上传正式固件并格式化 `mtd7`，执行 `sysupgrade -n` 自动重启；
5. 自动把下一阶段的 `bootcmd` 复制到剪贴板。

- **✅ 本阶段成功标志**：目录下生成 `backup/G7615AV5_<MAC>/` 且里面有 6 个 `.bin` 原厂备份文件，脚本窗口提示「固件刷写已触发，请立刻切回串口窗口」。

---

## 五、阶段 4｜二次拦进 U-Boot，固化启动命令并拔掉串口线

1. **立刻切回串口窗口**（`MobaXterm` 或 `screen`），在路由器自动重启出现启动日志瞬间**再次狂按回车**，停在 `=>` 提示符。
2. 直接粘贴剪贴板里的启动命令，然后逐行敲完下面 **4 行命令**：
   ```text
   setenv bootcmd 'mtd read spi-nand0 0x88000000 0x1700000 0x1000000; bootm 0x88000000#config-1'
   printenv bootcmd
   saveenv
   reset
   ```

- **✅ 本阶段成功标志**：`printenv bootcmd` 回显与上面完全一致、`saveenv` 提示保存成功、`reset` 后路由器正常重启。**此时可以安全拔掉 CH340 TTL 串口线了！**

---

## 六、阶段 5｜还原电脑网络、换口插线、登后台开分流

1. **还原电脑设置（关键，别漏！）**：把电脑有线网卡 IPv4 改回 **自动获取 IP（DHCP）**，重新开启系统防火墙与 Wi-Fi（macOS 如启动了 `tftpd`，终端执行 `sudo launchctl unload -w /System/Library/LaunchDaemons/tftp.plist` 关闭）。
2. **调整网线接法**：主光猫或主路由过来的上级网线插到 **2.5G 口（`lan1`）**；电脑有线插千兆口（`LAN2~LAN4`），或直接用手机/电脑连默认 Wi-Fi。
3. **登录后台启用 Prism**：打开 `http://192.168.10.1` → **`服务 -> Prism -> 配置文件`** 填入订阅点更新 → 回到 **`基本设置`** 勾选启用服务并保存。

---

## 七、默认成品状态一览

- **管理地址**：`http://192.168.10.1`（特意避开三大运营商主光猫默认 `192.168.1.1` 及常见家用主路由网段，插线即通不冲突）
- **用户名 / 密码**：`root` / **空（无密码）**
- **主机名 / 描述**：`KEARS` / `KEARS出品`
- **网口分工**：**2.5G 口（`lan1`）= WAN 口（DHCP 自动获取）**，其余千兆口为 LAN
- **Wi-Fi 6**：**默认开启并已预调稳定参数**——热点名 **`KEARS-2.4G`** / **`KEARS-5G`**，默认密码 **`12345678`**（已固化 `zte_woe_en=0`、国家代码 `CN`、纯 `WPA2-PSK`、5G `80 MHz` / 2.4G `20 MHz`，仅首次刷机初始化一次，**请进后台第一时间修改密码**；保留配置升级不会覆盖已有 Wi-Fi 设置）
- **内置工具**：`Prism`（智能分流，订阅与规则留空，可参考仓库 `rules/kears-rules-template.yaml`）、`Tailscale`（未登录）、`ZTE SQM`、`fwupdate`（指向 `oxkearss/my-zwrt-build`）
