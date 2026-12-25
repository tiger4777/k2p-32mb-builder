# 斐讯 K2P（MT7621AT + 硬改 512MB DDR3 + 32MB SPI NOR）· ImmortalWrt 25.12 云编译



- **硬件**：MT7621AT + 硬改 512MB DDR3 + 32MB SPI NOR（A2 版）
- **源码**：`immortalwrt/immortalwrt` @ `openwrt-25.12`（ramips MT7621）
- **补丁**：firmware 分区从 `0xa0000` 扩到整片 32MiB（`0xa0000 0x1f60000`），`IMAGE_SIZE` 15744k → 32128k；顺带补 `broken-flash-reset` 防软重启挂死
- **内存**：不用改（MT7621 内核自动探测，512MB 会识别为两段）

## 用法

Actions → `Build Phicomm K2P 32M` → **Run workflow**，默认 `source_ref=openwrt-25.12` 直接跑。
产物 `*phicomm_k2p*squashfs-sysupgrade.bin`（≤ 32899072 字节硬校验），走 Release + artifact。

## 编入插件

luci + 中文、WireGuard、DDNS-GO、MSD Lite（组播转单播）、UPnP、Vlmcsd（KMS）、ttyd、Argon 主题，以及 htop/nano/tcpdump/curl/zram/BBR 等常用工具。

## 刷机

`phicomm_k2p-squashfs-sysupgrade.bin` 直接 sysupgrade 刷入（32MB 硬改机）；首次建议先备份原厂分区。

## 进入系统

网卡改回自动获取 IP
访问 http://192.168.1.1（ImmortalWrt 默认地址）
用户名 root，密码为空 → 进去第一件事就是设置密码
以后升级：LuCI → 系统 → 备份/刷写固件 → 上传新的 -mtkuboot-squashfs-sysupgrade.bin （不勾「保留配置」可以彻底重置），或在 SSH 里 sysupgrade -n /tmp/新固件.bin。

## 说明

本仓库由 `Cyrusjy/ax6000-builder` 拆分而来，workflow 完全自包含（克隆源码 + 内联 Python 补丁 + 内联 .config），不依赖其他仓库。
