<div align="center">

# 极智元材 · ZetaMat

**AI for Science & Next-Generation Semiconductor Materials R&D**  
聚焦 AI for Science 与半导体新材料研发，构建开源的材料科学计算、可视化与工程基础设施。

[![Website](https://img.shields.io/badge/Website-zetamat--ai.com-0f172a?style=flat-square)](https://www.zetamat-ai.com/)
[![Semanta](https://img.shields.io/badge/Semanta-semanta.cn-1d4ed8?style=flat-square)](https://www.semanta.cn/)
[![Gnosys](https://img.shields.io/badge/Gnosys-gnosysai.com-0f766e?style=flat-square)](https://www.gnosysai.com/)
[![npm](https://img.shields.io/badge/npm-%40zetamat--ai-cb3837?style=flat-square&logo=npm)](https://www.npmjs.com/org/zetamat-ai)
[![X](https://img.shields.io/badge/X-%40Zetamatai-000000?style=flat-square&logo=x)](https://x.com/Zetamatai)
[![Email](https://img.shields.io/badge/Email-zetamat%40zetamat--ai.com-2563eb?style=flat-square)](mailto:zetamat@zetamat-ai.com)

</div>

---

## Products & Platforms · 产品与平台

Full-stack closed-loop materials R&D suite by **[极智元材 ZetaMat](https://www.zetamat-ai.com/)** ([产品全景 ↗](https://www.zetamat-ai.com/products/)):

| Product | Link | Overview |
| --- | --- | --- |
| **Semanta** | [semanta.cn ↗](https://www.semanta.cn/) · [Docs ↗](https://docs.semanta.cn/) | 半导体材料智能计算与设计平台 · Semiconductor materials design & computation platform |
| **Gnosys** | [gnosysai.com ↗](https://www.gnosysai.com/) | 企业级材料研发智能体交付平台 · Enterprise materials R&D agent platform (cloud & on-prem) |
| **MatToken** | [Details ↗](https://www.zetamat-ai.com/products/#mattoken) | 半导体与高分子多模态推理型数据库 · Multimodal PSPP reasoning database |
| **ZetaLab** | [Details ↗](https://www.zetamat-ai.com/products/#zetalab) | 自驱动智慧实验室与干湿闭环验证 · Self-driving smart lab & closed-loop validation |

---

## Open-Source Projects · 开源项目

### Materials Science UI (`TypeScript / React`)

| Package | Version | Demo | Overview |
| --- | --- | --- | --- |
| **[`matsci-crystal-viewer-kit`](https://github.com/ZetaMat-AI/matsci-crystal-viewer-kit)** | [![npm](https://img.shields.io/npm/v/%40zetamat-ai%2Fmatsci-crystal-viewer-kit?style=flat-square)](https://www.npmjs.com/package/@zetamat-ai/matsci-crystal-viewer-kit) | [Storybook ↗](https://zetamat-ai.github.io/matsci-crystal-viewer-kit/) | React & Three.js 3D 晶体结构查看器（单胞、多面体、声子动画、CIF/POSCAR/GLTF 导出） |
| **[`matsci-plot-kit`](https://github.com/ZetaMat-AI/matsci-plot-kit)** | [![npm](https://img.shields.io/npm/v/%40zetamat-ai%2Fmatsci-plot-kit?style=flat-square)](https://www.npmjs.com/package/@zetamat-ai/matsci-plot-kit) | [Storybook ↗](https://zetamat-ai.github.io/matsci-plot-kit/) | Plotly.js + Three.js 科学图表库（能带/态密度、声子谱、光学谱、多元相图） |
| **[`matsci-hypergraph-kit`](https://github.com/ZetaMat-AI/matsci-hypergraph-kit)** | [![npm](https://img.shields.io/npm/v/%40zetamat-ai%2Fmatsci-hypergraph-kit?style=flat-square)](https://www.npmjs.com/package/@zetamat-ai/matsci-hypergraph-kit) | [Storybook ↗](https://zetamat-ai.github.io/matsci-hypergraph-kit/) | Sigma.js v4 WebGL2 + Worker 材料知识超图组件（万级节点、7 种 SDF 几何、局部弹性拖拽，兼容 vis-network） |
| **[`matsci-device-viewer-kit`](https://github.com/ZetaMat-AI/matsci-device-viewer-kit)** | [![npm](https://img.shields.io/npm/v/%40zetamat-ai%2Fmatsci-device-viewer-kit?style=flat-square)](https://www.npmjs.com/package/@zetamat-ai/matsci-device-viewer-kit) | [Storybook ↗](https://zetamat-ai.github.io/matsci-device-viewer-kit/) | React & Three.js 3D 器件叠层结构查看器（钙钛矿光伏、OLED/LED、电极阵列与组分渐变剖面） |
| **[`matsci-search-periodic-kit`](https://github.com/ZetaMat-AI/matsci-search-periodic-kit)** | [![npm](https://img.shields.io/npm/v/%40zetamat-ai%2Fmatsci-search-periodic-kit?style=flat-square)](https://www.npmjs.com/package/@zetamat-ai/matsci-search-periodic-kit) | [Storybook ↗](https://zetamat-ai.github.io/matsci-search-periodic-kit/) | 交互式周期表与材料搜索组件（化学式、SMILES、Material ID、中英双语主题） |

### Backend & Engineering (`Go`)

| Repository | Stack | Overview |
| --- | --- | --- |
| **[`zetakit`](https://github.com/ZetaMat-AI/zetakit)** | Go · Protobuf / Connect / gRPC | Proto 驱动的 Go 服务脚手架与模块化组件库，单入口支持 Connect / gRPC / gRPC-Web，支持单体平滑拆微服务 |
| **[`decoratorgen`](https://github.com/ZetaMat-AI/decoratorgen)** | Go · Codegen (MIT) | 零运行时依赖的 Go 接口装饰器生成器，内置 `observe` / `logging` / `retry` / `timeout` / `cache` 模板 |

---

## Roadmap & AI Agent Resources · 开源计划与 Agent 入口

- **Next Up**：持续开源材料与 AI4S 核心算法、高通量计算/仿真 CLI 工具，以及面向科研智能体的标准化 Schema / Skills。
- **Agent Indexes**：[极智元材 llms.txt](https://www.zetamat-ai.com/llms.txt) ([full](https://www.zetamat-ai.com/llms-full.txt)) · [`matsci-crystal-viewer-kit`](https://zetamat-ai.github.io/matsci-crystal-viewer-kit/llms.txt) ([schema](https://zetamat-ai.github.io/matsci-crystal-viewer-kit/scene-schema.json)) · [`matsci-plot-kit`](https://zetamat-ai.github.io/matsci-plot-kit/llms.txt) ([SKILL.md](https://zetamat-ai.github.io/matsci-plot-kit/SKILL.md)) · [`matsci-hypergraph-kit`](https://zetamat-ai.github.io/matsci-hypergraph-kit/llms.txt) · [`matsci-device-viewer-kit`](https://zetamat-ai.github.io/matsci-device-viewer-kit/llms.txt)

---

## Connect · 联系我们

🌐 [极智元材 ZetaMat 官网](https://www.zetamat-ai.com/) · [公司动态](https://www.zetamat-ai.com/news/) · [加入我们](https://www.zetamat-ai.com/careers/) · 𝕏 [@Zetamatai](https://x.com/Zetamatai) · 📕 [小红书](https://xhslink.cn/o/2JPVGHXP3lV) · 🎵 [抖音](https://v.douyin.com/kyy8JtvCvp0/) · ✉️ zetamat@zetamat-ai.com
