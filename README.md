# 储立仁的个人博客（Hugo + PaperMod）

《Linux基础及应用》课程大作业：在 Linux 虚拟机上用 Hugo 搭建个人博客，并部署到 GitHub Pages。

- 本地访问：`http://<虚拟机IP>:1313/`
- 公网访问：<https://Morta1dr.github.io/blog/>
- 主题：[PaperMod](https://github.com/adityatelange/hugo-PaperMod)（git submodule）

## 环境

| 项目 | 说明 |
| --- | --- |
| 宿主机 | Windows 11 + Oracle VirtualBox 7.2.16 |
| 客户机 | Ubuntu 20.04.6 LTS（node1，192.168.56.101） |
| Hugo | v0.170.1 extended（linux/amd64，deb 安装） |
| Git | 2.25.1 |

## 目录结构

```text
blog/
├── hugo.toml                 # 站点配置：主题、菜单、搜索输出、首页信息
├── content/
│   ├── about.md              # 关于（姓名/专业/学院/班级/学号 + 照片）
│   ├── search.md             # 搜索页（layout: search）
│   ├── archives.md           # 归档页（layout: archives）
│   └── posts/                # 4 篇文章（3 篇实验笔记 + 1 篇随笔）
├── static/images/            # 头像与文章图片
├── themes/PaperMod/          # 主题（git submodule，不提交内容）
├── .gitignore                # 忽略 public/、resources/
└── .github/workflows/hugo.yaml  # GitHub Actions：构建并发布到 gh-pages
```

## 本地运行

```bash
cd ~/blog
hugo server --bind 0.0.0.0 -D --baseURL http://192.168.56.101:1313/
```

浏览器访问 `http://192.168.56.101:1313/` 即可。

## 部署（GitHub Pages）

1. 新建仓库 `blog`，把本目录推到 `main` 分支：

   ```bash
   git remote add origin https://github.com/Morta1dr/blog.git
   git push -u origin main
   ```

2. 仓库 **Settings → Pages → Build and deployment → Source** 选择 **GitHub Actions**。
3. 推送后 `.github/workflows/hugo.yaml` 会自动运行：checkout（`submodules: recursive`）→
   `peaceiris/actions-hugo` 安装 Hugo extended → `hugo --minify` → `peaceiris/actions-gh-pages`
   把 `public/` 发布到 `gh-pages` 分支。
4. 首次运行成功后，访问 <https://Morta1dr.github.io/blog/>。

## 遇到的问题与解决

1. **`apt` 报 403 Forbidden**
   `cn.archive.ubuntu.com` 和清华源都返回 403，装不上 git/curl。改用中科大源
   （`https://mirrors.ustc.edu.cn/ubuntu/`）后 `apt-get update && apt-get install -y git curl` 正常。

2. **GitHub Release 下载 Hugo 只有 16 KB/s**
   直连 `github.com/.../hugo_extended_*.deb` 速度极慢（21 MB 要下 20 多分钟）。
   改用加速前缀 `https://ghfast.top/https://github.com/...` 下载，40 秒完成，再拷进虚拟机 `dpkg -i` 安装。

3. **`git init -b main` 报错**
   虚拟机里的 git 是 2.25.1，不支持 `-b`。改为 `git init` 后用
   `git symbolic-ref HEAD refs/heads/main` 把默认分支改成 main。

4. **关于页面的头像不显示**
   Hugo 默认不渲染 Markdown 中的原始 HTML，`<img>` 被丢弃并提示
   `Raw HTML omitted`。在 `hugo.toml` 里加上
   `[markup.goldmark.renderer] unsafe = true` 后正常。

5. **`languageCode` 弃用警告**
   Hugo 0.158 之后 `languageCode` 被 `locale` 取代，启动时会有 WARN。改为
   `locale = "zh-CN"` 后警告消失。

6. **搜索没结果**
   搜索依赖 Fuse.js 读取首页生成的 JSON 索引。必须在 `hugo.toml` 中配置
   `[outputs] home = ["HTML", "RSS", "JSON"]`，并把搜索页的 `layout` 设为 `search`；
   确认 `public/index.json` 已生成后搜索即可返回结果。

7. **主题目录是空的**
   克隆仓库时忘记带子模块。`git clone --recurse-submodules`，
   或在 Actions 的 checkout 步骤加 `submodules: recursive`（否则 CI 里页面没有样式）。

8. **本地 `http://IP:1313/` 返回 404**
   `baseURL` 带了 `/blog/` 子路径，本地根路径就找不到页面。启动时加
   `--baseURL http://192.168.56.101:1313/` 覆盖即可。

## 文章

- 实验一：Linux 安装与基本命令练习
- 实验二：文件管理与 grep/sed/awk 文本过滤
- 实验三：Shell 脚本与 Makefile 实践
- 关于辉夜3完结（随笔）
