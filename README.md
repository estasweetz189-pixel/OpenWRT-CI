# OpenWRT-CI · S20P 专用分支

Fork 自 [VIKINGYFY/OpenWRT-CI](https://github.com/VIKINGYFY/OpenWRT-CI)，只服务一个目标：
**Super Gateway S20P（无 WIFI）**。其他机型的配置与自动编译流程已移除。

## 构建目标

| 项目 | 值 |
|---|---|
| 机型 | `supergateway_s20p`（mediatek / filogic） |
| 配置文件 | `Config/S20P-WIFI-NO.txt`（只选这一个设备） |
| 产物文件名 | 含 `mediatek-filogic-supergateway_s20p` 与 `WIFI-NO` |
| 无线 | 已剔除 mt76 / mt7915 / mt7916 / mt7986 全部驱动，固件无 WIFI |
| 默认主题 | [Maofan](https://github.com/huladabang/luci-theme-maofan)（luci-theme-maofan），已设为默认 |
| 默认地址 | `http://192.168.5.1`，LAN 口 DHCP 开启，网线直连即可进后台 |
| 默认主机名 | `S20P`，默认语言中文 |

## 与上游默认构建的差异

1. **只编一个机型**：上游 `MEDIATEK-WIFI-NO` 会同时编 `s20l / s20m / s20p / ex5700-telenor`，这里只保留 `s20p`。
2. **无 WIFI**：沿用上游 `WIFI-NO` 的驱动剔除参数，产物带 `WIFI-NO` 标识。
3. **默认主题换成 Maofan**：构建时克隆 `huladabang/luci-theme-maofan`，编译进固件，并通过 uci-defaults 把 `luci.main.mediaurlbase` 设为 `/luci-static/maofan`。
4. **精简插件**：去掉 NAS（samba4）、管控（AxonHub / Gecoos AC / WOL Ultra）、NATMap、UPnP；服务菜单只保留 HomeProxy。
5. **默认网络**：LAN 地址 `192.168.5.1/24`，dnsmasq DHCP 默认开启。

## 如何编译

仓库 → Actions → 左侧选 **S20P-WIFI-NO** → `Run workflow`。

- 什么都不用填，直接运行即可
- 构建完成后会自动发布到 **Releases**，产物名形如
  `mediatek-filogic-supergateway_s20p-squashfs-sysupgrade-*-WIFI-NO-*.bin`

## 刷机

1. 电脑网线接 S20P 的 LAN 口，浏览器打开 `http://192.168.5.1`
2. 首次登录用户名 `root`，默认无密码
3. 在 LuCI「系统 → 备份/升级」中刷入，**不要保留旧配置**

## 目录说明

- `Config/S20P-WIFI-NO.txt`：机型与内核配置
- `Config/GENERAL.txt`：插件增删与通用参数
- `Scripts/Packages.sh`：第三方软件包克隆（含 Maofan 主题）
- `Scripts/Settings.sh`：默认主题 / 主机名 / IP 等改动
- `Scripts/Handles.sh`：其他定制处理
- `.github/workflows/S20P-WIFI-NO.yml`：唯一入口
- `.github/workflows/WRT-CORE.yml`：公用编译核心（发布说明已改写）

## 说明

- 仅保留 `S20P-WIFI-NO` 与 `WRT-CORE` 两个工作流，上游的每日自动清理、其他平台矩阵编译都已删除
- 代码与脚本版权归上游作者；Maofan 主题版权归其作者（Apache-2.0）
