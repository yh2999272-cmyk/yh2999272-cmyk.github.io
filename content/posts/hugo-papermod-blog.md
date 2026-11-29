---
title: "用 Hugo 和 PaperMod 搭建个人博客并自动部署"
date: 2026-11-27
draft: false
author: "缪以恒"
categories: ["博客搭建"]
tags: ["Hugo", "PaperMod", "GitHub Pages", "GitHub Actions"]
summary: "记录在 Ubuntu 虚拟机上从零搭建本博客的全过程：安装 Hugo、引入 PaperMod 主题、配置首页与六大菜单、实现本地搜索，以及用 GitHub Actions 自动发布到 GitHub Pages 的完整配置。"
ShowToc: true
TocOpen: false
---

## 为什么选 Hugo

静态博客生成器里，Hugo 以“编译快、单文件可执行、不需要 Node 环境”出名。几百篇文章也能在 1 秒内构建完，非常适合放在配置不高的虚拟机里。主题方面，PaperMod 界面干净、自带深色模式、归档、标签、分类和搜索，几乎开箱即用。

## 一、安装 Hugo（extended 版）

Ubuntu 的 apt 源里没有新版 Hugo，直接从 GitHub Releases 下载 deb 包：

```bash
$ cd /tmp
$ curl -fL -o hugo.deb https://github.com/gohugoio/hugo/releases/download/v0.170.1/hugo_extended_0.170.1_linux-amd64.deb
$ sudo dpkg -i hugo.deb
$ hugo version
hugo v0.170.1+extended linux/amd64 BuildDate=2026-11-24T10:12:33Z
```

一定要选 **extended** 版本：PaperMod 使用 SCSS 样式，标准版会报 `this feature is not available in your current Hugo version`。

## 二、创建站点并引入主题

```bash
$ hugo new site ~/blog
$ cd ~/blog
$ git init -b main
$ git submodule add https://github.com/adityatelange/hugo-PaperMod.git themes/PaperMod
```

用 `git submodule` 而不是直接 `git clone`，是因为主题目录要作为仓库的一部分被版本管理，GitHub Actions 构建时加 `submodules: recursive` 才能取到主题源码。

## 三、核心配置

`hugo.toml` 里几个关键项：

```toml
baseURL = "https://yh2999272-cmyk.github.io/"
theme = "PaperMod"
defaultContentLanguage = "zh"

[outputs]
  home = ["HTML", "RSS", "JSON"]

[[menu.main]]
  identifier = "search"
  name = "搜索"
  url = "/search/"
  weight = 60
```

`home` 的输出里必须包含 `JSON`，PaperMod 的搜索正是读取 `index.json` 实现的。六个菜单项（首页、关于、标签、分类、归档、搜索）通过 `menu.main` 的 `weight` 控制顺序。

首页的自我介绍由 `homeInfoParams` 控制：

```toml
[params.homeInfoParams]
  Title = "你好，我是缪以恒"
  Content = "长安大学地球物理学专业本科生，记录 Linux 学习与建站过程。"
```

## 四、搜索与归档

搜索需要新建一页 `content/search.md`，把 `layout` 指定为 `search`：

```markdown
---
title: "搜索"
layout: "search"
url: "/search/"
placeholder: "输入关键词，例如 Linux、grep、Hugo"
---
```

归档页不需要写内容，PaperMod 自带 `/archives/` 布局，按年份分组列出全部文章，菜单里链接过去即可。

## 五、本地预览与局域网访问

```bash
$ hugo server --bind 0.0.0.0 -D --port 1313
```

`--bind 0.0.0.0` 让服务监听所有网卡，宿主机才能用 `http://192.168.56.101:1313` 打开；`-D` 表示连草稿一起渲染，方便预览。

## 六、GitHub Actions 自动部署

仓库根目录新建 `.github/workflows/hugo.yaml`：

```yaml
name: Deploy Hugo site

on:
  push:
    branches: ["main"]
  workflow_dispatch:

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive
          fetch-depth: 0
      - uses: peaceiris/actions-hugo@v3
        with:
          hugo-version: "0.170.1"
          extended: true
      - run: hugo --minify
      - uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./public
          publish_branch: gh-pages
```

流程是：推送到 `main` → Actions 检出代码（含主题子模块）→ 安装 Hugo → 构建 → 把 `public/` 推到 `gh-pages` 分支。GitHub Pages 的源设置为 `gh-pages` 分支后，每次推送都会自动更新线上站点。

另外 `.gitignore` 要忽略构建产物：

```gitignore
public/
resources/_gen/
.hugo_build.lock
```

## 踩坑记录

1. **主题是空目录**：只 `git clone` 而没有 `git submodule add`，推送到 GitHub 后 Actions 构建失败，报找不到 `themes/PaperMod/layouts`。
2. **搜索没有结果**：`[outputs]` 里漏了 `JSON`，页面能打开但输入关键词一直转圈。
3. **推送被拒**：GitHub 不接受密码认证，需要用 Personal Access Token；而且新增 workflow 文件时 Token 必须带 `workflow` 权限，否则报 `refusing to allow a Personal Access Token to create or update workflow`。
4. **中文乱码**：`hugo.toml` 里设置 `defaultContentLanguage = "zh"` 和 `hasCJKLanguage = true`，摘要和字数统计才正常。

博客上线后地址是 <https://yh2999272-cmyk.github.io/>，源码在 [GitHub 仓库](https://github.com/yh2999272-cmyk/yh2999272-cmyk.github.io)。
