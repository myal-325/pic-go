# pic-go · 图床

存放日常文档 / 笔记里用到的图片，并通过 jsDelivr 直接外链。仓库里还有一个自动生成的**在线图库**，用来浏览和复制链接。

- 在线图库：<https://myal-325.github.io/pic-go/>
- 仓库本身：公开，图片随仓库公开

## 在线图库

`index.html` 由脚本生成，直接托管在 GitHub Pages。功能：

- 缩略图网格（按体积倒序），点图看大图
- 每张三个动作：**复制**（jsDelivr 外链）、**MD**（复制 `![](…)`）、**打开**（GitHub 原文件）
- 顶部搜索文件名；右上「刷新」实时拉取仓库最新清单（新传的图刷新即见，不需要重新部署）

## 上传

### 方式一：PicGo

| 配置项 | 值 |
| --- | --- |
| 仓库 | `myal-325/pic-go` |
| 分支 | `main` |
| 存储路径 | `img/` |
| 自定义域名 | `https://cdn.jsdelivr.net/gh/myal-325/pic-go@main` |

> PicGo 3 的图床是「多配置」模型：装好后在「图床设置 → GitHub → 新建配置」里填上面四项，并在上传器里选中它。
> 它只显示**自己传过的**图，浏览历史图片请用上面的在线图库。

### 方式二：命令行（不依赖 GUI）

```bash
python tools/picgo_up.py 图1.png                 # 上传到 img/<当天日期>/
python tools/picgo_up.py 图1.png --raw            # 返回 raw.githubusercontent.com 链接
python tools/picgo_up.py 图1.png --name cover.png # 指定文件名
```

Token 从 `~/.gh_token_dsh` 或环境变量 `GH_TOKEN` 读取，需要 `repo` 权限。

## 外链格式

```
# 主用（CDN，国内可访问）
https://cdn.jsdelivr.net/gh/myal-325/pic-go@main/img/2026-11-28/xxx.png
# 备用（GitHub 直链）
https://raw.githubusercontent.com/myal-325/pic-go/main/img/2026-11-28/xxx.png
```

## 目录约定

```
img/YYYY-MM-DD/   按日期分目录存放（新图都放这里）
picgo*.jpg        早期上传的图片，直接放在根目录
index.html        在线图库（生成物，勿手改）
```

## 重新生成图库

```bash
python tools/gallery_build.py --push
```

脚本读仓库 Git Trees、按体积倒序生成 `index.html`，提交回 `main`，Pages 会自动重建（约 1 分钟）。

## 说明

- 仓库公开，**不要**放隐私图片、证件、截图中的密钥
- 单张建议 < 2 MB：大图会让图库首屏变慢（缩略图本身走 jsDelivr 的按需缩略）
- jsDelivr 对同一文件有缓存，覆盖同名文件后短时间内可能仍返回旧图
