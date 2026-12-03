# 🎄 Christmas Tree v17.6

单文件 HTML 圣诞树（Three.js 粒子 + MediaPipe 手势控制），桌面端 / 手机端同一份代码。

- 来源：飞书文档《12.13号圣诞树代码🎄V17.6版本》
- 代码整理与修复：https://github.com/Hwescon/christmas-tree-v17.6
- 本目录里的 `index.html` 是可直接部署的完整单文件应用（已修复飞书吞换行导致的语法错误，并做了手机适配）

## 本地预览

必须走 http（摄像头需要安全上下文，`file://` 拿不到权限）：

```bash
cd christmas-tree-v17.6
python -m http.server 8123 --bind 127.0.0.1
```

浏览器打开 http://127.0.0.1:8123/index.html

## 部署到 GitHub Pages

1. 在 GitHub 新建仓库（例如 `christmas-tree`），Public。
2. 把本目录里的 `index.html`（和这个 README）上传到仓库根目录。
3. 仓库 `Settings` → `Pages` → Source 选 `Deploy from a branch`，Branch 选 `main` + `/ (root)`，Save。
4. 等 1–2 分钟，访问 `https://<你的用户名>.github.io/christmas-tree/`。

## 玩法

- 鼠标拖动标题旋转；左侧面板调粒子密度、雪花、祝福语、字体、音乐、上传照片。
- 键盘：`空格` 聚合 / `Z` 散开 / `X` 抓照片 / 方向键旋转。
- 手势（需允许摄像头）：张开手掌 = 散开，握拳 = 聚合，捏合 = 抓照片。
- 手机端：底部工具条 `聚合 / 散开 / 抓图 / 镜头 / 设置`，单指拖动旋转、双指捏合缩放。

## 注意

- 依赖外网 CDN：`cdn.jsdelivr.net`（three@0.160、@mediapipe/tasks-vision@0.10.3）、`storage.googleapis.com`（手部模型）、Google Fonts。国内网络访问 jsdelivr 可能失败，页面会停在 `SYSTEM INITIALIZING`。
- 手势需要摄像头权限，距离 20–30cm、手倾斜约 45°、光线充足效果最好。
