# HX Bridge

当前发布：**v1.7.1**（Max 接收器 v4.14.5 / SP v4.14.5 / Max Unity 导出器 v1.7 / Unity 包 v1.5）

把 3ds Max 里调好的 PBR 材质，一键搬到 Unity，模型拖进场景就是对的颜色、金属度、粗糙度、法线和自发光。

不用在 Unity 里手工连图，也不用记哪个槽对应哪张图。

## 这是什么

三个互相独立的模块，共用一个安装包：

- **Max 端**：在 3ds Max 的物理材质上按槽位挂好贴图，点一下导出，生成 FBX、贴图目录和一份材质清单。
- **Unity 端**：监听工程里的固定目录，读到清单就自动建材质，并把材质绑进 FBX 的材质槽。
- **SP 实时端**：Substance 3D Painter 里画一笔，3ds Max 里近实时更新 BaseColor；全通道导出时再补齐粗糙度、金属度、法线、AO、不透明和发射。
- **安装包**：一个一键安装 bat 加三个单端 bat，双击即装；旧版直接覆盖，不保留备份目录。

## 支持版本

| 平台 | 版本 | 状态 |
|---|---|---|
| 3ds Max | 2026（中文版 / 英文版） | 已验证 |
| 3ds Max | 2024、2025 | 待验证 |
| Unity | 2022.3 LTS | 已验证 |
| Unity | 2021.3 LTS、2023.x、Unity 6 | 待验证 |

未验证的版本不是不能用，是没有跑过完整回归。用之前建议先拿一个小工程试一遍。

## 下载与安装

到右侧 Releases 下载最新版的 `HX_Bridge_1.7.1.zip`，完整解压，别在压缩包里直接双击。

**第一步，一键装 Max + SP + Unity 包**

双击 `⓪一键安装_v1.7.1.bat`。它会：

- 自动找到本机所有 3ds Max 脚本目录，删除旧接收器/旧导出器，写入 v4.14.5 接收器、v1.7 导出器和两个 startup 按钮；
- 自动找到 Substance 3D Painter 用户目录，删除旧 `hx_live` 和旧 HX 预设，写入 v4.14.5 插件和两个导出预设；
- 在 D 盘准备好 Unity 本地包：
  `D:\HXBridge\UnityPackage\com.hx.maxbridge`
  里面放 `package.json` 和 `Editor\HXMaxBridge.cs`。

一键安装不会改任何 Unity 工程，也不会弹 Unity 工程路径。

**第二步，Unity 新工程首次安装**

每个新工程只做一次：

1. 打开 Unity，菜单 `Window` → `Package Manager`
2. 左上角 `+` → `Add package from disk...`
3. 选文件 `D:\HXBridge\UnityPackage\com.hx.maxbridge\package.json`（选文件，不是文件夹）
4. 等编译完成，菜单栏出现 `HX Bridge`

`③安装-Unity端.bat` 是旧方式，会自动改工程 manifest，新流程不要用。

**第三步，立即生效并验证**

安装时 Max 如果正在运行，不用关 Max：菜单「脚本 → 运行脚本...」选包根目录的 `HX_立即生效.ms`，它会当场把当前 Max 内存里的旧按钮覆盖成新版，并直接打开 SP 实时面板。SP 仍需重启。

Max 工具栏如果没有「导出Unity」和「SP实时」，在「自定义 → 自定义用户界面 → 工具栏」的「HX 工具」类别里拖一次即可。

Max 里导出一个带材质的模型，Unity 里看自动生成的材质：基础色、金属度、粗糙度、法线、自发光五个槽都应该有图。

SP 里打开工程，勾选「画笔实时同步」，在 BaseColor 上画一笔；Max 的 SP 实时面板应显示推送序号、张数和耗时。

以后更新：重新双击 `⓪一键安装_v1.7.1.bat` 覆盖 D 盘包，老工程重新打开 Unity 自动生效，不需要再进 Package Manager。

## 它会做什么

Max 端：

- 按槽位读取基础颜色、金属度、粗糙度、AO、法线、发射、不透明七类贴图
- 贴图原路径失效时，按文件名在你指定的根目录里递归找回
- 找不到的逐条记进缺失清单，不静默跳过
- 输出 FBX、贴图副本、`hx_manifest.json` 和导出日志
- 可只导出选中物体，可把贴图内嵌进 FBX

Unity 端：

- 自动创建材质并绑进 FBX 材质槽，不生成预制体
- 金属度与粗糙度合成一张双通道图，R 存金属度、A 存光滑度
- 修正 Max 的 0–255 颜色，避免整片过曝
- 法线按法线贴图类型导入，可调强度
- AO 写入遮蔽槽，发射自动打开发光开关并设实时发光标记
- 双面、平铺与偏移、透明度模式按清单还原

SP 实时端：

- 画笔停笔 1.2 秒自动推 BaseColor，只推当前活动纹理集
- 只推 BaseColor 时不打断笔触；做贴图或烘 AO 时可关掉「画笔实时同步」
- 全通道导出分辨率 512 / 1024 / 2048 / 4096，快速阶段 256 / 512 / 1024
- BaseColor 可写 Opacity 到 A 通道，同时仍单独输出 Opacity
- AO 已烘焙才接，Emission 自动进发射槽

## 常见问题

**模型发白、材质像没挂上**

先确认材质面板里五个槽有没有图。如果 FBX 的 Materials 页被改成 Use External Materials (Legacy)，Unity 会生成一个空心同名材质把桥的材质顶掉。恢复成内嵌即可。

**删了 FBX 之后 Unity 报 missing**

旧版本会生成预制体，删 FBX 会让预制体找不到父级。当前版本不再生成预制体，重导一次就好。

**材质偏蓝、偏亮**

不是贴图错，是金属度高加光滑度高，反射了默认天空盒。加个环境贴图就正常。

**合成图是青色的**

正常。R 存金属度，A 存光滑度，G 与 B 是填充值，Unity 只读 R 和 A。

**自发光不亮**

项目里要有 Bloom 后处理，材质上的 Emission 要勾选，颜色可以拉到 HDR 值。

**Console 提示 Unity 以管理员权限运行**

这是 Unity 自己的提示，和插件无关，不影响导入。

## 卸载与回退

v1.7.1 的安装器是“新版直接覆盖、旧版直接删除”，不保留 `_HX_Backup`。

- Max / SP：重新运行旧版安装包，覆盖回旧脚本即可。
- Unity：在 Package Manager 里选中 `HX Max Bridge` → `Remove`，再 `Add package from disk` 选旧版 `package.json`；工程里不要留 `Assets\Editor\HXMaxBridge.cs` 副本。

## 已知限制

- Unity 没有全局编辑器插件目录；每个新工程第一次要用 Package Manager 添加一次本地包，之后更新共享包自动生效
- AO 不是自动生成的：SP 工程里要有 Ambient Occlusion 通道并烘焙，导出预设才可能生成 AO 文件
- 独立的不透明贴图不会自动挂接。Unity 用主贴图的 Alpha 控制透明，建议在 Substance 3D Painter 导出时把不透明合进 BaseColor 的 Alpha
- 不支持置换
- FBX 本身不携带遮蔽通道，AO 靠清单与独立贴图还原
- 一个工程里任何时刻只能有一份桥脚本：UPM 包一份，`Assets\Editor` 不能再留副本

## 反馈

遇到问题请在 Issues 里说明：Max 版本、Unity 版本、渲染管线、导出日志最后二十行、材质面板截图。信息齐了定位很快。

## 版权

代码与脚本版权归作者所有，未经书面许可不得二次分发或用于商业销售。
