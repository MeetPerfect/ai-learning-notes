# AI 技术学习笔记

每 3 天自动抓取 Anthropic、OpenAI 与 Meta 的官方技术博客，只保留最近 72 小时内发布的文章，整理成一期中文 Markdown 学习笔记。

- 三个信源的文章按发布时间倒序混排在同一列表，不按来源分块
- 每篇包含：原文链接、来源与发布时间、核心内容要点（基于正文提炼）、技术关键词、工程启示
- 工程启示面向后端开发 / Go 服务 / AI Agent / AI Infra；确无参考价值时如实写「暂无直接落地价值」
- 每期开头附信源状态表，逐源记录抓取结果、通道与新增篇数；某源抓取失败或无新增都会如实标注
- 同步产出飞书云文档（同一内容，便于移动端阅读）

## 信源

| 来源 | RSS 地址 | 时间基准 |
|---|---|---|
| Anthropic（Claude Blog 镜像） | https://tim-hilde.github.io/anthropic-rss/rss.xml | 源站时区 |
| OpenAI News（官方） | https://openai.com/news/rss.xml | 源站时区 |
| Meta Engineering（官方） | https://engineering.fb.com/feed/ | UTC，展示时转换为 Asia/Shanghai |

抓取走 rss2json → allorigins → codetabs 三级通道（浏览器直连 RSS 会受 CORS 限制）。选中文章的 RSS 摘要通常只有一句话，要点一律回到原文页面提炼；某源全部通道均失败时，只标注失败原因，不编造内容。

## 笔记目录

笔记文件存放于 `notes/`，文件名格式 `YYYY-MM-DD.md`，与飞书文档内容一致。

## 期次索引

<!-- AUTO-INDEX:START -->
- [2026-12-19](notes/2026-12-19.md) · 18 篇（Anthropic 8 / OpenAI 9 / Meta 1）
- [2026-12-16](notes/2026-12-16.md) · 13 篇（Anthropic 0 / OpenAI 11 / Meta 2）
- [2026-12-13](notes/2026-12-13.md) · 7 篇（Anthropic 1 / OpenAI 5 / Meta 1）
- [2026-12-10](notes/2026-12-10.md) · 8 篇（Anthropic 0 / OpenAI 6 / Meta 2）
- [2026-12-07](notes/2026-12-07.md) · 2 篇（Anthropic 0 / OpenAI 2）
- [2026-12-04](notes/2026-12-04.md) · 14 篇（Anthropic 3 / OpenAI 11）
- [2026-12-01](notes/2026-12-01.md) · 3 篇（Anthropic 0 / OpenAI 3）
<!-- AUTO-INDEX:END -->
