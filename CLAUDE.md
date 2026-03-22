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
/translate <博客URL>
```

## 规则

- 翻译规范见 `.claude/skills/translate/references/translation-guide.md`
- 图片必须下载到本地 `images/` 目录，不依赖外部链接
- 每篇文章输出为独立目录，包含 index.md + images/ + metadata.json
