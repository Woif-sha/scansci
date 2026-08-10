---
name: scansci-pdf
description: 通过 scansci 获取学术文献：检索、书目身份校验与 PDF 下载。
disable-model-invocation: true
---

# scansci

只在用户手动调用后执行。本 Skill 负责学术文献检索、书目身份校验与 PDF 获取；论文阅读、OCR、分析、比较、摘要、翻译、综述写作和非学术 PDF 不在范围内。

## 运行契约

- 以当前会话暴露的 Runtime Tool Schema 作为工具名称、参数、默认值、枚举、能力和返回结构的唯一事实来源。
- 把工作流步骤理解为 Capability Requirement，并将其绑定到当前可用的一个或多个工具；不要让用户替 Agent 选择工具。
- 把工具输出视为 Route Evidence。只有用户请求的 User Route 达到工作流后置条件时才算完成；工具调用成功本身不代表任务完成。
- 当前能力无法满足后置条件时，保留有用的部分结果，明确说明 Capability Gap 及受影响的条目，不要把降级结果报告为成功。
- 只报告会影响用户决定的范围、确认、必要操作、关键证据、限制和最终结果，不逐项复述工具调用。

## 分派

- 用户按主题或作者检索文献，包括“检索后下载”：先读取并执行 [`workflows/search.md`](workflows/search.md)。只有用户从 Search Summary 中选定有限集合后，才读取下载工作流。
- 用户提供一个或有限多个 DOI、DOI URL、arXiv ID 或 PMID，或者提供引用文件、粘贴的引用列表并要求获取 PDF：读取并执行 [`workflows/download.md`](workflows/download.md)。
- 机构访问或故障恢复请求：读取 [`workflows/legacy.md`](workflows/legacy.md)，直到 Support Workflow 完成迁移。

每次只加载当前 User Route 所需的工作流。原任务完成前，不把中间搜索、配置、登录或诊断步骤当作最终结果。
