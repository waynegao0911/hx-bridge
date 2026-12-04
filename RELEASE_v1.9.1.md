# HX Bridge v1.9.1

## 组件版本

- 安装包：1.9.1
- Max 侧栏：1.9.1
- Max 接收器：v4.14.5（内容为 1.8.6.1 的 global 热修，本轮未改）
- Max Unity 导出器：v1.8（本轮未改）
- SP 插件：v4.14.7（含右侧图标 / 浮窗修复）
- Unity 本地包：1.9.1（只改 `package.json`，脚本逻辑未改）

## 1.9.1 紧急修正（本次）

### 现象

重启 3ds Max 时弹窗“MAXScript 自动加载脚本错误异常”：

- 类型错误：调用需要函数或类，得到的是 undefined
- 文件：`...\scripts\startup\HX_Sidebar.ms`
- 行号：182

### 根因

`HXSidebar_ClosePanel` 在第 182 行调用 `HXSidebar_SetAccel`，但这个函数在第 236 行才定义，文件顶部也没有提前声明 `global HXSidebar_SetAccel`。

MAXScript 编译 `HXSidebar_ClosePanel` 时先把它当成隐式局部变量 `undefined`；启动时 `HXSidebar_Open()` 调用 `HXSidebar_ClosePanel()`，正好触发行 182。

### 修复

- 文件顶部增加 `global HXSidebar_SetAccel`；
- 函数定义和所有调用统一为 `HXSidebar_SetAccel`；
- 不改动其它面板逻辑、不改 Max 接收器 / Unity 导出器 / SP 插件。

## 1.9 合并内容

v1.9.1 同时包含 1.9 的全部内容：把 1.8.6 之后没有单独公开发版的 1.8.6.1～1.8.6.5 合并成一个稳定包。改动集中在 3ds Max 侧栏、U3D 导出设置、SP 面板入口和安装器；Max 接收器、Unity 导出器的核心导出逻辑没有重写。

## 新增与改进

### 1. Max 左侧常驻窄轨

- 不展开时只占一条窄竖条，`HX / U3D / SP` 同列对齐；
- 点 `U3D` 或 `SP` 在右侧展开二级面板，再点一次收起；
- 不再一启动就在屏幕中心弹一个大面板。

### 2. 二级面板默认展开

U3D 和 SP 各三组内容，第一次打开就能看到字段：

- U3D：工程目录 / 导出设置 / 导出与日志；
- SP：连接状态 / 接收控制 / 运行进度。

想收起时点标题行。

### 3. “目标管线”改成双按钮

原来的下拉框在 Max 深色主题下会吞掉选中文字，只剩空框和红色标注。现在改成：

- “内置管线”
- “URP 管线”

两个名称始终显示，当前选中项用蓝色底，不再依赖 ComboBox 的绘制。

### 4. 文件名称输入框

- 点进去能正常输入，`Backspace` / `Delete` 能删除；
- 输入就写入配置，切到 SP 面板或关闭重开不会回到旧名字；
- 输入框获得焦点时临时关闭 Max 键盘加速器，失焦或关闭面板时恢复。

### 5. SP 面板入口

- 面板默认收起，不再挤占右侧纹理集和图层；
- 右侧 Docks 工具栏保留 HX 图标，点图标以浮窗打开，再点收起；
- `窗口 -> HX Live 面板` 也能开关。

### 6. 安装器

- 自动查找 AppData、Program Files、`D:\3dmax` 等 Max 目录；
- 支持读取 `3dsMax.ini` 的自定义 Scripts 路径；
- 安装前清理旧的 `HX_Sidebar*.ms`，避免同一个 Max 加载多个侧栏；
- 包内保留 `HX_Sidebar_v1.8.1.ms` 作为回退备份。

## 修复的 Bug

### 1. 文件名称能输入但不能删除

现象：

- 字母能打进输入框；
- `Backspace` / `Delete` 无效；
- 按 `t` 反而触发 Max 工具；
- 输入框像“能点不能编辑”。

根因：3ds Max 的键盘加速器先吃掉了 `Backspace`、`Delete` 和字母键。

修复：输入框获得焦点时设 `enableAccelerators = false`，失焦 / 关闭面板 / 导出前恢复 `true`，避免 Max 快捷键一直失效。

### 2. 1.8.6.5 启动报“语法错误：位于 off，需要 =”

现象：Max 启动时 MAXScript 自动加载脚本报错，侧栏加载中断。

根因：函数参数名用了 MAXScript 保留字 `off`：

```maxscript
fn hxSidebar_SetAccel off = (
```

修复：参数改名为 `accelOff`，所有调用同步调整。

### 3. 目标管线选中后不显示名称

现象：下拉框只剩空框和红色标注，看不到“内置管线 / URP”。

根因：Max 深色 WinForms 主题吞掉了 ComboBox 的选中文字。

修复：不再修 ComboBox 绘制，直接改成双按钮 + 全局 `HXSidebar_U3D_Pipe`；导出函数读全局值，不再依赖 `SelectedIndex`。

### 4. 点 U3D / SP 报“调用需要函数或类，得到的是 undefined”

根因：侧栏启动时 `HXLV4_*`、`HXUE_*`、`hx4_*` 还没定义，被编译成函数内隐式局部变量，运行时全是 `undefined`。

修复：侧栏顶部统一声明 `global`，并自带配置读写，不再依赖后端符号。

### 5. 勾选框白框、点不动、勾选后文字消失

修复：改成 `[X] / [ ] + 文字`，整行可点，`Checked` 状态和文字同步保留。

### 6. 面板先在屏幕中心闪一下

修复：按窄轨位置直接创建二级面板，不再先出现在屏幕中心。

### 7. SP 启动后看不到 HX 面板，烘焙返回绘画模式后又消失

现象：

- Python 菜单里 `hx_live` 是勾选的，但右侧没有 HX 面板；
- 要反复点掉再点开；
- 烘焙贴图后返回绘画模式，面板又消失。

修复：面板默认收起；右侧 Docks 工具栏保留 HX 图标，点图标浮窗打开；`窗口 -> HX Live 面板` 也能开关，不再依赖 Python 菜单反复勾选。

### 8. 旧侧栏 / 旧版本残留

- 安装器清理 `startup` 里的旧 `HX_Sidebar*.ms`；
- 版本号统一为 1.9.1，避免标题是 1.9.1、实际加载 1.8.x 的情况。

## 其他说明

- Max 接收器仍是 `HX_Live_Receiver_v4.14.5.ms`；
- Max Unity 导出器仍是 `HX_UnityExporter_v1.8.ms`，导出逻辑未改；
- SP 插件是 `HX Live v4.14.7`；
- Unity `package.json` 版本改为 1.9.1，Unity 脚本逻辑未改；
- Unity 的 URP 材质生成仍按工程实际管线判断：工程是 URP 才生成 URP Lit；工程是 Built-in 时，即使 Max 选 URP 也会回退 Standard，避免内置工程里出现无法使用的 URP 材质；
- 已有 Unity 工程要生成 HX 材质，需要安装 `com.hx.maxbridge` 接收器；正确产物在 `Assets/HX_Import/<导出名>/Materials`。`Assets/HX_FromMax` 里的是 Unity 自动导入的原始文件，不是 HX 生成的材质。

## 安装步骤

1. 完整解压 `HX_Bridge_1.9.1.zip`，不要在压缩包里直接双击。
2. 先完全关闭 3ds Max 和 Substance 3D Painter。
3. 双击 `⓪一键安装_v1.9.1.bat`：
   - Max：覆盖旧接收器 / 导出器，写入 `HX_Sidebar.ms` 和两个 startup 按钮；
   - SP：覆盖 `hx_live` 插件和两个 HX 预设；
   - Unity：把本地包放到 `D:\HXBridge\UnityPackage\com.hx.maxbridge`。
4. 重新打开 3ds Max，左侧应显示 `HX / U3D / SP / 1.9.1`。
5. 重新打开 Substance 3D Painter。
6. Unity 新工程第一次：
   `Window` → `Package Manager` → `+` → `Add package from disk...`
   选 `D:\HXBridge\UnityPackage\com.hx.maxbridge\package.json`。

只装单端：

- `①仅安装-Max端_v1.9.1.bat`
- `②仅安装-SP端_v1.9.1.bat`
- `③安装到指定-Unity工程_v1.9.1.bat`

## 安装后注意

**不要用「脚本 → 运行脚本」反复加载 `HX_Sidebar.ms` 热更新。** CUI 停靠条在同一个 Max 进程里卸载后无法可靠重建，会出现窄轨消失。换版本请完整关闭 Max 再打开。

## 已知限制

- 侧栏不支持同进程热重载；
- SP 插件更新需要重启 SP；
- Unity 每个新工程第一次仍要用 Package Manager 添加本地包；
- AO 需要 SP 工程先烘焙，桥只负责搬运；
- 独立不透明贴图建议合进 BaseColor 的 Alpha；
- 不要手动把 HX 生成材质的 shader 从 Standard / Autodesk Interactive 切成 URP Lit；Unity 不会自动迁移贴图属性，会出现 `_BaseMap` 为空、材质变白。
