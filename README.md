# ZTE F7005MV3（ZX279133）NTFS3 + ksmbd NAS 固件与配置

基于 ZWRT `r0-a73ee05`（Linux 7.3.10，aarch64）同源编译的**免刷机 NTFS3 内核模块 + ksmbd SMB 共享**方案，用于把 USB 3.0 上的 NTFS 硬盘（免格式化、免拷数据）直接挂成家庭 NAS。

> 本仓库只含编译产物、构建工作流与脱敏配置模板，**不含任何账号密码、代理订阅或密钥**。请自行设置 SMB 密码并按需修改 UUID / IP。

## 目录说明

| 路径 | 用途 |
| --- | --- |
| `firmware/zwrt-a73ee05-ntfs3.zip` | 完整云构建产物（sysupgrade.bin + 模块 + manifest），适合整包刷机或提取模块 |
| `modules/*.ko` | 7 个现成内核模块，vermagic 均为 `7.3.10 SMP preempt mod_unload aarch64`，可直接 insmod |
| `.github/workflows/build-f7005mv3.yml` | GitHub Actions 云构建工作流（锁定上游提交，只编 plain 变体） |
| `.github/scripts/package_artifacts.py` | 产物打包脚本（过滤条件加入 `.ko`） |
| `configs/` | 已验证的设备配置模板（fstab、ksmbd、modules.d、hdparm 空闲停转） |

## 编译信息

- 上游：`fxfall/ZWRT`，锁定 `a73ee058fc781bc52e2872eb00ca7b637c405c75`（= r0-a73ee05，Linux 7.3.10）
- 追加包：`kmod-fs-ntfs3`、`kmod-nls-utf8`、`kmod-fs-ksmbd`、`ksmbd-server`、`luci-app-ksmbd`、`luci-app-zte-audit`、`zte-audit`
- 注意：锁定的源码中尚无 `luci-app-zte-oc`，已从配置中移除
- 构建耗时约 1–1.5 小时（免费 2 核 runner）；产物发布到 fork 仓库自己的 Releases
- 重新构建：仓库 Actions → **Build ZWRT F7005MV3** → Run workflow（Branch `main-v2`，tag 留空）

## 模块清单与加载顺序

`ntfs3.ko` 和 `ksmbd.ko` 是同一次内核编译的产物，未开启 MODVERSIONS，vermagic 一致，可直接加载：

```sh
# 基础库（内核已内建 libmd5 / libarc4 / libsha512，无需额外 .ko）
insmod /lib/modules/7.3.10/asn1_decoder.ko
insmod /lib/modules/7.3.10/oid_registry.ko
insmod /lib/modules/7.3.10/nls_ucs2_utils.ko
insmod /lib/modules/7.3.10/smb_compress.ko
insmod /lib/modules/7.3.10/ksmbd.ko
insmod /lib/modules/7.3.10/nls_utf8.ko
insmod /lib/modules/7.3.10/ntfs3.ko
```

开机自动加载：

```sh
cp configs/90-ntfs3 /etc/modules.d/90-ntfs3
cp configs/41-fs-ksmbd /etc/modules.d/41-fs-ksmbd
```

## 方案 A：不刷机，直接挂 NTFS（推荐）

1. 把 `modules/` 下 7 个 `.ko` 传到设备的 `/lib/modules/7.3.10/`，按上面顺序加载。
2. 插上 NTFS 硬盘，用 `blkid /dev/sda1` 查 UUID，先只读验证数据：

```sh
mount -t ntfs3 -o ro,noatime,iocharset=utf8 /dev/sda1 /mnt/h1
ls /mnt/h1
```

3. 确认无误后卸载，按 `configs/fstab.example` 写入 `/etc/config/fstab`（替换 UUID、关闭 `anon_mount`），重新挂载为读写：

```sh
umount /mnt/h1
/etc/init.d/fstab restart
mount | grep h1
```

`iocharset=utf8` 很关键：否则 NTFS 里的中文文件名会乱码。

## 方案 B：整包刷机

解压 `firmware/zwrt-a73ee05-ntfs3.zip`，在 LuCI 里用 `sysupgrade.bin` 保留配置刷写。同源同版本，仅多几个包；刷前建议备份 `/etc/config/` 与自定义脚本。(zip 内还含 `ntfs3.ko / nls_utf8.ko / ksmbd.ko` 及各依赖模块、manifest、sha256sums。)

## 启用 SMB 共享（ksmbd）

1. 从固件的 squashfs 或 `firmware/zwrt-a73ee05-ntfs3.zip` 提取用户态工具：
   `ksmbd.tools`、`ksmbd.addshare`、`ksmbd.adduser`、`ksmbd.control`、`ksmbd.mountd`、
   以及动态库 `libnl-3.so.200.26.0`、`libnl-genl-3.so.200.26.0`（并建 `libnl-3.so.200` / `libnl-genl-3.so.200` 软链）
2. 部署 `configs/ksmbd.conf.template` 到 `/etc/ksmbd/ksmbd.conf.template`、`configs/config-ksmbd.example` 到 `/etc/config/ksmbd`（按需修改）
3. 创建 SMB 账号（**请换成自己的密码**）：

```sh
/usr/sbin/ksmbd.adduser -a -p 'YOUR_PASSWORD' YOUR_USER
/etc/init.d/ksmbd enable
/etc/init.d/ksmbd start
cat /sys/class/ksmbd-control/stats   # 应显示 2 running 445 ...
```

4. 客户端连接：
   - Windows：`\\<路由器IP>\H1`，或映射为网络驱动器
   - iPhone/iPad/Mac：「文件」App / 访达 → 连接服务器 → `smb://<路由器IP>`，选注册用户

### 兼容性说明

- `ksmbd.conf.template` 里关闭了 `smb2 leases`、`oplocks`、`multi channel`，`server signing = auto`：
  解决了 WPS 打开网络盘文档时卡死（内核日志 `Failed to send message: -32`），同时兼容苹果 SMB 客户端。
- 默认未启用 mDNS(Bonjour) 与 WS-Discovery 广播，设备不会主动出现在网络邻居里，需手动输入地址连接。如需自动发现，可另行安装 `umdns`（部分版本的 jail/seccomp 会阻止多播发包，需设 `option jail 0`）或 `wsdd2`。

## 硬盘空闲自动停转（可选）

```sh
apk add --no-cache hdparm
cp configs/90-hdparm-spindown /etc/hotplug.d/block/90-hdparm-spindown
cp configs/hdparm-spindown.init /etc/init.d/hdparm-spindown
chmod 755 /etc/init.d/hdparm-spindown
/etc/init.d/hdparm-spindown enable
/etc/init.d/hdparm-spindown start
```

`hdparm -S 60` = 空闲 5 分钟停转（想改 20 分钟用 `-S 240`）。实测 USB 桥接会透传该命令，唤醒约 2 秒。注意 `hdparm` 装在 overlay 上，重刷固件会丢，需要重装。

拔盘前务必：`停 ksmbd` → `sync` → `umount /mnt/h1`，确认 `mount | grep sda1` 无输出后再拔。

## 已知限制

- 内核 7.3.10 默认无 FUSE/NTFS3，模块必须与设备内核同版本（vermagic 一致）；不同固件版本不能混用。
- 部分 USB 硬盘盒桥接在拔盘/休眠时返回 `SG_IO: bad/missing sense data`、`Synchronize Cache(10) failed`，属常见现象，不影响正常读写与停转。
- 若 NTFS 卷存在历史坏块，挂载时会提示 `Volume contains 2 bad blocks`；重要数据请另做备份。
- 本方案仅供个人学习与家庭使用，刷机/加载内核模块有风险，请自行备份数据。
