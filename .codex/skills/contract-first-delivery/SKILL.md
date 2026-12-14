---
name: contract-first-delivery
description: 在修复、接口或结构化输出变更、语义判断和分步交付前固定原始范围与可执行正反例。普通修复复用轻量约定，显式选择或已有消费者绑定的机器合同按版本校验。适用于兼容、权限、独立预期和验收边界容易被实施改变的任务。
---

# Contract First Delivery

## 先判断已有约束，再选材料

先核对用户原目标、全部必需结果、完成条件、权责和实际消费者。把已有约定、用例和验收记录作为入口，缺哪项补哪项。分步实施仍须覆盖全部原始要求。

1. **已有机器合同或明确选用完整包。** 先查旧任务、调用方与项目要求绑定的格式、版本、校验器和证据。即使只是小修，也必须按绑定版本运行对应校验，保留原件和失败结果。明示选择完整包时执行下节。缺工具、版本不符或阻断项未解决，记录缺口，暂停依赖该校验的动作，不得改走轻量路径或用当前示例替旧合同过关。
2. **其余任务用一份可执行约定。** 写清用户行为、真实入口、固定输入与正确输出、关键失败和反例、允许实施与禁止写入的范围、可执行检查及独立验收方式。普通可逆修复直接复用原约定和失败用例，不强制新建机器包或审批。缺陷先在真实入口复现目标失败，修复后用同例和相关回归复测，再按风险独立复核差异。环境错误单列。新增行为先定正反例。结构化输出按消费者补充必要的格式、兼容检查和示例。
3. **高风险要求叠加到两条路径。** 涉及语义、权限、身份、状态或验收口径时，实施前由有权人提供或确认独立于候选的正确预期，保留人工编写的答案、来源、反例、兼容条件、允许和禁止的操作。先做合同与语义联合前审，分别确认边界与可实施性。缺业务决定或授权时只暂停相关动作。实施后由未实施者按原范围与实际差异独立验收。不得由候选或生成模型替代人工答案。

例如导出遗漏末行，沿用原导出入口和两行输入，核对两行均在且空输入仍为空。若改为按权限隐藏末行，须先确认哪些人能看哪些行，并固定允许和拒绝两类答案。

## 显式选用的 v2 机器包

按[完整参考](references/REFERENCE.md)准备六件，编码前运行本包校验器，消除阻断项。旧版回放用原校验器，迁移另存并复核消费者。

- `constitution.json` 保存原目标、必需结果、排除项、边界、兼容、发布、质量与测试、完成与停止条件及范围变更权限。
- `module-contract.json` 定义输入输出、依赖、状态、错误、约束、消费者与覆盖全部要求的有序实施步骤。
- Create `artifact.schema.json` before implementing structured output behavior. 先确定结构约束，再实现结构化输出。用 `example.valid.json` 给出合法样例。`golden.json` 必须有独立人工答案、来源和复核说明。
- `acceptance-policy.json` 分开阻断与建议、证据能支持的结论及收尾字段。

## Completion Discipline

The smallest safe implementation slice is an entry point, not a default task or Session completion boundary.

- Do not replace the original scope with a smaller contract created for the first slice.
- Do not mark the task or Session done because one schema, fixture, contract test, implementation slice, or validation gate passed.
- Treat deletion, weakening, deferral, or transfer of an original must-have as a Scope Delta. Require explicit human approval for a material Scope Delta before using it to declare completion.
- Stop before full completion only for an allowed termination condition. Distinguish a verified blocker or required human decision from ordinary unfinished work.
- Final validation must compare landed artifacts with both the slice contract and the original goal, must-have ledger, and completion rule.

## 从安装目录运行

将 CFD_ROOT 设为本文件所在目录的绝对路径。在任意工作目录执行下列命令。验证实际合同时把最后一个参数换成实际包目录。

```sh
python3 "$CFD_ROOT/scripts/validate_contract_package.py" "$CFD_ROOT/examples/minimal-contract"
```

授权范围内的实现细节可直接探索。业务期望、权限、兼容或关键失败语义不明确时只澄清缺失部分。业务结果变化、删减要求或扩大权限须记录范围变化并取得相应批准。

## Evidence Boundary

A passing validator proves only that the package has the required structure and explicit cross-file relationships checked by the script. It does not prove business semantics, production readiness, security, performance, or suitability for every project.
