# hi-op 在线云编译（M301H / Hi3798MV300）

基于 `xzchsia/hi-openwrt-hi3798`（fork 自 `teasiu/hi-op`，OpenWrt 19.07.10 / armvirt）修改而成，产物就是盒子上现在跑的那套 `openwrt-armvirt-64-root.ext4.gz`。

## 目录结构

```
hi-op-cloudbuild/
├─ .github/workflows/build.yml     # 编译工作流（已适配 ubuntu-22.04）
├─ config/wifi-packages.conf       # 追加的无线组件清单
└─ README.md
```

## 怎么用

1. 先把 `xzchsia/hi-openwrt-hi3798` Fork 到自己的 GitHub 账号（整棵 OpenWrt 源码树，几百 MB）。
2. 把本目录的 `build.yml` 覆盖到 fork 仓库的 `.github/workflows/build.yml`，把 `wifi-packages.conf` 放到仓库根目录的 `config/` 下（`config/` 目录若已有同名设备配置文件，另起名字也行，工作流里同步改路径）。
3. 仓库 → Actions → `hi-op-cloudbuild` → Run workflow：
   - `arch` 选 `64`
   - `extra_packages` 留空（默认已带无线组件）
4. 约 1～2 小时，绿色对号后在 Releases 下载 `openwrt-armvirt-64-root.ext4.gz`。

## 相对原版改了什么

| 原版 | 现版 | 原因 |
|---|---|---|
| `runs-on: ubuntu-20.04` | `ubuntu-22.04` | GitHub 已下线 20.04 runner，不改必失败 |
| 依赖含 `lib32gcc1`、`python2.7` | 改 `lib32gcc-s1`，去掉 py2 | 22.04 里这两个包不存在 |
| `::set-output` | `$GITHUB_OUTPUT` / `action-gh-release@v2` | 旧语法已废弃 |
| 固定编 64+32 两遍 | 可选 64 / 32 / both | 省一半时间 |
| 无插件入口 | 读 `config/wifi-packages.conf` + 运行时手填 | 便于调整 |

## 刷入（与当前系统同一套流程）

1. 把 `openwrt-armvirt-64-root.ext4.gz` 上传到盒子，重命名为 `backup-64.gz`
2. `mount /dev/mmcblk0p8 /mnt/p8` → `cp backup-64.gz /mnt/p8/` → `sync` → `umount /mnt/p8`
3. 执行 `recoverbackup`，盒子自动重启，约 3～6 分钟回来

> 注意：p8 里已有的 `backup-64.gz` 会被覆盖，操作前先备份。当前 p8 里的 `backup-641.gz` 是旧 Ubuntu 海纳思的恢复镜像，别一起删。

## 关于「添加 WiFi 驱动」必须说清楚的

**这套流程编出来的 kmod 在这台盒子上加载不了，这是物理层面的限制，不是配置问题。**

原因链：

1. 工作流编的是 `armvirt/64` 目标，自带内核（19.07 是 4.14/4.19 那一路）。
2. 但刷机时**只取 rootfs**，内核仍然来自盒子 p6 分区的海思 `hi_kernel.bin`（`4.4.35_ecoo_83082668`）。
3. 于是 rootfs 里 `/lib/modules/<19.07内核版本>/` 与运行内核完全对不上，`insmod` 一律 `Invalid module format` —— 盒子上现在 `/lib/modules` 干脆是空的，就是这个原因。

所以：

- 板载 SDIO 无线（8822BS / MT7668）：19.07 源码树里**根本没有这两个驱动**，都是厂商 out-of-tree 代码，编不进去。
- 想在盒子上真的出 `wlan0`，只有两条路：
  1. **换掉内核**：把 hi-op 的完整内核 + rootfs 一起做成 `hi_kernel.bin` 塞进 p6（海思私有封装 + fastboot 启动链，社区里有人跑通主线 6.18，但没有现成封装流程，风险高、易变砖，`mv300-mv3dmw-usb-flash-64.zip` 可救）。
  2. **外挂 USB 无线网卡**：仍受第 2 条限制，除非能找到与该 4.4.35 内核 ABI 匹配的 `.ko`，否则同样加载不了。

结论：`wifi-packages.conf` 里列的驱动是「编得出来、在这台机器上用不了」的状态，留着是为了以后换内核或换设备时直接可用。当前盒子要上网，还是走网线最稳。