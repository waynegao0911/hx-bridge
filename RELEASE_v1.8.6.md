# HX Bridge v1.8.6

## 组件版本

- Max 侧栏：v1.8.6
- Max 接收器：v4.14.5（未改逻辑）
- SP 插件：v4.14.5（未改逻辑）
- Max Unity 导出器：v1.8（未改逻辑）
- Unity 本地包：1.8.6（只改 `package.json` 版本号，脚本逻辑未改）

## 这一版改了什么

### 1. Max 入口改成常驻窄轨

- 窄轨固定 46px，常驻 Max 左侧；
- `HX` 居中，`U3D`、`SP` 两个按钮同宽、同列对齐；
- 不点的时候只显示 `HX / U3D / SP / 1.8.6`，不展开任何面板；
- 再点同一个一级按钮，二级面板收起。

### 2. 二级面板改成“列表行 + 点击展开”

U3D：

- ① Unity 工程目录
- ② 导出设置
- ③ 导出与日志

SP：

- ① 连接状态
- ② 接收控制
- ③ 运行进度

默认只显示三行标题，点哪一行才展开哪一行的内容。同一时间只展开一个一级面板。

### 3. 勾选项状态可见、可点

之前是白框，看不出勾没勾、点不动，勾选后文字还会消失。现在统一为：

- `[X]  已勾选`
- `[ ]  未勾选`

整行都是按钮，点一下切换前缀，文字和 `Checked` 状态同步。

### 4. 修复点 U3D / SP 报错

报错原文：

```text
类型错误：调用需要函数或类，得到的是: undefined
```

根因不是后端没加载，而是 MAXScript 在 Max 启动时编译侧栏，此时 `HXLV4_*`、`HXUE_*`、`hx4_*` 还没定义，被编译成函数内的隐式局部变量，运行时全是 `undefined`。

修复：

- 侧栏脚本顶部统一把这些后端符号声明为 `global`；
- 侧栏自带 `hxSidebar_CfgGet` / `hxSidebar_CfgSet`，不再依赖后端 `hxCfgGet`；
- 查找导出器/接收器时优先从侧栏自身目录及上级 `scripts` 查找；
- U3D、SP 两个面板都能正常建出来，不再点一下就报错。

### 5. 修复面板先闪到屏幕中心

`createDialog` 创建二级面板时直接按窄轨位置定位，不再先出现在屏幕中心再回到侧边。

### 6. 去掉旧入口

U3D 面板底部不再出现旧的“SP 实时桥”。

### 7. 安装器

- 自动查找 `AppData`、`Program Files`、`D:\3dmax` 等 Max 安装目录；
- 读取 `3dsMax.ini` 的 `Scripts` 自定义路径补装；
- 安装前清掉 `startup\HX_Sidebar*.ms`，避免同时加载多个侧栏；
- 包内附 `Max\回退备份\HX_Sidebar_v1.8.1.ms`，需要时可直接回退。

## 安装步骤

1. 完整解压 `HX_Bridge_1.8.6.zip`，不要在压缩包里直接双击。
2. 先完全关闭 3ds Max 和 Substance 3D Painter。
3. 双击 `⓪一键安装_v1.8.6.bat`：
   - Max：覆盖旧接收器/导出器，写入 `HX_Sidebar.ms` 和两个 startup 按钮；
   - SP：覆盖 `hx_live` 插件和两个 HX 预设；
   - Unity：把本地包放到 `D:\HXBridge\UnityPackage\com.hx.maxbridge`。
4. 重新打开 3ds Max，左侧应出现 `HX / U3D / SP / 1.8.6` 窄轨。
5. 重新打开 Substance 3D Painter。
6. Unity 新工程第一次：
   `Window` → `Package Manager` → `+` → `Add package from disk...`
   选 `D:\HXBridge\UnityPackage\com.hx.maxbridge\package.json`

只装单端：

- `①仅安装-Max端_v1.8.6.bat`
- `②仅安装-SP端_v1.8.6.bat`
- `③安装到指定-Unity工程_v1.8.6.bat`

## 验证结果

- 在独立的第二个 Max 实例中启动，窄轨正常显示 `HX / U3D / SP / 1.8.6`；
- 点 `U3D`，三行面板正常建出，无报错；
- 点 `SP`，三行面板正常建出，① 展开能显示贴图目录、监听状态、当前纹理集、已绑定数量；
- 勾选行显示 `[X]` / `[ ]`，点击整行可切换，文字不消失；
- 安装脚本在 CHS、ENU、`D:\3dmax\3ds Max 2026` 三个 scripts 目录实际跑通；
- Unity 用临时工程测试，`manifest.json` 正确写入本地包路径。

## 安装后注意

**不要把 `HX_Sidebar.ms` 用「脚本 → 运行脚本」反复加载。** CUI 停靠条在同一个 Max 进程里卸载后无法可靠重建，会出现窄轨消失。换版本请完整关闭 Max 再打开。

## 已知限制

- 侧栏不支持同进程热重载；
- SP 插件更新需要重启 SP；
- Unity 每个新工程第一次仍要用 Package Manager 添加本地包；
- AO 需要 SP 工程先烘焙，桥只负责搬运；
- 独立不透明贴图建议合进 BaseColor 的 Alpha。
