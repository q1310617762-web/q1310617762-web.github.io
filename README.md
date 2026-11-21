# 我的个人博客

一个基于 **Astro 5 + Tailwind CSS 4** 的静态个人博客。内容用 Markdown 编写，构建产物是纯静态文件，加载快、SEO 友好、可免费托管。

线上地址：<https://q1310617762-web.github.io/>

> ⚠️ 用户名带 `-web` 后缀。少了它访问 `q1310617762.github.io` 会显示
> "There isn't a GitHub Pages site here" —— 那不是站点坏了，是地址不对。

## 功能

**内容与阅读**

- 文章列表 / 分页 / 详情，精选文章
- 分类、标签、归档页，标签云
- 站内搜索、文章目录 TOC（大屏右侧 sticky）
- 代码高亮（Shiki）+ 复制按钮
- 上一篇 / 下一篇、相关文章
- RSS 订阅、Sitemap、SEO / Open Graph

**站点与交互**

- 深色模式（明暗切换、无闪烁）
- 开屏动画（**一天只播一次**，站内点首页不重播）
- 页面过渡（ClientRouter，站内跳转不整页刷新）
- 背景壁纸**循环动效**：54 秒一轮呼吸式缩放 + 轻微漂移
  （系统开启「减弱动效」时自动静止）
- 返回顶部、卡片 hover 动效、44px 触控目标

**内容模块**

- 相册：往文件夹丢图即自动生成两档 WebP 缩略图
- **加密家人相册**：口令保护，访客看不到原图
- 新番更新：定时任务从 B 站抓取，封面自动转缩略图（省 98% 体积）
- 音乐播放器：5 首本地曲目 + 播放列表弹窗
- 友链页、关于页、微信二维码

## 目录结构

```
src/
├─ components/
│  ├─ ui/         设计系统基础件（Button / Card / Badge / Tag / Avatar）
│  ├─ layout/     外壳（侧栏 / 搜索 / 主题切换 / 音乐 / 返回顶部 / 页脚）
│  ├─ blog/       博客业务（文章卡 / 分页 / TOC / 相册 / 新番 / 评论）
│  └─ home/       首页专属（开屏 / 展示区 / Live2D）
├─ content/posts/ Markdown 文章
├─ content.config.ts  内容集合 schema 校验
├─ data/site.ts   站点配置（作者 / 导航 / 社交 / 音乐 / 相册 / 友链）
├─ layouts/       全站基础布局
├─ pages/         各页面与路由
├─ utils/         内容工具（文章 / 相册 / 新番 / 缩略图）
└─ styles/        设计令牌 + 全局样式

public/           静态资源（壁纸 / 相册原图 / 缩略图 / 音乐 / 二维码）
scripts/          构建辅助脚本（缩略图 / 相册同步 / 新番抓取 / 自动发布）
```

## 快速开始

```bash
npm install            # 安装依赖
npm run dev            # 本地开发 http://localhost:4321
npm run build          # 构建到 dist/
npm run preview        # 本地预览 dist/
```

### 常用脚本

| 命令 | 作用 |
|---|---|
| `npm run optimize:images` | 生成 WebP 缩略图、把壁纸压成 `wallpaper.webp` |
| `npm run sync:photos` | 把 `public/photos/` 的图同步进相册配置 |
| `npm run publish:photos` | 同步 + 优化 + 提交推送（自动发布） |
| `npm run fetch:anime` | 抓取最新新番列表 |
| `npm run set:wechat` | 处理微信二维码 |
| `npm run set:gate` | 设置家人相册口令 |

> 上传壁纸后**必须**跑一次 `optimize:images` —— CSS 用是它生成的 `wallpaper.webp`，
> 只换 `wallpaper.jpg` 网页上不会变化。

## 写文章

在 `src/content/posts/` 新增 `.md` 文件，Frontmatter：

```md
---
title: 标题
description: 摘要
pubDate: 2025-01-01
updatedDate: 2025-02-01    # 可选
category: 前端
tags: [Astro, 博客]
cover: /placeholder.svg    # 可选
draft: false               # 草稿不发布
featured: false            # 是否精选
---

正文 Markdown……
```

## 部署

推送到 `main` 后由 GitHub Actions（`.github/workflows/deploy-pages.yml`）自动构建并发布到 GitHub Pages。

```bash
npm run build
git add -A && git commit -m "更新"
git push
```

约 2 分钟后生效：<https://q1310617762-web.github.io/>

### 关于自定义域名 / 国内访问

`astro.config.mjs` 的 `site` 支持用 `SITE_URL` 环境变量覆盖；仓库里没有 `CNAME`，
所以当前走的是 `github.io` 默认域名。

GitHub Pages 在国内被限速（实测约 81 KB/s），想根治要换托管 ——
详见 [`部署与内容修改指南.md`](./部署与内容修改指南.md) 第一章。

## 文档

| 文档 | 内容 |
|---|---|
| [`部署与内容修改指南.md`](./部署与内容修改指南.md) | 上线部署、改内容、壁纸动效调参、常见问题 |
| [`方案-个人博客详细规划.md`](./方案-个人博客详细规划.md) | 最初的开发方案与模块拆解 |