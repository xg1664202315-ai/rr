# 18 岁 Rickroll 整蛊页

打开网址先显示封面，点封面上的「已满18岁」后直接全屏播放《Never Gonna Give You Up》。

只有这一条流程：不收集信息、没有登录、没有付款入口、不会跳转到其他网站。
点「未满18岁」只会出现一句提示。

## 文件

| 文件 | 作用 |
| --- | --- |
| `index.html` | 页面 |
| `cover.jpg` | 封面图（941×1672） |
| `rickroll-web.mp4` | 视频（约 17 MB，已压到适合网页播放） |
| `share.jpg` | 推特/社交平台的链接预览图（1200×630） |

三个文件必须放在同一个文件夹里。本地直接双击 `index.html` 就能测试。

## 发到 GitHub Pages（电脑/手机网页都行）

1. 在 GitHub 新建一个**公开**仓库，比如 `rickroll`（免费账号的 Pages 需要公开仓库）。
2. 把 `index.html`、`cover.jpg`、`rickroll-web.mp4`、`share.jpg` 四个文件上传到仓库根目录。
3. 仓库的 **Settings → Pages**：Source 选 `Deploy from a branch`，Branch 选 `main`，目录选 `/(root)`，保存。
4. 等 1–2 分钟，刷新 Pages 设置页，拿到类似 `https://你的用户名.github.io/rickroll/` 的链接。

把链接发朋友就行。第一次打开建议先自己点一次确认能播放。

## 改封面

替换 `cover.jpg` 即可。封面分辨率是 941×1672，两个按钮在原图中的位置写在 `index.html` 的 `HOTSPOTS` 里；如果换了不同排版的封面，需要同步改一下那两个坐标。
