# Spark Program | CellSweep — CKB 细胞级资产清理与安全回收工具

## 0. 标题与标签

**标题：** Spark Program | CellSweep — CKB 细胞级资产清理与安全回收工具

**标签：** Spark Program

## 1. 项目概述

CellSweep 是一个非托管的 CKB 细胞级资产清理与安全回收控制台，帮助用户从垃圾 Spore 和空代币 Cell 中回收容量，同时避免销毁有价值的资产。

**项目类型：** 开发者工具 / 钱包安全 / CKB 协议工具。

**线上产品：** https://cellsweep.vercel.app/

**核心功能：**

- X 光透视仪表盘：容量和 Cell 类别。
- Cell 浏览器：隔离、策略导入/导出。
- 熔解与回收：符合条件的 Spore、空 xUDT/sUDT Cell。
- 纯 CKB 整合：安全的纯 CKB Cell（次要操作；减少 Cell 数量，不增加容量）。
- Burn Guard：钱包签名前检查最终交易。

## 2. 团队简介

**核心成员：** Carl — 独立开发者、项目负责人和唯一贡献者。本申请没有其他合作者。

**联系方式：** oxdev6 (Oxdev) · GitHub

- Discord：carlcn6
- 邮箱：carll67788@gmail.com
- Telegram：carl6
- GitHub：[@oxdev6](https://github.com/oxdev6)
- 代码库：https://github.com/oxdev6/CellSweep

**背景：** TypeScript、React/Next.js，以及基于 CCC 的 CKB 钱包集成。当前 CellSweep MVP 包含钱包连接、Cell 分类、隔离、规划和 Burn Guard 包。

## 3. 项目背景

### 3.1 具体场景

一个 CKB 用户打开钱包，只看到总余额，却看不到余额背后的结构。钱包里可能有：

- 空投留下的几十个垃圾 Spore；
- 仍然占用容量的空 xUDT/sUDT Cell；
- 很多笔小额交易留下的分散纯 CKB Cell；
- 一笔 Nervos DAO 存款；
- 一个与 Bitcoin 绑定的 RGB++ Cell；
- 混在其中的一个有价值的 Spore 或代币 Cell。

用户想清理钱包、回收容量，但普通的“发送”或“整合”操作可能销毁数字对象或代币余额。钱包很少解释哪个 Cell 可以安全处理。结果是用户不敢动，容量继续被占用。

### 3.2 为什么这对 CKB 重要

CKB 的 Cell 模型让资产成为一等公民，但也让钱包卫生变成安全问题。每个 Cell 都有 lock、可选 type、data 和容量下限。Spore、xUDT/sUDT、Nervos DAO、RGB++ 各有自己的花费规则。一个能分类 Cell、构造精确交易的工具，对 CKB 生态有直接价值，而不是把其他链的普通钱包功能搬过来。

### 3.3 现有工具为什么不够

CCC 提供交易和签名原语，Spore SDK 提供 Spore 操作，xUDT 工具提供代币操作，钱包显示余额。它们都没有提供一个组合级的安全控制台来回答：*我应该动哪些 Cell、动了会发生什么、哪些绝对不能动？* 自我转账可以合并纯 CKB Cell，但无法告诉用户哪些 Cell 是 Spore、空代币、DAO 存款、RGB++ 资产或未知脚本。CellSweep 的职责是区分这些 Cell，并保护最终交易。

## 4. 解决方案

### 4.1 核心方案

CellSweep 位于 CCC 和协议 SDK 之上，提供非托管的安全层：

1. **发现** 用户钱包中的 Cell。
2. **分类** 为 Spore、xUDT/sUDT、DAO、RGB++、纯 CKB 或未知。
3. **隔离** 用户想保护的 Cell。
4. **规划** 只允许符合条件的操作：Spore 熔解、空代币关闭、纯 CKB 整合。
5. **构造** 带正确 Cell Dep、Witness、手续费和找零的精确交易。
6. **防护** 在签名前检查最终交易，阻止资产损失和策略违规。
7. **签名** 在用户钱包中完成并广播。

### 4.2 用户视角

用户可以打开 CellSweep，看到 40 个可熔解的 Spore、30 个可安全关闭的空 xUDT Cell、100 个可整合的纯 CKB Cell（减少 Cell 数量）。用户可以隔离那个有价值的 Spore，阅读人类可读的交易清单，只签署安全操作。如果交易会销毁 immortal Spore、消耗 DAO Cell、减少 UDT 金额或使用错误网络的 Cell Dep，Burn Guard 会在钱包看到交易之前阻止它。

### 4.3 差异化

- **不是钱包：** CellSweep 不持有私钥或资金。
- **不是协议 SDK：** 它把 CCC、Spore、xUDT 原语组合成安全工作流。
- **不是普通仪表盘：** 它操作具体 Cell，而不是总余额。
- **Bitcoin 参考：** Bitcoin 钱包用 coin control、PSBT 审查和铭文/Runes UTXO 隔离解决了类似的用户体验问题。CellSweep 借鉴的是这种*产品思路*，并适配 CKB 更丰富的 Cell 模型；这只是参考，不是本提案的重点。

**定位。** CellSweep 不是赞助式整合服务，也不是单纯的自我转账工具。CKB 已经支持通过自我转账合并纯 CKB Cell，手续费很低，最小 Cell 为 61/62 CKB；纯 CKB 整合减少的是 Cell 数量，不是总容量。CellSweep 的核心是分类和安全：识别 Spore、xUDT/sUDT、DAO、RGB++ 和未知 Cell，只规划符合条件的操作，并检查最终交易。真正的容量回收来自销毁垃圾 Spore 和空代币 Cell。它没有赞助池、没有补贴，也没有后端托管。

### 4.4 产品预览

| 仪表盘 | Cell 浏览器 |
| --- | --- |
| ![CellSweep 仪表盘](https://raw.githubusercontent.com/oxdev6/CellSweep/refs/heads/master/docs/screenshots/forum/dashboard.jpg?v=20261202) | ![CellSweep Cell 浏览器](https://raw.githubusercontent.com/oxdev6/CellSweep/refs/heads/master/docs/screenshots/forum/cells.jpg?v=20261202) |

| 熔解与回收 | Burn Guard |
| --- | --- |
| ![CellSweep 熔解与回收](https://raw.githubusercontent.com/oxdev6/CellSweep/refs/heads/master/docs/screenshots/forum/sweep.jpg?v=20261202) | ![CellSweep Burn Guard](https://raw.githubusercontent.com/oxdev6/CellSweep/refs/heads/master/docs/screenshots/forum/guard.jpg?v=20261202) |

**线上产品：** https://cellsweep.vercel.app/ · **更多截图：** [README](https://github.com/oxdev6/CellSweep#product-preview)

## 5. 技术方案

### 5.1 技术栈

- TypeScript monorepo：`apps/web`（Next.js 16 / React 19）、`packages/core`、`packages/guard`。
- CCC `@ckb-ccc/core`：Cell、交易、签名器、钱包连接。
- JoyID、UTXO Global、EIP-6963 MetaMask 路径、watch-only。
- Vitest 单元测试；OffCKB/devnet 交易 dry-run。
- 没有新 CKB 脚本、没有赞助池、没有后端托管，也没有服务端签名。

### 5.2 架构

```text
浏览器 UI
  → Cell 发现（CCC / indexer）
  → 网络级协议注册表
  → 分类器和 Spore/xUDT 解析器
  → 操作规划器
  → 精确交易构造器（deps、witnesses、fee、change）
  → 交易清单
  → Burn Guard v2
  → 钱包签名器
  → CKB
```

### 5.3 关键技术点

**网络级注册表。** 主网和测试网的 Cell Dep 不同。当前代码把每个已知 dep 都加到每笔交易；在测试网上会加入只在主网存在的 Spore/Cluster outpoint，导致交易无效。修复方式是按网络建立注册表，包含 code hash、hash type、cell dep、dep type、能力、来源和验证日期。

**容量与手续费。** Cell 必须满足 `capacity >= 8 + occupied(lock) + occupied(type) + len(data)`。标准 secp256k1 Cell 的最小容量是 61 CKB；CKB 官方文档建议实际使用 62 CKB 或更多。实现必须使用 CCC 的实际 `occupiedSize`，不能硬编码。手续费基于最终交易的序列化大小和 shannons/KB，复杂脚本还要考虑 cycle weight。当前虚拟字节公式会高估几个数量级，并可能破坏最小容量。

**Spore 熔解。** 熔解会消耗 Spore，并且不创建 Spore 输出。immortal Spore（`content-type` 包含 `immortal=true`）和 Spore Cluster 不能熔解；cluster proxy/agent Cell 有单独规则。实现会解析 SporeData，使用经过测试的 Spore/CCC 原语，加载正确的 Spore Cell Dep，并对未知部署 fail closed。

**xUDT/sUDT 关闭。** 数据前 16 字节是小端 uint128 金额。零余额 Cell 可以在没有代币输出的情况下被消耗。xUDT 增加了 flags、扩展脚本、owner mode 和可选 witness 数据；不支持的扩展只读。交易必须通过正确的 Cell Dep 加载 xUDT/sUDT 代码。

**Burn Guard v2。** 当前 guard 在最终交易生成之前运行。等 CCC 添加手续费输入、找零、deps 和 witnesses 后，交易可能已经不同。Burn Guard v2 会检查最终交易：冻结输入、只读资产、按类型的 UDT 金额守恒、Spore ID/数据精确性、纯 CKB 整合、occupied capacity、网络正确 deps、手续费上限、输出所有权和作用域覆盖。

**数据刷新。** 当前实时发现限制在 500 个 Cell。本阶段会增加分页和签名前刷新，避免使用已花费或不存在的 Cell。

## 6. 执行计划 / To-Do List

计划为 8 周，测试网优先，最后做一个低价值纯 CKB 主网 canary。Canary 用于验证签名和广播路径，不是容量回收声明；容量回收由测试网 Spore 熔解和代币关闭证明。

| 周 | 工作 | 里程碑 |
| --- | --- | --- |
| 1 | Spore、Cluster、xUDT、sUDT、DAO 的网络级协议注册表；测试向量；移除测试网交易中的主网 deps。 | 注册表 + 测试。 |
| 2 | 交易内核：occupied capacity、实际手续费、找零、Cell Dep、安全手续费输入过滤器。 | Devnet 纯 CKB 整合 dry-run。 |
| 3 | SporeData 解析；immortal/cluster/proxy 处理；带正确 dep 的 Spore 熔解构造器。 | 测试网 Spore 熔解证据。 |
| 4 | xUDT/sUDT 解析；零余额关闭；不支持扩展 fail closed；正确 xUDT/sUDT deps。 | 测试网代币关闭证据。 |
| 5 | 在最终交易上运行 Burn Guard v2；按类型 UDT 守恒；作用域覆盖；对抗性测试。 | Guard 测试报告。 |
| 6 | 整合 allowlist；测试网端到端；交易清单 UI；修复失败。 | 测试网 demo。 |
| 7 | 3–5 次测试网用户测试；一笔低价值纯 CKB 主网 canary；修复问题。 | 用户反馈 + canary 哈希。 |
| 8 | 文档、演示视频、CI、许可证、完成报告、公开发布。 | 公开 beta + 最终报告。 |

### To-do List

- [ ] 增加网络级协议注册表和正确的主网/测试网 Cell Dep。
- [ ] 用最终交易手续费替换虚拟字节估算。
- [ ] 强制 occupied capacity 和安全找零。
- [ ] 解析 SporeData，阻止 immortal/cluster/proxy 熔解。
- [ ] 只关闭普通、零余额的 xUDT/sUDT Cell。
- [ ] 在最终交易上运行 Burn Guard。
- [ ] 增加 UDT 金额守恒和精确数据检查。
- [ ] 限制整合为纯 CKB、允许的锁。
- [ ] 增加分页和签名前刷新。
- [ ] 构建交易清单 UI。
- [ ] 运行测试网 Spore 熔解、代币关闭和整合交易。
- [ ] 运行 3–5 次用户测试并发布报告。
- [ ] 运行一笔低价值纯 CKB 主网 canary。
- [ ] 增加 CI、许可证、文档和演示视频。

## 7. 所需资金与资金分配明细

### 7.1 申请金额

**1,000 美元等值，仅以 CKB 支付。**

预算以美元计价便于审核；所有付款仅申请 CKB。CKB 数量按付款日计算。不申请 USDI。

### 7.2 资金明细

| 类别 | 工作 | 小时 | 按 $20/小时 |
| --- | --- | ---: | ---: |
| 技术 | 协议注册表、网络范围、容量/手续费内核 | 16 | $320 |
| 技术 | Spore 熔解和 xUDT/sUDT 关闭引擎 | 15 | $300 |
| 技术 | Burn Guard v2、整合、对抗性测试 | 9 | $180 |
| 社区 | 3–5 次用户测试、反馈分析、测试网 demo | 5 | $100 |
| 文档 | CI、许可证、文档、演示视频、完成/资金报告 | 5 | $100 |
| **合计** |  | **50** | **$1,000** |

这是一个聚焦的原型预算：覆盖协议正确的测试网回收内核，以及一笔用于验证签名/广播路径的小额纯 CKB 主网 canary；不包含完整主网 GA。带资产的主网 canary、完整钱包矩阵和第三方审计属于后续工作。

### 7.3 付款方式

启动时 20%，其余 80% 按里程碑和最终报告支付，遵循 Spark Program 的标准多签流程。完成报告中会包含公开的资金使用报告。

## 8. 交付物与验证方式

| 交付物 | 完成标准 | 如何验证 |
| --- | --- | --- |
| 开源代码库 | 公开仓库，MIT 或 Apache-2.0 许可证；CI 通过。 | 打开仓库，检查许可证，运行 `npm install`、`npm test`、`npm run typecheck`、`npm run build`。 |
| 网络级协议注册表 | 主网/测试网 Spore、Cluster、xUDT、sUDT、DAO 条目，含来源和验证日期。 | 阅读注册表和测试；确认测试网交易不能包含主网专属 dep。 |
| 精确交易内核 | 从最终交易计算 occupied capacity、手续费、找零和 Cell Dep。 | 运行 devnet/测试网测试；检查手续费和容量断言。 |
| Spore 熔解 | 至少 3 笔测试网 Spore 熔解，使用正确 deps；immortal/cluster/proxy 被排除。 | 打开 explorer 链接和排除测试报告。 |
| xUDT/sUDT 关闭 | 至少 3 笔测试网零余额关闭，使用正确 deps；不支持扩展 fail closed。 | 打开 explorer 链接和失败用例测试。 |
| Burn Guard v2 | 拦截 immortal Spore、cluster、DAO、RGB++、错误网络 dep、减少 UDT 金额、冻结输入和不安全输出。 | 运行 guard 测试；阅读对抗性报告。 |
| 测试网 demo | 公开 URL；用户可以连接钱包、查看 Cell、隔离、规划并阅读清单。 | 打开 demo，按 3 分钟 walkthrough 操作，检查测试网交易哈希。 |
| 用户测试 | 3–5 次测试；任务结果和反馈公开。 | 阅读用户测试报告和链接的 demo。 |
| 主网 canary | 一笔低价值纯 CKB 整合在主网确认，用于验证签名/广播路径。 | 在 CKB explorer 查看交易哈希。 |
| 演示视频 | 3–5 分钟，展示发现、隔离、回收、guard 和测试网证据。 | 观看链接视频。 |
| 完成报告 | 原计划 vs 实际、关键决策、资金使用、剩余工作。 | 阅读公开 Talk 帖子。 |

## 9. 当前状态 vs. 资助范围

| 领域 | 当前状态 | 本 Spark 阶段资助 |
| --- | --- | --- |
| 仪表盘和 Cell 浏览器 | 已有 demo/live、筛选、选择、冻结。 | 保留；改进交易清单和警告。 |
| 隔离 | 本地策略、持久化、JSON 导入/导出。 | 保留；明确说明是钱包本地策略。 |
| 回收规划 | 识别 Spore 和空代币候选。 | 按操作类型的 Spore 熔解和代币关闭构造器。 |
| 交易正确性 | 通用单输出交易；缺少 xUDT/sUDT deps；手续费公式错误；每笔交易加所有 deps。 | 网络级 deps、精确手续费/容量/找零、按操作构造。 |
| Spore 处理 | 元数据/cluster 启发式；未解析 `immortal`。 | 解析 SporeData；阻止 immortal/cluster/proxy；测试网熔解。 |
| xUDT/sUDT 处理 | 只做分类；没有关闭交易。 | 带正确 dep 的零余额关闭；不支持扩展只读。 |
| Burn Guard | 规划阶段检查；只看数据长度。 | 最终交易检查；金额/内容守恒。 |
| 测试 | 24 个单元测试。 | 协议测试、devnet dry-run、测试网证据、对抗性 guard 测试。 |
| 用户验证 | 无。 | 3–5 次测试网用户测试和公开报告。 |
| 主网 | 未证明。 | 一笔低价值纯 CKB 整合 canary，用于验证端到端路径。 |

**本资助不包含：** 带资产的主网 canary、完整钱包矩阵（WalletConnect/硬件/移动端）、DAO/RGB++ 执行、完整第三方审计、主网 GA。

## 10. CKB 契合度

- **Cell Model：** 产品围绕 Cell 级资产、lock、type、data 和容量构建，不是把账户模型工具加上 CKB 标签。
- **Spore/DOB：** Spore 熔解是一等操作，包含 immortal、cluster、proxy/agent 处理。
- **xUDT/sUDT：** 零余额关闭是具体的状态卫生操作，需要类型脚本和 Cell Dep 正确。
- **CCC：** CellSweep 组合 CCC 原语，而不是发明平行的交易栈。
- **状态卫生：** 从垃圾和空 Cell 中回收容量，减少状态膨胀，让 CKB 回到生产性使用。
- **开放原语：** 注册表、分类器、交易构造器和 Burn Guard 可以被钱包和 dApp 复用。
- **Web5 / 用户自主权：** 设计上非托管；隔离策略保存在本地；用户在签名前审查人类可读清单。不托管身份或数据。开放注册表和 guard 可被 DID/Web5 钱包复用。
- **CKB 专用：** CellSweep 不是新链或代币。它的价值直接依赖 CKB 的 Cell 模型、Spore 和 xUDT/sUDT。
