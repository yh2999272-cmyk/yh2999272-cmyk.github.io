---
title: "用 Hugo 和 PaperMod 搭建博客并自动部署"
date: 2026-11-27
draft: false
author: "缪以恒"
categories: ["博客搭建"]
tags: ["Hugo", "PaperMod", "GitHub Pages", "GitHub Actions"]
summary: "在 Ubuntu 虚拟机上搭建本博客的完整过程：安装 Hugo、以子模块方式引入 PaperMod、配置首页与六个菜单、启用本地搜索，以及通过 GitHub Actions 自动构建并发布到 GitHub Pages 的配置说明。"
ShowToc: true
TocOpen: false
---

## Hugo 与 PaperMod

Hugo 是静态博客生成器，以单个可执行文件分发，无需安装 Node 环境，构建速度较快，适合在配置有限的虚拟机中运行。PaperMod 是 Hugo 的主题之一，提供深色模式、标签、分类、归档和搜索页面，配置项以 `hugo.toml` 中的参数为主。

## 一、安装 Hugo（extended 版）

Ubuntu 软件源中的 Hugo 版本较旧，从 GitHub Releases 下载 deb 包安装：

```bash
$ cd /tmp
$ curl -fL -o hugo.deb https://github.com/gohugoio/hugo/releases/download/v0.170.1/hugo_extended_0.170.1_linux-amd64.deb
$ sudo dpkg -i hugo.deb
$ hugo version
hugo v0.170.1-c8b03de9564cf846a3986e879727d638bb96ab33 linux/amd64 BuildDate=2026-11-17T16:38:13Z VendorInfo=gohugoio
```

PaperMod 使用 SCSS 编写样式，必须安装 **extended** 版本；标准版构建时会提示 `this feature is not available in your current Hugo version`。

## 二、创建站点并引入主题

```bash
$ hugo new site ~/blog
$ cd ~/blog
$ git init -b main
$ git submodule add https://github.com/adityatelange/hugo-PaperMod.git themes/PaperMod
```

主题使用 `git submodule` 引入而非直接克隆目录，使主题源码作为仓库的一部分被版本管理；GitHub Actions 检出代码时加 `submodules: recursive` 才能获取主题文件。

## 三、核心配置

`hugo.toml` 中的关键项：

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

`home` 输出中必须包含 `JSON`，PaperMod 的搜索页面读取首页生成的 `index.json` 作为数据源。六个菜单项（首页、关于、标签、分类、归档、搜索）通过 `menu.main` 中的 `weight` 确定排列顺序。

首页的介绍文字由 `homeInfoParams` 配置：

```toml
[params.homeInfoParams]
  Title = "你好，我是缪以恒"
  Content = "长安大学地球物理学专业本科生，记录 Linux 学习与建站过程。"
```

## 四、搜索与归档页面

搜索页需要在 `content` 下新建 `search.md`，并将 `layout` 指定为 `search`：

```markdown
---
title: "搜索"
layout: "search"
url: "/search/"
placeholder: "输入关键词，例如 Linux、grep、Hugo"
---
```

归档页由 PaperMod 自带的 `/archives/` 布局生成，按年份分组列出全部文章，只需在菜单中链接该地址，无需编写正文。

## 五、本地预览与局域网访问

```bash
$ hugo server --bind 0.0.0.0 -D --port 1313
```

`--bind 0.0.0.0` 使服务监听全部网卡，宿主机可通过 `http://192.168.56.101:1313` 访问；`-D` 表示同时渲染草稿文章，便于预览。

## 六、GitHub Actions 自动部署

在仓库根目录新建 `.github/workflows/hugo.yaml`：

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

执行流程为：推送到 `main` → Actions 检出代码（含主题子模块）→ 安装 Hugo → 构建 → 将 `public/` 目录发布到 `gh-pages` 分支。GitHub Pages 的发布源设置为 `gh-pages` 分支后，每次推送都会更新线上站点。

`.gitignore` 中需要忽略构建产物：

```gitignore
public/
resources/_gen/
.hugo_build.lock
```

## 常见问题与处理

1. **主题目录为空**：若只克隆主题目录而未使用 `git submodule add`，推送后 Actions 构建会因找不到 `themes/PaperMod/layouts` 而失败。
2. **搜索无结果**：`[outputs]` 中缺少 `JSON` 时，搜索页可以打开但无法返回结果。
3. **推送被拒绝**：GitHub 已不接受密码认证，需使用 Personal Access Token；新增工作流文件时 Token 需要 `workflow` 权限，否则报 `refusing to allow a Personal Access Token to create or update workflow`。
4. **中文摘要显示异常**：在 `hugo.toml` 中设置 `defaultContentLanguage = "zh"` 和 `hasCJKLanguage = true`，摘要与字数统计才按中文规则处理。

博客地址为 <https://yh2999272-cmyk.github.io/>，源码位于 [GitHub 仓库](https://github.com/yh2999272-cmyk/yh2999272-cmyk.github.io)。
