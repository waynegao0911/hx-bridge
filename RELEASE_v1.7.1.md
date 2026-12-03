# HX Bridge v1.7.1

## 组件版本

- Max 接收器：v4.14.5
- SP 插件：v4.14.5
- Max Unity 导出器：v1.7
- Unity 本地包：v1.5（UPM，包版本 1.7.1）

## 安装

1. 完整解压 `HX_Bridge_1.7.1.zip`。
2. 双击 `⓪一键安装_v1.7.1.bat`：
   - Max 端覆盖旧接收器/旧导出器，并自动识别 `3dsMax.ini` 里的自定义脚本目录；
   - SP 端覆盖旧插件/旧预设；
   - Unity 端把本地包放到：
     `D:\HXBridge\UnityPackage\com.hx.maxbridge`
     不写任何 Unity 工程。
3. 每个新 Unity 工程第一次：
   `Window` → `Package Manager` → `+` → `Add package from disk...`
   选 `D:\HXBridge\UnityPackage\com.hx.maxbridge\package.json`
4. 以后更新重新双击 `⓪一键安装_v1.7.1.bat`，老工程重新打开 Unity 自动生效。

## 本次修复

- 修复 Max 按钮把 `v4.14.5` 用 `as float` 解析失败、文件存在却报“没找到 `HX_Live_Receiver_v*.ms`”的问题；按钮不再解析版本号，直接使用找到的最新文件。
- 按钮同时搜索 `getDir #userScripts`、`getDir #scripts` 和 `scripts\..\userscripts`，兼容 Max 自定义安装路径。
- 安装器读取 `3dsMax.ini` 的 `Scripts` / `Additional Scripts`，自动补装到自定义脚本目录及同级 `userscripts`。
- 安装器改为直接覆盖旧文件，不再要求先卸载旧版。

## 不重启 Max（覆盖后立即生效）

包根目录新增 `HX_立即生效.ms`。安装时 Max 正在运行也不用关：

1. Max 中文版菜单：`脚本` → `运行脚本...`
2. 选包根目录的 `HX_立即生效.ms`
3. 它会当场把当前 Max 内存里的旧“SP实时 / 导出Unity”按钮覆盖成新版，并直接打开 SP 实时面板

以后测试新按钮，不用反复开关 Max。SP 端更新仍需重启 SP。

## 已知限制

- AO 需要 SP 工程里添加 Ambient Occlusion 通道并烘焙，桥只负责搬运。
- 独立的不透明贴图不会自动挂接；建议在 SP 导出时把不透明合进 BaseColor 的 Alpha。
- 安装器不保留 `_HX_Backup`；回退需要重新装旧版覆盖。
