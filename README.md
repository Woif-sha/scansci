# scansci

简体中文 | [English](README_EN.md)

`scansci` 是一个轻量、纯手动调用的 Agent Skill，用于学术文献检索、书目身份校验和 PDF 获取。它编排独立的 `scansci-pdf` MCP 服务所提供的能力：本仓库的 Skill 名为 `scansci`，`scansci-pdf` 则指 MCP 服务及上游项目。

## 能力范围

Skill 会按需加载四个工作流之一：

- 裸调用维护：仅输入 `$scansci` 时，检查既有 `scansci-pdf` checkout 的上游更新，安全快进并同步已配置的 MCP 客户端。
- 主题或作者检索：支持 Quick Search、Standard Search 和显式请求的 Systematic Search，并完成身份校验、OA 状态判断及 Search Completion Status 报告。
- PDF 获取：支持有限的 DOI、DOI URL、arXiv ID、PMID 集合，以及包含题名、APA 引用、BibTeX 和 DOI 的文献列表。
- 机构访问与针对性恢复：只在用户明确请求或 Route Evidence 表明需要时加载，完成后返回并重试原检索或下载任务。

论文阅读、OCR、全文提取、分析、比较、摘要、翻译、综述写作、引文格式导出、Zotero 管理和非学术 PDF 不属于本 Skill。

## 调用方式

在 Codex 中手动选择或调用 `scansci`，然后提供主题、作者、论文标识符、题名或文献列表。仅调用 `$scansci` 而不附加任务时，会检查并同步既有上游 checkout 与 MCP 安装。`disable-model-invocation: true` 确保普通学术讨论、DOI 文本或相邻任务不会自动启动本 Skill。

主要交互边界：

- 用户明确提供的有限标识符集合直接下载，不重复确认条目集合。
- 由题名或列表解析形成的下载队列只包含身份已验证的条目，并在下载前连同数量和 Paper Library 确认一次。
- “检索并下载”先交付 Search Summary，等待用户选择有限集合，再加载 PDF 获取工作流；检索本身不授权下载全部候选。
- 登录与诊断只是恢复步骤，完成后必须回到原任务；工具调用成功不等于 User Route 完成。

## 本地存储

最终且已验证的 PDF 写入用户选择的 Paper Library 根目录；候选文件、会话、浏览器/Tor 运行时、批次诊断、隔离响应和索引写入独立的 Scan Cache。Scan Cache 可以是 Paper Library 的一个命名子目录，但不能与其为同一目录。真实路径只存在于本机 `scansci-pdf` MCP 配置中；portable Skill 和本仓库都不保存个人绝对路径。

本机确认标记只包含 `schema_version`、`paper_library_explicit` 和 `scan_cache_explicit`，不会复制真实路径。路径确认位于 [`workflows/download.md`](workflows/download.md)，唯一落盘规则位于 [`conventions/storage.md`](conventions/storage.md)。

首次使用内建默认路径时，用户需要在下载前选择位置；已有非默认路径只确认或替换一次，之后直接复用。

机构认证优先使用下载器可复用的 scansci 会话。出版社会话不跨域复用；验证码和凭据只由用户在可见登录界面完成。普通付费墙可复用会话 cookie，Cloudflare 场景则保持同一浏览器上下文并从出版社页面触发正式下载。权威流程位于 [`workflows/recovery.md`](workflows/recovery.md)。

正式出版商下载从已验证的文章页开始，在同一执行面和持久化 publisher profile 中完成页面内机构登录、返回文章、触发正式 PDF 控件和响应捕获。出版社/运行时失败的条件分类位于 [`gotchas/publisher-access.md`](gotchas/publisher-access.md)；其中 IEEE `418` 只在精确命中 `Unable to Load Page`/`Unusual Traffic Detected` 证据时停止 IEEE 请求，不改变其他出版社的常规恢复路径。

## 项目结构

```text
scansci/
├── SKILL.md                 # 手动调用边界、运行契约与最小分派
├── workflows/
│   ├── maintenance.md       # 裸调用时的上游与 MCP 维护
│   ├── search.md            # 主题/作者检索与下载接力
│   ├── download.md          # 标识符、文献列表与共享下载契约
│   └── recovery.md          # 机构访问与针对性恢复
├── conventions/
│   └── storage.md           # Paper Library/Scan Cache 唯一落盘约定
├── gotchas/
│   └── publisher-access.md  # 出版社会话连续性、失败分类与 IEEE 418 特例
├── CONTEXT.md               # 维护者词汇表，不进入运行时加载路径
├── AGENTS.md                # 仓库协作规则
└── docs/agents/             # issue、标签与领域文档约定
```

`SKILL.md` 只指向当前请求需要的工作流。`CONTEXT.md` 用于维护与设计讨论，运行入口不会引用它，从而降低普通调用的上下文开销。

## 设计原则

- Runtime Tool Schema 是工具能力、名称、参数、默认值和返回契约的唯一事实来源。
- 工作流描述稳定的 Capability Requirement、确认边界、后置条件和 Route Evidence，不绑定容易漂移的工具实现。
- Search Summary 根据用户目标组织，不定义固定结果结构或持久化 Search Receipt。
- 能力不足时保留有用的部分结果并明确 Capability Gap，不以静默降级伪装完成。
- 只有出现实际压力时才扩展结构；当前紧凑结构按需加载 workflow 与单一 storage convention，不使用 routing manifest、同步脚本或验收脚手架。

## 开发与许可

本项目源自 [`Rimagination/scansci-pdf/skill`](https://github.com/Rimagination/scansci-pdf/tree/master/skill)，开发基线为上游提交 [`a4f4d2a`](https://github.com/Rimagination/scansci-pdf/commit/a4f4d2a970e8e95eb1878933c339ba8579d0e7d1)。规格和任务通过本仓库的 GitHub Issues 管理。

仓库只接收 Skill 定义、必要的 Agent 配置、许可和简洁项目文档。请勿提交论文、下载文件、引文导出、凭据、Cookie、缓存、研究笔记或其他生成产物。项目沿用 Apache License 2.0；使用者应遵守适用法律、出版商条款和机构访问政策。
