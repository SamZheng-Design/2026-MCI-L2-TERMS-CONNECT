# 条款通 Terms Connect

> Micro Connect 滴灌通平台 "9个通" 中的第6个产品 — 投融资双方的 **条款磋商台**

## 在线地址
- **Production**: https://termsconnect.pages.dev

## 功能概览

### 页面
| 页面 | 路由 | 功能 |
|------|------|------|
| 首页 | `/` | Hero区 + RBF公式卡片 + 协商卡片列表（含状态标签）|
| 协商工作区 | `/negotiation/:id` | 视角切换 + 三联动滑块 + 实时计算 + 时间线 + 方案对比 + 历史参考 + 邀请分享 |
| 独立计算器 | `/calculator` | 参数输入表单 → 三联动滑块 + 多方案对比 |
| 登录页 | `/login` | V33 风格登录/注册，独立页面 |
| 邀请落地页 | `/invite/:token` | 扫码/点击邀请链接后的接受页 |

### API 端点
| 方法 | 路径 | 功能 |
|------|------|------|
| GET | `/api/terms/negotiations` | 获取协商列表 |
| POST | `/api/terms/negotiations` | 新建协商 |
| GET | `/api/terms/negotiations/:id` | 获取协商详情 |
| POST | `/api/terms/negotiations/:id/propose` | 提交新方案 |
| PUT | `/api/terms/negotiations/:id/accept` | 接受条款 |
| PUT | `/api/terms/negotiations/:id/reject` | 拒绝条款 |
| POST | `/api/terms/calculate` | 纯计算接口 |
| GET | `/api/terms/history` | 历史参考案例（支持按行业筛选）|
| POST | `/api/terms/ai-suggest` | AI方案建议 |
| POST | `/api/terms/initiate` | 通间调用发起 |
| POST | `/api/auth/register` | 用户注册 |
| POST | `/api/auth/login` | 用户登录 |
| POST | `/api/auth/logout` | 用户登出 |
| GET | `/api/auth/me` | 获取当前用户信息 |
| POST | `/api/invite/create` | 创建邀请链接+Token |
| GET | `/api/invite/:token` | 获取邀请详情 |
| POST | `/api/invite/:token/accept` | 接受邀请 |

### 核心交互
- **三联动滑块**: 融资金额为主变量，拖动自动联动分成比例和联营期限
- **实时计算引擎**: IRR、回收期、月均回款、回收倍数即时更新
- **方案对比表**: 保存多组配置并排比较（localStorage 持久化）
- **协商时间线**: 按轮次记录提案，每条提案独立接受/拒绝/反提案
- **邀请分享**: 生成邀请链接+QR码，分享给协商方扫码加入
- **登录系统**: V33 白卡深色极光背景全屏覆盖式登录/注册弹窗，支持游客模式
- **状态管理**: 所有操作持久化到 localStorage

### 设计系统
- Apple 风格设计，毛玻璃 Navbar，Aurora 深色 Footer
- V33 登录覆盖层：深色极光粒子背景 + 白色卡片
- 品牌色 `#5DC4B3` + 专属紫 `#8B5CF6`
- Inter + Montserrat + Noto Sans SC 字体
- 滚动渐现动画 + 滑块拖拽反馈

### 国际化
- 中英文切换 (`?lang=en`)，所有链接保持语言参数传递

## 数据架构
- **数据模型**: TermsNegotiation, TermsProposal, CalculatedMetrics, SliderConfig, HistoryCase
- **存储**: localStorage（客户端）— Demo 模式，不依赖外部数据库
- **Mock 数据**: 2条协商记录 + 6条历史案例

## 技术栈
- **框架**: Hono + TypeScript + JSX (SSR)
- **部署**: Cloudflare Pages (wrangler)
- **样式**: Tailwind CSS (CDN) + 自定义 CSS Design Tokens
- **图标**: FontAwesome 6.4
- **QR码**: qrcode-generator (CDN)
- **交互**: 纯原生 JS（inline script，零前端框架依赖）

## 本地开发

### 环境要求
- Node.js >= 18
- npm >= 9

### 安装
```bash
git clone https://github.com/SamZheng-Design/2026-MCI-L2-TERMS-CONNECT.git
cd 2026-MCI-L2-TERMS-CONNECT
npm install
```

### 开发
```bash
# 构建
npm run build

# 本地预览（Cloudflare Pages 模拟）
npx wrangler pages dev dist --port 3000

# 或使用 Vite 开发服务器（热更新）
npm run dev
```

### 部署到 Cloudflare Pages
```bash
# 1. 登录 Cloudflare
npx wrangler login

# 2. 创建项目（首次）
npx wrangler pages project create termsconnect --production-branch main

# 3. 构建并部署
npm run build
npx wrangler pages deploy dist --project-name termsconnect
```

## 项目结构
```
├── src/
│   ├── index.tsx              # 主路由入口
│   ├── api.ts                 # API 路由（协商/认证/邀请）
│   ├── renderer.tsx           # HTML 渲染器（含登录覆盖层）
│   ├── components/
│   │   ├── Navbar.tsx         # 导航栏组件
│   │   ├── Footer.tsx         # 页脚组件
│   │   └── SliderPanel.tsx    # 三联动滑块面板
│   ├── data/
│   │   ├── i18n.ts            # 国际化文本
│   │   └── mock.ts            # Mock 数据
│   └── pages/
│       ├── home.tsx           # 首页
│       ├── negotiation.tsx    # 协商工作区
│       ├── calculator.tsx     # 独立计算器
│       ├── login.tsx          # 登录页
│       └── invite.tsx         # 邀请落地页
├── public/
│   └── static/
│       └── style.css          # 全局样式（1200+ 行设计系统）
├── ecosystem.config.cjs       # PM2 配置（沙盒环境用）
├── wrangler.jsonc             # Cloudflare 配置
├── vite.config.ts             # Vite 构建配置
├── tsconfig.json              # TypeScript 配置
└── package.json               # 依赖与脚本
```

## License
Private — Micro Connect Group
