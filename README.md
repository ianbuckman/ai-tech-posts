# AI Tech Posts

英文 AI 技术博客的高质量中文翻译。由 Claude Code 驱动，自动抓取、翻译并发布。

## 已翻译文章

| 日期 | 文章 | 来源 | 发布位置 |
|------|------|------|----------|
| 2026-04-11 | 长时间运行智能体的高效框架 | [Anthropic](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) | [飞书文档](https://www.feishu.cn/docx/PPXpd36bRoR0DexLhmecBnUYnCb) |
| 2026-03-22 | [构建高效的智能体](posts/2026-03-22-building-effective-agents/index.md) | [Anthropic](https://www.anthropic.com/engineering/building-effective-agents) | 本地 |

## 使用方式

本项目通过 [Claude Code](https://claude.com/claude-code) 的 `/translate` skill 运行：

```
/translate <博客URL>           # 翻译并发布到 Notion（默认）
/translate <博客URL> --lark    # 翻译并发布到飞书文档
/translate <博客URL> --local   # 翻译并保存到本地 posts/ 目录
```

## 项目结构

```
ai_tech_posts/
├── posts/                          # 翻译后的文章
│   └── {YYYY-MM-DD}-{slug}/
│       ├── index.md                # 中文译文（含 YAML frontmatter）
│       ├── images/                 # 本地化图片
│       └── metadata.json           # 元数据
├── .claude/skills/translate/       # 翻译 skill 定义
│   ├── SKILL.md                    # 工作流（抓取→图片→翻译→发布）
│   └── references/
│       └── translation-guide.md    # 翻译规范（术语表、标点、语气）
└── CLAUDE.md                       # 项目规则
```

## 翻译规范

- 品牌名、产品名保留英文（OpenAI, GPT-4, Claude 等）
- AI/ML 术语首次出现加英文括注：智能体（Agent）
- 全角中文标点，中英文间加空格
- 代码块、公式保持原样
- 语气专业清晰，避免翻译腔

完整规范见 [translation-guide.md](.claude/skills/translate/references/translation-guide.md)。

## License

翻译内容版权归原作者所有，本项目仅供学习交流。
