# ZTE ZXHN G7615AV5 批量刷机速查手册（KEARS 定制版）

> **注意**：本流程包**仅限 ZTE ZXHN G7615AV5** 使用，严禁用于 G7611V2、E2633 或其他型号！

---

## 一、准备文件（放在同一个纯英文目录，如 `E:\zwrt\`）

从仓库 [Releases](https://github.com/oxkearss/my-zwrt-build/releases) 下载以下文件放入同一目录：
1. `zwrt-zte-zx279133-zte_g7615av5-initramfs.itb`（内存引导版）
2. `zwrt-zte-zx279133-zte_g7615av5-squashfs-sysupgrade.bin`（正式持久化版）
3. `flash_g7615av5.bat`（Windows 一键备份刷机脚本）或 `flash_g7615av5.sh`（macOS / Linux 一键备份刷机脚本）

---

## 二、硬件与电脑准备

1. **TTL 串口线序**（黑色散热板右侧小窗内 4 个竖排圆孔，将 4 个黄色网口朝上，**从上往下**）：
   - 第 1 孔（圆孔）：`GND` → 接 CH340 `GND`
   - 第 2 孔（圆孔）：`RXD` → 接 CH340 `TXD`
   - 第 3 孔（圆孔）：`TXD` → 接 CH340 `RXD`
   - 第 4 孔（方孔，`VCC`）：**留空！严禁接线！**
   - CH340 跳线帽插在 **`3V3`**；不要折断旁边白色细光纤，插针别碰黑色铁板。
2. **Windows 电脑设置**：
   - **临时断开 Wi-Fi**（内存引导阶段 `initramfs.itb` 固定为 `192.168.1.1`，易与三大运营商主光猫默认 `192.168.1.1` 冲突），关闭 Windows 防火墙。
   - 网线接光猫 **千兆口（LAN2~LAN4）**，有线网卡设为静态 IP **`192.168.1.100`** / 掩码 `255.255.255.0` / 网关 `192.168.1.1`。
   - 打开 MobaXterm：
     - 新建串口连接：`115200 8N1`，流控 `None`。
     - 顶部 **Servers → TFTP server**：目录指向 `E:\zwrt`，点击 ▶ 启动。
3. **macOS / Linux 电脑设置**：
   - 准备 **USB-C 转有线网卡**（扩展坞也可）；新版 macOS 对 CH340 **原生免驱**，插入后在终端执行 `ls /dev/cu.usb*` 即可看到串口设备路径（如 `/dev/cu.usbserial-xxx`）。
   - **临时断开 Wi-Fi** 与系统防火墙（防止拦截 UDP 69 TFTP 端口及 `192.168.1.1` 网段冲突）。
   - 网线接光猫 **千兆口（LAN2~LAN4）**，在 `系统设置 → 网络 → USB 有线网卡` 设为手动 IP **`192.168.1.100`** / 子网掩码 `255.255.255.0`。
   - **串口连接**：终端执行 `screen /dev/cu.usbserial-xxx 115200`（换成实际端口；退出串口按 `Ctrl+A`，松开再按 `K`，然后按 `Y` 确认）。
   - **macOS 内置 TFTP 服务**（把 `initramfs.itb` 放进系统目录后启动）：
     ```bash
     sudo cp zwrt-zte-zx279133-zte_g7615av5-initramfs.itb /private/tftpboot/
     sudo chmod 644 /private/tftpboot/zwrt-zte-zx279133-zte_g7615av5-initramfs.itb
     sudo launchctl load -F /System/Library/LaunchDaemons/tftp.plist
     ```
     *(刷完后执行 `sudo launchctl unload -w /System/Library/LaunchDaemons/tftp.plist` 即可关闭。)*

---

## 三、单台 3 步快刷流程（约 5 分钟一台）

### 第 1 步：U-Boot 引导内存版（不要改环境变量，不要敲 `saveenv`）
光猫通电瞬间在串口窗口狂按回车停在 `=>`，粘贴以下 5 行：

```text
setenv ipaddr 192.168.1.1
setenv serverip 192.168.1.100
setenv initrd_high 0x8f800000
tftpboot 0x88000000 zwrt-zte-zx279133-zte_g7615av5-initramfs.itb
bootm 0x88000000#config-1
```

等待约 30 秒，串口刷完启动日志（能看到 `lan3: Link is Up`）即可。

### 第 2 步：运行一键备份刷机脚本
- **Windows**：双击运行 `flash_g7615av5.bat`
- **macOS / Linux**：在固件所在目录打开终端，执行：
  ```bash
  chmod +x flash_g7615av5.sh && ./flash_g7615av5.sh
  ```

脚本会自动完成以下操作：
1. 清理旧 `192.168.1.1` 指纹并校验设备确认为 `mtd7=ubi`；
2. 按本机 MAC 创建独立目录 `backup\G7615AV5_<MAC>\`，备份并校验 6 个原厂分区（`mtd0`～`mtd5`）；
3. 上传正式固件并格式化 `mtd7`，执行 `sysupgrade -n` 自动重启；
4. 自动把下一阶段的 `setenv bootcmd ...` 复制到你的剪贴板。

### 第 3 步：重启拦截 U-Boot 并固化启动命令
设备自动重启出现 U-Boot 瞬间狂按回车停在 `=>`，右键粘贴剪贴板内容再按顺序敲入：

```text
setenv bootcmd 'mtd read spi-nand0 0x88000000 0x1700000 0x1000000; bootm 0x88000000#config-1'
printenv bootcmd
saveenv
reset
```

---

## 四、刷完后的默认成品状态

- **管理地址**：`http://192.168.10.1`（特意避开三大运营商主光猫默认 `192.168.1.1` 及常见家用主路由网段，插线即通不冲突）
- **用户名 / 密码**：`root` / **空（无密码）**
- **主机名 / 描述**：`KEARS` / `KEARS出品`
- **网口分工**：**2.5G 口（`lan1`）= WAN 口（DHCP 自动获取）**，其余千兆口为 LAN
- **Wi-Fi 6**：**默认开启并已预调稳定参数**——热点名 **`KEARS-2.4G`** / **`KEARS-5G`**，默认密码 **`12345678`**（已固化 `zte_woe_en=0`、国家代码 `CN`、纯 `WPA2-PSK`、5G `80 MHz` / 2.4G `20 MHz`，仅首次刷机初始化一次，**请进后台顺手修改密码**；保留配置升级时不会覆盖已有 Wi-Fi 设置）
- **内置工具**：`Prism`（智能分流，订阅与规则留空，可参考仓库 `rules/kears-rules-template.yaml`）、`Tailscale`（未登录）、`ZTE SQM`、`fwupdate`（指向 `oxkearss/my-zwrt-build`）
