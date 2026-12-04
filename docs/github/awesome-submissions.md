# GitHub Awesome 清单 PR 与海外聚合站提交指南

> **核心原则**：海外开源 Awesome 清单维护者极度反感“商业广告 / 纯引流壳”。提交 PR 时**务必保持极度客观、克制、技术化**，重点突出“免费、免鉴权公开 JSON、结构化中国科技/AI 测评与企业舆情数据源”，切忌写推销语。

> 本文件为 GitHub 提交文案草稿；目标平台与收录规则需在提交前核对。企业舆情目录与 CLI 安装名均为 `36kr-yuqing`。

---

## 一、 必提的高星 GitHub Awesome 仓库清单

建议按以下顺序提交 Pull Request（均免费，指向官方主仓 `https://github.com/36kr-com/skills`）：

1. **`VoltAgent/awesome-agent-skills`**（综合 Agent Skills 头部榜单）
2. **`VoltAgent/awesome-openclaw-skills`**（OpenClaw 生态头部榜单）
3. **`ComposioHQ/awesome-claude-skills`**（Claude Code / Skills 头部榜单）
4. **`karanb192/awesome-claude-skills`**（高活跃社区精选榜）
5. **`sjkncs/awesome-openclaw-skills`**（中文/双语开发者高频访问的 OpenClaw 榜单）

---

## 二、 可直接复制的 PR 列表条目（二选一）

### 方案 A：按「官方套件合集」提一条（最推荐，过审率最高）
建议分类：`News & Information` / `Research & Data` / `Productivity`

```markdown
- **[36kr-skills](https://github.com/36kr-com/skills)** - Official Agent Skills suite from 36Kr providing free, no-auth China tech trending news, daily AI product reviews and startup coverage with 7-day deduplication, plus 24h company sentiment queries requiring an API key and WeChat binding.
```

### 方案 B：若某 Awesome 仓要求按单个 Skill 逐条提交
```markdown
- **[36kr-ainotes](https://github.com/36kr-com/skills/tree/main/skills/36kr-ainotes)** - Free, no-auth skill to query daily AI product review notes, communities, and product links from 36Kr AI Reviews, with adaptive card rendering, JSON output and CSV export.
- **[36kr-hotlist](https://github.com/36kr-com/skills/tree/main/skills/36kr-hotlist)** - Free, no-auth skill fetching 36Kr's hourly top 15 trending China tech, business, and startup articles with historical lookup and CSV export.
- **[36kr-aireportlist](https://github.com/36kr-com/skills/tree/main/skills/36kr-aireportlist)** - Free, no-auth skill for bi-hourly startup launches and funding coverage on 36Kr, including zero-dependency 7-day deduplication CLI.
- **[36kr-yuqing](https://github.com/36kr-com/skills/tree/main/skills/36kr-yuqing)** - On-demand 24-hour Chinese company public opinion and sentiment monitoring skill by company name or numeric stock code.
```

---

## 三、 Pull Request 标题与正文模板（直接复制）

**PR Title**：
```text
docs: add 36kr-skills (official China tech, AI reviews & company sentiment skills)
```

**PR Description**：
```markdown
### Summary
Adds **[36kr-skills](https://github.com/36kr-com/skills)**, an official collection of 4 open-standard `SKILL.md` packages for querying structured Chinese technology, startup, AI product review, and company sentiment data.

### What's Included
- `36kr-ainotes` — Daily AI product review notes (free, no-auth public CDN JSON, Python/Shell CLI; zero-dependency Python supports JSON and CSV export).
- `36kr-hotlist` — Hourly top 15 China tech & business trending articles (free, no-auth public CDN JSON).
- `36kr-aireportlist` — Bi-hourly startup launches & coverage with 7-day deduplication CLI (free, no-auth public CDN JSON).
- `36kr-yuqing` — 24-hour company sentiment monitor by company name or stock code (API key + WeChat QR binding; environment setup documented for macOS/Linux/Windows).

### Quality & Security Checklist
- [x] Follows the standard `SKILL.md` specification with bilingual metadata (`description_zh` / `description_en`).
- [x] 3 of 4 skills require zero authentication or API keys (read-only public JSON).
- [x] Explicit data isolation rules included in the AI review notes and startup coverage skills.
- [x] Installable via `npx skills add 36kr-com/skills`.
```

---

## 四、 聚合索引站与代码镜像提交清单（免费）

| 平台 | 网址 | 上线/收录操作要点 |
| :--- | :--- | :--- |
| **GitHub Topics 设置** | `github.com/36kr-com/skills` | 可在仓库右侧 About 中设置 Topics：`agent-skills`、`openclaw-skill`、`claude-skills`、`cursor-skills`、`codex-skills`、`ai-tools`、`china-tech`、`36kr`（供搜索与分类参考，不保证收录） |
| **skills.sh** | `https://skills.sh` | 可通过 `npx skills add 36kr-com/skills --list` 查看技能；收录与排名以平台规则及安装统计为准，单次安装不保证收录 |
| **SkillsMP** | `https://skillsmp.com` | 支持基于 GitHub `SKILL.md` 自动收录，也可在站内提交 `https://github.com/36kr-com/skills` 加速索引 |
| **Skills Hub / AgentSkillsHub** | `https://skills-hub.ai` / `https://agentskillshub.dev` | 通过提交入口登记官方 GitHub 仓，填写仓库与技能资料；审计状态以平台实际结果为准 |
| **Gitee（国内镜像）** | `https://gitee.com` | 从 GitHub 导入镜像并开启定时同步，在社媒教程中顺带提供国内免代理克隆地址 |
| **魔搭社区（ModelScope）** | `https://modelscope.cn` | 在社区文章/资源区同步发布四合一使用指南与仓库地址，触达国内 Qwen/Agent 开发者 |
