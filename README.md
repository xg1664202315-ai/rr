# 18 岁 Rickroll 整蛊页

## 正式网址

**https://xg1664202315-ai.github.io/rr/?v=4**

页面、封面和推特预览图都在这个仓库里，GitHub Pages 会一直提供访问。
`?v=4` 只是绕过浏览器缓存的版本号，不会过期；只要仓库和 GitHub 账号还在，这个链接就一直有效。

打开网址先显示封面，点封面上的「已满18岁」后直接播放《Never Gonna Give You Up》。

只有这一条流程：不收集信息、没有登录、没有付款入口、不会跳转到其他网站。
点「未满18岁」只会出现一句提示。

## 文件

| 文件 | 作用 |
| --- | --- |
| `index.html` | 页面 |
| `cover.jpg` | 封面图（941×1672） |
| `share.jpg` | 推特/社交平台的链接预览图（1200×630） |
| `rickroll-web.mp4` | 可选：想完全自托管时用的视频（约 17 MB，目前线上视频走 CDN） |

线上版默认播放原站同一个视频 CDN 上的文件（和你给的原链接同源），仓库里只放页面、封面和预览图。
本地直接双击 `index.html` 也能测试（需要联网加载视频）。

想完全自托管：把 `index.html` 里 `VIDEO_URL` 改成 `'rickroll-web.mp4'`，再把 `rickroll-web.mp4` 和页面放在同一个目录/仓库根目录。

## 发到 GitHub Pages（电脑/手机网页都行）

1. 在 GitHub 新建一个**公开**仓库，比如 `rickroll`（免费账号的 Pages 需要公开仓库）。
2. 把 `index.html`、`cover.jpg`、`share.jpg` 上传到仓库根目录（要自托管就再加上 `rickroll-web.mp4`）。
3. 仓库的 **Settings → Pages**：Source 选 `Deploy from a branch`，Branch 选 `main`，目录选 `/(root)`，保存。
4. 等 1–2 分钟，刷新 Pages 设置页，拿到类似 `https://你的用户名.github.io/rickroll/` 的链接。

把链接发朋友就行。第一次打开建议先自己点一次确认能播放。

## 改封面

替换 `cover.jpg` 即可。封面分辨率是 941×1672，两个按钮在原图中的位置写在 `index.html` 的 `HOTSPOTS` 里；如果换了不同排版的封面，需要同步改一下那两个坐标。
