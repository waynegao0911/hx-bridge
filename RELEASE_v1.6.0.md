# v1.6.0

把已经跑通的 SP 实时贴图桥并入 HX Bridge 分发包。包还是同一个，安装入口还是双击 bat，但 Unity 段和 SP 段保持独立：独立脚本、独立面板、独立安装。

## 增加了什么

- 新增 Substance 3D Painter 12.1 ↔ 3ds Max 2026 近实时 PBR 贴图桥。
- 新增 Max 导出器面板底部“SP 实时桥（独立面板）”按钮，点击打开 HX Live 接收器。
- 新增 Max 工具栏“SP实时”按钮，不打开 Unity 导出面板也能直接进实时面板。
- 新增 `②安装-SP端.bat`，双击安装 SP 插件 v4.11 和两个 HX MaxBridge 导出预设。
- 新增全通道导出分辨率选项：512 / 1024 / 2048 / 4096。
- 新增 BaseColor 写入 Opacity 到 A 通道的开关，同时仍单独输出 Opacity。

## 改了什么

- Max 导出器版本改为 v1.6，保留原 Unity 导出功能，只增加 SP 入口和工具栏按钮。
- Max 接收器改为 v4.9：重载脚本前先停掉旧 Timer，定时器不再直接读取已销毁面板的勾选框，修复点“SP实时”时 `MAXScript dotNet event handler 异常`。
- 自动推送改为只推 BaseColor，停笔 1.2 秒触发，导出前检查 SP busy，不再每次全通道导出。
- 自动推送只导出当前活动纹理集，多材质工程不再整工程重导。
- Max 接收器改为读取面板“AO / 不透明 / 置换”勾选，不再覆盖用户选择。
- 修复未烘焙 AO 被接成黑块、AO 烘焙后又被自动接线清掉。
- 修复 Emission 通道名不识别、被“通道缺失”跳过。
- 修复 OpenPBR 通道名 basemetalness / specularroughness 不识别。
- 修复改工程名后贴图前缀错位。

## 什么保持不变

- Unity 端脚本仍是 `HXMaxBridge_v1.5.cs`，本次没有改一行。
- Max 到 Unity 的导出流程不变：仍然是 FBX + `hx_manifest.json` + `Textures` 目录。
- Unity 端的材质生成、贴图槽位、发射/透明处理逻辑不变。
- SP 实时段与 Unity 导出段仍然完全独立，关掉一个不影响另一个。
- 默认交换目录仍是 `D:\HXLive`。
- 旧版备份机制仍是 `_HX_Backup`，升级不需要先卸载。

## 安装

下载 `HX_Bridge_1.6.0.zip`，完整解压后按需运行：

1. `①安装-Max端.bat`：装 Unity 导出器 v1.6 + SP 接收器 v4.9，注册两个独立工具栏按钮。
2. `②安装-SP端.bat`：先完全退出 SP，再双击，装插件和两个导出预设。
3. `③安装-Unity端.bat`：把 Unity 工程根目录拖进窗口，安装 v1.5 桥脚本。

三个 bat 可以分开装，互不依赖。升级不需要先卸载。

## 兼容

- Substance 3D Painter 12.1（Python 插件）
- 3ds Max 2026 中文版
- Unity 2022.3 LTS 及以上（Unity 段沿用 v1.5）
- 默认交换目录 `D:\HXLive`；没有 D: 盘需同时改 SP 与 Max 的 `LIVE_DIR` / `IN_DIR`

## 校验值

SHA256：`8e5725d77a35a3648c37bba595d9b4c3dddf121e0db9953a4b43af62c8abf459`

体积：59,938 字节
