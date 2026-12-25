# 第三方开源参考与公开数据来源声明

`keygeo-cli` 主体代码采用 MIT 许可证发布，运行时零商业闭源依赖。以下公开数据与开源参考资料用于爬虫目录、官方 IP 段核验与 AI 引荐归因：

| 数据文件 / 能力 | 来源 | 许可 / 说明 |
|---|---|---|
| `src/data/cidr-ranges.json` | OpenAI、Anthropic、Perplexity、Google、Microsoft Bing、Apple、Amazon、Mistral、DuckDuckGo、Kimi（月之暗面）、Common Crawl、Parallel、Linkup、Naver、Seznam 等厂商公开发布的官方爬虫 IP 段 | 厂商公开技术文档 |
| `src/data/crawlers.json` | 各厂商官方爬虫文档与公开目录整理，目录结构与部分证据分级参考 MIT 开源项目 [GEOInflow-Lite](https://github.com/yaojingang/GEOInflow-Lite) | MIT / 厂商公开信息 |
| `src/referrer-catalog.ts` | 主流海内外 AI 助手公开域名与 UTM 规则整理 | 公开域名信息 |

## MIT 许可声明（GEOInflow-Lite 参考数据）

Copyright (c) GEOInflow-Lite Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
