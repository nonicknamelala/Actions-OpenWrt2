# Actions-OpenWrt（多设备编译版）

基于 [P3TERX/Actions-OpenWrt](https://github.com/P3TERX/Actions-OpenWrt) 模板升级改造，支持多设备、多源码分支并行编译。

## 主要特性

- **多设备并行编译**：每个设备一个独立 workflow，配置互不影响。
- **按设备管理定制文件**：`files/<设备名>/` 目录存放各设备的定制文件（如 `/etc/config/wireless`），workflow 通过 `DEVICE` 环境变量自动拷贝对应设备目录；目录不存在或为空时自动跳过，新增设备无需修改编译逻辑。
- **无线配置按设备预置**：解决无线 `option path` 等硬件绑定参数无法通用的多设备适配问题。
- **小米 4A 千兆版改分区**：通过 `diy-part2-mi4a.sh` 覆盖自定义 DTS/MK，将固件分区扩容至 16MB。
- **源码更新自动检查**：`update-checker.yml` 检测上游源码更新后自动触发对应设备的编译。

## 支持的设备

| 工作流 | 设备 | 目标平台 | 源码 | 分支 |
| :--- | :--- | :--- | :--- | :--- |
| `openwrt-builder.yml` | 通用（Lean's lede） | - | coolsnowwolf/lede | master |
| `openwrt-builder-ac2100.yml` | 小米 Redmi AC2100 | ramips/mt7621 | openwrt/openwrt | v25.12.6 |
| `openwrt-builder-k2p.yml` | 斐讯 K2P | ramips/mt7621 | openwrt/openwrt | v25.12.6 |
| `openwrt-builder-mi4a.yml` | 小米路由器 4A 千兆版 | ramips/mt7621 | openwrt/openwrt | v25.12.6 |
| `openwrt-builder-n1.yml` | n1 | bcm27xx/bcm2710 | openwrt/openwrt | v24.10.8 |

## 目录结构

```
.
├── .github/workflows/              # GitHub Actions 工作流
│   ├── openwrt-builder.yml         # 通用编译（Lean's lede）
│   ├── openwrt-builder-ac2100.yml  # 小米 Redmi AC2100
│   ├── openwrt-builder-k2p.yml     # 斐讯 K2P
│   ├── openwrt-builder-mi4a.yml    # 小米路由器 4A 千兆版
│   ├── openwrt-builder-n1.yml      # n1
│   └── update-checker.yml          # 源码更新检查
├── files/                          # 各设备定制文件
│   ├── ac2100/etc/config/wireless
│   ├── k2p/etc/config/wireless
│   └── mi4a/etc/config/wireless
├── mi4a/                           # 小米 4A 千兆版改分区用 DTS/MK
├── *.config                        # 各设备编译配置
├── diy-part1.sh                    # feeds 更新前自定义脚本
├── diy-part2.sh                    # feeds 更新后自定义脚本（通用）
└── diy-part2-mi4a.sh               # 小米 4A 千兆版专用 DIY 脚本
```

## 使用说明

1. 点击仓库右上角 **Use this template** 新建仓库。
2. 按需准备各设备的 `.config` 文件（命名需与对应 workflow 中的 `CONFIG_FILE` 一致）。
3. 如需为某设备定制文件，在 `files/<设备名>/` 下按根文件系统目录结构放置即可。
4. 进入 **Actions** 页面，选择对应设备的 workflow，点击 **Run workflow** 手动触发（或由 `update-checker.yml` 检测到上游更新后自动触发）。
5. 编译完成后，在 Actions 页面下载 Artifacts，或在 Releases 页面下载固件。

## 新增设备方法

1. 复制一个现有设备 workflow，修改 `name`、`CONFIG_FILE`、`DEVICE` 等环境变量。
2. 在仓库根目录放置对应的 `.config` 文件。
3. 在 `files/<设备名>/` 目录下放置该设备的定制文件（可选，无对应目录时自动跳过）。
4. 如需额外的编译期改动，可新建 `diy-part2-<设备名>.sh` 并在 workflow 的 `DIY_P2_SH` 中指定。

## 常见问题

- **无线配置 `option path` 如何获取？** 需在已刷机的低版本 OpenWrt 真机上执行 `wifi detect`（或查看 `/sys/class/ieee80211/` 下的 phy 路径）。该命令只能在真机无线驱动加载后运行，无法在编译容器中执行。
- **为什么 `files` 要按设备分目录？** 不同设备无线硬件的 PCIe 路径（`option path`）不同，按设备分目录可避免路径硬编码导致的跨设备冲突。

## Credits

- [Microsoft Azure](https://azure.microsoft.com)
- [GitHub Actions](https://github.com/features/actions)
- [OpenWrt](https://github.com/openwrt/openwrt)
- [coolsnowwolf/lede](https://github.com/coolsnowwolf/lede)
- [P3TERX/Actions-OpenWrt](https://github.com/P3TERX/Actions-OpenWrt)
- [peter-evans/repository-dispatch](https://github.com/peter-evans/repository-dispatch)
- [softprops/action-gh-release](https://github.com/softprops/action-gh-release)
- [Mattraks/delete-workflow-runs](https://github.com/Mattraks/delete-workflow-runs)

## License

[MIT](https://github.com/P3TERX/Actions-OpenWrt/blob/main/LICENSE) © [**P3TERX**](https://p3terx.com)