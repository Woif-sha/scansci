# 机构访问与故障恢复

本文件定义 Support Workflow。只在用户明确请求机构访问或诊断，或者原 User Route 的 Route Evidence 表明恢复会改变下一步行动时加载；普通检索和下载不预读本文件。登录、诊断或环境就绪都不是独立的 User Route 完成证据。

## 1. 保存恢复上下文

**Capability Requirement：** 记录原 User Route、受阻步骤、相关论文或查询、已完成工作、失败证据和仍需满足的后置条件。用户明确发起恢复时，也要确定恢复服务于哪个检索或 PDF 获取结果。

**后置条件：** Support Workflow 有一个可重试的返回点；没有原任务上下文时，只询问定位该返回点所需的最少信息。

## 2. 选择恢复分支

**Capability Requirement：** 解释原步骤的失败证据，选择能恢复该步骤的最小 Support Workflow 分支，或确认当前 Runtime Tool Schema 存在 Capability Gap。

根据证据选择一个会改变下一步行动的分支：

- `institutional_access`：付费墙、登录过期、需要机构认证，或用户明确要求通过机构访问；
- `diagnostics`：网络、代理、环境或运行时失败，且定位原因能够决定修复或替代行动；
- `capability_gap`：当前 Runtime Tool Schema 没有足以恢复原步骤的能力。

普通的无结果、closed/unknown OA 状态、单一来源失败或仍有优先来源可继续时，返回原工作流处理，不扩大为恢复流程。

**后置条件：** 分支与具体失败证据对应；无法恢复时直接形成有依据的 Capability Gap。

## 3. 机构访问

仅对 `institutional_access` 执行。

**Capability Requirement：** 依据 Runtime Tool Schema 选择与目标论文、出版社或机构入口相符的认证能力，并直接打开所需登录界面。向用户说明当前界面中必须完成的操作和何时返回；凭据始终由用户在登录界面输入，不在对话或 Skill 中收集、保存或转述。

用户明确指定访问来源时遵从该来源。未指定时保持下载工作流的来源优先关系，不把某个登录工具或机构方案固化为默认。

**后置条件：** 有 Route Evidence 表明认证会话可用于原受阻步骤，或有明确的认证失败/Capability Gap。界面打开或用户完成登录动作本身不等于原任务完成。

## 4. 故障诊断

仅对 `diagnostics` 执行。

**Capability Requirement：** 从当前 Runtime Tool Schema 选择能区分实际下一步的最小诊断能力，定位网络、代理、环境或运行时故障。只执行与原失败相关的诊断；不要为一般失败运行全面健康检查，也不要用静默回退掩盖错误。

报告诊断结论和必要操作。需要用户更改外部网络、提供授权或作出配置选择时，明确暂停点；当前任务范围内、已获授权且可逆的恢复动作可直接执行。

**后置条件：** 故障已被修复，或已转化为具体的必要用户操作、不可满足的 Capability Gap 或仍可尝试的原工作流行动。

## 5. 返回并重试

**Capability Requirement：** 恢复保存的原 User Route 上下文，重试准确的受阻步骤，并把新的 Route Evidence 交回原工作流判断。

恢复动作结束后，回到保存的受阻步骤，使用原论文、查询、来源偏好、Search Depth、下载队列与本地配置重试。不要要求用户重新授权已经确认的集合或路径，也不要因恢复而扩展原任务范围。

根据重试后的 Route Evidence 由原工作流判断最终状态：

- 检索回到 Search Completion Status 与 Search Summary；
- PDF 获取回到逐项成功、失败、未解析和最终路径；
- 重试仍无法满足后置条件时，报告部分结果与 Capability Gap。

只向用户报告诊断结论、必要操作和重试结果。Support Workflow 只有在控制权已返回原 User Route，并得到诚实的最终状态后才结束。
