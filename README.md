# 电工学习笔记

基于 Hugo + [hugo-book](https://github.com/alex-shpak/hugo-book) 主题的中文电工学习笔记站。

## 快速开始

```bash
git clone https://github.com/tooplick/Electric-study-note.git
cd Electric-study-note
```

## 本地开发

### 环境要求

| 依赖 | 版本 |
|------|------|
| Hugo | extended **0.163.3** | 
| Git | 近期版本即可 |

### 预览

```bash
hugo server -D      # -D 包含草稿；默认 http://localhost:1313
```


### 构建

```bash
hugo --gc --minify    # 产物在 public/，提交前必须零错误、零告警
```

### 验证

改了排版或图片后，起 `hugo server` 用 Chrome 无头模式截图核对页面，确认图文对齐、无溢出、无失效图片：

```bash
chrome --headless=new --window-size=1400,3000 --screenshot=page.png http://localhost:1313/docs/basic/
```

删过图片的话，再 `grep` 一遍确认没有残留引用。

## 部署

本站部署在 Cloudflare Pages，配置见 [`wrangler.toml`](./wrangler.toml)。

### Cloudflare Pages 自动部署

在 Cloudflare Pages 中连接 GitHub 仓库，并设置：

| 配置项 | 值 |
|------|------|
| 构建命令 | `hugo --gc --minify` |
| 输出目录 | `public` |
| Hugo 版本 | `0.163.3` |

推送到生产分支后，Cloudflare Pages 会自动构建并发布。

### Wrangler 手动部署

先完成 Cloudflare 登录，再构建并发布 `public/`：

```bash
npx wrangler login
hugo --gc --minify
npx wrangler pages deploy public --project-name studynote
```

## 贡献指南

### 内容规范

- 中文全角标点；术语用「」标注，如「左开右闭」；关键结论加粗。
- 标题层级照现有序号写法：`## 一、结构与触点`、`### 1. 两线制`。
- 对比、参数、接线对应关系用 Markdown 表格；操作步骤用有序列表。
- 电气图形优先用**教材原图截图**，统一放 `static/images/book/`，按内容命名（如 `relay-symbols.webp`）；**位图一律用 webp**，不要 png / jpg；文件名一律用英文，链接显示文字与实际文件名一致。手绘 SVG 只在教材没有对应图时使用。
- 写法固定为 `![图的说明](/images/... "标题")`，说明里写清教材图号。
- 图还没备好时，在原位置留提示：`> 图片待补充：教材图 12-32 热过载继电器图形符号（…）。`
- 交叉链接用站内绝对路径，不带 `.md`：`[继电器](/docs/components/relay/)`。
- 待办写 `> [!NOTE] 待整理`（GitHub 风格提示块），别用 HTML。

### 新增页面

1. 在对应章节目录下建 `页面名/index.md`（或直接建 `页面名.md`）。
2. front matter 至少包含 `title`、`weight`；`weight` 决定侧边栏顺序，同级按 10 递增（10、20、30），插页用中间值（15、25）。
3. 写完本地 `hugo server -D` 预览，确认图文对齐、无溢出、无失效图片。

