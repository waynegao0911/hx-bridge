# HX Bridge

当前发布：**v6.14**（Max 侧栏 6.14 / 接收器 v4.15 / SP 4.14.7 / Unity 导出器 v1.8.1 / Unity 包 1.8）

把 3ds Max 里调好的 PBR 材质，一键搬到 Unity，模型拖进场景就是对的颜色、金属度、粗糙度、法线和自发光。

不用在 Unity 里手工连图，也不用记哪个槽对应哪张图。

## 这是什么

三个互相独立的模块，共用一个安装包：

- **Max 端**：左侧常驻一条 HX 窄轨，点 U3D 展开导出面板，点 SP 展开 SP 实时接收面板，点 MAX 展开材质 / 轴心工具面板；
- **Unity 端**：读取 `hx_manifest.json`，自动建材质并绑进 FBX 材质槽；
- **SP 实时端**：Substance 3D Painter 里画一笔，3ds Max 里近实时更新 BaseColor；全通道导出时再补齐粗糙度、金属度、法线、AO、不透明和发射；
- **安装包**：一个一键安装 bat 加分端 bat，双击即装，旧版直接覆盖。

## 支持版本

| 平台 | 版本 | 状态 |
|---|---|---|
| 3ds Max | 2026（中文版 / 英文版） | 已验证 |
| 3ds Max | 2024、2025 | 待验证 |
| Unity | 2022.3 LTS | 已验证 |
| Unity | 2021.3 LTS、2023.x、Unity 6 | 待验证 |

未验证的版本不是不能用，是没有跑过完整回归。用之前建议先拿一个小工程试一遍。

## 包装了什么（v6.14）

- 主包 `HX_Bridge_6.14_一键安装包.zip`：Max / SP / Unity 三端一次装完；
- 分端小包（在主包的 `分端小包\` 里，也单独挂在 Releases 附件上）：
  - `HX_Bridge_6.14_SP端.zip` —— 只装 Substance Painter，附 `安装说明_SP端.txt`
  - `HX_Bridge_6.14_Unity端.zip` —— 只接 Unity 工程，附 `安装说明_Unity端.txt`

窄轨只保留 `MAX / U3D / SP` 三段；AI 建模段（`HX_AI_Build.ms` / `HX_Model.ms`）不在本包里。
## 下载与安装

下载 `HX_Bridge_6.14_一键安装包.zip`（Releases 附件或仓库根目录同名文件），完整解压，别在压缩包里直接双击。

### 安装步骤

1. **先关掉 3ds Max 和 Substance 3D Painter**。安装要覆盖 startup 脚本和 SP 插件，关掉再装最稳。
2. 双击 `⓪一键安装_v6.14.bat`。它会：
   - 自动找到本机 3ds Max 的 `scripts` 目录，清掉旧的 `HX_Sidebar*.ms`、旧接收器、旧导出器；
   - 写入 `HX_Sidebar.ms`（6.14 窄轨，含 MAX 面板）、`HX_UnityExporter_v1.8.ms`、`HX_Live_Receiver_v4.15.ms` 和两个 startup 工具栏按钮；
   - 自动找到 Substance 3D Painter 用户目录，覆盖 `hx_live` 插件和两个 HX 导出预设；
   - 在 D 盘准备 Unity 本地包：
     `D:\HXBridge\UnityPackage\com.hx.maxbridge`
     没有 D 盘时放到 `%LOCALAPPDATA%\HXBridge\UnityPackage\com.hx.maxbridge`。
   - 一键安装**不会改任何 Unity 工程**，也不会弹 Unity 工程路径。
3. **重新打开 3ds Max**。左侧会出现窄轨，显示 `HX / MAX / U3D / SP / 6.14`。
4. **重新打开 Substance 3D Painter**，SP 插件才会加载。
5. Unity 新工程首次使用：
   1. 打开 Unity，菜单 `Window` → `Package Manager`
   2. 左上角 `+` → `Add package from disk...`
   3. 选 `D:\HXBridge\UnityPackage\com.hx.maxbridge\package.json`（选文件，不是文件夹）
   4. 等编译完成，菜单栏出现 `HX Bridge`
6. 验证：Max 里导出一个带材质的模型，Unity 里看自动生成的材质；SP 里画一笔，看 Max 的 SP 面板有没有收到。

### 只装某一端

- `①仅安装-Max端_v6.14.bat`
- `②仅安装-SP端_v6.14.bat`
- `③安装到指定-Unity工程_v6.14.bat`

`③` 会改指定工程的 `Packages\manifest.json`，把 `com.hx.maxbridge` 指向 D 盘本地包。也可以直接把 Unity 工程文件夹拖到 `⓪` 上，效果一样。

### 安装后必看

**不要用「脚本 → 运行脚本」重复加载 `HX_Sidebar.ms` 来热更新。** CUI 停靠条在同一个 Max 进程里卸载后无法可靠重建，会出现窄轨消失。要换版本就完整关掉 Max 再开。

## Max 窄轨怎么用

窄轨默认只占一条很窄的竖条，不展开任何面板。

- 点 `U3D`：右侧展开 U3D 导出面板
- 点 `SP`：右侧展开 SP 接收面板
- 点 `MAX`：右侧展开 MAX 工具面板（一键材质 / 轴心变换 / 批量重命名）
- 再点同一个按钮，或点面板右上角关闭，面板收起，只留下窄轨

二级面板是“列表行 + 点击展开”：

U3D：

- ① Unity 工程目录：工程路径、贴图根目录
- ② 导出设置：文件名称、目标管线、只导出选中物体、FBX 内嵌贴图、完成后打开目录
- ③ 导出与日志：导出到 Unity 工程、仅导出到本地、日志、清空日志、打开上次目录

SP：

- ① 连接状态：贴图目录、监听状态、当前 SP 纹理集、已绑定数量
- ② 接收控制：逐个确认、单个开始、批量开始、停止、解除选中物体绑定
- ③ 运行进度

MAX：

- ① 一键材质：`PBR 材质`（Max 的「PBR 材质（金属/粗糙）」）与 `标准材质`两个按钮，选中几个模型就给几个独立材质球，有材质也覆盖，多维材质保留槽位与顺序
- ② 轴心变换：`底心` / `中心`，只挪轴心不改世界位置
- ③ 批量重命名：一个输入框 + `全部重命名` 按钮，模型 / 材质 / 贴图一起改

勾选项统一显示为：

```text
[X]  已勾选
[ ]  未勾选
```

点整行切换，文字和勾选状态都会保留。

## 批量重命名怎么用

选中模型（框选或 Ctrl 点多选），点 `MAX` → ③，只输入一个名字，点 `全部重命名`：

```text
输入 xx  →  模型 xx_1   材质 xx_mat_1   贴图 xx_tex_1
```

- **序号从 1 开始，不补零**：是 `xx_1`，不是 `xx_01`、`xx_001`
- **下划线不用自己打**：输入框里已固定一个 `_`，写 `xx` 就行；结尾手滑多打的 `_` 会自动去掉，不会出现双下划线
- **三者序号对应**：模型是几号，它的材质、贴图就是几号，进 SP 不会错乱
- 一个材质挂多张贴图：`xx_tex_1_1`、`xx_tex_1_2`
- 多维材质：父 `xx_mat_2`，子 `xx_mat_2_1`、`xx_mat_2_2`
- 模型原本没材质：弹窗问你 `PBR 材质` / `标准材质` / `跳过，只改名`，没得选就跳过，不会自己猜
- 模型有材质但没有贴图：贴图这步自动跳过，只改模型和材质
- 编号按物体名排序，不按框选顺序，同一批模型点几次结果都一样
- 只改名，不动文件：贴图路径和位图对象都不变
- 支持 Ctrl+Z 整批撤销；再点一次会重新从 1 开始，建议一次选全要改的模型再点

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

**装完后左侧没有 HX 窄轨**

先确认 Max 是**完全退出后重新打开**的，不是只关了场景窗口。还不行就看 `scripts\startup` 下是不是同时存在多个 `HX_Sidebar*.ms`；只保留一个 `HX_Sidebar.ms`，再重启 Max。不要用「运行脚本」反复加载侧栏。

**点 U3D 或 SP 报“调用需要函数或类，得到的是 undefined”**

1.8.6 已修掉。原因见 `RELEASE_v1.8.6.md`：侧栏启动时后端符号还没加载，被编译成隐式局部变量。若仍出现，说明 `scripts` 目录里还混着旧版导出器/接收器，重新跑一次 `①仅安装-Max端_v6.14.bat`。

**点「全部重命名」没反应，或只有模型改了、材质贴图没变**

三种可能：输入框是空的（至少要有一个名字）；选中的模型确实没材质且弹窗里点了「跳过」；加载的是旧版侧栏。先确认 Max 里 `MAX` 面板 ③ 有输入框和 `全部重命名` 按钮，没有就是旧版，重跑 `①仅安装-Max端_v6.14.bat` 并完全关闭 Max 再开。

**重命名把名字改乱了想恢复**

`Ctrl+Z` 整批撤销，一次操作就是一步撤销。别用「编辑 → 撤销」以外的办法改回去，位图对象名和文件路径都没有被动过。

**勾选框看不到勾、点不动**

1.8.6 改成 `[X] / [ ] + 文字` 的整行按钮，点整行即可切换；如果还是白框，说明加载的是旧侧栏，确认 startup 里只有 1.8.6 的 `HX_Sidebar.ms`。

**点 U3D/SP 面板先在屏幕中间闪一下**

1.8.6 已改成按窄轨位置定位，不再先创建在屏幕中心。仍闪说明是旧版侧栏。

**重启 Max 报“HX_Sidebar.ms 第 182 行 undefined”**

1.9.1 已修。根因是 `HXSidebar_ClosePanel` 在 `HXSidebar_SetAccel` 定义之前调用它，且没有提前声明 global。1.9.1 在文件顶部加了 `global HXSidebar_SetAccel`，并把函数名和所有调用统一。若还报错，说明加载的是旧 `HX_Sidebar.ms`，重新跑 `①仅安装-Max端_v6.14.bat`，完全关闭 Max 再打开。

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

v6.14 安装器覆盖前会留备份：Max 侧栏存成 `HX_Sidebar.ms.bakprev<时间>`，SP 插件目录改名成 `hx_live.bak<时间>`，都不删。

- Max / SP：重新运行旧版安装包覆盖即可。
- Max 回退上一版：把 `scripts\startup` 里的 `HX_Sidebar.ms.bakprev<时间>` 改名回 `HX_Sidebar.ms`，完全关闭再重开 Max。
- Unity：在 Package Manager 里选中 `HX Max Bridge` → `Remove`，再 `Add package from disk` 选旧版 `package.json`；工程里不要留 `Assets\Editor\HXMaxBridge.cs` 副本。

## 已知限制

- 侧栏不支持同进程热重载，换版本必须重开 3ds Max
- Unity 没有全局编辑器插件目录；每个新工程第一次要用 Package Manager 添加一次本地包，之后更新共享包自动生效
- AO 不是自动生成的：SP 工程里要有 Ambient Occlusion 通道并烘焙，导出预设才可能生成 AO 文件
- 独立的不透明贴图不会自动挂接。Unity 用主贴图的 Alpha 控制透明，建议在 Substance 3D Painter 导出时把不透明合进 BaseColor 的 Alpha
- 不支持置换
- FBX 本身不携带遮蔽通道，AO 靠清单与独立贴图还原
- 一个工程里任何时刻只能有一份桥脚本：UPM 包一份，`Assets\Editor` 不能再留副本
- Unity 材质跟随工程实际渲染管线：Built-in 工程里即使 Max 选 URP，也会回退 Standard，不会把工程改成 URP
- 不要手动把 HX 生成材质的 shader 从 Standard / Autodesk Interactive 切成 URP Lit；Unity 不会自动迁移贴图属性，会出现 `_BaseMap` 为空、材质变白

## 反馈

遇到问题请在 Issues 里说明：Max 版本、Unity 版本、渲染管线、导出日志最后二十行、材质面板截图。信息齐了定位很快。

## 版权

代码与脚本版权归作者所有，未经书面许可不得二次分发或用于商业销售。
