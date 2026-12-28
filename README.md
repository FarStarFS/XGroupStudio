# XGroup Studio

**X集团多功能编辑器** — XGroup 系列 mod 的桌面管理/编辑工具，配套 SPT 5.0 服务端模组。

本仓库是 **XGroup 系列发布仓库**：提供下载、更新日志、许可证和第三方声明；不包含源码（源码不公开）。

## 下载

请到 [Releases](../../releases) 下载最新版本。当前最新为 **XGroup Studio 1.6.24 测试版**（SPT 5.0.1 兼容修复）；1.0.0 正式版与 1.6.23 旧测试版仍保留在 Releases。XGroup-Shop 为 **1.2.0**。

- **XGroup Studio 1.6.24 测试版** — Windows 10/11 x64 安装版、免安装便携版与整合包
- **SPT_XGroup-Studio 0.6.6** — 配套服务端模组（48982 / 47965 分开）
- **XGroup-Shop 1.2.0** — 独立商人（含 XGroupMasterKey 1.2.2）；48982 / 47965 分开
- **其他 XGroup 组件** — InstantSearch 1.0.0、AutoAmmo 1.3.3、ThermalScope（48982 2.3.2 / 47965 1.5.3）、Hyperspace 1.2.1、ContainerWeight **1.0.1**、LiveMonitor 1.0.12（48982 / 47965 分开）

**48982 与 47965 的服务端模组、数据与客户端插件不可混用。** 支持 SPT 5.0.0 的 EFT 1.3.5.1.48982 / 1.2.0.0.47965，以及 SPT 5.0.1（仅 48982）。

## 最新测试版 1.6.24

- **容器内容不计重修复**：XGroupContainerWeight 1.0.1 修正 TotalWeight 补丁目标（ContainerCollection），修复 SPT 5.0.0 / 5.0.1 下补丁不生效的问题。
- **SPT 5.0.1 兼容性**：已实测（48982）服务端 0.6.6、XGroup-Shop 1.2.0 与客户端插件加载通过。
- **组件版本**：App 1.6.24（功能同 1.6.23）、服务端 0.6.6、LiveMonitor 1.0.12、ContainerWeight 1.0.1；其他组件版本不变。
- 本版仍为测试版；Fika 真实双人联机仍待完整验证。

## 主要功能（1.6.23 起）

- **战局实时监测**：XGroupLiveMonitor 1.0.12 采集血量/能量/水分、负重、位置、物品、任务、等级/经验、状态效果与逐容器背包；App 可回满血量/能量/水分或回满全部（只改当前战局客户端内存，不写存档）。
- **藏身处升级材料取消带勾**：App「生产与升级」页开关，服务端 0.6.6 去掉设施升级材料的 FIR 要求，可关闭恢复。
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
