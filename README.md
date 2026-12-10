# KeyGEO CLI & Agent Skill (`keygeo-cli`)

**中文 AI 搜索优化（GEO / Generative Engine Optimization）开源本地检查工具包、本地 `stdio` MCP 服务与 Coding Agent Skill**  
由 **青禾创想 KeyGEO（上海青禾创想科技有限公司）** 以 MIT 协议开源 · 官网：https://www.keygeo.cn

> Open-source Chinese GEO CLI, zero-config local `stdio` MCP server, and Agent Skill (Claude Code / Cursor / Codex / Antigravity) by **Qinghe Chuangxiang KeyGEO**.

---

## 为什么开源这套工具？

海外现有的 GEO 开源工具大多只关注英文搜索引擎与通用 `llms.txt` 概念，并不了解中文环境下最容易踩的坑：
- **官网看似能打开，但 AI 根本读不到**：国内常见 Next.js/Vue 纯前端空壳页、WAF 误杀 `Bytespider`/`Baiduspider`/`OAI-SearchBot` 返回 403、子页遗留 `noindex`；
- **技术博客或社区文章发不出去、发了 AI 也不摘引**：普通个人号在知乎/CSDN/掘金/小红书误带商务邮箱、外链或促销词触发机审驳回，或者全是泛泛而谈的宣传腔；
- **服务器日志里到底来了哪些 AI 爬虫、有没有真实 AI 引流不清楚**：把纯训练爬虫和实时检索爬虫混为一谈，产生不必要的封禁焦虑。

`keygeo-cli` 纯本地运行、零账号门槛，直接解决这三件高频研发与增长日常检查。

---

## 四大核心能力

### 1. 官网 32 项 AI 可读性 + 中文搜索引擎专项体检（`keygeo check`）

```bash
# 单页 32 项 + 百度 TLS / TDK / AI 清单漂移体检
npx keygeo check https://example.com

# 首页 + 自动抽查最多 4 个高价值核心子页（价格/产品/FAQ/文档/关于页）
npx keygeo check https://example.com --pages 5

# 接入 CI 门禁：仅在出现 P0 必改硬伤（爬虫 403、CSR 空壳、noindex 误配等）时返回退出码 2
npx keygeo check https://example.com --pages 5 --fail-on p0

# 检查本机开发服（默认防 SSRF 禁止 localhost，需显式开启）
npx keygeo check http://localhost:3000 --allow-localhost
```

- **反焦虑分级**：明确区分 **P0 必改硬伤**、**P1 重要建议** 与 **选配参考**（`llms.txt`、`mcp/server-card.json` 等按需补充，不制造伪焦虑）。
- **中文搜索引擎独家体检（零大模型 Token）**：
  - **百度 HTTPS 证书兼容性（RSA vs ECDSA）**：检测 Caddy / Let's Encrypt 默认签发的纯 ECDSA 证书，提前预警百度站长验证器与旧版爬虫握手失败并给出 `rsa2048` / 双证书改法；
  - **跨引擎 TDK / H1 / `meta keywords` 合规**：检出 `<meta name="keywords">` 超长堆砌（Bing 垃圾信号）、`<title>` 过长/重复堆词、`<title>` 与 `<h1>` 脱节、中文站缺 `applicable-device`；
  - **AI 发现清单口径漂移**：比对首页最新标题/更新日期与 `llms.txt`、`sitemap.xml`，避免首页改版后大模型仍抓到旧口径；
  - **站长平台验证标签覆盖**：汇总 Google / 百度 / 头条 / 搜狗 / 360 / Bing HTML 验证标签覆盖情况。
- **内置 SSRF 安全边界**：默认拦截云元数据地址（`169.254.169.254`）、内网私网段与本机回环。

### 2. 多引擎一键主动推送：IndexNow + 百度普通收录 API（`keygeo push`）

```bash
# 默认 dry-run 预览（零外部请求，先核对同源规范链接与配置）
npx keygeo push https://example.com/sitemap.xml --indexnow --baidu

# 发版后正式推送（从环境变量读取 INDEXNOW_KEY 与 BAIDU_PUSH_TOKEN，输出自动脱敏）
INDEXNOW_KEY=xxx BAIDU_PUSH_TOKEN=yyy \
  npx keygeo push https://example.com/sitemap.xml --indexnow --baidu --submit
```

- 一条命令同时通知 **IndexNow（Bing / ChatGPT Search / Yandex）** 与 **百度普通收录 API（文心生态）**；
- 内置规避百度 `site=https://...` 参数不可 URL 编码的常见报错（`400 site init fail`），所有日志与报错自动脱敏 `token=***`。

### 3. 13 项中文社区防拒审与可引用性成稿检查（`keygeo review`）

```bash
# 发知乎 / CSDN / 掘金普通个人号前自检防拒审与横评宽度
npx keygeo review ./post.md --brand "青禾智企" --identity community_personal --compare

# 发小红书或公众号前检查篇幅与可读性
npx keygeo review ./note.md --brand "青禾智企" --platform xiaohongshu --queries "企业协同软件 选型,私有化部署"
```

- 仅作建议提示（`advisoryOnly: true, canPublish: true`），绝不阻断保存或发布；
- 覆盖首段品牌完整性、占位符清理、普通号防风控（邮箱/推广链接/促销引导）、正文纯净度、信息增益密度与多品牌客观横评覆盖面等 13 项检查。

### 4. 流式 AI 爬虫与 AI 引流日志分析（`keygeo logs`）

```bash
# 支持 Nginx / Apache Combined 与 Cloudflare JSON / NDJSON 日志（流式逐行读取，大文件不爆内存）
npx keygeo logs ./access.log --top 10
npx keygeo logs ./cloudflare-logpush.ndjson --json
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

提供 4 个纯本地无状态工具（无需任何 KeyGEO 账号）：
- `keygeo_check_website`
- `keygeo_push_urls`
- `keygeo_review_draft`
- `keygeo_analyze_logs`

### 安装标准 Agent Skill

将本仓库中的 `skills/keygeo/` 目录复制到你的 Coding Agent Skill 目录（如 `.claude/skills/keygeo`、`.agents/skills/keygeo` 或 `.cursor/skills/keygeo`），即可让本地 AI 助手在改完官网后自动跑 32 项 + 中文引擎专项验收、按实战方法做关键词拓词与品牌同名消歧、发版后一键推送 IndexNow 与百度 API，以及在发社区稿件前完成 13 项防拒审自检。

---

## 需要多引擎真实排名与竞品对比？

`keygeo-cli` 专注解决单机本地自查（官网可读性、单篇稿件质量、服务器爬虫日志）。  
如果你希望定期用同一批真实客户问题，在 **豆包、DeepSeek、腾讯元宝、Kimi、文心一言、通义千问及小红书点点** 中实测品牌的真实推荐比例、拆解竞品为何被推荐并生成系统化优化方案，欢迎访问 **青禾创想 KeyGEO**：https://www.keygeo.cn

---

## License

[MIT](./LICENSE) © 2026 上海青禾创想科技有限公司（青禾创想 KeyGEO）
