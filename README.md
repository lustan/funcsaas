# funcsaas — AI 原生企业软件交付平台

> **代码边际成本趋零，AI Agent 驱动开源项目从评估到运维的全生命周期交付。**  
> 首期标杆试点：**JeeWMS 智能仓储底座（华东生鲜冷链仓场景）**

`funcsaas` 是一个面向企业级开源软件定制交付的交互式控制台原型。它基于**全量 AST 代码血缘图谱**、**SPI 零侵入扩展**与 **Protected Core 内核保护锁**理念，完整串联起开源底座选型、结构化需求蓝图评估、隔离沙箱二开验证、银行级审批门禁签发以及 7×24h AIOps 自动自愈的端到端交付闭环。

---

## 核心功能与业务闭环

应用内置全局 5 阶段交付状态机（`DISCOVERY` → `BLUEPRINT_FROZEN` → `SANDBOX_VERIFIED` → `GATE3_APPROVED` → `PRODUCTION_LIVE`），并通过 `localStorage` 持久化演示状态（支持顶部导航栏一键「重置演示状态」）。

### 1. 开源底座大厅 (`/hub`)
- **一句话需求快速试算**：输入业务定制诉求（或选用示例需求），自动携带上下文跳转至 AI 评估工作台并生成对应增量方案。
- **企业级开源底座矩阵**：
  - **已认证可用底座**：**JeeWMS 智能仓储底座**（`Java / SpringBoot`，L4 全量 AST 图谱就绪，12 个标准扩展 Hook，0.00% 内核篡改率）。
  - **即将上线底座（支持预约优先接入）**：`RuoYi-Vue-Pro`、`Odoo 开源 ERP`、`Chatwoot 智能客服`。

### 2. 需求评估蓝图 (`/studio/discovery`)
- **Discovery Agent 结构化访谈**：支持自然语言追问（如对接金蝶 ERP、冷库温湿度阈值冻结、ZPL 溯源面单打印等）与可点击业务策略芯片开关，实时联动右侧蓝图。
- **三视图实时蓝图画布**：
  - **Fit-Gap 匹配度矩阵**：清晰区分原生开箱即用（0 点）与 SPI 增量二开项，精确映射目标类与 Hook 符号。
  - **业务流程与架构时序图**：动态渲染标准 SVG 架构时序图（`SequenceDiagramSvg`）。
  - **数据库增量 DDL 预览**：仅生成 Append-Only 增量建表/索引语句（无 `DROP / TRUNCATE`），支持一键复制 SQL。
- **GATE 1 蓝图冻结**：确认工作量点数与预计交付周期后冻结需求蓝图，锁定 `WmStockService` 为物理只读。

### 3. 沙箱二开控制台 (`/studio/sandbox`)
- **TDD 自动化自愈流水线监控**：可重新触发模拟执行 AST 切片、SPI 生成、Protected Core 静态扫描与 QA 自动化回归，展示 QA Agent 浮点精度自愈修复记录。
- **JeeWMS 实操沙箱模拟器**：
  - 选择预置冷链出库任务单并自由输入电子秤实称重量（支持快捷填入 `+5%` 超差或 `+1.6%` 正常值）。
  - 实时校验 **称重 ±3.0% 硬拦截** 与 **生鲜批次剩余效期 < 1/3 锁定**，拦截与放行记录实时写入 `wm_weight_error_log` 审计台账。
- **多维度代码与业务核对**：同时提供**业务变更语义翻译（Business Diff）**与**底层 Git Diff 对比**，确认后提交至 GATE 3 签发。

### 4. 审批门禁中心 (`/studio/gates`)
- **前置自动化硬校验清单**：涵盖 Protected Core 内核保护锁校验、增量 DDL 安全性扫描、12,450 条 SKU 账实平衡预演、生产快照冷备回滚校验。
- **三级门禁授权与密码学签发**：依次完成 `GATE 1`、`GATE 3`、`GATE 4` 审批，签发 EdDSA 签名格式的 `Gate JWT Token`，并将全局生命周期推进至 `PRODUCTION_LIVE`。

### 5. AIOps 运维守护 (`/studio/aiops`)
- **生产可观测性指标与实时曲线**：监控接口 P99 响应耗时（SVG 实时折线图 + SLA 200ms 基线）、PDA 扫码复核成功率、容器节点健康度与称重防呆拦截统计。
- **慢查询故障自愈闭环**：点击「模拟 PDA 扫码慢查询告警」触发 P99 飙升告警，查看 AIOps Agent 根因定位与在线无锁 DDL 补丁（`ALGORITHM=INPLACE, LOCK=NONE`），一键执行热修复将 P99 耗时从 `2,840ms` 恢复至 `38ms` 并写入审计历史。

---

## 技术栈

- **前端框架**：React 19 + TypeScript + Vite 8
- **路由管理**：React Router v7（`HashRouter`）
- **样式与图标**：Tailwind CSS v4 + Lucide React + Motion
- **字体排版**：Plus Jakarta Sans（展示标题）/ DM Sans（正文）/ JetBrains Mono（代码与数据指标）

---

## 目录结构

```text
.
├── .github/workflows/deploy.yml        # GitHub Pages 自动构建与部署工作流
├── .env.example                        # 环境变量示例 (GEMINI_API_KEY)
├── index.html                          # HTML 入口与字体/Meta 配置
├── metadata.json                       # 应用元数据
├── package.json                        # 依赖与 npm 脚本配置
├── tsconfig.json                       # TypeScript 编译配置
├── vite.config.ts                      # Vite 配置（端口 3000、Tailwind 插件与路径别名）
├── public/assets/aistudio/             # 静态图片资源
└── src/
    ├── App.tsx                         # 应用根组件与路由定义
    ├── main.tsx                        # React 挂载入口
    ├── index.css                       # Tailwind CSS 与字体变量定义
    ├── types/funcsaas.ts               # 核心领域模型与状态机类型定义
    ├── data/initialDemoState.ts        # 开源底座目录、策略芯片与初始演示数据
    ├── context/DemoContext.tsx         # 全局状态管理、交互动作与 localStorage 持久化
    ├── components/
    │   ├── discovery/SequenceDiagramSvg.tsx  # 动态 SVG 业务架构时序图
    │   └── layout/
    │       ├── TopNav.tsx              # 顶部导航栏与状态重置按钮
    │       └── StagePipelineBar.tsx    # 5 阶段交付状态机进度条
    └── pages/
        ├── HubPage.tsx                 # 开源底座大厅
        ├── DiscoveryPage.tsx           # 需求评估蓝图工作台
        ├── SandboxPage.tsx             # 沙箱二开控制台
        ├── GatesPage.tsx               # 审批门禁中心
        └── AiOpsPage.tsx               # AIOps 运维守护中心
```

---

## 快速开始

### 环境要求
- Node.js `>= 20`（推荐 Node.js 22）
- npm

### 安装与本地开发

```bash
# 1. 安装依赖
npm install

# 2. 启动开发服务器（默认监听 0.0.0.0:3000）
npm run dev
```

### 常用命令

| 命令 | 说明 |
| :--- | :--- |
| `npm run dev` | 启动 Vite 开发服务器（端口 `3000`） |
| `npm run build` | 执行生产环境静态打包，输出至 `dist/` |
| `npm run preview` | 本地预览 `dist/` 生产构建产物 |
| `npm run lint` | 运行 `tsc --noEmit` 进行 TypeScript 类型检查 |
| `npm run clean` | 清理 `dist/` 与构建产物 |

### 环境变量

如需扩展接入服务端 Gemini 能力，可参考 `.env.example` 配置环境变量：

```env
GEMINI_API_KEY=
```

---

## 部署

仓库已配置 `.github/workflows/deploy.yml`：向 `main` 分支推送代码或手动触发 Workflow 时，会自动使用 Node.js 22 安装依赖、执行 `npm run build` 并将 `./dist` 发布至 GitHub Pages（`vite.config.ts` 已在 `build` 模式下配置 `base: './'` 适配相对路径部署）。
