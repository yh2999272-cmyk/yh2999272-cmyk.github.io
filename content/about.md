---
title: "关于"
url: "/about/"
summary: "关于本站：站点信息、技术配置与内容来源"
hidemeta: true
ShowToc: false
ShowReadingTime: false
ShowBreadCrumbs: false
comments: false
---

<div style="text-align:center;margin:1.5rem 0;">
  <img src="/images/me.jpg" alt="缪以恒" width="180" style="display:block;margin:0 auto;border-radius:10px;box-shadow:0 4px 14px rgba(0,0,0,.18);" />
  <div style="margin-top:.6rem;color:#888;font-size:.9rem;">缪以恒 · 长安大学</div>
</div>

## 基本信息

| 项目 | 内容 |
| --- | --- |
| 姓名 | 缪以恒 |
| 学号 | 2023901716 |
| 学院 | 地质工程与测绘学院 |
| 专业 | 地球物理学 |
| 班级 | 2023260203 |

## 站点说明

本站为《Linux 基础及应用》课程结课作业「基于 Hugo 搭建个人博客」的提交站点，公网地址为 <https://yh2999272-cmyk.github.io/>。

站点使用 Hugo 0.170.1（extended）构建，主题为 PaperMod，源码托管于 GitHub 仓库 [yh2999272-cmyk.github.io](https://github.com/yh2999272-cmyk/yh2999272-cmyk.github.io)。main 分支保存站点源码，推送后由 GitHub Actions 完成构建，产物发布至 gh-pages 分支并由 GitHub Pages 对外提供访问。

## 页面结构

站点共包含六个页面，导航菜单按 weight 由小到大排列：

| 页面 | 路径 | 说明 |
| --- | --- | --- |
| 首页 | `/` | 展示个人简介与文章列表，配置于 `[params.homeInfoParams]` |
| 关于 | `/about/` | 站点信息、技术配置与内容来源 |
| 标签 | `/tags/` | 按标签聚合文章 |
| 分类 | `/categories/` | 按分类聚合文章 |
| 归档 | `/archives/` | 按年月归集全部文章，由 `layout: archives` 生成 |
| 搜索 | `/search/` | 由 `layout: search` 生成，读取首页输出的 JSON 索引 |

## 技术配置

- **站点配置**：`hugo.toml` 中设置 `baseURL`、`theme = "PaperMod"` 与 `defaultContentLanguage = "zh"`；`[outputs]` 中为首页增加 `JSON` 输出，作为搜索页的数据来源。
- **主题引入**：PaperMod 以 git submodule 方式引入至 `themes/PaperMod`。
- **内容组织**：文章统一存放于 `content/posts`，front matter 中设置 `title`、`date`、`draft`、`categories`、`tags` 与 `summary`，四篇文章均以 `draft: false` 发布。
- **标签与分类**：由 front matter 中的 `tags`、`categories` 自动生成聚合页面，页面标题在各自的 `_index.md` 中定义。
- **自动部署**：GitHub Actions 使用 `actions/checkout`（`submodules: recursive`）检出代码，`peaceiris/actions-hugo` 完成构建，`peaceiris/actions-gh-pages` 发布产物，最后调用 Pages API 主动触发一次站点构建。

## 内容来源

站内文章整理自本课程的实验与平时作业，包括 Linux 基本命令与目录操作、文本处理工具 grep 与 sed、awk 数据统计、Shell 脚本与 Makefile 编译实践，以及本站的搭建过程记录。文章内容以命令、参数说明与操作结果为主，用于记录课程实践内容。
