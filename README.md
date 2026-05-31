<div align="center">

# ⬡ OSIRIS-ZH

### 全球开源情报系统 — 简体中文版

[![Live Demo](https://img.shields.io/badge/osirisai.live-00E5FF?style=for-the-badge&logo=vercel&logoColor=white)](https://osirislive.app)
[![Next.js](https://img.shields.io/badge/Next.js-16-black?style=for-the-badge&logo=next.js)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://typescriptlang.org)
[![MapLibre](https://img.shields.io/badge/MapLibre_GL-GPU_Rendered-396CB2?style=for-the-badge)](https://maplibre.org)
[![License](https://img.shields.io/badge/License-MIT-D4AF37?style=for-the-badge)](LICENSE)

**基于 [OSIRIS](https://github.com/simplifaisoul/osiris) 改进的实时全球情报仪表盘，已全面中文化。**

融合实时航班追踪、CCTV 监控网络、地震监测、冲突区域地图、24/7 新闻源和 OSINT 侦察工具包，
全部呈现在 GPU 加速的 3D 地球界面中。

[Live Demo](https://osirisai.live) · [原始项目](https://github.com/simplifaisoul/osiris) · [反馈问题](https://github.com/Kaiserhuang/OSIRIS_ZH/issues)

</div>

---

## 📖 项目说明

**OSIRIS-ZH** 是基于 [simplifaisoul/osiris](https://github.com/simplifaisoul/osiris) 的中文化改进版本。

### 改进内容

- ✅ **全面中文化** — 所有 UI 界面、面板标题、标签、状态提示、快捷键说明、地图弹窗等均已翻译为简体中文
- ✅ **区域预设中文化** — 预设视图中的地区名称使用中文显示
- ✅ **时间显示本地化** — 相对时间使用"分钟前/小时前/天前"中文格式
- ✅ `html lang="zh-CN"` — 页面语言标记为简体中文

原始项目由 [@simplifaisoul](https://github.com/simplifaisoul) 开发，本分支仅做中文本地化适配，保留所有原始功能。

---

## 功能概览

| 领域 | 数据源 | 数量 |
|------|-------|:----:|
| **✈️ 航空追踪** | ADSB.lol (OpenSky Network) | 10,000+ 实时航班 |
| **🚢 海事监控** | aisstream.io (AIS) | 全球船舶定位 |
| **📹 CCTV 监控** | TfL、WSDOT、Caltrans 等 13 国路政 | 2,000+ 摄像头 |
| **🌍 地震监测** | USGS 美国地质调查局 | M2.5+ 全球地震 |
| **🔥 活跃火灾** | NASA FIRMS (VIIRS + MODIS) | 全球火点 |
| **🌩️ 恶劣天气** | NASA EONET、NOAA/NWS | 极端天气事件 |
| **🛰️ 卫星追踪** | SatNOGS | 2,000+ 卫星 TLE |
| **📡 太空天气** | NOAA SWPC | Kp 指数、太阳耀斑 |
| **📰 实时新闻** | 25+ 全球直播频道 + Telegram OSINT | 24/7 更新 |
| **🛡️ 网络威胁** | CISA KEV、AlienVault OTX | CVE 漏洞情报 |
| **🔍 OSINT 工具** | DNS/WHOIS/BGP/Shodan/CVE/GitHub 等 | 17 项侦察工具 |
| **💹 金融市场** | Yahoo Finance、CoinGecko | 国防股、大宗商品、加密 |
| **🏛️ 制裁查询** | OpenSanctions (OFAC SDN) | 人员/组织/船舶制裁名单 |

---

## 快速开始

```bash
git clone https://github.com/Kaiserhuang/OSIRIS_ZH.git
cd OSIRIS_ZH
npm install
npm run dev
```

打开 [http://localhost:3000](http://localhost:3000)

### Docker 部署

```bash
git clone https://github.com/Kaiserhuang/OSIRIS_ZH.git
cd OSIRIS_ZH
cp .env.template .env
docker compose up -d
```

---

## 架构

```
┌─────────────────────────────────────────────────┐
│                  OSIRIS 客户端                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │
│  │ MapLibre  │  │  HUD     │  │  侦察工具包   │  │
│  │  GL (GPU) │  │  面板    │  │  端口扫描    │  │
│  │  WebGL    │  │  图层    │  │  DNS/WHOIS  │  │
│  │  渲染     │  │  控制    │  │  漏洞扫描    │  │
│  └──────────┘  └──────────┘  └──────────────┘  │
├─────────────────────────────────────────────────┤
│               NEXT.JS API 路由                    │
│  /api/flights         /api/earthquakes          │
│  /api/cctv            /api/news                 │
│  /api/fires           /api/maritime             │
│  /api/gdelt           /api/satellites           │
│  /api/weather         /api/scanner              │
│  /api/sentinel        /api/live-news            │
│  /api/osint/*  (whois, dns, ip, cve, sanctions) │
├─────────────────────────────────────────────────┤
│              外部数据源                           │
│  ADSB.lol · USGS · NASA · NOAA · TfL · NVD     │
│  GDACS · EONET · FIRMS · SatNOGS · RSS         │
│  Telegram · Yahoo Finance · OpenSanctions       │
└─────────────────────────────────────────────────┘
```

---

## 键盘快捷键

| 按键 | 功能 |
|:----:|------|
| `F` | 切换全屏 |
| `S` | 分享当前视图 |
| `L` | 切换图层面板 |
| `M` | 切换市场面板 |
| `I` | 切换情报信息 |
| `R` | 重置为全局视图 |
| `?` | 显示快捷键帮助 |
| `ESC` | 关闭面板/弹窗 |

---

## 环境变量

核心功能 **无需任何 API 密钥** 即可运行。复制 `.env.template` 为 `.env` 并按需配置：

```env
OSIRIS_PORT=3000
SCANNER_URL=
SCANNER_KEY=
FIRMS_API_KEY=
OPENSKY_CLIENT_ID=
OPENSKY_CLIENT_SECRET=
N2YO_API_KEY=
AIS_API_KEY=
```

---

## 技术栈

| 层次 | 技术 |
|------|------|
| 框架 | Next.js 16 (App Router, Turbopack) |
| 语言 | TypeScript 5 |
| 地图引擎 | MapLibre GL JS (WebGL) |
| 动画 | Framer Motion |
| 图标 | Lucide React |
| 样式 | 自定义 CSS 设计系统 |
| 部署 | Vercel Edge Network |

---

## 许可

MIT — 详见 [LICENSE](LICENSE)

---

<div align="center">

### **🙏 致谢**

原始项目由 [@simplifaisoul](https://github.com/simplifaisoul) 创建并维护。
OSIRIS-ZH 仅进行中文本地化适配，保留所有原始功能和架构。

🔗 [原始项目: simplifaisoul/osiris](https://github.com/simplifaisoul/osiris)

---

**Built by [Kaiserhuang](https://github.com/Kaiserhuang) · Based on [OSIRIS](https://github.com/simplifaisoul/osiris) by simplifaisoul**

</div>
