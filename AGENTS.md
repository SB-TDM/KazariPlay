# AGENTS.md — KazariPlay

## 项目与边界

Windows 视觉小说库管理与启动工具；Python 3.11 + pywebview + SQLite，TypeScript 前端，独立 C++ overlay 提供截图 toast。

- `main` / `develop` 为无翻译原版；翻译、Hook、AI 字幕实验保留在 `feature/hook-translation`，不整分支合入原版，不混用两版生成物。
- 保护用户数据库、配置、封面和截图；旧实验字段与配置作为不执行的兼容数据保留。自动元数据匹配保留用户评分。

## 开始任务

修改、构建、打包或提交前，先读 [工作约束](docs/dev/DEV_RULES.md)：数据保护、破坏性操作、验证门禁、提交与推送边界、代码联动规则在此维护。

按任务阅读相关文档和代码；跨模块时再扩大范围：

| 任务 | 阅读入口 |
|---|---|
| 总体架构、跨模块数据流 | [架构总览](docs/ARCHITECTURE.md) |
| 扫描、判重、启动、进程与截图 | [core](docs/backend/core.md)；标题归一化与身份键联动另读 [utils](docs/backend/utils.md) |
| 元数据匹配、来源与候选 | [core](docs/backend/core.md)、[匹配流程](docs/dev/METADATA_MATCH_FLOW.md)；沿 `src/kazari_play/core/metadata/` 的既有分层修改 |
| 数据库、迁移、持久化 | [database](docs/backend/database.md) |
| js_api、任务生命周期、后端刷新 | [桥接与 UISync](docs/backend/ui-bridge.md) |
| 前端交互、构建与内联 | [前端总览](docs/frontend/README.md)，按需查 [模块说明](docs/frontend/modules.md) |
| 封面存储与本地服务 | [封面模型与服务决策](docs/adr/0002-local-http-cover-service.md)，结合 `core/media/cover_store.py`、`ui/services/cover_service.py`（均位于 `src/kazari_play/`） |
| C++ overlay、管道协议与编译 | [overlay 架构](docs/overlay.md)、[构建说明](overlay/README.md) |
| 自动更新、替换与回滚 | [更新设计](docs/dev/AUTO_UPDATE_DESIGN.md)、[提速与就绪复用](docs/dev/AUTO_UPDATE_SPEEDUP_PLAN.md)，结合 `src/kazari_play/utils/update/` |
| 打包、发布、版本规则 | [打包说明](docs/dev/PACKAGING.md)、[版本策略](docs/dev/VERSIONING.md) |

- 改动对应的验证命令见 [测试说明](docs/dev/testing.md)。其他文档按 [文档索引](docs/README.md) 定位。
- 分支同步与旧数据兼容规则见 [分支流程](docs/dev/BRANCH_WORKFLOW.md)。分支、remote 和工作区状态用 Git 现场核对；版本读取 `src/kazari_play/version.py`。
- 文档中的历史进度、计划和验收记录按其记录时点理解；修改前结合相关实现与测试核对行为。

## 从源码运行

需要 Windows、Python 3.11、Node.js/npm 和 WebView2。在工作区根目录执行：

```bash
pip install -r requirements.txt
npm --prefix src/kazari_play/ui/web_assets ci
npm --prefix src/kazari_play/ui/web_assets run build
python src/kazari_play/main.py
```

前端源码在 `src/kazari_play/ui/web_assets/ts/`；`js/` 是编译产物。类型检查、模块登记和编译门禁按工作约束执行。Overlay 双架构构建与隔离自测包按上表对应说明执行。

## 收尾与文档维护

- 每次任务收尾，在 [CHANGELOG](docs/dev/CHANGELOG.md) 按实际时间追加详细工作记录：原因、处理过程、具体改动、验证结果和未完成项；关键失败尝试与暂缓原因可一并记录。旧记录保留当时事实。
- 模块文档维护当前职责、关键数据流、接口、约束和测试入口；机制或边界变化时更新，保留必要定位线索，不逐函数复刻实现。
- 工作约定或阅读入口变化时更新本文件；文档索引维护导航，不重复记录功能进度。普通任务无需同步更新 BACKLOG 或历史计划。
- [RELEASE_NOTES](RELEASE_NOTES.md) 在发版时按实际发布范围整理面向用户的说明，与日常 CHANGELOG 分工维护。
