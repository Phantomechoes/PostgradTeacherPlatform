# 考研专业课师资供应平台

仓库名：`PostgradTeacherPlatform`

这是一个面向考研专业课的师资供应平台。当前目标不是马上做出完整小程序，而是先建立一个可以长期维护的 GitHub 工程底座，再按阶段补上后端、数据库、内部管理后台和小程序骨架。

GitHub 是本项目的唯一事实源：代码、Issue、文档和状态都以本仓库为准。

- 仓库地址：<https://github.com/Phantomechoes/PostgradTeacherPlatform>
- 产品版本：V0.1 Foundation
- 当前最近完成 Sprint：Sprint 2 — 上岸生基础师资库
- Sprint 0：Done
- Sprint 1：Done
- Sprint 2：Done
- 当前正在进行：暂无业务任务；现有业务功能开发暂停
- 当前阶段：调研准备（提纲正在校准，正式结论尚未形成）
- 下一业务 Sprint：未获批准
- 当前主要开发机：macOS；已验证本地环境：macOS / Windows；CI：Linux

## 现在做到哪一步

当前阶段：Sprint 0、Sprint 1、Sprint 2 均已 **Done**。项目处于调研准备阶段，现有业务功能开发暂停。调研提纲正在校准，正式调研结论尚未形成。正式调研/访谈尚未启动，启动需 Owner 单独批准。下一业务 Sprint 未获批准。未经 Owner 批准，不进入 Sprint 3，不实现 Public Teacher API / S2-04，也不开始新的业务开发。

Sprint 0（已完成）：

| 编号 | 内容 | 状态 |
|---|---|---|
| S0-01 | 仓库起步：目录、说明文档、协作规范、Issue/PR 模板 | Done |
| S0-02 | 后端骨架：FastAPI、健康检查、测试与代码检查 | Done |
| S0-03 | 数据库：PostgreSQL、SQLAlchemy、Alembic | Done |
| S0-04 | 内部管理后台骨架 | Done |
| S0-05 | 持续集成（CI） | Done |

Sprint 1（已完成）：

| 编号 | 内容 | 状态 |
|---|---|---|
| S1-01 | 主数据 Schema（School / College / Major / AdmissionCatalog / Direction / ExamSubject） | Done（PR #14 / `a46a09c`） |
| S1-02 | 只读主数据 API | Done（PR #16 / `936d11f`） |
| S1-03A | Stable Master Data Admin API | Done |
| S1-03B | AdmissionCatalog Admin API | Done |
| S1-03C | Admin Web Master Data UI | Done（Issue #31 / PR #32） |
| S1-04 | 导入 / 种子数据 | Done（Issue #35 / PR #36） |

Sprint 2（已完成）：

| 编号 | 内容 | 状态 |
|---|---|---|
| S2-01 | Teacher Data Schema | Done |
| S2-02 | Teacher Admin API | Done |
| S2-03 | Teacher Admin Web | Done |

更细的进度见 [`PROJECT_STATUS.md`](./PROJECT_STATUS.md)。

只读 API 合同见 [`docs/api/s1-02-master-data-read-api.md`](./docs/api/s1-02-master-data-read-api.md)。

S1-04 导入合同见 [`docs/import/s1-04-import-format.md`](./docs/import/s1-04-import-format.md)。学习文档见 [`docs/learning/s1-04-master-data-import-and-seed.md`](./docs/learning/s1-04-master-data-import-and-seed.md)。本地 CLI 在 `backend/` 下运行 `uv run --locked python -m app.importer data/seeds/devseed.json`（默认 dry-run）。这是 localhost development tooling，不是生产摄取管道。

## 现在还没有什么

请先按这个预期来看仓库，避免误以为已经可以运行业务系统：

- 已有 FastAPI、PostgreSQL / SQLAlchemy / Alembic；当前 Alembic head `695107900fc3`
- 已有 Sprint 1 Master Data：Public Read API、Admin API、Admin Web、导入 / seed
- 已有 Teacher foundation schema、Teacher Admin API、Teacher Admin Web
- 仍没有 auth / login
- 仍没有 Public Teacher API
- 仍没有可运行的微信小程序工程
- 仍没有 payment、commission、automatic matching、student selection、完整机构端、完整考研生端、IM

这些不是遗漏，而是按冻结的 V0.1 边界，有意留到后续 Sprint。

## 当前仓库里有什么

根目录说明已落地。`backend/` 含 Master Data 与 Teacher Admin API。`admin-web/` 含 Master Data 与 Teacher Admin Web。`miniprogram/` 仍只有占位 README，尚未初始化可运行工程。

现在可以直接阅读：

| 文件 | 用途 |
|---|---|
| [`README.md`](./README.md) | 项目入口，说明现在到哪一步 |
| [`AGENTS.md`](./AGENTS.md) | Codex 每次任务必读的仓库操作规范 |
| [`PROJECT_STATUS.md`](./PROJECT_STATUS.md) | 当前 Sprint、进行中任务和阻塞项 |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | 如何开 Issue、开分支、提 Pull Request |
| [`CHANGELOG.md`](./CHANGELOG.md) | 版本变化记录 |
| [工程规范 V0.3](./docs/product/开发前工程规范_V0.3.md) | 工程规范入口，经 Owner 批准并合并到 `main` 后生效 |
| [工程规范 V0.2](./docs/product/开发前工程规范_V0.2.md) | V0.3 生效前适用的冻结基线 |
| [`docs/product/开发前工程规范_V0.1.md`](./docs/product/开发前工程规范_V0.1.md) | 历史工程规范（V0.1，已由 V0.2 supersede） |
| [`docs/product/DECISIONS_PENDING.md`](./docs/product/DECISIONS_PENDING.md) | 调研尚未确认、禁止写死的事项 |
| [`docs/api/s1-02-master-data-read-api.md`](./docs/api/s1-02-master-data-read-api.md) | S1-02 只读主数据 API 合同 |
| [`docs/import/s1-04-import-format.md`](./docs/import/s1-04-import-format.md) | S1-04 JSON 导入合同 |
| [`docs/learning/s1-04-master-data-import-and-seed.md`](./docs/learning/s1-04-master-data-import-and-seed.md) | S1-04 导入学习文档 |
| [`docs/api/s2-02-teacher-admin-api.md`](./docs/api/s2-02-teacher-admin-api.md) | S2-02 Teacher Admin API 合同 |
| [`docs/learning/s2-01-teacher-data-schema.md`](./docs/learning/s2-01-teacher-data-schema.md) | S2-01 师资 Schema 学习文档 |
| [`docs/learning/s2-02-teacher-admin-api.md`](./docs/learning/s2-02-teacher-admin-api.md) | S2-02 Teacher Admin API 学习文档 |
| [`docs/learning/s2-03-teacher-admin-web.md`](./docs/learning/s2-03-teacher-admin-web.md) | S2-03 Teacher Admin Web 学习文档 |
| [`.gitignore`](./.gitignore) | 哪些文件不允许提交到 GitHub |
| [`.editorconfig`](./.editorconfig) | 统一编辑器的缩进和换行 |
| [`.github/ISSUE_TEMPLATE/development_task.md`](./.github/ISSUE_TEMPLATE/development_task.md) | 开发任务 Issue 模板 |
| [`.github/ISSUE_TEMPLATE/bug_report.md`](./.github/ISSUE_TEMPLATE/bug_report.md) | 缺陷报告 Issue 模板 |
| [`.github/pull_request_template.md`](./.github/pull_request_template.md) | Pull Request 审查模板 |

## 当前目录结构（骨架已建立）

以下结构来自已冻结的工程规范。`backend/` 已可运行 FastAPI、主数据与 Teacher Admin API；`admin-web/` 已可在本地维护主数据与师资；小程序仍只有占位说明，尚未初始化可运行工程：

```text
PostgradTeacherPlatform/
├─ backend/            后端（Master Data + Teacher Admin API）
├─ admin-web/          内部管理后台（Master Data + Teacher Admin Web）
├─ miniprogram/        微信小程序（仍只有占位 README / 尚未初始化可运行工程）
├─ docs/               产品、调研、架构、数据库、API、学习文档
│  ├─ product/         工程规范与待决策事项
│  ├─ database/        主数据 Schema 设计
│  ├─ api/             只读 API 与 Admin API 合同
│  ├─ import/          S1-04 导入合同
│  └─ learning/        给负责人看的学习文档
├─ scripts/            可选平台辅助脚本（非核心开发流程）
├─ .github/            Issue / PR 模板与 CI
├─ AGENTS.md
├─ README.md
├─ PROJECT_STATUS.md
├─ CONTRIBUTING.md
├─ CHANGELOG.md
├─ .gitignore
└─ .editorconfig
```

不在本任务中新增 `docs/governance/` 或其他治理类目录。

## 当前技术栈（已冻结）

这些选择已经冻结。S0-02 已落地 Python 3.12 + uv + 最小 FastAPI（`GET /health`）。S0-03 已落地 SQLAlchemy 2.x、Alembic 与本机 PostgreSQL 18.x 连接。S0-04 已落地 React + TypeScript + Vite + Ant Design 骨架。S1-01 已落地 7 张主数据表。小程序尚未落地：

- 后端：Python 3.12、FastAPI、SQLAlchemy 2.x、Alembic、Pydantic、PostgreSQL、pytest、Ruff
- 管理后台：React、TypeScript、Vite、Ant Design、pnpm、ESLint、Prettier
- 小程序：微信原生小程序、TypeScript、TDesign Miniprogram
- 当前主要开发机：macOS Apple Silicon
- 已验证本地环境：macOS 原生、Windows 原生
- CI：Linux / GitHub Actions

## 本地开发如何开始

1. 用 Git 打开本仓库，开发时不要直接改 `main`。当前任务以 [`PROJECT_STATUS.md`](./PROJECT_STATUS.md) 和 GitHub Issue 为准。
2. 先读本文件和 [`PROJECT_STATUS.md`](./PROJECT_STATUS.md)。
3. 启动后端、配置 `.env`、跑 migration / pytest / Ruff：见 [`backend/README.md`](./backend/README.md)。
4. 启动管理后台、跑 lint / build：见 [`admin-web/README.md`](./admin-web/README.md)。需要同时启动 backend。
5. 若要提需求或改代码，按 [`CONTRIBUTING.md`](./CONTRIBUTING.md) 先开 GitHub Issue，再开对应分支。
6. 不要把 `.env`、密码、Token 或真实数据库口令提交进仓库。

macOS / Windows 的安装差异写在各模块 README，不在根 README 堆细节。

小程序当前仍不能启动。

## 协作原则（摘要）

Codex 负责主要开发执行。ChatGPT 辅助产品规划，审查技术方案、检查点交付和 PR。Owner 作最终产品决策，批准开发、负责验收并决定是否批准合并。

- 先解释，再修改；一个任务一个分支；`main` 始终保持稳定。
- 原则上：没有 GitHub Issue，不开发。
- 调研尚未确认的业务规则不得写死。被阻塞的事项统一记入 [`docs/product/DECISIONS_PENDING.md`](./docs/product/DECISIONS_PENDING.md)。
- Codex 默认逐检查点汇报并等待 Owner 明确批准。未经批准不得修改文件、提交或 push。针对单个 Issue 的一次性执行授权按工程规范 §6.3 办理。

完整规则见 [仓库操作规范](./AGENTS.md) 与 [工程规范 V0.3](./docs/product/开发前工程规范_V0.3.md)。
