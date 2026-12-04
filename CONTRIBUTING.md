# 如何参与本项目

Codex 负责主要开发执行。ChatGPT 辅助产品规划、技术方案审查、Checkpoint Review 和 PR Review。Owner 作最终产品决策，批准开发、负责验收并决定是否批准合并。

完整工程规范见 [V0.3](./docs/product/开发前工程规范_V0.3.md)，经 Owner 批准并合并到 `main` 后生效。Codex 的仓库操作规范见 [`AGENTS.md`](./AGENTS.md)。
调研尚未确认的事项：[`docs/product/DECISIONS_PENDING.md`](./docs/product/DECISIONS_PENDING.md)。

当前 Sprint 与当前任务以 [`PROJECT_STATUS.md`](./PROJECT_STATUS.md) 和 GitHub Issue 为准。不要把某个 Issue 写进本文件。

## 必须遵守的原则

1. GitHub 是唯一事实源。
2. 不要直接在 `main` 上开发。`main` 必须始终可理解、可回滚。
3. 原则上：**没有 GitHub Issue，不开发。**
4. 一个 Issue 对应一个主要分支、一个可验收目标。
5. 先解释，再修改。未经项目负责人明确回复“开始 / 继续 / 按方案做”，不得改文件、安装依赖、提交、push 或执行数据库变更。
6. 调研尚未确认的业务规则不得写死。
7. 不要把 `.env`、密码、Token、真实数据库口令或未授权敏感资料提交进仓库。

按工程规范 §6.3，普通任务默认拆成 2～5 个检查点。Codex 在每个检查点停止、汇报并等待 Owner 明确批准继续。只有 Owner 针对具体 Issue 单独明确授权一次性完成，才可在该 Issue 已批准范围内连续执行。此授权不包含自行合并 PR、扩大范围或启动下一 Sprint。

## 开始一个任务前

Codex 先读根 `AGENTS.md`、适用的目录规则和 `PROJECT_STATUS.md`，再核对 Git、当前 Issue 及相关文档。Git 检查包括：

```text
git status
git branch --show-current
git log -5 --oneline
git remote -v
git fetch
```

确认：

- 当前不在 `main` 上开发；
- 工作区没有来源不明的未提交修改；
- 即将修改的内容属于当前 Issue。

若发现未知未提交修改：**立即停止，不得覆盖。**

## Issue

新工作先开 GitHub Issue。开发任务使用 [`.github/ISSUE_TEMPLATE/development_task.md`](./.github/ISSUE_TEMPLATE/development_task.md)；真实缺陷使用 [`.github/ISSUE_TEMPLATE/bug_report.md`](./.github/ISSUE_TEMPLATE/bug_report.md)。Issue 至少写清：

- 背景
- 当前阶段依据（为什么现在可以做，是否受调研阻塞）
- 目标
- 明确不做的事
- 验收条件
- 影响范围：backend / admin-web / miniprogram / database / docs / ci
- 负责人验收后应理解的 3 件事

当前被调研阻塞、禁止擅自正式开发的内容包括：支付、佣金结算、自动推荐、完整机构端、完整考研生端、学生选师、试听、换师、SLA 正式规则、合同/发票、IM、自动抓取个人联系方式。  
这些事项统一记入 [`docs/product/DECISIONS_PENDING.md`](./docs/product/DECISIONS_PENDING.md)。

## 分支

只保留长期稳定主分支：`main`。

功能分支命名：

```text
feature/<issue-id>-<short-name>
fix/<issue-id>-<short-name>
docs/<issue-id>-<short-name>
chore/<issue-id>-<short-name>
```

示例：

```text
chore/s0-01-repository-bootstrap
feature/21-school-model
fix/34-school-search
docs/40-interview-v1
```

发现新的独立问题，应新建 Issue 和新分支，不要在当前 PR 里顺手扩大范围。

## 提交说明

采用简化 Conventional Commits：

```text
feat: ...
fix: ...
docs: ...
test: ...
refactor: ...
chore: ...
ci: ...
```

禁止无意义信息，例如 `update`、`change`、`fix stuff`。

未经项目负责人明确批准，禁止：

- 直接提交 `main`
- `git push --force`
- `git reset --hard`
- 改写历史
- 删除未知分支
- 覆盖他人工作
- 由 Codex 自行合并 Pull Request

## Pull Request

每个 PR 必须对应一个 Issue。开 PR 时使用 [`.github/pull_request_template.md`](./.github/pull_request_template.md)。PR 至少写清：

- 对应 Issue
- 做了什么，为什么这么做
- 本次明确没有做什么
- 修改了哪些文件
- 数据库 / API 有没有变化
- 如何在本地手工验收（如有平台差异，分 macOS / Windows 写；不要求每个 PR 在两台机器上都人工跑）
- 自动测试的真实命令和结果（没有测试时如实写“本阶段无自动测试”）
- 项目负责人需要理解的 3 个概念
- 风险与已知限制

代码完成不等于任务完成。还需要文档、解释、负责人验收，以及批准后的合并。

## 本地开发注意

当前主要开发机是 macOS。正式支持 macOS 原生与 Windows 原生。CI 使用 Linux。

### 通用

- 文本文件使用 UTF-8；换行与缩进以 [`.editorconfig`](./.editorconfig) 为准。
- 本地密钥只放在 `.env`，仓库只提交 `.env.example`。真实数据库口令不得进入 Git / Issue / PR。
- uv 管理 Python 3.12，并按 `backend/uv.lock` 管理后端依赖。VS Code 选择本项目独立的 `backend/.venv` 解释器，不使用系统 Python、Anaconda 或其他科研项目的虚拟环境。
- 管理后台使用 Node.js 24 + Corepack 管理的 pnpm 12.4；不要用 `npm install -g pnpm`。
- FastAPI / SQLAlchemy / Alembic 使用应用角色 `postgrad_teacher_platform_app`，不要使用 `postgres` 超级用户作为日常 `DATABASE_URL`。
- 核心流程优先：`git`、`uv`、`pnpm`、`alembic`、`pytest`、`ruff`。不要把平台专用绝对路径或平台专用 shell 写成唯一实现。

### macOS

- Owner 的 macOS 开发机使用 Homebrew 安装 Git、GitHub CLI、PostgreSQL 18、Node.js 24 和 uv，并用 Homebrew 管理本机 PostgreSQL 服务。其他开发者可选用满足版本约束的安装方式。项目运行不要求 Homebrew。
- zsh 可作为 shell，不是核心要求。
- 不要把 `/Users/<username>/` 或 `/opt/homebrew` 写进仓库文档当强制路径。

### Windows

- 使用 Git for Windows；允许原生 PowerShell。
- 不把 WSL 或容器当成当前前提。
- Windows PostgreSQL 的服务名、`.exe` 路径以本机安装为准；文档中的 `E:\...` 只是某台已验收机器的示例，不是强制路径。

## 当前阶段不要做的事

当前任务范围以 [`PROJECT_STATUS.md`](./PROJECT_STATUS.md) 和对应 GitHub Issue 为准。未经批准不要开始下一 Sprint 或扩大 Issue。

Sprint 0、Sprint 1、Sprint 2 已完成。现有业务功能开发暂停。项目处于调研准备阶段：调研提纲正在校准，正式调研结论尚未形成。下一业务 Sprint 未获批准，必须依据调研结果，通过 Planning 审查并取得 Owner 明确批准后才能启动。

默认不要开始：

- 未在当前 Issue 范围内的业务功能
- Sprint 3、S2-04、Public Teacher API，以及任何新的业务开发
- 爬虫、支付、推荐、选师；真实招生数据导入仍须负责人另开决策（S1-04 的合成导入工具已经完成）
- CD / Docker / E2E / branch protection
- 被调研阻塞的业务功能
- 在 PostgreSQL Workbench 里手工 CREATE / ALTER / DROP 替代 Alembic
