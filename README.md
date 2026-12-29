# Euro Atlas — 世界旅游资源查询平台

> 产品与设计真理见 [`docs/product-spec-2026-09.md`](docs/product-spec-2026-09.md)。

Euro Atlas 是一个使用**世界各地旅游资源**的查询平台：把系统要求、代码名称（城市码、酒店代码名、供应商代码等）与各地旅游资源（城市、酒店、餐厅、景点、MICE 活动、车程等）结合在同一套结构里，逐步存入更多资源，统一格式化收在同一个网站下面。

## 资源模块

| 模块 | 说明 |
|---|---|
| 城市库（`/knowledge`） | 国家 / 城市 / 景点资料页；城市页带英文名与城市码 |
| 酒店库（`/hotels`） | 静态参考酒店（Booking 评分≥7 + 欧元参考价，非实时） |
| MICE 活动库（`/mice`） | 1697 条欧洲活动/技术参访目录，Excel 生成、可增量扩充 |
| 地图（`/map`） | 按地图浏览旅游资源 |
| 设置（`/settings`） | 数据备份导出/导入、类型排序 |
| 餐厅库（`/restaurants`，数据准备中） | 各城市餐厅 / 供应商联系方式与签约状态，数据先存 `references/euro/restaurants/` |

新增资源类型沿用同一套 schema、同一 URL 结构与筛选/卡片/表格视图，不另起炉灶。

## 技术栈

- **框架**: Next.js 16.3 App Router + Turbopack（`src/app/`）
- **地图**: Leaflet + React-Leaflet（CSR only，`dynamic(..., { ssr: false })`）
- **样式**: Tailwind CSS 4 + CSS 变量双主题（浅色蓝灰 / 深色夜蓝）
- **存储**: localStorage（`euro-itineraries` / `euro-entities` / `euro-templates`），约 5MB 上限
- **AI**: DeepSeek API（`deepseek-chat`，OpenAI 兼容 SDK，`response_format: json_object`）
- **文件解析**: pdf2json（PDF）/ mammoth（Word）/ xlsx（Excel）
- **测试**: `npm test`（node:test）

## 快速开始

```bash
npm install

# 环境变量（.env.local，已被 gitignore，需手动创建）
# DEEPSEEK_API_KEY=...         # AI 行程解析
# PARSE_API_TOKEN=...          # 可选；部署公网时解析接口鉴权

npm run dev
```

## 文档导航

| 文档 | 内容 |
|---|---|
| `CLAUDE.md` | **权威开发规则**（架构、用车规则、AI 解析、数据模型、改动守则） |
| `docs/architecture.md` | 架构速览（响应式 store 数据流、模块地图、不变量） |
| `docs/coach-rules.md` | 用车规则（R1-R4 场景）中文说明 |
| `docs/mice.md` | MICE 活动模块说明 |
| `context.md` | 北欧 MICE 行程解析规则（Viking Line / NGS / 路桥税） |
| `PRODUCT.md` / `DESIGN.md` | 产品定位与设计系统 |
| `docs/HANDOFF.md` | 跨机迁移/开发交接手册 |
| `.claude/design-decisions.md` | 历史设计决策（32 轮访谈沉淀） |

## 数据安全

- 全部数据在 localStorage，**写满时行程列表显示红色警告横幅**，指引去 `/settings` 备份
- `exportAllData()` / `importAllData()` 打包行程+实体+模板为单个 JSON
- 跨标签页自动同步（`storage` 事件）
- 解析接口鉴权：请求需带 `Authorization: Bearer <token>`（`.env.local` 的 `PARSE_API_TOKEN`）
