# 个人博客系统设计文档

> 日期: 2026-05-08  
> 版本: 1.0

---

## 1. 概述

基于 Next.js + TypeScript + MySQL 的全栈个人博客系统。支持 Markdown 文章编辑、标签分类、匿名评论、全文搜索、图片上传、RSS 订阅等完整功能。极简美学设计，关注阅读体验。

---

## 2. 技术栈

| 层面 | 选择 |
|------|------|
| 框架 | Next.js 15（App Router） |
| 语言 | TypeScript |
| 数据库 | MySQL |
| ORM | Prisma |
| 样式 | Tailwind CSS |
| Markdown 编辑器 | @uiw/react-md-editor |
| Markdown 渲染 | react-markdown + remark-gfm + rehype-highlight |
| 图标 | lucide-react |
| 暗色模式 | next-themes |
| 图片存储 | Vercel Blob |
| 部署 | Vercel（MySQL 需 Railway/Aiven 等外部托管） |

---

## 3. 数据库 Schema

### posts
| 列 | 类型 | 说明 |
|----|------|------|
| id | INT AUTO_INCREMENT | 主键 |
| title | VARCHAR(255) NOT NULL | 文章标题 |
| slug | VARCHAR(255) UNIQUE NOT NULL | URL 友好的唯一标识 |
| content | MEDIUMTEXT NOT NULL | Markdown 正文 |
| excerpt | VARCHAR(500) | 文章摘要 |
| coverImage | VARCHAR(500) | 封面图 URL |
| status | ENUM('draft','published') DEFAULT 'draft' | 发布状态 |
| publishedAt | DATETIME | 发布时间 |
| createdAt | DATETIME DEFAULT NOW() | 创建时间 |
| updatedAt | DATETIME | 更新时间 |

### tags
| 列 | 类型 | 说明 |
|----|------|------|
| id | INT AUTO_INCREMENT | 主键 |
| name | VARCHAR(100) UNIQUE NOT NULL | 标签名 |
| slug | VARCHAR(100) UNIQUE NOT NULL | URL 友好标识 |

### post_tags（多对多关联）
| 列 | 类型 | 说明 |
|----|------|------|
| postId | INT FK→posts | 文章 ID |
| tagId | INT FK→tags | 标签 ID |
| PRIMARY KEY (postId, tagId) | | |

### comments
| 列 | 类型 | 说明 |
|----|------|------|
| id | INT AUTO_INCREMENT | 主键 |
| postId | INT FK→posts | 所属文章 |
| authorName | VARCHAR(100) NOT NULL | 评论者昵称 |
| authorEmail | VARCHAR(255) | 评论者邮箱（Gravatar） |
| authorWebsite | VARCHAR(500) | 评论者网站（可选） |
| content | TEXT NOT NULL | 评论内容 |
| createdAt | DATETIME DEFAULT NOW() | 评论时间 |
| isApproved | BOOLEAN DEFAULT TRUE | 审核状态 |
| parentId | INT FK→comments (nullable) | 父评论 ID（支持嵌套回复） |

### 索引
- posts: `FULLTEXT(title, content)` — 全文搜索
- posts: `INDEX(status, publishedAt)` — 已发布文章排序
- comments: `INDEX(postId, createdAt)` — 文章评论查询
- tags: `INDEX(slug)` — 标签查找

---

## 4. 路由设计

### 前台
| 路由 | 页面 | 说明 |
|------|------|------|
| `/` | 首页 | 文章列表（分页），展示最新已发布文章 |
| `/posts/[slug]` | 文章详情 | 正文渲染 + 目录 + 评论区 |
| `/tags/[tag]` | 标签筛选 | 按标签过滤的文章列表 |
| `/search` | 搜索 | `?q=` 参数，全文搜索 |
| `/rss.xml` | RSS 源 | 动态生成 RSS 2.0 XML |
| `/sitemap.xml` | 站点地图 | SEO 用 |

### 后台
| 路由 | 页面 | 说明 |
|------|------|------|
| `/admin` | 仪表盘 | 文章列表，支持草稿/已发布筛选 |
| `/admin/posts/new` | 新建文章 | Markdown 编辑器 |
| `/admin/posts/[id]/edit` | 编辑文章 | 加载已有文章到编辑器 |
| `/admin/tags` | 标签管理 | 标签增删改 |

### API
| 路由 | 方法 | 说明 |
|------|------|------|
| `/api/upload` | POST | 图片上传，返回 URL |
| `/api/comments` | POST | 提交评论 |

---

## 5. 组件架构

### 布局组件
```
RootLayout
├── Header（站点标题、导航、暗色模式切换、搜索入口）
├── Main Content
└── Footer（版权、RSS 链接）
```

### 首页
```
HomePage
├── HeroBanner（可选：最新/置顶文章大卡）
├── PostList
│   └── PostCard × N（标题、摘要、日期、阅读时间、标签）
└── Pagination
```

### 文章详情页
```
PostPage
├── PostHeader（标题、日期、阅读时间、标签、封面图）
├── PostBody
│   ├── TableOfContents（侧栏粘性定位，从标题自动生成）
│   └── MarkdownRenderer（正文渲染 + 代码高亮）
└── CommentSection
    ├── CommentList
    │   └── CommentCard × N（昵称、Gravatar 头像、内容、时间、回复）
    └── CommentForm（昵称、邮箱、网站、内容）
```

### 后台
```
AdminLayout
├── AdminSidebar（导航：文章、新建、标签）
└── Content Area
    ├── PostTable（文章列表：标题、状态、日期、操作）
    ├── PostEditor（Markdown 双栏编辑 + 预览）
    │   ├── TitleInput
    │   ├── TagSelector
    │   ├── CoverImageUpload
    │   ├── MDEditor
    │   ├── SaveDraftButton
    │   └── PublishButton
    └── TagManager（标签列表 + 新增/删除）
```

---

## 6. 数据流

### 文章查询（SSR / ISR）
Server Component → Prisma → MySQL → 渲染 HTML → 返回客户端  
文章详情页使用 `generateStaticParams` + ISR（`revalidate: 60`），让已发布页面定期更新。

### 文章修改（Server Actions）
客户端 MDEditor → Server Action `savePost()` → Prisma → MySQL → `revalidatePath()` 刷新缓存

### 搜索（客户端交互）
客户端 search form → URL query param → Server Component 读取 `?q=` → MySQL FULLTEXT → 渲染结果

### 评论提交（Server Action + revalidate）
客户端 CommentForm → Server Action `addComment()` → Prisma → MySQL → `revalidatePath()` 刷新文章页缓存

### 图片上传（API Route）
客户端拖拽/选择图片 → FormData POST `/api/upload` → 上传到 Vercel Blob → 返回 URL → 插入 Markdown

---

## 7. 功能细节

### 7.1 Markdown 编辑器
- 使用 `@uiw/react-md-editor`
- 工具栏：粗体、斜体、标题、链接、图片、代码块、引用、列表
- 支持 GFM（表格、任务列表、删除线）
- 编辑器作为 Client Component 岛，其余后台页面为 Server Components

### 7.2 图片上传
- 支持拖拽到编辑器区域
- 支持格式：jpg, png, gif, webp, svg
- 文件大小限制：5MB
- 自动生成唯一文件名（UUID + 原始扩展名）
- 存储到 Vercel Blob，返回公开 URL
- 上传后自动插入 Markdown 图片语法到光标位置

### 7.3 全文搜索
- MySQL FULLTEXT INDEX on posts(title, content)
- 搜索页面：输入关键词 → URL 参数 → Server Component 查询
- 结果按相关度排序
- 搜索范围仅限已发布文章

### 7.4 评论系统
- 匿名评论：昵称必填，邮箱可选（用于 Gravatar 头像）
- 支持嵌套回复（parentId 自关联）
- 简单反垃圾：同一 IP 每分钟最多 2 条评论
- 默认自动通过审核（isApproved = true）

### 7.5 RSS
- 路由 `/rss.xml`，动态生成 XML
- 包含最近 20 篇已发布文章
- 每篇包含完整 Markdown 渲染后的 HTML
- 标准 RSS 2.0 格式

### 7.6 SEO
- 每页动态生成 `<title>` 和 `<meta>`（通过 `generateMetadata`）
- Open Graph 标签（标题、描述、封面图、URL）
- 自动生成 `sitemap.xml`
- 结构化数据（Article JSON-LD）

### 7.7 阅读时间
- 中文按 ~300 字符/分钟估算
- 英文按 ~200 单词/分钟估算
- 文章页标题下方展示 "约 X 分钟"

### 7.8 目录导航
- 从 Markdown 标题（H2, H3）自动生成
- 侧栏粘性定位
- IntersectionObserver 高亮当前阅读标题
- 点击标题平滑滚动

### 7.9 暗色模式
- next-themes 实现
- 检测系统偏好，支持手动切换
- 持久化到 localStorage
- 所有组件适配暗色（编辑器、代码块、评论）

---

## 8. 设计风格

### 色调
- 亮色：纯白底 `#fff`，正文 `#1a1a2e`，次要 `#6b7280`
- 暗色：背景 `#0f0f1a`，正文 `#e4e4e7`，次要 `#9ca3af`
- 强调色：`#2563eb`（蓝，用于链接和按钮）
- 代码块背景：浅色 `#f5f5f5`，深色 `#1e1e2e`

### 字体
- 正文：系统字体栈（-apple-system, "Segoe UI", "Noto Sans SC", sans-serif）
- 标题：系统衬线备用（"Noto Serif SC", Georgia, serif）
- 代码："JetBrains Mono", "Fira Code", monospace
- 后续可通过 Google Fonts / 本地字体优化

### 排版
- 文章页最大宽度 720px，居中
- 行高 1.8（中文阅读舒适）
- 段落间距 1.5em
- 首屏标题字号 2.25rem

### 动效
- 链接 hover 下划线过渡
- 卡片 hover 微阴影提拉
- 暗色模式切换丝滑过渡（`transition-colors`）
- 页面间无动画（保持简洁）

---

## 9. 项目结构

```
blogsite/
├── app/
│   ├── layout.tsx                  # 根布局
│   ├── page.tsx                    # 首页
│   ├── not-found.tsx               # 404
│   ├── posts/
│   │   └── [slug]/
│   │       └── page.tsx            # 文章详情
│   ├── tags/
│   │   └── [tag]/
│   │       └── page.tsx            # 标签筛选
│   ├── search/
│   │   └── page.tsx                # 搜索
│   ├── admin/
│   │   ├── layout.tsx              # 后台布局
│   │   ├── page.tsx                # 仪表盘
│   │   ├── posts/
│   │   │   ├── new/
│   │   │   │   └── page.tsx        # 新建文章
│   │   │   └── [id]/
│   │   │       └── edit/
│   │   │           └── page.tsx    # 编辑文章
│   │   └── tags/
│   │       └── page.tsx            # 标签管理
│   ├── rss.xml/
│   │   └── route.ts                # RSS
│   ├── sitemap.xml/
│   │   └── route.ts                # 站点地图
│   └── api/
│       ├── upload/
│       │   └── route.ts            # 图片上传
│       └── comments/
│           └── route.ts            # 评论 API
├── components/
│   ├── layout/
│   │   ├── header.tsx
│   │   └── footer.tsx
│   ├── posts/
│   │   ├── post-card.tsx
│   │   ├── post-list.tsx
│   │   └── markdown-renderer.tsx
│   ├── comments/
│   │   ├── comment-list.tsx
│   │   ├── comment-card.tsx
│   │   └── comment-form.tsx
│   ├── admin/
│   │   ├── post-editor.tsx         # Client Component
│   │   ├── post-table.tsx
│   │   └── tag-manager.tsx
│   ├── search/
│   │   └── search-bar.tsx
│   ├── ui/
│   │   ├── pagination.tsx
│   │   ├── toc.tsx
│   │   ├── theme-toggle.tsx
│   │   └── badge.tsx
│   └── seo/
│       └── json-ld.tsx
├── lib/
│   ├── prisma.ts                   # Prisma client 单例
│   ├── actions.ts                  # Server Actions
│   ├── markdown.ts                 # 渲染 & 阅读时间
│   ├── search.ts                   # 全文搜索
│   ├── rss.ts                      # RSS 生成
│   └── utils.ts                    # 通用工具
├── prisma/
│   └── schema.prisma
├── public/
│   └── images/                     # 静态资源（Logo、Favicon 等）
├── tailwind.config.ts
├── next.config.ts
├── package.json
├── tsconfig.json
└── .env                            # DATABASE_URL
```

---

## 10. 非功能需求

- **性能**：Lighthouse 得分 > 90（首页、文章页）
- **SEO**：所有前台页面 Google 可索引
- **响应式**：移动端/平板/桌面完美适配
- **可维护性**：Prisma 迁移管理，Server Components 模式
- **安全**：Server Actions 服务端校验，SQL 注入由 Prisma 防护，上传限制文件类型和大小

---

## 11. 开发阶段

| 阶段 | 内容 |
|------|------|
| 1. 脚手架 & 配置 | Next.js 项目初始化、Prisma、Tailwind、字体、暗色模式 |
| 2. 数据库 & 数据层 | Schema、迁移、Prisma Client、Server Actions |
| 3. 前台页面 | 首页、文章详情、标签页、搜索页 |
| 4. 后台管理 | 仪表盘、文章编辑器、标签管理 |
| 5. 交互功能 | 评论、搜索、图片上传 |
| 6. 分发 & SEO | RSS、Sitemap、Meta 标签、JSON-LD |
| 7. 打磨 & 部署 | 响应式优化、性能调优、Vercel 部署 |
