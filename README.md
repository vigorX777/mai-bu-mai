# 买不买

一个纯前端的交易心理趣味测试。用户在准备买入、加仓或卖出时回答 5 道情境题，获得可保存、可分享的“今日韭菜人格卡”。

产品不荐股、不预测涨跌、不采集股票或持仓数据。完整产品基线见 `PRODUCT_DESIGN.md`，当前交接状态见 `HANDOFF.md`。

作者：[vigorxu](https://github.com/vigorX777) · 公众号：懂点儿AI · X：[@vigorX777](https://x.com/vigorX777)

在线体验：[mai.vigorxu.ac.cn](https://mai.vigorxu.ac.cn)

## 核心功能

- **三条交易路径 × 30 题情境题库**：覆盖买入、加仓、卖出 3 条路径 × 5 个固定心理关口（冲动来源、证据判断、计划完整性、亏损与后悔、反事实检验）× 2 套场景版本（常青股民梗与热点梗），每选项含“体面理由 / 手写潜台词 / 点击释放语”三层文案。
- **七维偏差 + 隐藏人格确定性评分**：覆盖追涨、从众、回本、抄底、损失厌恶、过度自信、计划漂移 7 种普通人格与「下单刹车员」隐藏人格，输出副人格贴纸、同款比例与行为暴露回溯。
- **高清人格卡导出与社交传播**：基于 `html-to-image` 导出 1080×1350（4:5）含 3D 角色与网站二维码的高清 PNG 分享卡，页脚内置公众号二维码弹层。
- **零后端可复现链接**：将路径、题目版本与作答编码进 URL，重开即由纯函数复现同一结果；移动端通过“首次点看潜台词、二次点确认”设计无焦虑心理刹车。

## 目录结构

```text
.
├── app/                # Next.js App Router / React 19 页面与答题交互组件
├── lib/domain.ts       # 30 题题库、7+1 人格配置、确定性评分与 URL 编解码
├── public/characters/  # 8 张本地化 3D 角色 PNG 与二维码资产
├── worker/index.ts     # Cloudflare Workers 入口（配置见 wrangler.jsonc）
├── tests/              # 评分可达性、平分规则与渲染 HTML 自动化测试
└── PRODUCT_DESIGN.md   # 完整产品设计基线
```

## 本地运行与部署

要求 Node.js `>=22.13.0`。

```bash
npm install
npm run dev        # 本地开发预览
npm run deploy     # 构建并部署至 Cloudflare Workers (mai.vigorxu.ac.cn)
```

## 验证

```bash
npm test
npm run lint
```

`npm test` 会先完成 Vinext/Sites 构建，再验证题库结构、连续换题、确定性评分、平分规则、副人格、隐藏人格、8 种人格可达性和服务端产品边界。

## 技术边界

- React 19 / Next.js（Vinext + Vite 8 + Tailwind CSS 4）纯前端单页站点，主生产环境部署于 **Cloudflare Workers**（`wrangler.jsonc`），Codex Sites 仅作备用。
- 题库、评分与人格配置均位于本地 TypeScript。
- 仅使用 `localStorage` 恢复当前答题和最近结果。
- 角色图片与社交预览图全部本地化。
- 不使用数据库、账号、行情、新闻、券商、AI 或其他运行时 API（仓库内模板遗留的 `db/`、`drizzle/` 未被业务逻辑启用）。
