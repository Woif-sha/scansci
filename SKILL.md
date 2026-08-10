---
name: scansci-pdf
description: 通过 scansci 获取学术文献：检索、书目身份校验与 PDF 下载。
disable-model-invocation: true
---

# scansci

只在用户手动调用后执行。本 Skill 负责学术文献检索、书目身份校验与 PDF 获取；论文阅读、OCR、分析、比较、摘要、翻译、综述写作和非学术 PDF 不在范围内。

## Orchestration Contract

- 以当前 Runtime Tool Schema 作为所有可执行工具事实的唯一来源，把工作流中的 Capability Requirement 绑定到当前可用能力。
- 把工具输出视为 Route Evidence；只有原 User Route 达到工作流后置条件时才算完成。无法满足时保留部分结果并明确 Capability Gap。

## 分派

- 用户按主题或作者检索文献，包括“检索后下载”：先读取并执行 [`workflows/search.md`](workflows/search.md)。只有用户从 Search Summary 中选定有限集合后，才读取下载工作流。
- 用户只提供单篇论文题名、一个或有限多个 DOI、DOI URL、arXiv ID、PMID，或者提供引用文件、粘贴的引用列表并要求获取 PDF：读取并执行 [`workflows/download.md`](workflows/download.md)。
- 用户明确请求机构访问或故障诊断，或者当前 User Route 的证据表明认证、网络、代理、环境或运行时恢复会改变下一步行动：读取 [`workflows/recovery.md`](workflows/recovery.md)，完成后返回并重试原 User Route。

每次只加载当前 User Route 所需的工作流。原任务完成前，不把中间搜索、配置、登录或诊断步骤当作最终结果。
