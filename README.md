# 多层电子系统的时间缩放理论（τ-scaling）｜网页版期末汇报课件

> **主论文**：Tingbo He. *A time scaling theory for multi-layer electronic systems*. *Science China Information Sciences*, 2026, 69(8): 183401. [DOI: 10.1007/s11432-026-5028-5](https://doi.org/10.1007/s11432-026-5028-5)  
> **团队**：吴彦组（李Y、张HZ、张BL）｜2026 年 12 月

本项目是一套**单文件横向翻页 HTML 网页汇报课件**（共 17 页），采用 **瑞士国际主义 × IKB 克莱因蓝** 视觉风格，支持本地离线直开与 Vercel 静态在线部署。

---

## 目录结构

```text
.
├── index.html                                           # 17 页瑞士风 IKB 网页课件主入口（可离线双击打开）
├── assets/                                              # 课件本地运行时资源
├── images/                                              # 课件插图与 3D 硬件演示视频
├── docs/                                                # 可直接分发的配套教程与报告文档
│   ├── HTML课件设计架构与工程实现说明.pdf                  # 2 页精简版：网页课件设计、Skill 用法与部署说明
│   ├── 多层电子系统的时间缩放理论_期末汇报_分发版.pdf        # 课件静态 PDF 分发版
│   └── 华为韬定律论文_组会读书报告.pdf                     # 主论文深度解读与组会读书报告
└── README.md
```

---

## 快速体验

> **在线访问说明**：此前汇报演示期间绑定的自定义域名现已解绑下线。如需完整体验交互动效与演示视频，请直接下载本仓库后**本地离线打开 `index.html`**（零依赖、断网可用），或直接浏览 `docs/` 中的 PDF 分发版。

### 方式一：本地离线打开（推荐，零依赖）
1. 克隆或下载本仓库压缩包并解压；
2. 用 **Chrome / Edge** 直接双击打开根目录下的 `index.html` 即可完整播放（断网可用，无需安装额外软件或字体）。

### 方式二：自行一键部署（Vercel / GitHub Pages）
- **Vercel**：Fork 后导入自己的 Vercel，Framework Preset 保持 `Other`、构建命令留空即可自动部署；如需统计访问人数，可在 Vercel 项目 **Analytics** 标签页开启 Web Analytics。
- **GitHub Pages**：在仓库 **Settings → Pages → Deploy from a branch (`main` / `/ (root)`)** 开启即可生成在线访问地址。

---

## 演示交互与快捷键

| 操作 / 按键 | 功能 | 说明 |
| :--- | :--- | :--- |
| `←` / `→` 或滚轮 / 触屏 | 前后翻页 | 横向平滑切换并触发当页原生入场动效 |
| 底部圆点悬停 | 类 macOS Dock 缩略图导航 | 呼出 5 连钟形曲线实时缩略图，点击任意页直达 |
| `ESC` | 全局缩略图总览 | 弹出 4 列全页宫格索引，便于 Q&A 快速定位 |
| `P` | 演讲者双屏模式 | 打开讲稿备注、计时器与独立观众同步窗口 |
| `B` | 静态节能模式 | 一键关闭所有动画，适配低配教室投影电脑 |
| `#pN` / `Ctrl+R` | 页码分享与刷新记忆 | 网址加 `#p10` 直达指定页，刷新自动停留在当前页 |

---

## 设计说明与致谢

- 详细的视觉设计思路、`guizang-ppt-skill` 使用方法、交互动效实现与 Vercel + GoDaddy 部署流程见 [`docs/HTML课件设计架构与工程实现说明.pdf`](./docs/HTML课件设计架构与工程实现说明.pdf)。
- 网页课件模板规范与双屏演播底座基于开源项目 [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) 二次定制开发。
- 本项目开发过程联合使用了 **Google Gemini 4 Neon** 与 **GPT 6.2 Sol** 辅助工程实现；所有论文数据、实测指标、Web of Science 检索记录、DOI 与期刊分区均由小组成员人工回库核验。
