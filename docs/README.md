# KazariPlay 文档索引

- 用户安装与使用：[README](../README.md)。
- 工作约定与按任务阅读入口：[AGENTS](../AGENTS.md)。
- 领域术语：[GLOSSARY](../GLOSSARY.md)；第三方组件与许可证：[THIRD_PARTY](../THIRD_PARTY.md)。

本页按用途列出文档及其适用范围，不维护版本、提交或验收进度副本。进度与证据在对应记录中追溯；历史记录按其时点和产品线理解，不等同于当前实现已通过验收。

## 架构与模块

| 文档 | 用途 |
|---|---|
| [架构总览](ARCHITECTURE.md) | 总体分层、核心对象、关键数据流与生命周期 |
| [后端总览](backend/README.md) | 业务、数据、桥接与工具层的职责和依赖 |
| [core](backend/core.md) | 扫描、身份键、启动、进程、匹配与截图的模块说明 |
| [database](backend/database.md) | 数据结构、迁移机制与持久化边界 |
| [桥接与 UISync](backend/ui-bridge.md) | js_api、任务生命周期、推送事件与前后端边界 |
| [utils](backend/utils.md) | 路径、配置、网络客户端、标题归一化等工具说明 |
| [元数据匹配流程](dev/METADATA_MATCH_FLOW.md) | 候选判断、结果状态、未匹配区与游戏身份来源 |
| [前端总览](frontend/README.md) | 前端架构、构建与内联、全局模型及渲染约定 |
| [前端模块](frontend/modules.md) | 前端模块职责、依赖与关键入口 |
| [前端资源说明](../src/kazari_play/ui/web_assets/README.md) | TypeScript、HTML、CSS 的构建与加载约定 |
| [Overlay 架构](overlay.md) | C++ 截图提示、命名管道协议与 Python 对接 |
| [Overlay 构建](../overlay/README.md) | 工具链、双架构编译、运行与产物隔离 |
| [WebView2 优化](ui/WEBVIEW2_OPTIMIZATION.md) | 启动参数取舍、性能基线与优化原则 |

## 开发与发布

| 文档 | 用途 |
|---|---|
| [工作约束](dev/DEV_RULES.md) | 用户数据保护、修改纪律、验证门禁与提交推送边界 |
| [分支流程](dev/BRANCH_WORKFLOW.md) | 原版与实验产品线的分支协作、同步和数据兼容规则 |
| [测试说明](dev/testing.md) | 测试入口、覆盖范围与改动验证映射 |
| [打包说明](dev/PACKAGING.md) | 构建、隔离数据、发布资产与冻结包验证 |
| [版本策略](dev/VERSIONING.md) | 版本编号、唯一版本来源与历史编号映射 |

## 工作记录与决策

| 文档 | 用途 |
|---|---|
| [CHANGELOG](dev/CHANGELOG.md) | 作者与 AI 的详细工作记录：时间、原因、处理、改动、验证与遗留事项 |
| [RELEASE_NOTES](../RELEASE_NOTES.md) | 面向用户的版本变化、升级事项与已知问题 |
| [ADR 目录](adr/) | 重要决策、备选方案、取舍与后果 |
| [ADR-0001：版本号重新定义](adr/0001-version-renumbering.md) | 版本体系调整的背景与历史编号处理 |
| [ADR-0002：封面模型与本地服务](adr/0002-local-http-cover-service.md) | 单文件封面模型、本地 HTTP 服务、迁移与缓存的设计取舍 |
| [历史问题与仓库决策](dev/DEVELOPMENT_BACKLOG.md) | 审查问题、修复证据、仓库决策与遗留验证记录 |
| [自动更新代码审查](dev/AUTO_UPDATE_CODE_REVIEW_20261014.md) | 更新器缺陷、根因、修复与受控/真实链路演练证据 |
| [前端审查与修复记录](ui/FRONTEND_REVIEW_REPAIR_PLAN_20261011.md) | 前端问题复现、根因、修复及源码 GUI/DPI 等验收边界 |

## 设计方案与历史资料

### 设计与专项分析

| 文档 | 用途 |
|---|---|
| [Windows 自绘窗口与系统主题](plans/WINDOWS_FRAME_THEME_PLAN.md) | 自绘窗口原生行为、DPI、系统主题及高对比度的实施设计与验收边界 |
| [纯白交响曲主题资料核对](ui/MASHIRO_THEME_RESEARCH.md) | 本体秋冬季节、日常环境与宣传视觉的来源、证据边界和设计启示 |
| [自动更新设计](dev/AUTO_UPDATE_DESIGN.md) | 更新源、数据保护、替换/回滚与健康检查的设计依据 |
| [exe 版本资源分析](dev/EXE_VERSION_HINTS.md) | 标题、开发商和引擎线索的样本分析与使用边界 |

### 已实施计划归档

`archive/implemented-plans/` 集中保留主体已落地的计划、设计取舍与实施证据。归档不表示所有候选项已实施或验收全部完成，原有未验证范围继续保留在记录中。

| 文档 | 用途 |
|---|---|
| [更新提速与就绪复用](archive/implemented-plans/AUTO_UPDATE_SPEEDUP_PLAN.md) | 下载通道、缓存复用、性能埋点与更新耗时的设计和演练记录 |
| [主界面设计](archive/implemented-plans/MAIN_UI_REDESIGN_PLAN.md) | 界面结构、交互设计、保护约束与原验收要求 |
| [主页设计](archive/implemented-plans/MAIN_UI_HOME_DESIGN.md) | 主页布局、统计、快捷入口与空库引导的设计和实施记录 |

### 替代技术方案

下列文档保留替代技术路线比较与实施草案，不作为当前分支的构建入口；采用情况需结合原文与对应产品线确认。

| 文档 | 用途 |
|---|---|
| [C++ 重写方案](plans/CPP_REWRITE_PLAN.md) | C++ 全栈重写的路线与取舍 |
| [Tauri 迁移方案](plans/TAURI_MIGRATION_PLAN.md) | Tauri + Python sidecar 的架构草案 |
| [WinHost 实施方案](plans/WINHOST_IMPLEMENTATION_PLAN.md) | C++ WinHost + WebView2 + Python sidecar 的设计与实施步骤 |

### 历史归档

`archive/` 用于追溯开发背景、修复过程与交接证据，不替代当前模块说明。

| 文档 | 用途 |
|---|---|
| [自测反馈交接](archive/TRIAL_FEEDBACK_20261007.md) | 进度面板、取消反馈与匹配文案问题的复现、证据和验收要求 |
| [开发会话记录](archive/SESSION_20261008.md) | 扫描、封面解耦、搜索超时与候选字段勾选的改动记录 |
| [开发运行记录](archive/RUNTIME_20261020.md) | 匹配结果、来源耗时、封面加速与人工确认项的实测记录 |
| [封面下载优化](archive/COVER_DOWNLOAD_OPTIMIZATION.md) | 匹配与封面下载解耦、超时和并发控制的优化背景 |
| [主界面 G0 排查](archive/MAIN_UI_REDESIGN_G0_TRIAGE.md) | 主界面重构的早期基线与实施记录 |
| [UI 优化讨论](archive/UI_OPTIMIZATION_DISCUSSION.md) | 评审证据与候选建议，不自动授权全量实施 |
| [历史 UI 改造计划](archive/UI_REDESIGN_PLAN.md) | 历史 UI 改造的设计与批次记录 |
| [Hook/翻译交接](archive/HOOK_TRANSLATION_HANDOVER.md) | 仅适用于历史与翻译实验产品线，不表示原版提供相关能力 |
| [字幕控制面板交接](archive/UI_REVIEW_CONTROL_PANEL_HANDOVER.md) | 实验字幕控制面板与 UI 审查的历史交接 |
| [C# 迁移草案](archive/MIGRATION_PLAN.md) | Python → C# + WebView2 的历史方案 |
