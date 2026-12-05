# Sigma-with-Wiki

> 本项目使用 AI 创作，请仔细甄别。

一个**知识库驱动的 1-on-1 AI 导师**，以通用 Agent Skill 的形式组织。先把网页、PDF 或笔记转化为可复用的 Markdown 学习 wiki，再从 wiki 中取教材进行苏格拉底式教学，最后把误解、掌握度和复习计划写回 wiki，形成 **知识 → 教学 → 沉淀** 的闭环。

设计来源：

- [BV1eRR9B2Eie](https://www.bilibili.com/video/BV1eRR9B2Eie/)
- [Sigma SKILL](https://github.com/sanyuan0704/sanyuan-skills/blob/main/skills/sigma)
- [Karpathy's LLM Wiki Pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)

## 通用化改造

当前版本（1.1.0）按通用 Agent Skill 规范重构，主要变化：

- **标准 frontmatter**：只保留 `name`、`description`、`license`、`metadata`，移除 Hermes 专属的 `platforms` 等字段。
- **渐进式披露**：`SKILL.md` 只保留路由、核心约束和快速流程；详细步骤下沉到 `references/`。
- **工具能力抽象**：不再硬编码 `web_extract`、`search_files`、`read_file` 等工具名，改为「能力契约 + 宿主映射」。
- **可配置输出路径**：`WIKI_ROOT` 默认 `./sigma-wiki/`，兼容原 `$WIKI` 变量。
- **自然语言可触发**：斜杠命令只是别名；没有命令机制的宿主可用自然语言完成同样流程。
- **英文入口 + 多语言教学**：`SKILL.md` 使用英文以提升跨模型兼容性；教学内容仍按 `--lang` 或用户语言输出。
- **修复悬空引用**：移除了原 `SKILL.md` 中指向不存在的 `doc/` 目录的说明。

## 核心流程

```text
                  ┌──────────────────────────────────────┐
                  │         Sigma-with-Wiki              │
                  │                                      │
  /wiki <action>  │                     /study <topic>   │
       │          │                         │            │
       ▼          │                         ▼            │
  ┌────────┐      │                   ┌────────────┐     │
  │ Ingest │      │                   │ 读取 Wiki  │     │
  │   ↓    │      │                   │    ↓       │     │
  │ Simple │      │                   │ 诊断       │     │
  │   ↓    │      │                   │    ↓       │     │
  │Teaching│──────┼────→              │ Roadmap    │     │
  └────────┘      │                   │    ↓       │     │
                  │                   │ 教学循环    │     │
                  │                   │    ↓       │     │
                  │                   │ 沉淀回写    │     │
                  │                   └────────────┘     │
                  └──────────────────────────────────────┘
```

## 功能特性

### 知识库（`/wiki`）

- **Ingest** — 从 URL、PDF、本地文件摄取源材料，按 SHA-256 去重，原文存入不可变的 `raw/`。
- **自动 Teachify** — 将条目级 `simple` 知识转化为完整教学页，含讲解、示例、误解、边界情况和至少 3 道练习题。
- **Query** — 优先用简单知识回答；追问时再引用教学页的深度内容。
- **Search** — 返回文件路径和匹配行片段，排除 `raw/`。
- **Lint** — 检查孤儿页、死链、索引完整性、标签合规、教学完整性、误解引用等。

### 教学（`/study`）

- **概念依赖展开** — 从教学页的 `Related Teaching Pages` 递归展开，去重后按拓扑顺序教学。
- **苏格拉底式提问** — 不直接给答案，卡住时问更小的问题。
- **掌握度门控** — 按「正确性、解释力、新场景应用、概念区分」四维评分，单题 ≥3/4 且整体 ≥80% 才进阶。
- **误解追踪** — 用反例让学习者自己发现矛盾；必须能说出旧模型错在哪才算解决。
- **交错练习与间隔重复** — 旧概念混入新题；复习间隔 1d→2d→4d→8d→16d→32d。
- **学习沉淀** — 会话结束写回 `session.md`、误解库和学习者画像。

## 仓库结构

```text
sigma-with-wiki/
├── SKILL.md                        # 精简入口：路由、核心约束、快速流程
├── README.md                       # 本文件
├── references/
│   ├── workflows.md                # ingest / teachify / query / search / lint / study / resume
│   ├── data-model.md               # 目录契约、页面 schema、概念依赖算法
│   ├── host-compatibility.md       # 工具能力映射与降级策略
│   ├── pedagogy.md                 # Bloom 2-Sigma、提问法、评分、误解、间隔重复
│   ├── html-templates.md           # roadmap / summary / visuals 模板
│   └── excalidraw.md               # 概念图元素与配色
```

学习产出统一写入当前工作目录下的 `sigma-wiki/`，结构见 `references/data-model.md`。

## 快速开始

```text
# 1. 摄取源材料（自动 teachify）
/wiki ingest https://example.com/python-decorators

# 2. 查询已有知识
/wiki query Python 装饰器是什么？

# 3. 开始学习
/study python-decorators

# 4. 恢复上次学习
/study python-decorators --resume
```

没有斜杠命令的宿主可以直接说：

```text
把这篇 https://example.com/python-decorators 加进我的学习 wiki，然后教我 Python 装饰器。
```

## 命令参考

### `/wiki <action> [args]`

| 子命令 | 示例 | 说明 |
|--------|------|------|
| `ingest` | `/wiki ingest <url> [<url> ...]` | 摄取一个或多个 URL 或本地文件 |
| `teachify` | `/wiki teachify python-decorators` | 将 simple 知识转化为教学知识 |
| `query` | `/wiki query 闭包是什么？` | 查询知识库并合成回答 |
| `search` | `/wiki search closure` | 返回文件路径和匹配行片段 |
| `lint` | `/wiki lint` | 知识库健康检查 |

### `/study <topic> [options]`

| 用法 | 说明 |
|------|------|
| `/study <topic>` | 启动新教学会话 |
| `/study <topic> --level beginner\|intermediate\|advanced` | 指定起始水平 |
| `/study <topic> --lang <code>` | 指定教学语言 |
| `/study <topic> --resume` | 恢复已有会话并执行间隔复习 |

## 安装

把整个目录放到宿主扫描的 skills 目录，确保文件夹名与 `name` 一致：

```bash
# Codex
cp -r sigma-with-wiki "${CODEX_HOME:-$HOME/.codex}/skills/"

# Claude Code
cp -r sigma-with-wiki ~/.claude/skills/

# Hermes
cp -r sigma-with-wiki ~/.hermes/skills/
```

Windows PowerShell：

```powershell
Copy-Item -Recurse sigma-with-wiki "$env:USERPROFILE\.codex\skills\"
```

安装后由宿主根据 `name` 和 `description` 自动发现。Codex 可用 `$sigma-with-wiki` 显式调用；Claude Code 可用 `/sigma-with-wiki`；Hermes 可用 `/wiki` 和 `/study`。

## 兼容性

| 能力 | 必需性 | 常见实现 |
|------|--------|----------|
| 获取 URL 内容 | URL 摄取必需 | `web_extract`、`WebFetch`、fetch 工具、`curl` |
| 读写文件 | 必需 | `read_file` / `write_file`、Read / Write、shell |
| 列目录与搜索 | 必需 | `search_files`、Grep / Glob、`rg` |
| 向学习者提问 | 必需 | 结构化提问工具或普通对话 |
| 执行 shell | 可选 | `terminal`、Bash、PowerShell |
| 打开浏览器 | 可选 | `open`、`xdg-open`、`start` |
| 生成图片 | 可选 | `image_gen` 或图像模型；不可用时改用 HTML/SVG |

缺少可选能力时按 `references/host-compatibility.md` 降级，不阻塞会话。缺少 URL 获取能力时，可让用户粘贴内容或保存为本地文件。

## 与原始 skills 的关系

| Skill | 输出目录 | 说明 |
|-------|----------|------|
| `sigma`（原） | `sigma/` | 独立的苏格拉底导师，不依赖知识库 |
| `llm-wiki`（原） | `~/wiki/` | 独立的知识库管理，不含教学功能 |
| **`sigma-with-wiki`（本）** | **`./sigma-wiki/`** | **知识库驱动的教学系统（推荐）** |

三个 skill 可同时安装，目录互不重叠。

## 参考

- [Bloom's 2-Sigma Effect (Bloom, 1984)](https://doi.org/10.3102/0013189X013006004)
- [Karpathy's LLM Wiki Pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- [Sigma Tutor（原 skill）](https://github.com/sanyuan0704/sanyuan-skills/blob/main/skills/sigma)
- [BV1eRR9B2Eie](https://www.bilibili.com/video/BV1eRR9B2Eie/)

## License

MIT
