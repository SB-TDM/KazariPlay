# Windows 自绘窗口原生化与系统主题

关联：[Issue #1](https://github.com/SB-TDM/KazariPlay/issues/1) 第 2、3 项。

本文是实施设计，不是当前功能说明或验收记录。实施经过与结果追加到 [CHANGELOG](../dev/CHANGELOG.md)；落地后在相关模块说明维护当前机制，避免多处同步进度。

## 1. 范围与已确认方向

- 保留现有 HTML/CSS 自绘标题栏、品牌区、窗口按钮和普通亮暗配色；不切回系统标题栏，不重做内容区布局。
- 把拖拽、边缘缩放、贴靠和窗口状态交给 Windows；不再靠页面连续鼠标坐标模拟原生窗口行为。
- 主题在现有配置与 Settings 链路中增加 `system`，区分用户模式和实际显示；补系统变化及高对比度适配。
- 本轮不做安装器、签名、AppUserModelID、单实例、热键/托盘/通知，不修改扫描、匹配、启动、截图等游戏业务或更新替换流程，不顺带调整 WebView2 启动参数。
- 沿用 Python + pywebview + TypeScript；不迁移 C++/Tauri，不自动升级依赖。需要依赖变更时先说明必要性和影响。

## 2. 源码与既有约束

| 部分 | 当前机制与必须保护的内容 |
|---|---|
| `src/kazari_play/main.py` | `frameless=True`、`easy_drag=False`；主屏 `GetSystemMetrics` 定初始大小；主题在 HTML 组装时注入首帧 |
| `ui/web_assets/index.html`、`css/global/titlebar.css` | 自绘标题栏及三个可键盘操作的按钮；外观保留 |
| `ui/web_assets/ts/window.ts`、`ui/web_bridge.py` | JS 连续鼠标坐标与后端 move/resize；按钮 `aria-label`、后端 `_maximized` 各自猜测最大化状态，需由原生状态替代 |
| `ui/web_assets/ts/settings-theme.ts`、`settings.ts` | 主题即时保存；其他字段按保存快照提交。加载/保存有会话与迟到响应保护，扩展时保留 |
| `ui/services/config_service.py`、`utils/infra/config.py` | 配置唯一持久化入口；保留旧配置、未知字段处理和保存失败语义 |
| `ui/sync.py`、`ui/web_assets/ts/state.ts` | 后端推送统一经 UISync → `window.__app`，不另建窗口/主题推送链路 |

上表中 `ui/`、`utils/` 路径均相对 `src/kazari_play/`。

既有设计与验证边界：[主界面设计](../archive/implemented-plans/MAIN_UI_REDESIGN_PLAN.md)、[前端修复记录](../ui/FRONTEND_REVIEW_REPAIR_PLAN_20261011.md) 的 FR-03/FR-06 与 §6.2、[前端总览](../frontend/README.md)、[桥接说明](../backend/ui-bridge.md)。旧视觉改造中的文件范围限制只适用于当时任务，不阻止本次经确认的原生窗口改动。

核对的 pywebview 6.2.1 提供 `window.native`、窗口创建与最大化/还原事件。其 WinForms 实现使用 `AutoScaleMode.Dpi`、按窗口 DPI 转换尺寸，并调用旧 `SetProcessDPIAware`；不能仅增加一份 manifest 就假定跨屏处理已正确。

## 3. 自绘外观与原生行为

### 3.1 平台逻辑集中管理

在现有 `ui/` 分层内集中封装 Windows 窗口行为，桥只转发窗口意图。挂接、句柄生命周期、消息处理和解绑在同一处；不把 ctypes/WndProc 逻辑扩散到各桥方法或前端。

- 通过真实 native Form 获取自身窗口句柄；使用指针宽度正确的 HWND、WPARAM、LPARAM、LRESULT，避免截断 64 位句柄。
- 原生挂接与控件访问在窗口所属 GUI 线程执行；不能假定 pywebview 的普通事件回调都在 GUI 线程。
- 保留消息回调引用，处理窗口句柄重建、关闭与解绑；未处理消息交回原过程。
- WndProc 内只处理即时原生状态，不同步等待 JS/桥响应；前端更新经既有 UISync 排队，防止跨线程重入与死锁。
- 原生挂接失败明确记录并中止本阶段验收，不静默切回旧 JS 拖拽链路伪装成功。

### 3.2 命中、贴靠与按钮

- 原生窗口保持允许缩放、最小化、最大化和系统菜单所需样式；用 `WM_NCCALCSIZE` 等处理自绘客户区，避免叠出第二条系统标题栏。
- `WM_NCHITTEST` 为标题空白区返回 `HTCAPTION`，边缘/角返回系统缩放命中值，最大化按钮区域返回 `HTMAXBUTTON`；DWM 消息按官方自定义框架流程处理。
- 拖动、双击标题栏、Win+方向键、Win+Z、最大化按钮悬停/点击各自只有一个动作入口，避免原生非客户区与 DOM click 重复触发。
- 自绘按钮的 hover/pressed、键盘操作和可访问名称要与真实命中一致，不能为了 Snap 菜单放弃已有按钮交互。
- 标题栏/按钮热区以实际 DOM 几何与窗口 DPI 换算，不在 Python 另抄 `40px`/`46px` 等 CSS 尺寸；跨屏、布局变化后更新。屏幕坐标支持负值，CSS px 与物理 px 明确转换。

**实施前置验证：**WebView2 的子窗口可能先接收命中消息。必须在真实 pywebview 窗口验证消息路由、父窗口原生行为和最大化悬停菜单；不能只在父 WndProc 写 `HTMAXBUTTON` 就宣称可用。需要利用框架/WebView2 支持或处理实际消息路由时，先以隔离窗口验证，不能无依据遍历、修改其他进程 HWND。

### 3.3 状态与删减

- 窗口是否最大化以系统状态为准；系统操作后也要同步。贴靠的普通窗口不能被误当成最大化。
- 前端仅显示系统状态并发出意图；`aria-label` 不再决定动作，桥不再保存独立 `_maximized` 事实。
- 原生路径验证通过后移除 `.resizer` DOM/CSS、`bindResize`、连续 `windowMoveDrag`/`windowResize` 等旧链路及无调用方法、类型和测试桩，不保留两套并行控制。
- 复用现有任务/资源退出清理，原生解绑不改变关闭按钮的产品语义，本轮不改为关闭到托盘。

## 4. DPI、工作区与窗口尺寸

- 冻结 EXE 显式声明 PerMonitorV2；保留所需兼容性、权限与 common controls manifest 内容，不覆盖为只含 DPI 的残缺 manifest。
- 源码启动在创建任何 HWND 前设置并核验 DPI 上下文；若上下文已由宿主锁定，报告实际模式，不能把设置失败记为成功。主窗口与 Overlay 分别核验，后者已有 PMv2 不代表主窗口完成。
- 初始窗口使用选定启动显示器的工作区与 DPI，避免主屏尺寸配合 pywebview 再次缩放。明确 API 的逻辑/物理坐标，窗口初始大小和最小尺寸保持在可用工作区内。
- 跨屏 `WM_DPICHANGED` 的推荐矩形由窗口封装与 WinForms 协调应用一次，避免漏处理或双重缩放；更新边框命中厚度和自绘热区。最大化不遮挡任务栏，也覆盖自动隐藏任务栏场景。

**尺寸约束需先测量再确定：**现有最小 `900×620` 会阻碍部分半屏/三列贴靠，不能仅接入 Snap 菜单就宣称所有布局可用。先测 100/150/200% 与常见工作区；如要降低最小宽度，需说明搜索、命令区、设置弹窗与卡片布局变化并确认范围。不直接取消最小尺寸或隐藏操作按钮来通过验收。

## 5. 主题：模式与显示分离

| 信息 | 归属 |
|---|---|
| `theme = system / light / dark` | 用户偏好，沿用配置键与即时持久化链路 |
| 实际 light/dark | 按用户模式及 Windows `AppsUseLightTheme` 解析，供首帧与运行时渲染，不写回覆盖用户模式 |
| 高对比度/系统颜色 | 系统可访问性状态，运行时读取并监听，不作为新的用户主题副本保存 |

- 旧用户已保存的 `light`/`dark` 不自动改成 `system`；新用户默认 `system`。普通设置保存不把解析后的颜色覆盖回偏好。
- 设置页在原主题卡中增加“跟随系统”，选择即保存；关闭设置不撤销主题。侧栏现有快速亮暗切换仍表示手动选择，回到系统模式通过设置页完成。
- 首帧由同一套解析规则生成，避免先亮后暗；Windows 设置改变后，无需重启或重开设置。仅跟随模式响应亮暗变化，手动模式保持选择。
- 运行时通知与配置读取共享状态归属，保留 FR-03/FR-06 的迟到配置、保存快照和关闭/重开保护。保存失败反馈真实结果，非法主题不持久化。
- 高对比度启用时优先遵循系统颜色；使用 `forced-colors` 与系统色处理必要边界、焦点、选中态和原生表单，退出后恢复所选模式。覆盖自绘标题栏和模态，不滥用 `forced-color-adjust:none`。
- 普通模式保留已有品牌渐变和用户已确认的配色；本任务不做全局审美或主题重设计。监听在关闭时释放，不引入轮询整个配置文件的平行状态链路。

## 6. 实施顺序与退出条件

| 阶段 | 退出条件 |
|---|---|
| 原生接缝验证 | 隔离的真实 pywebview 窗口确认 GUI 线程挂接、WebView2 命中路由、拖拽/边缘缩放/最大化悬停可行，关闭无残留；同时记录窗口/DPI/工作区与最小尺寸问题 |
| 窗口接入 | 自绘外观不变；系统状态同步；旧鼠标几何链路移除；源码与冻结主进程 DPI 行为有实际证据 |
| 系统主题接入 | 三态选择、首帧、实时系统变化、高对比度、旧配置兼容和保存失败/乱序用例通过 |
| 集成验收 | 下表适用场景有环境、提交、步骤、实际结果和未验证边界；相关模块说明及 CHANGELOG 已更新 |

实际进度只记 CHANGELOG。未经实机验证的能力不填已验收；第 2、3 项完成也不自动关闭 Issue #1。

## 7. 验证

| 层次 | 必测内容 |
|---|---|
| Python 定向测试 | 命中优先级、按钮/边缘、负坐标、100/125/150/200% 换算、工作区与最大化几何；主题模式解析、系统通知、非法值/保存失败、关闭解绑；Win32 依赖隔离，正常与拒绝路径均覆盖 |
| 前端定向测试 | 最大化显示由系统事实驱动；按钮不从文案推断状态；无重复点击；三态主题、跟随/手动切换、旧配置迟到、保存逆序、高对比度切换不改偏好 |
| 既有门禁 | typecheck、build、`verify_frontend.py`、`test_classic_boundary.py`、`test_ui_sync.py`、桥契约/前端回归及 Python 语法检查；新增测试按现有独立脚本模式接入 |
| Windows 源码 GUI | 拖拽、双击、八方向缩放、Alt+Space/Alt+F4、任务栏操作、最小化/还原与按钮显示；Snap 悬停/Win+Z/Win+方向键；首帧与运行时系统主题/高对比度；真实隔离数据，不触碰用户游戏库 |
| 跨环境与冻结包 | Windows 10/11，100/125/150/200%，异 DPI 双屏/负坐标屏、贴靠↔最大化↔还原、任务栏与自动隐藏；确认 EXE manifest 与实际 HWND DPI 上下文，不以浏览器 viewport 模拟替代 |

本机缺少 Python 3.11、依赖、双屏或其他系统时明确记录未验证项；不修改用户系统主题/DPI、重启 Explorer 或修改真实配置来凑验证结果。需要系统设置变更的场景由用户配合或在隔离测试环境验证。

## 8. 核验资料

- pywebview 6.2.1：[WinForms 实现](https://github.com/r0x0r/pywebview/blob/6.2.1/webview/platforms/winforms.py)、[窗口事件](https://github.com/r0x0r/pywebview/blob/6.2.1/webview/event.py)、[WebView2 适配](https://github.com/r0x0r/pywebview/blob/6.2.1/webview/platforms/edgechromium.py)。针对项目固定依赖核验，不推定更新版本行为。
- Microsoft：[自定义 DWM 框架](https://learn.microsoft.com/en-us/windows/win32/dwm/customframe)、[自绘最大化按钮与 Snap](https://learn.microsoft.com/en-us/windows/apps/desktop/modernize/ui/apply-snap-layout-menu)、[进程 DPI 声明](https://learn.microsoft.com/en-us/windows/win32/hidpi/setting-the-default-dpi-awareness-for-a-process)、[WM_DPICHANGED](https://learn.microsoft.com/en-us/windows/win32/hidpi/wm-dpichanged)。
