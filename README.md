# 3D Tilted Ring Music Album Showcase · Audio Player

一个纯前端单文件实现的 **3D 环形唱片展示播放器**：14 张专辑卡片首尾相连组成封闭 3D 圆环，整体带倾斜视角与惯性物理动画，内置基于 Web Audio API 的实时合成器音源。零依赖、零外部资源，单 HTML 文件即可运行。

**在线演示：[https://nl1492.github.io/music-ring-player/](https://nl1492.github.io/music-ring-player/)**

## ✨ 特性

- **封闭 3D 圆环**：14 张专辑卡片以约 880px 半径组成圆柱形阵列，透视深度可调
- **惯性物理**：拖拽、滚轮拨动后有角速度衰减与自动吸附（SNAP）对齐到最近卡片
- **倾斜相机 Rig**：整体画面带 Roll / Pitch 倾斜（默认右上至左下），配合鼠标视差轻微环视
- **实时合成音源**：无音频文件，每首曲目由 Web Audio API 按 BPM 实时生成 Kick / Bass / 和弦 / 琶音，覆盖 synthwave、techno、ambient、hardcore、breakbeat、dub、industrial 等风格
- **程序化封面**：专辑封面由 Canvas 按种子算法绘制，无任何图片资源
- **完整播放器**：播放/暂停、上下曲、进度条拖拽（scrub）、音量/静音、播完自动切歌
- **Rig 调节面板**：可实时调节 Tilt Z / Pitch X / 半径 / 透视 / 速度 / 背面可见度，一键 RESET

## 🎮 操作方式

| 操作 | 效果 |
|------|------|
| 鼠标拖拽 / 触摸拖动 | 甩动圆环旋转（带惯性） |
| 滚轮 | 逐张滚动切换 |
| ← / → 方向键 | 切换上一张 / 下一张 |
| Space | 播放 / 暂停当前居中卡片 |
| 点击卡片 | 居中该专辑并播放 |
| 点击底部播放条 | 播放控制、进度跳转、音量 |

## 🛠 技术实现

- **单文件架构**：HTML + CSS + 原生 JS，全部内联，约 78 KB
- **GPU 加速渲染**：`transform-style: preserve-3d` + `translate3d`，卡片静态 3D 变换只计算一次，动画循环仅更新相机 Rig
- **帧率无关物理**：角速度衰减、相机插值、节拍脉冲均使用 `1 - e^(-k·dt)` 指数平滑
- **Web Audio 合成引擎**：`OscillatorNode` + `BiquadFilterNode` + `GainNode` 构建音色，按 BPM 步进音序器驱动
- **虚拟播放时钟**：`currentTime` 在 rAF 循环中累加，驱动进度条、自动切歌与封面律动

## 🚀 本地运行

无需构建，直接用浏览器打开 `index.html` 即可；或：

```bash
git clone https://github.com/NL1492/music-ring-player.git
# 打开 index.html
```

> 注：浏览器要求用户先交互一次才能启动 AudioContext，首次点击播放后声音正常。

## 📦 部署

托管于 GitHub Pages（`main` 分支根目录）。修改 `index.html` 后 push 即自动重新部署。

## License

[MIT](LICENSE)
