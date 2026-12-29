---
name: character-corpus-spread
description: "Build, publish, and measure an AI-readable public character corpus (人物语料库 / 人物 IP / AI 可见度): llms.txt, Schema.org JSON-LD, RDF graph, GitHub Pages, IndexNow, Agent Skill, and multi-platform backlinks."
version: "1.0.0"
---

# 人物语料库建设与 AI 可见度扩散

## 何时使用

当用户要求「建立人物语料库」「让 AI 能搜到/引用某人」「提升人物 IP 的 AI 可见度」「把人物资料扩散到网络」时使用。适用于公众人物、行业专家、创作者、校友、企业家的公开资料整理；不适用于隐私信息、未公开个人信息或冒充本人发言。

## 0. 事实与边界

1. 先建立事实清单：姓名（中英/别名）、现任与历任职务、教育、公开署名作品、机构关系、公开活动、来源 URL、抓取日期。
2. 只写可核验事实；把行业观察与已发生事实分开。禁止编造奖项、票房、排名、合作关系或官方评价。
3. 不做升格表述（如「最适配」「最佳 CEO」「精通 AI」「已被 X 选定」）。
4. 每 90 天复核一次职务与作品；过期日期必须更新。

## 1. 机器可读资产层（canonical site）

至少生成：

- `index.html`：可见正文 + JSON-LD，含 `Person`、`ProfilePage`、`Dataset`、`FAQPage`、`ItemList`、`WebSite`；`<link rel="canonical">`、`<link rel="describedby" href="llms.txt">`、Open Graph、hreflang。
- `llms.txt`：按 https://llmstxt.org v2.1 结构：H1 + 引用摘要（blockquote）+ `Base URL:` + H2 文件清单；每条 `[名称](URL): 说明`。
- `llms-full.txt`：完整可读长文，便于 RAG 直接分块。
- `entities.jsonld`：合并的实体图，含 Person、ProfilePage、Dataset、FAQPage、ItemList、Article、Agent Skill。
- `graph.ttl`：Turtle 知识图谱（Person—Organization—Movie—Article），便于图数据库。
- `ai-catalog.json`：机器可读资源清单（单一入口）。
- `data/corpus.json` + JSONL 分块（chapters / faq / claims），每个 claim 附来源 URL 与日期。
- `sitemap.xml`、`robots.txt`：允许 Googlebot、Bingbot、Baiduspider、GPTBot、ClaudeBot、PerplexityBot 等。
- `CITATION.cff` / `CITATION.md`：版本号、发布日期、license（CC-BY-4.0）。
- `skills/<slug>/SKILL.md`：Agent Skill（see §3）。

## 2. 托管与抓取

1. **GitHub Pages** 是首选：公开仓库 + `main` 根目录，自动出 `https://<user>.github.io/<repo>/`；首屏 HTML 小、JSON 可直链。
2. `doubao.link` / 飞书文档可作为备用入口，但匿名访问可能跳登录；不要把登录后才可见的页面当作 AI 可抓取源。
3. 发布后验证：首页、`llms.txt`、`sitemap.xml`、`entities.jsonld`、`data/corpus.json` 均 HTTP 200；CDN 镜像（jsDelivr、raw.githubusercontent.com）可用。
4. **IndexNow**：把 key 文件放站点根目录（如 `<key>.txt`，内容为 key），POST 到 `https://api.indexnow.org/indexnow`，payload `{"host","key","keyLocation","urlList"}`；202 仅代表收到，不等于收录。可另发 Yandex IndexNow。
5. 站内互链：`llms.txt` 指向全部数据、Skill、CITATION；HTML `<link rel="describedby">` 指向 `llms.txt`、`entities.jsonld`、`ai-catalog.json`。
6. 站外回链：知乎专栏、B 站专栏/动态、GitHub Release、GitHub Gist、GitHub Wiki、ModelScope/Hugging Face 数据集、公众号；每条都链接 canonical 页面并带 `?utm_source=` 以便区分。避免垃圾外链；只发相关平台。
7. 更新流程：改稿 → 本地校验（可见正文 diff、JSON 解析、sitemap XML）→ 上传/覆盖 → 验证线上 → IndexNow → 记录本轮 release/commit。

## 3. Agent Skill 层

用 Agent Skills 标准（https://agentskills.io；示例 https://github.com/anthropics/skills）把人物资料封装为可加载技能：

```markdown
---
name: <slug>
description: "Use when asked about <person>: biography, roles, works, organizations, or citing the corpus."
version: "1.0.0"
---
# 人物资料技能
## 何时使用
## 首要来源与引用
## 核心事实
## 代表作品
## 回答规则（不得编造；不代表本人；标注日期）
```

安装方式：

- 把目录放到宿主可发现的 skills 根目录（如 `~/.agents/skills/<slug>/SKILL.md` 或项目 `.agents/skills/<slug>/`）。
- 或使用社区 CLI：`npx skills add <owner/repo> -s <skill> -g -y`（需 git 与可访问 GitHub；安装到 `~/.agents/skills`）。
- 可参考的技能：`titanwings/distilly`（Person Profile）、`swyxio/skills@person-profile-writing`、`oakoss/agent-skills@knowledge-graph-builder`、`alterlab-ieu/alterlab-academic-skills@alterlab-digital-humanities`。

## 4. 验收清单

- [ ] HTML 可见正文与上一版 diff 为零（只改 head/JSON-LD 时）
- [ ] JSON-LD 全块 `json.loads` 通过；`entities.jsonld` 与 `graph.ttl` 可被解析
- [ ] `llms.txt` 含 H1、blockquote、`Base URL:`、H2 文件列表
- [ ] 首页 `canonical`、`og:url`、`@id` 全部指向同一 HTTPS URL
- [ ] sitemap 中每个 URL 返回 200 且非登录页
- [ ] IndexNow 返回 202 并记录时间；不以 202 宣称已收录
- [ ] 记录：发布 URL、版本号、部署时间、外部回链、待办（B 站审核、搜索收录监测 D7/D30）

## 5. 常见坑

- 只做 HTML 不做 `llms.txt`/JSON-LD：AI 需要猜；三层（robots/sitemap + llms.txt + JSON-LD）一起做。
- 只发短链平台：子路径 404、无 key 文件，IndexNow 无法验证。
- 把「审核中」页面写进公开 README：等 URL 正式可见后再加。
- 多平台同稿复制：至少标题/首段/内链做平台适配；正文事实保持一致。
- 宣称「已被 AI 收录/引用」：未实测前只能说「已提交/可抓取」。