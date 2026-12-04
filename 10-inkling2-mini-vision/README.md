# Inkling 2 Mini：在 AMD Radeon GPU 上看懂草图并生成 3D 交互网页 [ROCm]

在单卡 AMD Radeon GPU（约 48GB 显存）上使用 ROCm 构建的 `llama-server` 部署多模态模型 `Inkling 2 Mini`，完成界面草图图文问答，并根据同一张草图直接生成可交互的单文件 Three.js 3D 峡谷飞行仿真网页。

## 目录结构

- [inkling2-mini-vision.ipynb](inkling2-mini-vision.ipynb) — 完整交互式教程 Notebook
- [assets/flight-layout.png](assets/flight-layout.png) — 3D 飞行界面区域布局草图（多模态输入图）
- [assets/flight-prompt.txt](assets/flight-prompt.txt) — 3D 飞行网页生成提示词与实现约束
- [assets/three.min.js](assets/three.min.js) 与 [assets/THREE-LICENSE.txt](assets/THREE-LICENSE.txt) — 用于离线内联打包的 Three.js r128 脚本及 MIT 许可

## 运行环境

| 项目 | 说明 |
|------|------|
| 平台 | AMD Radeon Cloud（[radeon.anruicloud.com](https://radeon.anruicloud.com/)）或本地 ROCm Linux 环境 |
| 镜像 | `Base`（Ubuntu 24.04、ROCm 7.2+、Python 3.12） |
| GPU | 单卡 `gfx1100` AMD Radeon GPU，建议 **48GB 显存**（峰值显存占用约 23.3 GiB） |
| 临时盘空间 | 约 **25 GB**（存放在 `/var/tmp/inkling2-mini-vision/`） |

## 使用方法

1. 将本目录完整上传至工作区（确保 `inkling2-mini-vision.ipynb` 与 `assets/` 在同一目录）。
2. 在 JupyterLab 中打开 `inkling2-mini-vision.ipynb`，按顺序执行全部单元。
