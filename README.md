# keygeo-cli — 免费开源的 GEO 检测工具 & CLI / MCP Server

**免费开源的 GEO 检测工具（GEO 免费检测工具 / AI SEO 与生成式引擎优化 CLI、本地 `stdio` MCP 服务与 Agent Skill）**  
无需注册、纯本地运行、零大模型 Token 消耗，一键检测企业官网能否被 **豆包、DeepSeek、Kimi、通义千问、文心一言、腾讯元宝、小红书点点** 以及 **ChatGPT、Perplexity、Gemini、Claude、百度与 Google** 正常抓取、读懂与引用。

> **网页端免安装在线体检（官网 32 项 GEO 检测 + 国内 7 平台免费 AI 品牌体检）**：https://www.keygeo.cn/geo-check  
> 由 **青禾创想 KeyGEO（上海青禾创想科技有限公司）** 以 MIT 协议开源 · 官方网站：https://www.keygeo.cn

> **English**: Free open-source **GEO (Generative Engine Optimization) & AI SEO / AEO checker CLI**, zero-config local `stdio` MCP server, and Coding Agent Skill (Claude Code / Cursor / Codex / Antigravity) built for both global AI engines (ChatGPT, Perplexity, Gemini, Claude) and Chinese AI / search ecosystems (Doubao, DeepSeek, Baidu, Bing, IndexNow).

---

## 为什么选择 `keygeo-cli` 做 GEO 检测？

市面上很多 GEO 检测脚本只看英文 `robots.txt` 和 `llms.txt`，很容易漏掉中文站与出海站真正导致「搜不到、引不到」的致命问题：

| 检查场景 | `keygeo-cli` 本地开源版 | 常见单页英文检测脚本 |
|---|---|---|
| **官网 32 项 AI 可读性体检**（抓取阻断、CSR 空壳、`noindex`、结构化数据、实体信号） | ✅ 支持单页与多页抽查（`--pages 5`）+ CI 门禁（`--fail-on p0`） | 仅检查少量基础字段 |
| **百度 HTTPS 证书兼容性检测**（识别 Caddy / Let's Encrypt 纯 ECDSA 导致百度验证失败） | ✅ 内置 TLS 实测并给出 `rsa2048` 修复方案 | ❌ 无 |
| **跨引擎 TDK / H1 / `meta keywords` 防降权检查**（检出超长堆砌与标题脱节） | ✅ 内置百度 / Google / Bing 规范检查 | ❌ 仅查标题是否存在 |
| **AI 发现清单同步检查**（首页改版后核对 `llms.txt` 与 `sitemap.xml` 是否漂移） | ✅ 自动比对口径与更新日期 | ❌ 无 |
| **发版一键推送搜索引擎**（IndexNow + 百度普通收录 API） | ✅ `keygeo push` 干跑预览 + 自动脱敏正式推送 | ❌ 无 |
| **中文内容防拒审与可引用性自检**（知乎 / CSDN / 掘金 / 公众号 / 小红书 13 项检查） | ✅ `keygeo review`（仅提示不拦截） | ❌ 无 |
| **AI 爬虫与真实 AI 引流日志分析**（严格区分实时检索爬虫 vs 训练爬虫 vs 真实进站） | ✅ `keygeo logs` 流式解析大日志 | ❌ 无 |
| **本地 `stdio` MCP + Coding Agent Skill**（Claude Code / Cursor / Codex 开箱即用） | ✅ 内置 4 个无状态本地工具 | ❌ 无 |

---

## 30 秒快速开始

```bash
# 1. 对任意官网做 32 项 AI 可读性 + 中文引擎专项 GEO 检测（无需安装，无需账号）
npx keygeo-cli check https://example.com

# 2. 首页 + 自动抽查最多 4 个高价值核心子页（价格/产品/FAQ/文档/关于页）
npx keygeo-cli check https://example.com --pages 5

# 3. 接入 CI/CD 门禁：仅在出现 P0 必改硬伤（爬虫 403、CSR 空壳、noindex 误配）时返回退出码 2
npx keygeo-cli check https://example.com --pages 5 --fail-on p0
```

不想装 Node.js？也可以直接打开网页版免费检测入口：https://www.keygeo.cn/geo-check

---

## 四大核心能力

### 1. 官网 32 项 AI 可读性 + 中文搜索引擎专项体检（`keygeo check`）

```bash
# 单页体检（32 项 AI 可读性 + 百度 RSA TLS + TDK/keywords 合规 + AI 清单同步 + 站长标签覆盖）
npx keygeo-cli check https://example.com

# 检查本机开发服（默认防 SSRF 禁止 localhost 与内网段，需显式开启）
npx keygeo-cli check http://localhost:3000 --allow-localhost
```

- **反焦虑分级**：明确区分 **P0 必改硬伤**、**P1 重要建议** 与 **选配参考**（`llms.txt`、`mcp/server-card.json` 等按需补充，不制造伪焦虑）。
- **中文搜索引擎独家体检（纯规则计算，零大模型 Token）**：
  - **百度 HTTPS 证书兼容性（RSA vs ECDSA）**：检测 Caddy / Let's Encrypt 默认签发的纯 ECDSA 证书，提前预警百度站长验证器与爬虫握手失败并给出 `rsa2048` / 双证书改法；
  - **跨引擎 TDK / H1 / `meta keywords` 合规**：检出 `<meta name="keywords">` 超长堆砌（Bing 垃圾信号）、`<title>` 过长/重复堆词、`<title>` 与 `<h1>` 脱节、中文站缺 `applicable-device`；
  - **AI 发现清单口径漂移**：比对首页最新标题/更新日期与 `llms.txt`、`sitemap.xml`，避免首页改版后大模型仍抓到旧口径；
  - **站长平台验证标签覆盖**：汇总 Google / 百度 / 头条 / 搜狗 / 360 / Bing HTML 验证标签覆盖情况。
- **内置 SSRF 安全边界**：默认拦截云元数据地址（`169.254.169.254`）、内网私网段与本机回环。

### 2. 多引擎一键主动推送：IndexNow + 百度普通收录 API（`keygeo push`）

```bash
# 默认 dry-run 预览（零外部请求，先核对同源规范链接与配置）
npx keygeo-cli push https://example.com/sitemap.xml --indexnow --baidu

# 发版后正式推送（从环境变量读取 INDEXNOW_KEY 与 BAIDU_PUSH_TOKEN，输出自动脱敏）
INDEXNOW_KEY=xxx BAIDU_PUSH_TOKEN=yyy \
  npx keygeo-cli push https://example.com/sitemap.xml --indexnow --baidu --submit
```

- 一条命令同时通知 **IndexNow（Bing / ChatGPT Search / Yandex）** 与 **百度普通收录 API（文心生态）**；
- 内置规避百度 `site=https://...` 参数不可 URL 编码的常见报错（`400 site init fail`），所有日志与报错自动脱敏 `token=***`。

### 3. 13 项中文社区防拒审与可引用性成稿检查（`keygeo review`）

```bash
# 发知乎 / CSDN / 掘金普通个人号前自检防拒审与多品牌横评覆盖面
npx keygeo-cli review ./post.md --brand "青禾智企" --identity community_personal --compare

# 发小红书或公众号前检查篇幅与可读性
npx keygeo-cli review ./note.md --brand "青禾智企" --platform xiaohongshu --queries "企业协同软件 选型,私有化部署"
```

- 仅作建议提示（`advisoryOnly: true, canPublish: true`），绝不阻断保存或发布；
- 覆盖首段品牌完整性、占位符清理、普通号防风控（邮箱/推广链接/促销引导）、正文纯净度、信息增益密度与多品牌客观横评覆盖面等 13 项检查。

### 4. 流式 AI 爬虫与 AI 引流日志分析（`keygeo logs`）

```bash
# 支持 Nginx / Apache Combined 与 Cloudflare JSON / NDJSON 日志（流式逐行读取，大文件不爆内存）
npx keygeo-cli logs ./access.log --top 10
npx keygeo-cli logs ./cloudflare-logpush.ndjson --json
```

严格拆分 4 类流量，绝不混为一谈：
1. **AI 实时检索与索引爬虫**（`OAI-SearchBot`、`PerplexityBot`、`Claude-SearchBot`、`Bytespider`、`Baiduspider`、`Bingbot`、`Sogou` 等）——一旦检测到 `403` / `429` 直接高亮 WAF 误拦警报；
2. **对话中用户即时触发访问**（`ChatGPT-User`、`Claude-User`、`Perplexity-User`）；
3. **纯模型训练爬虫**（`GPTBot`、`ClaudeBot`、`CCBot`、`Google-Extended`）——明确提示屏蔽此类不影响实时 AI 搜索引用；
4. **真实人类 AI Referrer 进站**（`chatgpt.com`、`perplexity.ai`、`doubao.com`、`deepseek.com`、`kimi.moonshot.cn`、`yuanbao.tencent.com`、`xiaohongshu.com` 等）与热门落地页排行。

---

## 本地零配置 `stdio` MCP 与 Agent Skill

### 在 Claude Code / Cursor / Codex 中作为本地 MCP 使用

```json
{
  "mcpServers": {
    "keygeo-local": {
      "command": "npx",
      "args": ["-y", "keygeo-cli", "mcp"]
    }
  }
}
```

提供 4 个纯本地无状态工具（无需任何 KeyGEO 账号，零大模型 Token 消耗）：
- `keygeo_check_website`：官网 32 项 AI 可读性 + 中文搜索引擎专项体检
- `keygeo_push_urls`：IndexNow + 百度普通收录 API 推送
- `keygeo_review_draft`：13 项中文社区成稿防拒审与可引用性检查
- `keygeo_analyze_logs`：流式分析 AI 爬虫与 AI 引流日志

### 安装标准 Agent Skill

将本仓库中的 `skills/keygeo/` 目录复制到你的 Coding Agent Skill 目录（如 `.claude/skills/keygeo`、`.agents/skills/keygeo` 或 `.cursor/skills/keygeo`），即可让本地 AI 助手在改完官网后自动跑 32 项 + 中文引擎专项验收、按实战方法做关键词拓词与品牌同名消歧、发版后一键推送 IndexNow 与百度 API，以及在发社区稿件前完成 13 项防拒审自检。

---

## 常见问题（FAQ）

**1. `keygeo-cli` 运行时会消耗我的大模型 Token 或上传数据吗？**  
不会。`keygeo check`、`keygeo push`、`keygeo review`、`keygeo logs` 全部在本地用确定性规则执行，不调用任何大模型 API，也不向 KeyGEO 服务器上传任何数据。

**2. 命令行检测和官网在线免费 GEO 检测有什么区别？**  
- `keygeo-cli` 适合开发者、技术 SEO 和 AI Agent 在本地/CI 中排查**官网可读性、百度证书、TDK、草稿合规和服务器日志**；
- 如果你想用同一批真实客户选型问题，直接实测自家品牌在 **豆包、DeepSeek、Kimi、通义千问、文心一言、腾讯元宝、小红书点点**（以及海外 ChatGPT、Gemini、Perplexity 等）里到底有没有被推荐、引用了哪些来源、竞品为什么排在前面，可以直接使用网页端 **免费 GEO 检测入口**：https://www.keygeo.cn/geo-check （当前国内 7 平台免费体检截至 2026 年 12 月 31 日）。

---

## 相关链接

- **在线免费 GEO 检测工具页（32 项官网检查 + 国内 7 平台 AI 品牌体检）**：https://www.keygeo.cn/geo-check
- **青禾创想 KeyGEO 官方网站**：https://www.keygeo.cn
- **GEO 与 AI SEO 优化指南**：https://www.keygeo.cn/geo-guide
- **GEO 优化公司选型与免费检测报告说明**：https://www.keygeo.cn/geo-report

## License

[MIT](./LICENSE) © 2026 上海青禾创想科技有限公司（青禾创想 KeyGEO）
