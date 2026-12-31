# pic-go · 图床 / 图片展示页

线上：<https://myal-325.github.io/pic-go/>

一个纯静态的图片托管与展示页：图片本体存在本仓库，`index.html` 单文件页面负责浏览；无构建步骤、无后端。

## 仓库结构

```
index.html      单页图库（内嵌清单 + 样式 + 脚本）
img/           原图（jpg / png / gif / webp 等）
thumbs/        对应缩略图（列表用）
```

## 功能

- 网格浏览、关键词搜索、点图灯箱预览（原图）。
- 每张图可一键「复制」原图直链、「MD」复制 Markdown 图片语法、「打开」查看原图。
- 页面内嵌图片清单（打开即显示）；点「刷新」可通过 GitHub API 重新读取仓库文件树。
- 图片地址按 jsDelivr → raw.githubusercontent → GitHub 三级回退；支持被个人首页以 iframe 嵌入（postMessage 同步高度与滚轮）。

## 说明

- 当前页面为**只读浏览**：网页本身不含上传 / 删除入口；新增或删除图片通过维护仓库中的 `img/`、`thumbs/` 与 `index.html` 清单完成。
- README 原写的「上传 / 浏览 / 删除」为早期版本的功能；现以实际页面为准。

## 相关

- 个人首页：<https://github.com/myal-325/stock-dashboard>
- 完整站点与复盘：<https://github.com/myal-325/stock-review>
