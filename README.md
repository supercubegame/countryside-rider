# 乡野骑行 · Countryside Rider

一款可以直接在浏览器里玩的 **Low-Poly 3D 电动单车互动游戏**。在乡间公路、农田、风车与村庄之间，完成 10 项骑行训练，或者自由探索这片乡村。

[![在线试玩](https://img.shields.io/badge/▶_在线试玩-GitHub_Pages-b9f36b?style=for-the-badge)](https://supercubegame.github.io/countryside-rider/)
![Three.js](https://img.shields.io/badge/Three.js-0.160.0-black?style=for-the-badge&logo=threedotjs)
![Single File](https://img.shields.io/badge/单文件-index.html-102e2d?style=for-the-badge)

![乡野骑行游戏截图：第三人称弯道骑行，风车、农田与远山](assets/curve.svg)

## ▶ 在线试玩

**https://supercubegame.github.io/countryside-rider/**

打开链接即可游玩，无需安装。电脑端推荐 Chrome / Edge；手机端支持触控按钮与拖动观察。

## 玩法亮点

- **10 项骑行训练**：平稳起步、直线骑行、连续绕桩、减速、弯道、定点停车，绿色训练门实时指引目标。
- **自由骑行**：不受任务限制，自由探索环形公路、农田、风车与村庄。
- **双视角切换**：第一人称看车把与数字仪表，第三人称看完整车辆与骑行者。
- **实时 HUD**：速度、电量、里程、训练进度与小地图。
- **代码生成世界**：场景、车辆、人物与物理全部由代码生成，无外部模型素材。

## 游戏截图

| 自由骑行 · 第三人称 | 骑行训练 · 第一人称绕桩 |
|---|---|
| ![自由骑行第三人称视角](assets/free-ride.svg) | ![第一人称绕桩训练，绿色训练门与锥桶](assets/training-first-person.svg) |
| **弯道骑行 · 07 关** | **开始界面** |
| ![弯道骑行关卡](assets/curve.svg) | ![游戏开始界面](assets/start-screen.svg) |

## 训练路线

| 关卡 | 训练项目 | 内容 |
|---|---|---|
| 01 | 平稳起步 | 熟悉电动单车加速 |
| 02 | 直线骑行 | 保持行驶方向 |
| 03–05 | 连续绕桩 | 左右转向与方向控制 |
| 06 | 减速训练 | 将速度降至 12 km/h 以下 |
| 07–09 | 弯道骑行 | 入弯、出弯回正、安全过弯 |
| 10 | 定点停车 | 在指定区域完全停车 |

## 操作

| 按键 | 功能 |
|---|---|
| W / ↑ | 加速 |
| S / ↓ | 减速、倒车 |
| A / D | 左右转向 |
| 空格 | 紧急刹车 |
| 鼠标移动 | 自由观察 |
| 鼠标左键 | 加速并朝观察方向转向 |
| 鼠标右键 | 刹车 |
| V | 第一 / 第三人称切换 |
| C | 视角回正 |
| R | 重置车辆 |
| T | 切换训练 / 自由模式 |
| ESC | 释放鼠标 |

手机端：左下转向与视角，右下刹车与加速，拖动画面观察四周。

## 技术说明

- 单文件 `index.html`（约 38 KB），部署于 GitHub Pages（`main` 分支根目录）。
- 3D 引擎：[Three.js](https://threejs.org/) 0.160.0，CDN 加载并带备用 CDN。
- 本地运行：在仓库目录起任意静态服务器，或直接用浏览器打开 `index.html`（需联网加载 Three.js）。

## 项目结构

```text
.
├── index.html          # 游戏本体（场景、物理、HUD、输入）
├── assets/
│   ├── curve.svg / free-ride.svg / training-first-person.svg / start-screen.svg  # 游戏截图
│   └── favicon.svg     # 站点图标
└── README.md
```

> 骑行物理为游戏化简化模拟，适合互动体验与操作教学，不代替现实道路驾驶训练。
