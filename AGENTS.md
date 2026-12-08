# AGENTS.md — PuaSE 仓库指引

## 这个仓库是什么
- **Agent 配置仓库，不是普通代码库。** `PuaSE.md`、`PuaSE-protocol.md`、`subagent/**/*.md` 是**运行时 Agent 配置**（被 `install.py` 装进 OpenCode 后生效），改动会直接改变 Agent 行为——不要当作文档"润色"。
- 全仓必须是**简体中文**（`description`、注释、说明一律中文）。
- 仓库本体**无测试 / lint / 构建**；唯一可构建产物是 `website/`。

## 不可违反的配置约束
- frontmatter 的 `name` / `description` / `mode` / `model` / `temperature` **禁止修改**。
- `permissions: any` 仅 `PuaSE.md`（`mode: primary`）；子 Agent 一律 `mode: subagent`，无 `permissions` 字段。
- `developer/*.md` 在 frontmatter 后紧跟 `<HARD-GATE>` 标签。
- 子 Agent `.md` 末尾普遍为 `### 交付后`（多带 `(TODO)`）；`PuaSE.md` 无此后缀。
- **未经用户明确允许，禁止 `git commit` / `git push`。**

## 安装与生效
- `python install.py` 复制 `PuaSE.md` + `PuaSE-protocol.md` + `subagent/**` 到 OpenCode agents 目录（默认 `~/.config/opencode/agents/PuaSE`）。
- 选项：`--no-prompt`（纯复制）、`--target <dir>`。
- **改源码 `.md` 后必须重跑 `install.py` 才生效。**

## 目录与文件要点
- `PuaSE.md` — 编排主文件（决策骨架）。分节为 **§1–§5、§7，无 §6**；文中/他处出现的 `§6.x`（如 §6.4）均为过时引用。
- `PuaSE-protocol.md` — 详细协议（§A–§L），**仅在异常场景按需读取**。
- `subagent/` — **17 个子 Agent**：`architect`（`architect-full.md` 是其 full 模式）、`code-reviewer`、`documenter`、`explore`、`quality-inspector`、`reflector`、`developer/`（go/rust/csharp/java/python/cpp/web）、`dba/`（mysql/oracle/postgresql）、`security/security-expert`。
  - ⚠️ `explore` 未登记在 `docs/AGENT_LIST.md` / `PuaSE.md` 表 / README，属**已知漂移**（文档写 16，实为 17）。
- `website/` — 唯一的真实代码：Vite 6 静态站，`base: '/PuaSE/'`。
- `.PuaSE/improvement-track.md` — reflector 复盘追加的改进项；Agent **不得据此自行改行为**（由用户决定）。

## 增删子 Agent（必读）
- 需**同步四处一起提交**：`PuaSE.md` 的 subagents 表、`docs/AGENT_LIST.md`、`README.md`、`docs/PROJECT_STRUCTURE.md`。
- 文档引用类修复（如改章节号）默认先**全仓 grep 旧串**，列出命中文件再决定范围。

## website 命令（在 `website/` 内执行）
- `npm ci`（用 `website/package-lock.json`）· `npm run dev` · `npm run build`（→ `dist/`）· `npm run preview`
- CI：Node 20。`.github/workflows/build.yml` 仅在改动 `website/**` 的 push/PR 时构建校验；`deploy.yml` 在 main push 或 `v*.*.*` tag 部署到 `gh-pages`（tag → `/PuaSE/versions/<tag>/`）。

## 不要做
- 不要在本仓库创建 `opencode.json`（用户侧配置，不跟踪）；本仓库无 `CLAUDE.md` / `.cursorrules`。
- 不要假设 `docs/specs|plans|superpowers|kpi`、`.PuaSE`、`website/dist` 已入库——它们被 `.gitignore` 忽略（本地可能存在）。
