---
name: keygeo
description: Run local Chinese GEO (Generative Engine Optimization) checks with keygeo-cli — 32-item website AI readability audit + Baidu RSA TLS / TDK / meta keywords / llms.txt drift checks, multi-engine IndexNow + Baidu API push, 13-item Chinese community anti-rejection draft review, and streaming Nginx/Cloudflare AI crawler & AI referrer log analysis. Use whenever building/updating a website for AI search visibility, auditing TDK/keywords, pushing new URLs after release, writing articles for Zhihu/CSDN/Juejin/WeChat/Xiaohongshu, or diagnosing AI bot 403 blocks.
---

# KeyGEO Local GEO Skill (`keygeo-cli`)

Open-sourced under the MIT License by **青禾创想 KeyGEO（上海青禾创想科技有限公司）** · https://www.keygeo.cn

## When to Use This Skill

1. **After modifying website routes, SSR/metadata, TDK/keywords, `robots.txt`, `sitemap.xml`, `llms.txt`, or JSON-LD**: run `keygeo check` (or local MCP tool `keygeo_check_website`) to verify AI crawlers and Chinese search engines (Baidu/Toutiao/Sogou/360) can connect, fetch, and parse the homepage and core subpages without ECDSA-only Baidu handshake issues, CSR empty shells, accidental `noindex`, `meta keywords` stuffing, or `llms.txt` drift.
2. **After deploying a release**: run `keygeo push` (or `keygeo_push_urls`) to notify IndexNow (Bing / ChatGPT Search / Yandex) and Baidu Push API in one command (defaults to dry-run; pass `--submit` explicitly to POST).
3. **When expanding user-intent keywords or diagnosing brand-name collision**: follow the Keyword Expansion & Brand Disambiguation workflows below.
4. **Before publishing brand or technical articles to Chinese communities** (知乎 / CSDN / 掘金 / 微信公众号 / 小红书): run `keygeo review` (or `keygeo_review_draft`) to catch community ad-filter risks, missing evidence, or narrow 1–2 brand comparisons.
5. **When checking whether AI search bots are crawling your site or getting blocked by WAF/CDN**: run `keygeo logs` (or `keygeo_analyze_logs`) on Nginx/Apache or Cloudflare JSON access logs.

## Command Reference

### 1. Website 32-Item + Chinese Search Engine Audit

```bash
# Public site (single page or core 5 pages)
npx keygeo check https://example.com --pages 5

# Local dev server during development (explicitly opt in to localhost)
npx keygeo check http://localhost:3000 --pages 5 --allow-localhost

# CI gate: fail only on P0 blockers (HTTP errors, crawler 403, CSR shell, noindex)
npx keygeo check https://example.com --pages 5 --fail-on p0
```

Guidance for agents:
- Prioritize **P0 blockers** first (homepage unreachable, `robots.txt` / WAF blocking `Bytespider`, `Baiduspider`, `OAI-SearchBot`, `PerplexityBot`, `Bingbot`, accidental `noindex`, or CSR empty shell).
- Pay special attention to **Chinese engine P1 items**:
  - `tls_baidu_rsa`: If Caddy/Let's Encrypt serves an **ECDSA-only** certificate, Baidu Webmaster verification and older Baidu crawlers frequently fail TLS handshakes ("无法连接到您网站的服务器"). Recommend `tls { key_type rsa2048 }` in Caddy or an RSA 2048 / dual RSA+ECDSA certificate.
  - `tdk_keywords_audit`: Keep `<title>` concise (25–36 chars, no 3× repeated phrases), trim `<meta name="keywords">` to 5–8 focused terms (avoiding Bing spam signals), align `<h1>` with `<title>` search terms, and add `<meta name="applicable-device" content="pc,mobile" />` on Chinese responsive pages.
  - `ai_manifest_sync`: Whenever homepage `<title>`, `<h1>`, or core offerings change, update `llms.txt`, `llms-full.txt`, `ai/*.json`, `feed.xml`, and `sitemap.xml` `<lastmod>` together so LLMs do not cite outdated copy.
- Never bypass SSRF protections for cloud metadata (`169.254.169.254`) or private LAN IPs.

### 2. Multi-Engine Active Push (`IndexNow` + Baidu Push API)

```bash
# Dry-run preview first (zero external POSTs)
npx keygeo push https://example.com/sitemap.xml --indexnow --baidu

# Execute real POST after deployment (tokens stay in env vars and are redacted in output)
INDEXNOW_KEY=<key> BAIDU_PUSH_TOKEN=<token> \
  npx keygeo push https://example.com/sitemap.xml --indexnow --baidu --submit
```

Guidance for agents:
- Never commit `BAIDU_PUSH_TOKEN` to git; store it in a gitignored `.env` file (`chmod 600`) or CI secret.
- Google does not support IndexNow; remind the user to submit `sitemap.xml` in Google Search Console (and request indexing for newly added pages).
- For Toutiao/Doubao (字节生态), submit `sitemap.xml` in `zhanzhang.toutiao.com` and optionally load the official Toutiao auto-include JS asynchronously on production hostnames only.

### 3. Keyword Expansion & Brand Disambiguation Workflow (Zero-Token Agent SOP)

When the user asks to improve search visibility or resolve brand-name collision (e.g., Google auto-correcting or mixing a newer brand name with a high-volume similar name):
1. **Audit current TDK/H1/FAQ first** with `keygeo check <url> --pages 5 --json`.
2. **Mine real user-intent queries** instead of guessing internal jargon: check real search autocomplete/suggestions (Google / Baidu / WeChat / Xiaohongshu) and compare search demand (e.g. `AI SEO`, `免费检测`, `多少钱`, `怎么选`, `排名优化`).
3. **Place keywords by engine weight**:
   - Highest weight: `<title>` (put high-intent platform/category terms directly in subpage titles), `<h1>`, visible intro paragraphs, and visible `<details>` / FAQ Q&A matching JSON-LD `FAQPage`.
   - Keep `<meta name="keywords">` concise (5–8 terms per page); put long-tail phrasing in natural body prose and FAQs.
   - Sync updated positioning into `llms.txt`, `ai/*.json`, and `feed.xml`.
4. **Resolve brand-name collision**:
   - Include the exact brand name in homepage `<h1>` and `<title>`;
   - Publish a clear `/about` entity disambiguation statement + `Organization` JSON-LD (`legalName`, `alternateName`, `url`);
   - Add canonical anchor links pointing to the exact homepage URL from owned sister sites and official profiles.

### 4. 13-Item Chinese Community Draft Review (Advisory Only)

```bash
npx keygeo review ./draft.md \
  --brand "品牌规范名" \
  --identity community_personal \
  --compare \
  --queries "核心选型检索词1,核心选型检索词2"
```

Guidance for agents:
- All checks are advisory (`advisoryOnly: true, canPublish: true`) — fix real risks (accidental personal-account emails/promo links, missing concrete evidence, narrow 1–2 brand comparison) and keep copy plain and reader-ready.

### 5. Streaming AI Crawler & Referrer Log Analysis

```bash
npx keygeo logs ./access.log --top 10
```

Guidance for agents:
- Keep **real-time search crawlers** (`OAI-SearchBot`, `PerplexityBot`, `Bytespider`, `Baiduspider`, `Bingbot`, `Sogou`) strictly separate from **model training crawlers** (`GPTBot`, `ClaudeBot`, `CCBot`, `Google-Extended`).
- Highlight any `403` or `429` blocks on real-time search crawlers for WAF/CDN allowlisting.

## Local Zero-Config MCP Mode

Start stdio MCP with:

```bash
npx keygeo mcp
```

Exposed local tools: `keygeo_check_website`, `keygeo_push_urls`, `keygeo_review_draft`, `keygeo_analyze_logs`.
