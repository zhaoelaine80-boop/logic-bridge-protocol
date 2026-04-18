# Sage · LogicBridge

将「用户故事 / 操作路径」导出为 **PRD 模版（Markdown）**（含元信息、背景目标、用户故事、功能与数据、NFR、验收、附录等），并在对话中持续校准 **需求闭环度**（0–100%）。技术栈：**Manifest V3、React、Tailwind、Lucide**。

## Sage 品牌资源

| 资源 | 路径（源码） | 用途 |
| --- | --- | --- |
| Favicon / 工具栏图标 | `src/assets/brand/sage-favicon.svg` | `npm run icons` → `public/icon*.png`（侧栏标题旁小图标） |
| 主 Logo（猫头鹰全图） | `src/assets/brand/owl-logo.svg` | 品牌全图素材；如需改工具栏风格可改 `build-brand-icons` 源文件 |
| 横版标识 | `src/assets/brand/sage-logo-horizontal.svg` | Side Panel 顶栏 |
| Favicon | `src/assets/brand/sage-favicon.svg` | 侧边栏页签图标（`main.tsx` 注入） |

**色彩（Tailwind `sage.*` + 少量渐变）**

- 主色（猫头鹰）：`#7C3AED` → `#A78BFA`
- 智慧金（强调 / 已填槽位）：`#FBBF24` → `#F59E0B`
- 深色背景：`#1E1B4B`（`bg-sage-ink`）
- 浅色底（按钮等）：`#F8FAFC`（`bg-sage-light`）
- 标题字：`#1E293B`（`text-sage-title`）；辅助字：`#64748B`（`text-sage-muted`）

## 目录结构

```
logic-bridge/
├── manifest.config.ts    # 扩展清单（CRXJS）
├── vite.config.ts
├── vitest.config.ts      # 单元/冒烟测试（Vitest）
├── tests/                # PRD 导出等断言
├── scripts/
│   └── build-brand-icons.mjs   # owl-logo → public/icon*.png
├── src/
│   ├── assets/brand/     # Sage SVG
│   ├── background/       # Service Worker
│   ├── components/       # UI（Side Panel）
│   ├── logic/            # API、故事转换、License、设置、brandTheme
│   └── sidepanel/        # 侧边栏入口 HTML / main.tsx
├── Spec template.md      # PRD 导出结构依据（十二节 + 写作说明）
├── skills/               # OpenClaw Python Skill（可选）
└── dist/                 # 构建产物（加载此目录）
```

## 本地开发

```bash
npm install
npm run dev
```

## 构建

```bash
npm run build
```

构建会先执行 `npm run icons`（用 `sharp` 将 `owl-logo.svg` 导出为 `public/icon16.png` 等，供扩展清单使用）。

**自动化测试（无浏览器）**：`npm test` 或 `npm run test:smoke`（Vitest，同套用例）— 校验 PRD 导出含「零～十二」节与 `packageGenerator` 链路；`npm run test:watch` 用于开发时监听；**不能**替代在 Chrome 里加载扩展的人工可用性测试。

在 Chrome 中打开 `chrome://extensions` → **开发者模式** → **加载已解压的扩展程序** → 选择项目下的 `dist/`。

点击工具栏图标打开 **Side Panel**（需在清单中已授予 `sidePanel` 权限）。

## 配置 API

在侧边栏 **API 设置** 中填写（凭据仅写入本机 `chrome.storage.local`，扩展不向 Sage 服务器回传 Key；请求由浏览器直连你填写的 API）：

- **Base URL**：如 `https://api.deepseek.com` 或 `https://api.openai.com/v1`（视厂商文档而定）
- **API Key**：对应平台的密钥
- **Model**：如 `deepseek-chat`、`gpt-4o-mini`

顾问对话依赖模型在回复末尾输出可解析的 JSON（代码块），用于更新清晰度进度与四要素槽位。

## License（MVP）

- 演示用有效 Key（与仓库内哈希校验一致）：`LOGICBRIDGE-DEMO-2026`
- 未激活时，**导出 PRD**（复制或保存）可免费使用 **1 次**；之后需填写 License 或从「解锁全功能」前往支付页（链接可在 `src/logic/constants.ts` 中替换）。

## Python Skill（第四阶段）

```bash
pip install pydantic
python3 skills/prd_architect.py
```

入口函数：`logic_bridge_protocol`，详见 `skills/README.md`。

### ClawHub（英文 Skill 包）

目录：`skills/logic-bridge-protocol/`（`SKILL.md` + `protocol.py`，英文说明，便于上传 ClawHub）。

## 可用性测试（2026-04-14）

| 项目 | 结果 |
| --- | --- |
| `npm run build` | 通过 |
| `npm run typecheck` | 通过 |
| 构建产物中 Side Panel HTML 资源路径 | 相对路径，可加载 `assets` |
| `skills/prd_architect.py` 闭环/成功路径 | 通过（短文本失败、长故事成功） |

**建议人工复测**：在 Chrome 加载 `dist/` 后，配置真实 API Key，对话后可 **复制到剪贴板** 或 **保存为本地 .md**（含**顾问对话摘录**；未满 100% 清晰度时为初稿说明 + 契约）。也可继续对话至 100% 再导出终稿。
