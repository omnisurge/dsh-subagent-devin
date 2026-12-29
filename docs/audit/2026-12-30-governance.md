# 2026-12-30 技术债巡检：变异门禁证据与文档去熵

- 基线：[`75fb8995495d5bde78a56d3660aecef4135cc5ce`](https://github.com/omnisurge/dsh-subagent-devin/commit/75fb8995495d5bde78a56d3660aecef4135cc5ce)（main）
- 范围：完整 Git tree 40 个 blob；定向读取 23 个入口、开发/契约文档、CI、脚本、测试与 provider/client 文件。静态审查及既有公开 CI 日志，不是本次测试执行。
- 原则：维护期仅修缺陷，保留独立仓库与故障域，不合并平台 API、不加业务能力。参考 [Harness Engineering](https://openai.com/index/harness-engineering/) 与 [dead-code-sweep](https://github.com/petekp/agent-skills/blob/main/skills/dead-code-sweep/SKILL.md)，以真实门禁和单一事实源为准。

## P1：变异测试门禁可能把环境故障或无关失败记作指定行为命中

**证据**

- [测试 workflow](https://github.com/omnisurge/dsh-subagent-devin/blob/75fb8995495d5bde78a56d3660aecef4135cc5ce/.github/workflows/test.yml#L9-L39) 使用 ubuntu-latest，先在仓库安装依赖，主线另跑 `sh scripts/mutations.sh`。它没有传入 `PROFILE_NM`；[变异脚本](https://github.com/omnisurge/dsh-subagent-devin/blob/75fb8995495d5bde78a56d3660aecef4135cc5ce/scripts/mutations.sh#L6-L38) 默认取应用 profile 的 node_modules，把该目录的作用域依赖链接到每个临时副本。Hosted CI 在开发指南中明确不具有已安装应用，仓库 npm 安装位置与脚本默认位置不同。除非另外提供该路径，依赖来源不一致；脚本没有未变异副本的相同环境基线。
- [同一脚本 L30–38](https://github.com/omnisurge/dsh-subagent-devin/blob/75fb8995495d5bde78a56d3660aecef4135cc5ce/scripts/mutations.sh#L30-L38) 只检查输出包含 `fail [1-9]`，没有断言失败的测试身份与预期、区分依赖加载失败/超时/测试基础设施错误，或先证明同一测试环境的原始副本全绿。参数 `expect` 仅影响打印文案，不是判定条件。
- 历史 [run 42569896824 的 mutations job](https://github.com/omnisurge/dsh-subagent-devin/actions/runs/42569896824/job/129004752313) 状态 success，脚本/workflow 与当前基线内容相同。日志依次打印 27 条“变红”，每条间隔约 20 秒，与脚本 20 秒测试超时参数接近；未显示实际失败测试名或失败原因。Node 22 [普通 job](https://github.com/omnisurge/dsh-subagent-devin/actions/runs/42569896824/job/129004609312) 确实记录 64 pass、0 fail。普通 job 与变异副本不同，不能用其成功证明变异证据。**未能证明历史 27 项无效，也未能证明指定测试确实杀死变异**；耗时接近不是超时定论。
- [开发指南](https://github.com/omnisurge/dsh-subagent-devin/blob/75fb8995495d5bde78a56d3660aecef4135cc5ce/docs/guides/development.md#L25-L38) 及 [SPEC G1](https://github.com/omnisurge/dsh-subagent-devin/blob/75fb8995495d5bde78a56d3660aecef4135cc5ce/docs/specs/devin-subagent.md#L92-L101) 声称每条变异必须令指定用例变红，实际门禁判定不充分。

**最小建议**

1. 让本地/CI 默认使用已验证的同一套依赖路径；允许显式指定 profile，但入口立即核查临时副本中必要依赖可解析，错误退出并保留必要、脱敏的诊断。
2. 从干净副本先跑一次与变异完全相同的命令、参数、依赖与超时；必须通过后才开始变异。每条变异声明预期测试/断言身份，以结构化测试结果判定；未变异失败、模块加载失败、进程超时/取消、锚点未命中、无关断言失败都归为门禁失败（不是有效 kill）。实际命中的失败才计数；测试和运行环境错误单列。
3. 保留 5 个测试文件和 27 条既有变异的覆盖，不为通过而删除或屏蔽测试。仅重构门禁与验证，不改变插件运行时策略。

**验收**（由开发者运行，当前未执行）

- 在本地已有依赖与不依赖 DSH profile 的干净 CI fixture 中各执行 `npm test` 和 `sh scripts/mutations.sh`。输出基线测试数量/通过情况以及逐条实际失败测试身份、分类和统计。
- 单元合成负例：缺失依赖、未变异副本已失败、故意不存在的锚点、无关测试失败、超时、真实指定断言失败、无效果变异（survivor）。只有最后的真实指定断言失败例计为 kill；其余异常或 survivor 应使门禁非零退出。无需真实 Devin、用户凭据、真实 DSH profile 或网络调用。
- 验证普通 tests 及原有变异数量不缩减。历史日志只保留为当时的执行记录；新的 G1 结论须附实际结构化证据，不能追溯性改写历史实测。

## P2：当前契约的测试引用过期，容易误导验收

**证据**

- [SPEC L20、33、62、78](https://github.com/omnisurge/dsh-subagent-devin/blob/75fb8995495d5bde78a56d3660aecef4135cc5ce/docs/specs/devin-subagent.md#L20-L78) 引用了 `docs/specs/identity.test.mjs`、`test/page.contract.test.mjs`、`test/config.schema.test.mjs`、`test/acp-fake.test.mjs`；完整 tree 无这四个文件。
- [package.json 的 test 脚本](https://github.com/omnisurge/dsh-subagent-devin/blob/75fb8995495d5bde78a56d3660aecef4135cc5ce/package.json#L36-L39) 和 [开发指南现行文件表](https://github.com/omnisurge/dsh-subagent-devin/blob/75fb8995495d5bde78a56d3660aecef4135cc5ce/docs/guides/development.md#L13-L23) 指向 provider/probe/cli/client-contract/client-render 五个实际文件；这些不是相同文件名。不能只把旧路径替换成新路径并宣称覆盖全部要求。
- [SPEC L39、L52–54](https://github.com/omnisurge/dsh-subagent-devin/blob/75fb8995495d5bde78a56d3660aecef4135cc5ce/docs/specs/devin-subagent.md#L35-L55) 的 command 默认描述（应用自带绝对路径）与同一节后文、[Config 声明](https://github.com/omnisurge/dsh-subagent-devin/blob/75fb8995495d5bde78a56d3660aecef4135cc5ce/lib/index.js#L51-L55) 和 [配置指南](https://github.com/omnisurge/dsh-subagent-devin/blob/75fb8995495d5bde78a56d3660aecef4135cc5ce/docs/guides/configuration.md#L19-L21) 的空字符串/自动发现描述冲突。用户应以真实配置默认与显式坏路径行为为准。

**最小建议及验收**

- 把 SPEC 的验收映射更新为现行实际用例（如 client-contract、provider 的 Config/defaults 和假后端测试）；逐项核对覆盖内容、缺失项明确列为待验，不恢复已淘汰的重复测试文件。保留 G3–G6 的真实产物/客户端/真实宿主验证边界。更新 command 默认与显式路径错误条款，不改实际 CLI 查找行为。
- 增加只读文档路径校验（仅校验明确要求当前存在的仓内测试文件/链接；历史提交、历史验收记录、动态路径应允许明确例外）。在合成副本去掉一个被引用测试路径，门禁应报该路径；当前路径全部存在时通过。开发指南只引用规格中的唯一验收映射，历史证据不改写。

## 边界

未运行测试、CI、真实应用、真实 Devin 或付费模型；未核验实际宿主版本及 tarball。只提交治理报告，后续由维护者选定最小改动。未提出破坏公开接口、合并平台 API 或改变部署的方案。
