# AI Tech Posts

英文 AI 技术博客的中文翻译项目。

## 项目结构

- `posts/` — 翻译后的文章，每篇一个目录 `{日期}-{slug}/`
  - `index.md` — 翻译后的中文 markdown
  - `images/` — 本地化的图片
  - `metadata.json` — 元数据（源 URL、翻译日期等）
- `.claude/skills/translate/` — 翻译 skill 定义

## 使用方式

```
/translate <博客URL>              # 默认发布到 Notion
/translate <博客URL> --lark       # 发布到飞书文档
/translate <博客URL> --local      # 写到本地 posts/ 目录
```

## 规则

- 翻译规范见 `.claude/skills/translate/references/translation-guide.md`
- 本地模式：图片下载到 `images/` 目录，每篇文章输出为独立目录（index.md + images/ + metadata.json）
- Notion/飞书模式：图片使用原始 CDN 链接嵌入
- 飞书模式依赖 `lark-cli`，需先通过 `lark-cli auth login` 完成认证
