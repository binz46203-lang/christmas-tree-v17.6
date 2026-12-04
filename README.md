# Christmas Tree v17.6 · Grand Luxury Tree

单文件 3D 圣诞树页面（Three.js + MediaPipe Hands 手势控制），可直接通过 GitHub Pages 访问。

## 在线访问

部署完成后地址形如：`https://<你的用户名>.github.io/christmas-tree-v17.6/`

打开后浏览器会询问摄像头权限，允许后可用手势控制；不允许也能用键盘和鼠标/触屏操作。

## 操作方式

- 鼠标拖标题、拖动画布旋转；滚轮缩放
- `空格` 聚合 / `Z` 散开 / `X` 抓照片 / 方向键旋转
- 手势：张开手掌 = 散开，握拳 = 聚合，捏合 = 抓照片
- 手机端：底部工具条「聚合 / 散开 / 抓图 / 镜头 / 设置」，单指拖动旋转、双指捏合缩放

## 依赖

页面运行时从 CDN 加载：three@0.160、@mediapipe/tasks-vision@0.10.3、Google Fonts。
首次加载需要能访问 jsDelivr，网络不通时会停在 `SYSTEM INITIALIZING`。

## 来源

模板取自 <https://github.com/Hwescon/christmas-tree-v17.6>（原作者从飞书文档整理并修复分号/换行问题）。
本仓库仅做部署，未改动页面逻辑。