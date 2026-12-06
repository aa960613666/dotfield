# DotField · 点阵生成器

[简体中文](README.md) | [English](README.en.md)

**纯前端单文件点阵图案生成器 —— 零依赖、零构建、打开即用。**

A single-file, zero-dependency dot pattern generator. Runs entirely in your browser.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Online Demo](https://img.shields.io/badge/在线演示-GitHub%20Pages-blue)](https://aa960613666.github.io/dotfield/)

![界面截图](docs/screenshot.png)

---

## ✨ 特性

- **32 个模板** —— 星系环、锯齿轮环、向日葵、玫瑰线、利萨茹、圆填充、有机散点、瓦片弧线……点卡片即套用
- **17 种排列方式** —— 同心圆、网格、六边形、螺旋、放射线、Truchet 瓦片、蓝噪声散点、圆填充等
- **28 种轮廓** —— 圆、方、星形、心形、齿轮、月牙、盾牌……内置图形填点；也可导入自定义 SVG/PNG 图标（20 万+ 开源图标库）
- **14 种大小规律** —— 径向渐变、菱形层次、聚光灯、斜条纹、棋盘、分层色阶、随机……
- **作品库** —— 应用内保存/载入（localStorage 持久化），缩略图卡片墙，点击即恢复
- **图标库** —— 内置 8 个开源图标集（Material / Phosphor / Tabler / Lucide 等），国内直连镜像
- **导出** —— PNG（2×）/ SVG（可缩放矢量）/ 复制到剪贴板

## 🚀 快速开始

**方式一：在线使用**（推荐）

👉 [https://aa960613666.github.io/dotfield/](https://aa960613666.github.io/dotfield/)

**方式二：本地运行**

无需安装任何依赖，下载 `index.html` 用浏览器打开即可。

## 🖼️ 示例

| | |
|---|---|
| ![星系环](docs/preview-sunflower.png) | ![导出示例](examples/galaxy-dark.svg) |

## 🛠️ 技术要点

- **单 HTML 文件**，零外部 JS/CSS 依赖（图标库数据按需从 CDN 拉取）
- Canvas 预览 + SVG 导出，两者使用同一套确定性渲染管线（固定随机种子，同一参数永远生成同一图案）
- 几何计算全部在归一化空间进行，导出自动缩放
- 图标库数据源：`registry.npmmirror.com`（国内直连）→ Iconify API（备用），自动切换
- 作品库基于 localStorage 持久化

## 📁 目录结构

```
├── index.html          # 生成器本体（全部代码都在这一个文件里）
├── examples/           # 示例输出
└── docs/               # README 截图
```

## 📖 使用

1. 从「模板」选一个起点，或自选「排列方式 × 形状 × 大小规律」组合
2. 拖动滑块实时调整，画布即时预览
3. 满意后点「保存」存入作品库，或「导出 PNG / SVG」拿走成品
4. 想要精确复刻某张参考图？用「描摹参考图」功能逐点提取

## 📄 协议

[MIT](LICENSE)
