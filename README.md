# XGroup Studio

**X集团多功能编辑器** — XGroup 系列 mod 的桌面管理/编辑工具，配套 SPT 5.0 服务端模组。

本仓库是 **XGroup 系列发布仓库**：提供下载、更新日志、许可证和第三方声明；不包含源码（源码不公开）。

## 下载

请到 [Releases](../../releases) 下载最新版本。当前最新为 **XGroup Studio 1.6.26 测试版**；1.0.0 正式版保留。**旧的联机测试版 v1.6.6 / v1.6.23 / v1.6.24 / v1.6.25 已下架，请使用 1.6.26。** XGroup-Shop 为 **1.2.0**。

- **XGroup Studio 1.6.26 测试版** — Windows 10/11 x64 安装版、免安装便携版与整合包
- **SPT_XGroup-Studio 0.6.7** — 配套服务端模组（48982 / 47965 分开）
- **XGroup-Shop 1.2.0** — 独立商人（含 XGroupMasterKey 1.2.2）；48982 / 47965 分开
- **其他 XGroup 组件** — InstantSearch 1.0.0、AutoAmmo 1.3.3、ThermalScope（48982 2.3.2 / 47965 1.5.3）、Hyperspace 1.2.1、ContainerWeight **1.0.1**、LiveMonitor 1.0.12（48982 / 47965 分开）

**48982 与 47965 的服务端模组、数据与客户端插件不可混用。** 支持 SPT 5.0.0 的 EFT 1.3.5.1.48982 / 1.2.0.0.47965，以及 SPT 5.0.1（仅 48982）。

## 最新测试版 1.6.26

- **跳蚤市场等级限制解除**：市场页新增开关；服务端 0.6.7 把 `globals.config.RagFair.MinUserLevel` 设为 0 并关闭 `RagfairMinUserLevelByCategory`，同时解除最低等级与物品/分类等级门槛；可关闭恢复原值；需重启服务端并完全重启客户端；不改任务、商人好感、黑名单、FIR 或存档。
- **容器调整重做（MGMod 风格）**：只列出跳蚤市场「装备 → 容器」分类中的容器（武器箱、物品箱、医疗箱、钥匙包等），不含背包、弹挂、安全箱；可对主网格扩容（1–50 格）、无重量、允许任意物品，并支持恢复默认。
- **联机大厅示例占位符改为通用地址**：主机地址、Force IP、Force Bind IP 的示例改为 `192.168.1.50`；旧的联机测试版已下架。
- **继承 1.6.25 / 1.6.24**：配置读取失败显示具体文件/原因；ContainerWeight 1.0.1；SPT 5.0.1（仅 48982）兼容。
- **Fika 提示**：Fika 3.0.0 在 SPT 5.0.1 下开启 VOIP 主持时可能卡加载；将 `BepInEx\config\com.fika.core.cfg` 的 `Allow VOIP` 改为 `false` 后可单人主持（已实测），Fika 新版本发布后建议更新；真实双人联机仍待验证。
- 本版仍为测试版；Fika 真实双人联机仍待完整验证。

## 主要功能（1.6.23 起）

- **战局实时监测**：XGroupLiveMonitor 1.0.12 采集血量/能量/水分、负重、位置、物品、任务、等级/经验、状态效果与逐容器背包；App 可回满血量/能量/水分或回满全部（只改当前战局客户端内存，不写存档）。
- **藏身处升级材料取消带勾**：App「生产与升级」页开关，服务端 0.6.7 去掉设施升级材料的 FIR 要求，可关闭恢复。
- **容器修改**：服务端 0.6.7 只处理跳蚤市场「装备 → 容器」分类；App「容器调整」页可按 MGMod 风格扩容/无重量/允许任意物品；旧版 AddFilter/RemoveExcluded 字段继续兼容。
- **模组安装兼容与手动安装**：zip 顶层 LICENSE/NOTICE 等说明文件不再被误拒；模组管理页可打开服务端/客户端模组目录手动安装。

## 安装顺序

1. 安装/解压 XGroup Studio App（选择对应游戏版本的 mod 包）。
2. 把服务端模组解压到 `SPT_Runtime\user\mods\`；启动一次 SPT，生成 `xgroup-studio.json`（token 不要分享）。
3. 如使用 XGroup-Shop，按包内 README 安装。
4. 其他客户端组件按各自包内 README 安装；LiveMonitor 配合 App「实时监测」页使用。

## 许可

- XGroup/FarStar 原创部分：**CC BY-NC-ND 4.0**（Attribution-NonCommercial-NoDerivatives 4.0 International）；见 `LICENSE` 与 `NOTICE`。
- 第三方组件保留各自许可证；详见 `THIRD-PARTY-NOTICES.md` 与 `THIRD-PARTY-LICENSES.md`（App 便携包内也附带）。
- 旧版本发布包中的第三方许可/署名以包内文件为准。

## 支持作者

如果你有能力，可以为开发者提供资助，谢谢。

[爱发电](https://ifdian.net/a/F4r574r)

**官方 QQ 群：1141895271**

## 说明

- 本仓库只放公共发布信息；不包含内部计划、审计、调研、个人存档或 token。
- 本仓库不包含 BepInEx 游戏内任务跳过插件（该功能已取消，任务修改在 App 的「任务」页完成）。
