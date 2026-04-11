---
name: translate
description: 将英文 AI 技术博客翻译为中文，默认发布到 Notion，也可写到本地或飞书文档。使用方法：/translate <博客URL> [--local|--lark]
allowed-tools: WebFetch, Bash, Read, Write, Edit, Glob, Grep, mcp__claude_ai_Notion__notion-create-pages, mcp__claude_ai_Notion__notion-update-page, mcp__claude_ai_Notion__notion-search, ReadMcpResourceTool
argument-hint: "<博客文章URL> [--local 写到本地 | --lark 写到飞书文档 | 默认写到 Notion]"
---

# 博客翻译 Skill

将英文 AI 技术博客翻译为高质量中文版本，保留所有图片和格式。

## 输出模式

- **Notion 模式（默认）**：翻译后发布为 Notion 页面，图片使用原始 CDN 链接嵌入
- **飞书模式（--lark）**：当用户在参数中包含 `--lark`（或说"写到飞书"/"发到飞书"等类似表述）时，翻译后通过 `lark-cli` 创建飞书文档，图片通过飞书 `<image>` 标签内联嵌入到正文对应位置
- **本地模式（--local）**：当用户在参数中包含 `--local`（或说"写到本地"/"保存到本地"等类似表述）时，输出到 `posts/{slug}/` 目录，图片下载到本地

## 执行流程

收到用户提供的 URL 后，严格按以下阶段执行：

---

### Phase 0: 输入验证与准备

1. 验证参数是一个有效的 URL（以 `http://` 或 `https://` 开头）
2. 判断输出模式：
   - 如果参数包含 `--local`，或用户明确说"写到本地"/"保存到本地"等，则为**本地模式**
   - 如果参数包含 `--lark`，或用户明确说"写到飞书"/"发到飞书"等，则为**飞书模式**
   - 否则为**Notion 模式**（默认）
3. 从 URL 提取 slug：
   - 取 URL 路径最后一段作为基础 slug
   - 移除非字母数字和连字符的字符
   - 加日期前缀，格式：`YYYY-MM-DD-slug`（使用当天日期）
   - 例如：`https://openai.com/blog/gpt-5` → `2026-03-22-gpt-5`
4. **仅本地模式**：设置输出目录 `posts/{slug}/`，创建 `mkdir -p posts/{slug}/images`
5. 如果本地模式且目录已存在且包含 `index.md`，提醒用户已有翻译，询问是否覆盖

---

### Phase 1: 抓取内容

1. 使用 **WebFetch** 工具抓取博客页面：
   - URL：用户提供的原始 URL
   - prompt：`Return the full article content in markdown format. Preserve ALL headings, lists, code blocks, blockquotes, tables, and images. Images must be in ![alt](url) format with full absolute URLs. Do not summarize or truncate. If the content is behind a paywall or login wall, say "PAYWALL_DETECTED" at the beginning.`
2. 检查返回内容：
   - 如果包含 `PAYWALL_DETECTED`，告知用户该文章可能需要付费，询问是否继续处理已获取的内容
   - 如果内容明显不完整（少于 200 字），警告用户内容可能被截断
   - 如果抓取失败，报告错误并停止

---

### Phase 2: 处理图片

1. 从 Phase 1 获取的 markdown 中，用正则提取所有图片 URL：`!\[.*?\]\((https?://[^)]+)\)`
2. 解码图片真实 URL（如 `/_next/image?url=...` 需要 URL decode 提取实际 CDN 地址）
3. 为每张图片生成安全文件名（序号前缀 + 语义名称 + 扩展名，如 `01-augmented-llm.png`）

**Notion 模式：**
- 保留原始 CDN URL，直接在 markdown 中使用 `![alt](CDN_URL)` 格式
- 无需下载图片到本地

**飞书模式（--lark）：**
- 将 `![alt](CDN_URL)` 转换为飞书 `<image>` 标签格式，保留在正文对应位置：
  ```html
  <image url="CDN_URL" align="center" caption="翻译后的 alt 文本"/>
  ```
- 无需下载图片到本地

**本地模式（--local）：**
- 使用 Bash 执行：`curl -L -s -o "posts/{slug}/images/{filename}" "{url}"`
- 验证下载成功：检查文件大小 > 0
- 建立映射表：`{原始URL} → {本地相对路径}`（格式：`images/{filename}`）
- 下载失败的图片保留原始 URL 作为 fallback
- 汇报下载结果：成功 N 张，失败 M 张

---

### Phase 3: 翻译

在翻译前，先读取翻译规范文件：

```
Read .claude/skills/translate/references/translation-guide.md
```

然后对 Phase 1 获取的 markdown 内容进行翻译，严格遵循翻译规范：

**翻译规则要点：**
- 品牌名、产品名不翻译（OpenAI, GPT-4, Claude 等）
- 通用英文术语不翻译（Transformer, token, RLHF 等）
- AI/ML 专业术语首次出现时加英文括注：微调（Fine-tuning）
- 使用全角中文标点：，。；：？！""''（）——……
- 代码块、公式、命令行内容保持原样不翻译
- 中英文之间加一个半角空格
- 保留原文的标题层级、列表、引用等所有 markdown 结构
- 语气专业清晰，避免翻译腔

**翻译范围：**
- 翻译：正文、标题、图片 alt 文本、表格内容
- 不翻译：代码块、URL、公式、文件路径

---

### Phase 4: 组装输出

根据输出模式选择不同的输出方式：

#### Notion 模式（默认）

1. **准备 Notion Markdown 内容**：
   - 先通过 `ReadMcpResourceTool` 读取 `notion://docs/enhanced-markdown-spec` 获取 Notion Markdown 规范
   - 图片保留原始 CDN URL，使用 `![alt](CDN_URL)` 格式
   - 在文章开头添加一个 callout 块包含元数据（原文链接、作者、日期）
   - 不要在 content 中包含页面标题（Notion 会自动显示 title 属性）

2. **创建 Notion 页面**：
   - 使用 `mcp__claude_ai_Notion__notion-create-pages` 创建页面
   - `title`：`"中文标题 | English Title"`
   - `icon`：🤖
   - `cover`：使用文章第一张图片的 CDN URL
   - `content`：Notion-flavored Markdown 格式的翻译内容

3. **分步写入**（如果内容过长导致创建失败）：
   - 先创建带标题和简短内容的页面
   - 再用 `mcp__claude_ai_Notion__notion-update-page` 的 `replace_content` 命令写入完整内容

#### 飞书模式（--lark）

1. **准备 Markdown 内容**：
   - 图片使用飞书 `<image>` 标签格式（在 Phase 2 中已从 `![alt](url)` 转换），内联在正文对应位置
   - 在文章开头添加元数据信息（原文链接、作者、日期），使用引用块格式
   - 不要在 markdown 中包含页面标题（飞书文档会自动显示 title）

2. **将 Markdown 写入临时文件**：
   - 使用 Write 工具将翻译后的 markdown 内容写入项目目录下的临时文件 `lark-translate-temp.md`

3. **创建飞书文档**：
   - 使用 Bash 执行：`lark-cli docs +create --title "中文标题 | English Title" --markdown @lark-translate-temp.md`
   - 如果用户指定了 `--folder-token` 或 `--wiki-space`，附加对应参数
   - 记录返回的文档 URL 和 token

4. **清理临时文件**：
   - 删除项目目录下的 `lark-translate-temp.md`

5. **失败处理**：
   - 如果 `lark-cli` 命令失败，检查错误信息（认证过期、权限不足等）
   - 提示用户运行 `lark-cli auth login` 重新认证，或回退到本地模式

#### 本地模式（--local）

1. **替换图片路径**：将翻译后 markdown 中的图片 URL 替换为本地相对路径
   - `![alt](https://example.com/img.png)` → `![alt](images/01-img.png)`
   - 下载失败的图片保留原始 URL

2. **写入 index.md**：使用 Write 工具创建 `posts/{slug}/index.md`，包含 YAML frontmatter：
   ```markdown
   ---
   title: "翻译后的中文标题"
   source: "原始URL"
   author: "原文作者（如能获取）"
   date: "原文发布日期（如能获取）"
   translated: "翻译日期 YYYY-MM-DD"
   ---

   {翻译后的正文内容}
   ```

3. **写入 metadata.json**：使用 Write 工具创建 `posts/{slug}/metadata.json`：
   ```json
   {
     "source_url": "原始URL",
     "slug": "slug",
     "title_original": "原文标题",
     "title_translated": "中文标题",
     "author": "作者",
     "date_published": "原文日期或 unknown",
     "date_translated": "YYYY-MM-DD",
     "images": {
       "total": 5,
       "downloaded": 4,
       "failed": ["https://example.com/broken.png"]
     }
   }
   ```

---

### Phase 5: 总结

向用户展示翻译结果摘要：

1. **标题**：显示翻译后的中文标题
2. **输出位置**：
   - Notion 模式：显示 Notion 页面链接
   - 飞书模式：显示飞书文档链接
   - 本地模式：显示 `posts/{slug}/` 目录结构和图片下载情况
3. **内容预览**：显示翻译后文章的前 2-3 段
4. **询问**：是否需要调整翻译内容或术语

---

## 错误处理

| 场景 | 处理方式 |
|------|----------|
| URL 无效 | 提示用户提供有效的 URL |
| WebFetch 失败 | 改用 `curl` 通过 Bash 抓取 HTML，再用 Python/BeautifulSoup 提取正文 |
| 付费墙/登录墙 | 提醒用户，处理已获取的部分内容 |
| 图片下载失败（本地模式） | 保留原始 URL，继续翻译流程 |
| 内容过短/截断 | 警告用户，继续处理已有内容 |
| 目录已存在（本地模式） | 询问是否覆盖 |
| Notion 创建失败 | 尝试分步写入（先创建再 replace_content）；如仍失败，回退到本地模式 |
| 飞书 lark-cli 认证失败 | 提示用户运行 `lark-cli auth login` 重新认证 |
| 飞书文档创建失败 | 检查错误信息，提示用户排查；如仍失败，回退到本地模式 |
