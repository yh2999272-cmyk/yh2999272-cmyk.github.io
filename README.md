# 缪以恒的博客

基于 [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 搭建的个人静态博客，通过 GitHub Actions 自动构建并发布到 GitHub Pages。

- 线上地址：<https://yh2999272-cmyk.github.io/>
- 作者：缪以恒（长安大学 地质工程与测绘学院 地球物理学专业）

## 本地运行

```bash
# 安装 Hugo extended（Ubuntu 示例）
sudo dpkg -i hugo_extended_*_linux-amd64.deb

# 克隆（含主题子模块）
git clone --recurse-submodules https://github.com/yh2999272-cmyk/yh2999272-cmyk.github.io.git
cd yh2999272-cmyk.github.io

# 启动本地服务（局域网可访问）
hugo server --bind 0.0.0.0 -D --port 1313
```

打开 <http://localhost:1313/> 预览。

## 目录结构

```
.
├── .github/workflows/hugo.yaml   # 自动构建与部署
├── content/
│   ├── about.md                  # 关于页
│   ├── search.md                 # 搜索页（layout: search）
│   └── posts/                    # 文章
├── static/images/                # 图片资源
├── themes/PaperMod/              # 主题（git submodule）
└── hugo.toml                     # 站点配置
```

## 部署流程

推送到 `main` 分支后，GitHub Actions 会：

1. 检出代码并递归拉取主题子模块；
2. 安装 Hugo extended；
3. 执行 `hugo --minify` 生成 `public/`；
4. 将构建结果推送到 `gh-pages` 分支，由 GitHub Pages 对外提供服务。

## 常见问题

- **主题为空**：克隆时加 `--recurse-submodules`，或执行 `git submodule update --init --recursive`。
- **搜索无结果**：确认 `hugo.toml` 中 `[outputs] home` 包含 `JSON`。
- **推送失败**：GitHub 已不支持密码认证，请使用 Personal Access Token（需 `repo` 与 `workflow` 权限）。
