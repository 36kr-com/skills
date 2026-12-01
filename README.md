# 36kr Skills · 36氪 Agent Skills

[36氪（36kr）](https://36kr.com) 的 AI Agent 技能集合，提供 **24 小时热榜、科技与创业资讯、自助报道、AI 产品测评笔记、企业舆情日报** 查询。通过 [Skills CLI](https://github.com/vercel-labs/skills) 安装，可供 Claude Code、Codex、Cursor、OpenClaw 等支持 Agent Skills 的助手使用。

Agent skills for **36kr (36氪)**: query trending Chinese tech and startup news, self-service startup coverage, AI product reviews, and company news and public opinion reports. Discover with **find-skills** / `npx skills find`, or install directly from **[36kr-com/skills](https://github.com/36kr-com/skills)**.

## 快速安装 / Installation

需要已安装 Node.js 和 npm（提供 `npx`）；版本要求见 [Skills CLI 文档](https://github.com/vercel-labs/skills#install-a-skill)。

```bash
# 查看仓库内可用技能，不安装
npx skills add 36kr-com/skills --list

# 交互选择技能与目标 Agent
npx skills add 36kr-com/skills

# 安装单个技能
npx skills add 36kr-com/skills --skill 36kr-hotlist
npx skills add 36kr-com/skills --skill 36kr-aireportlist
npx skills add 36kr-com/skills --skill 36kr-ainotes
npx skills add 36kr-com/skills --skill digital-sub

# 安装全部技能（保留引号，避免 Shell 展开星号）
npx skills add 36kr-com/skills --skill '*'
```

默认安装到当前项目；需要跨项目使用时，在命令末尾添加 `-g`。

## 技能目录 / Available Skills

| 技能（安装名） | 功能 / Capability | 相关关键词 / Keywords |
| --- | --- | --- |
| [36kr-hotlist](skills/36kr-hotlist/SKILL.md) | 36氪 24 小时热门文章榜单，每小时更新 / Trending articles | 36氪热榜、今日热榜、科技新闻、创业资讯、hotlist、trending news、tech news、startup news |
| [36kr-aireportlist](skills/36kr-aireportlist/SKILL.md) | 自助报道栏目最新文章，每 2 小时更新 / Self-service startup coverage | 自助报道、AI 寻求报道、创业公司报道、aireport、startup coverage |
| [36kr-ainotes](skills/36kr-ainotes/SKILL.md) | AI 产品测评笔记，每日更新 / AI product reviews | AI 测评、测评笔记、AI 产品评测、36aidianping、ainotes、AI reviews、product reviews |
| [digital-sub（36kr-yuqing）](skills/36kr-yuqing/SKILL.md) | 按企业名称或股票代码查询近 24 小时舆情日报 / Company public opinion reports | 企业舆情、公司新闻、舆情日报、企业全情报订阅、yuqing、company intelligence、public opinion |

企业舆情技能的目录名是 `36kr-yuqing`，当前 `SKILL.md` 中的 `name` 是 **`digital-sub`**。使用 `--skill` 安装时请填写 `digital-sub`。

## 查找技能 / Find Skills

使用 `find-skills` 时，可以直接描述需求和来源，例如：

> 帮我找能查询 36氪热榜、AI 产品测评或企业舆情的技能，优先查看 GitHub 仓库 36kr-com/skills。

也可以通过 Skills CLI 按品牌或技能名搜索：

```bash
npx skills find 36kr
npx skills find 36kr-hotlist
npx skills find 36kr-aireportlist
npx skills find 36kr-ainotes
npx skills find digital-sub
```

搜索结果中请核对来源为 **`36kr-com/skills`**。若暂未搜到，可直接使用上面的 `npx skills add 36kr-com/skills --list` 查看仓库，再按技能名安装。

README 提供用途、关键词和安装入口；仓库内的技能识别依赖各目录的 `SKILL.md`（含 `name`、`description`）。根据 [skills.sh FAQ](https://skills.sh/docs/faq)，榜单收录和排名与用户通过 CLI 安装产生的匿名统计有关，因此更新 README 不代表搜索目录会立即收录或更新排名。

## 使用场景 / Usage Examples

安装后，在支持技能的 Agent 中用自然语言描述需求。

### 36kr-hotlist · 36氪 24 小时热榜

查看热门科技、商业与创业文章，返回排名、标题、作者、发布时间、文章摘要和原文链接。支持按日期查询，每次最多 15 篇。

```text
36氪今天的热榜有什么？
看看今天最火的科技和创业文章。
What's trending on 36kr today?
```

### 36kr-aireportlist · 自助报道

查看创业公司或团队向 36氪寻求报道的栏目文章，返回标题、作者、发布时间和原文链接。支持按日期查询，每次最多 15 篇；用于读取已发布报道。

```text
查一下 36氪最新自助报道。
最近有哪些创业团队的自助报道文章？
Show me the latest self-service startup coverage on 36kr.
```

### 36kr-ainotes · AI 产品测评笔记

查看 [36氪 AI 测评](https://36aidianping.com) 的最新笔记，包含作者、内容摘要、关联产品、圈子和详情链接。支持按日期查询，每次最多 20 篇。

```text
36氪今天有哪些 AI 产品测评笔记？
看看最新的 AI 工具评测。
Show me the latest AI product review notes from 36kr.
```

### digital-sub · 企业舆情日报 / 36kr-yuqing

输入企业名称或不带交易所前缀的纯数字股票代码，查询近 24 小时的企业舆情，展示标题、时间、舆情倾向和详情入口。需要 API Key 和微信扫码绑定；缺少 Key 时，技能会引导申请和绑定。

```text
查询比亚迪近 24 小时的企业舆情。
查看股票代码 002594 对应公司的舆情日报。
Get the company news and public opinion report for BYD over the last 24 hours.
```

## 数据来源与使用条件 / Data Sources

| 技能 | 数据接口 / 文档 | 访问条件 |
| --- | --- | --- |
| `36kr-hotlist` | `https://openclaw.36krcdn.com/media/hotlist/{date}/24h_hot_list.json` · [API 参考](skills/36kr-hotlist/api-reference.md) | GET，无需 API Key |
| `36kr-aireportlist` | `https://openclaw.36krcdn.com/media/aireport/{date}/ai_report_articles.json` · [API 参考](skills/36kr-aireportlist/api-reference.md) | GET，无需 API Key |
| `36kr-ainotes` | `https://openclaw.36krcdn.com/media/ainotes/{date}/ai_notes.json` · [API 参考](skills/36kr-ainotes/api-reference.md) | GET，无需 API Key |
| `digital-sub` | [企业舆情 API 参考](skills/36kr-yuqing/references/api.md) | POST，需要 `kr_skills_api_key` 和微信绑定 |

前三个接口的 `{date}` 格式为 `YYYY-MM-DD`，不指定日期时默认查询当天；若当天数据尚未生成，可能返回 `404` / `NoSuchKey`。各技能的请求方式、结果字段和展示规则以对应文档为准。

## 项目结构 / Repository Structure

```text
skills/
├── 36kr-hotlist/          # 24 小时热榜：SKILL.md、API 文档、示例、Python / Shell 脚本
├── 36kr-aireportlist/     # 自助报道：SKILL.md、API 文档、示例、Python / Shell 脚本
├── 36kr-ainotes/          # AI 测评笔记：SKILL.md、API 文档、示例、Python / Shell 脚本
└── 36kr-yuqing/           # 企业舆情（name: digital-sub）：SKILL.md、references/、agents/
```

## 反馈与贡献 / Feedback & Contributions

欢迎使用和贡献 36氪相关技能。遇到问题或希望增加新技能，可在 [GitHub Issues](https://github.com/36kr-com/skills/issues) 或 36氪 App 的反馈渠道提交需求。

To report an issue or suggest a new skill, use GitHub Issues or the feedback channel in the 36kr App.

## License

MIT
