# 3D 圣诞树 · 雪夜来信

一个可以直接在手机浏览器里打开的 3D 圣诞树单页：

- 开头是一封手写信纸，点「走进圣诞夜」进入 3D 雪景
- 拖动旋转视角，滚轮 / 双指缩放
- 点击树下三份礼物，盒盖弹开并触发 3D 彩纸与星光
- 隐藏彩蛋：树顶星星许愿、树后的雪人先生、连点标题听 Jingle Bells

页面是单文件离线网页，Three.js 与信纸字体子集都已内嵌，没有外部依赖。

## 用 NFC 卡打开

线上地址（把这条写入 NFC 卡的 URL / NDEF 记录，手机碰一碰即可用浏览器打开）：

**https://chenfeng-ai.github.io/xmas-tree/**

> 写入 NFC 时选择 URL / URI / NDEF 记录类型，内容就是上面的 `https://` 地址。页面是公开的，任何拿到链接的人都能打开。

## 更新页面

修改 `index.html` 后，推送或上传到 `main` 分支，GitHub Pages 会自动重新部署（通常需要一两分钟）。

## 第三方组件

- Three.js（MIT License）
- Noto Serif CJK SC 字体子集（SIL Open Font License 1.1）
