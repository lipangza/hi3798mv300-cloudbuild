# 分区备份（M301H / Hi3798MV300 / 板型 mv3dmw）

来源：海纳思官方短接 USB 刷机包 `mv300-mv3dmw-usb-flash-64.zip`（同一台机器的原厂/可用分区）。
**这里只放"不需要重新编译"的分区**；p6 内核、p9 根分区由本项目自己编译产出，不放进来。

## 分区对照

| 文件 | 分区 | 大小 | 作用 | 是否需编译 |
|---|---|---|---|---|
| `p1_fastboot.bin` | p1 | 1 MB（实用 834 KB） | 一级引导（bootrom 之后），刷错必砖 | ❌ |
| `p2_bootargs.bin` | p2 | 64 KB | 启动参数，含 `bootcmd=mmc read 0 0x1FFFFC0 0x7000 0x14000; bootm` | ❌ |
| `p3_baseparam.img` | p3 | 4 MB（实用 5.8 KB） | 板级参数（MAC/序列号等） | ❌ |
| `p4_pq_param.bin` | p4 | 4 MB（实用 175 KB） | 画质参数 | ❌ |
| `p5_logo.img` | p5 | 4 MB（实用 147 KB） | 开机 LOGO | ❌ |
| `p7_recoverybox64.ext4` | p7 | 64 MB（实用 17.7 MB） | 恢复系统（recovery 用） | ❌ |
| — | p6 | 40 MB | 内核（`hi_kernel.bin`） | ✅ 本仓库编译 |
| — | p8 | 512 MB | backup 分区（`backup-64.gz`） | ✅ 用编译产物替换 |
| — | p9 | ~7 GB | 根文件系统 | ✅ 本仓库编译 |

## 恢复方法

**方式一：USB 短接（救砖用）**
1. 断电，短接主板 C46 与 HDMI 外壳（或 eMMC 旁测试点）
2. 插 USB（靠近网口的那个口），上电
3. 用 HiTool / 海兔工具按上表分区逐个写入

**方式二：系统内写入（系统还能起来时）**
```sh
# 例：恢复 p1
dd if=p1_fastboot.bin of=/dev/mmcblk0p1 bs=1M conv=fsync
# 恢复 p2
dd if=p2_bootargs.bin of=/dev/mmcblk0p2 bs=1M conv=fsync
```
> p1/p2 刷错会直接变砖，务必确认目标分区号（`cat /proc/partitions`）。

## 缺失项（需另行备份）

- **p6 原始内核**：本机尚未备份，刷 p6 之前必须先在盒子上执行：
  ```sh
  dd if=/dev/mmcblk0p6 of=/tmp/p6_kernel_backup.bin bs=1M
  ```
  再取回来（约 40 MB）。