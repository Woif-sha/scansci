# scansci

`scansci-pdf` 是一个轻量、纯手动调用的 Agent Skill，用于学术文献检索、书目身份校验和 PDF 获取。它依据当前会话中的 scansci MCP Runtime Tool Schema 选择能力，不内置工具清单、参数表、来源数量或固定返回样例。

## 能力范围

Skill 提供三条按需加载的流程：

- 主题或作者检索：支持 Quick Search、Standard Search 和显式请求的 Systematic Search，核验候选身份与 OA 状态，并报告 Search Completion Status 和限制。
- PDF 获取：支持有限 DOI、DOI URL、arXiv ID、PMID 集合，以及题名、APA、BibTeX、DOI 等混合文献列表。
- 机构访问与故障恢复：仅在用户明确请求或原任务证据需要时加载；认证或诊断后必须返回并重试原检索/下载任务。

论文阅读、OCR、全文提取、分析、比较、摘要、翻译、文献综述写作、引文格式导出、Zotero 管理和非学术 PDF 不属于本 Skill。

## 使用方式

在 Codex 中手动选择或点名调用 `scansci-pdf`，并给出目标，例如检索主题、作者名、论文标识符或引用列表。Skill 设置了 `disable-model-invocation: true`，不会因普通学术讨论、DOI 文本或相邻任务自动启动。

常见交互边界：

- 用户明确给出的有限标识符集合直接进入下载，不重复确认集合。
- 列表解析后只把身份已验证的条目放入真实下载队列，并在下载前展示条目、数量和 Paper Library，确认一次。
- “搜索并下载”先交付 Search Summary，等待用户选择有限集合，再加载下载工作流；检索不授权下载全部候选。
- 登录或诊断只是恢复步骤，完成后回到原任务；工具调用成功不等于用户请求完成。

## 本地存储

最终 PDF 写入用户选择的 Paper Library，临时数据写入 Scan Cache。两个真实路径只存在于本机 scansci MCP 配置中，可以不同，也可以相同；portable Skill 和仓库不保存个人绝对路径。

独立的本机确认标记只记录 `schema_version`、`paper_library_explicit` 和 `scan_cache_explicit`，不复制真实路径；其权威结构定义在 [`workflows/download.md`](workflows/download.md) 的共享下载契约中。

首次使用内建默认路径时，下载前需要选择两个位置；已有非默认位置则只确认或修改一次。确认后的配置在后续有限下载中复用。

## 项目结构

```text
scansci/
├── SKILL.md                 # 手动调用边界、运行契约与最小分派
├── workflows/
│   ├── search.md            # 主题/作者检索及下载接力
│   ├── download.md          # 已知标识符、文献列表与共享下载契约
│   └── recovery.md          # 机构访问和故障恢复
├── CONTEXT.md               # 维护者领域词汇表，不在普通执行路径加载
├── AGENTS.md                # 仓库协作约束
└── docs/agents/             # issue、标签和领域文档约定
```

`SKILL.md` 只指向当前请求需要的工作流。`CONTEXT.md` 服务于维护和设计讨论，运行入口不引用它，避免普通任务承担领域文档的上下文成本。

## 设计原则

- Runtime Tool Schema 是工具能力、名称、参数、默认值和返回契约的唯一事实来源。
- 工作流描述稳定的 Capability Requirement、确认边界、后置条件和 Route Evidence，不绑定易漂移的工具实现。
- Search Summary 根据用户目标组织，不定义固定字段或持久化检索回执。
- 能力不足时保留部分结果并明确 Capability Gap，不以静默降级伪装完成。
- 只有出现实际路由、内容或多运行环境压力时才增加结构；当前版本不使用 routing manifest、规则层、同步脚本或验收脚手架。

## 开发与许可

本项目源自 [`Rimagination/scansci-pdf/skill`](https://github.com/Rimagination/scansci-pdf/tree/master/skill)，初始开发基线为上游提交 [`a4f4d2a`](https://github.com/Rimagination/scansci-pdf/commit/a4f4d2a970e8e95eb1878933c339ba8579d0e7d1)。问题与规格通过本仓库 GitHub Issues 管理。

仓库只接收 Skill 定义、所需 Agent 配置、许可和简洁项目文档。不要提交论文、下载结果、引文文件、凭据、Cookie、缓存、研究笔记或其他生成产物。项目沿用 Apache License 2.0；使用者应遵守所在地区法律、出版商条款与机构访问政策。
