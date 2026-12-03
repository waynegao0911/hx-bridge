# HX Bridge v1.7.0

## 组件版本

- Max 接收器：v4.14.5
- SP 插件：v4.14.5
- Max Unity 导出器：v1.7
- Unity 本地包：v1.5（UPM，包版本 1.7.0）

## 安装

1. 完整解压 `HX_Bridge_1.7.zip`。
2. 双击 `⓪一键安装_v1.7.bat`：
   - Max 端和之前一样，覆盖旧接收器/旧导出器；
   - SP 端和之前一样，覆盖旧插件/旧预设；
   - Unity 端把本地包放到：
     `D:\HXBridge\UnityPackage\com.hx.maxbridge`
     不写任何 Unity 工程。
3. 每个新 Unity 工程第一次：
   `Window` → `Package Manager` → `+` → `Add package from disk...`
   选 `D:\HXBridge\UnityPackage\com.hx.maxbridge\package.json`
4. 以后更新重新双击 `⓪一键安装_v1.7.bat`，老工程重新打开 Unity 自动生效。

## 本次修复

- 同一材质反复同步时 BitmapTex 节点越加越多：复用已有节点，不再重复创建。
- 同一 Max 项目做第二个模型时，第一个模型的贴图被重复接线：SP 每次手动同步前清空 `done.txt`。
- 多材质同步时 `done.txt` 写入失败：增加重试。
- `Painter is busy` 导致新建工程失败：放回队列重试。
- 新增批量“逐个确认”：SP 载入 A 后停下，画完点“完成当前 → 载入下一个”，导出 A 并自动载入 B。

## Unity 端变化

- 代码只保留一份：`D:\HXBridge\UnityPackage\com.hx.maxbridge`。
- 一键安装不再改工程 `manifest.json`。
- 新工程首次用 Package Manager 添加本地包；之后更新共享包自动生效。
- `③安装-Unity端.bat` 是旧方式，会自动改工程 manifest，新流程不要用。

## 已知限制

- AO 需要 SP 工程里添加 Ambient Occlusion 通道并烘焙，桥只负责搬运。
- v1.7 安装器不保留 `_HX_Backup`；回退需要重新装旧版覆盖。
