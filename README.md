<div align="center">
  <img src="assets/logo.svg" width="88" height="88" alt="Agent Atlas 标志" />

# Agent Atlas · AI Agent 产品经理实战

  <p><b>给产品经理的两篇开源中文教程，从判断什么值得交给 Agent 做，到验证它能否上线。</b></p>
  <p>
    <a href="book1/README.md"><img src="https://img.shields.io/badge/产品方法-10%20章-b7791f?style=flat-square&amp;labelColor=403d36" alt="入门篇，产品方法 10 章" /></a>
    <a href="book2/README.md"><img src="https://img.shields.io/badge/产品工程-11%20章-2c6f75?style=flat-square&amp;labelColor=403d36" alt="进阶篇，产品工程 11 章" /></a>
    <a href="LICENSE-CONTENT"><img src="https://img.shields.io/badge/书稿-CC%20BY--SA%204.0-29271d?style=flat-square&amp;labelColor=403d36" alt="书稿许可 CC BY-SA 4.0" /></a>
    <a href="LICENSE-CODE"><img src="https://img.shields.io/badge/代码-Apache%202.0-4b6f3d?style=flat-square&amp;labelColor=403d36" alt="代码许可 Apache 2.0" /></a>
  </p>
  <p>
    <a href="book1/00-introduction.md">阅读入门篇</a> ·
    <a href="book2/00-introduction.md">阅读进阶篇</a> ·
    <a href="#完整目录">完整目录</a> ·
    <a href="CONTRIBUTING.md">参与贡献</a> ·
    <a href="STYLE_GUIDE.md">写作规范</a>
  </p>
</div>

<br/>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <img src="assets/banner-light.svg" width="1000" alt="Agent 产品从选择场景、设计执行路径到评估与上线的过程" />
  </picture>
</div>

## 从一个产品问题读起

用户请 Agent 退订并退款。服务商返回了受理编号，钱还没到账。产品界面该显示“已完成”还是“处理中”？如果服务商只同意部分退款，谁来决定接不接受？

这类问题需要同时考虑**用户想要的结果、Agent 获得的授权和能证明结果的证据**。两篇教程可以独立阅读，也可以带着实际项目中的问题直接查阅。

| 你要做的判断 | 推荐章节 | 读的时候留意什么 |
| --- | --- | --- |
| 新需求值得用 Agent 做吗？ | [入门篇 2 · 机会识别与场景选择](book1/02-opportunity-and-scenario-selection.md) | 比较任务价值、可行性和风险。 |
| 退订和退款能让 Agent 自己办到哪一步？ | [入门篇 4 · Agent 产品定义](book1/04-agent-product-definition.md) | 列出允许的动作、需要确认的条件和完成证据。 |
| 采购订单提交超时，直接重试会重复下单吗？ | [进阶篇 8 · 可靠性工程](book2/08-reliability-engineering.md) | 先查外部订单状态，再决定从哪一步恢复。 |
| 新版本试了十道题，答对九道就能上线吗？ | [进阶篇 7 · 评估工程](book2/07-harness-and-eval-engineering.md) | 检查样本覆盖范围、执行过程和旧版本表现。 |
| 调研任务需要多个 Agent 分工吗？ | [进阶篇 11 · 多 Agent 协作](book2/11-multi-agent-engineering.md) | 先比较单个 Agent 的表现，再核算交接成本和权限风险。 |

## 两篇教程怎么选

| [入门篇 · Agent 产品方法](book1/README.md) | [进阶篇 · Agent 产品工程](book2/README.md) |
| --- | --- |
| <a href="book1/00-introduction.md"><img src="assets/covers/book1-agent-product-method-cover.png" width="180" alt="阅读《AI Agent 产品经理实战》入门篇" /></a> | <a href="book2/00-introduction.md"><img src="assets/covers/book2-agent-product-engineering-cover.png" width="180" alt="阅读《AI Agent 产品经理实战》进阶篇" /></a> |
| 从客户服务与事务办理、企业知识与办公两组案例出发，沿着产品生命周期学习场景选择、产品定义、评估和运营。 | 按工程问题查阅上下文、知识、记忆、工具和执行路径的设计方法，再看怎样让用户接管任务、验证可靠性和持续运营。 |

两篇正文均已收录，仍在持续校订。仓库维护 Markdown 书稿和可编辑图示，暂不提供网站、PDF 或配套工程脚手架。

## 完整目录

### 入门篇

| 章节 | 核心问题 |
| --- | --- |
| [引言](book1/00-introduction.md) | 为什么 Agent 产品需要独立的产品方法？ |
| [1. AI Agent 产品入门](book1/01-ai-agent-product-basics.md) | 用户需要的是一次回答，还是一个可验证的结果？ |
| [2. 机会识别与场景选择](book1/02-opportunity-and-scenario-selection.md) | 什么需求真正值得 Agent 化？ |
| [3. 用户研究与任务建模](book1/03-user-research-and-task-modeling.md) | 怎样把需求还原成真实任务？ |
| [4. Agent 产品定义](book1/04-agent-product-definition.md) | 怎样定义 MVP、自主等级和人工介入边界？ |
| [5. 交互、信任与控制权](book1/05-interaction-trust-and-control.md) | 怎样让用户理解、控制并接管 Agent？ |
| [6. 从产品需求到能力方案](book1/06-from-requirements-to-capabilities.md) | 怎样把产品要求映射为模型、知识、工具和工作流？ |
| [7. Agent 评估体系](book1/07-agent-evaluation.md) | 怎样证明产品有效，而不只是演示效果好？ |
| [8. 可靠性、安全与成本](book1/08-reliability-safety-and-cost.md) | 怎样管理错误行动、权限、隐私和单位经济性？ |
| [9. 上线、运营与持续迭代](book1/09-launch-operations-and-iteration.md) | 怎样从真实失败和用户反馈中持续改进？ |
| [10. 产品路线图与组织协作](book1/10-roadmap-and-collaboration.md) | 何时扩展能力，团队怎样共同负责结果？ |
| [后记](book1/11-afterword.md) | 做 Agent 产品需要长期坚持哪些判断？ |

### 进阶篇

| 章节 | 核心问题 |
| --- | --- |
| [引言](book2/00-introduction.md) | 产品经理为什么需要理解 Agent 产品工程？ |
| [1. Prompt 与 Context Engineering](book2/01-prompt-and-context-engineering.md) | 模型每一步应该看到什么？ |
| [2. Retrieval / Knowledge Engineering](book2/02-retrieval-and-knowledge-engineering.md) | 什么材料可以成为当前判断的依据？ |
| [3. Memory Engineering](book2/03-memory-engineering.md) | 什么信息应该被记住、更新或遗忘？ |
| [4. Tool Loop Engineering](book2/04-tool-loop-engineering.md) | Agent 怎样行动、观察、继续和停止？ |
| [5. Graph Engineering](book2/05-graph-engineering.md) | 怎样把状态和路径变成可恢复机制？ |
| [6. Agent Experience Engineering](book2/06-agent-experience-engineering.md) | 用户怎样委托、理解和接管长任务？ |
| [7. Eval Harness 与评估工程](book2/07-harness-and-eval-engineering.md) | 怎样把质量判断变成发布证据？ |
| [8. Reliability Engineering](book2/08-reliability-engineering.md) | 系统怎样在失败后仍然保持业务正确？ |
| [9. Safety Engineering](book2/09-safety-engineering.md) | 怎样限制 Agent 做出不可接受的行动？ |
| [10. Production Engineering](book2/10-production-engineering.md) | 怎样把版本、发布、观测和运营接成闭环？ |
| [11. Multi-Agent Engineering](book2/11-multi-agent-engineering.md) | 怎样把职责拆分成可验证、可恢复且权限隔离的协作？ |
| [后记](book2/12-afterword.md) | 怎样避免把 Engineering 变成术语清单？ |

## 适合谁阅读

- 希望转向 AI 产品或 Agent 产品的产品经理；
- 正在负责 Agent 产品，希望补齐工程判断能力的从业者；
- 需要与设计、算法、工程、安全和运营团队共同交付 Agent 的项目负责人。

默认读者理解基本产品工作，不要求具备模型训练或 Agent 编程经验。本书也不提供需要搭建环境的完整工程代码。

## 项目结构

```text
.
├── .github/              # Issue 与 Pull Request 模板
├── assets/               # 标志、明暗横幅和两篇书稿的封面
├── book1/                # 入门篇正文与插图
├── book2/                # 进阶篇正文与插图
├── diagrams/
│   ├── source/           # 可编辑 Mermaid 源文件
│   └── svg/              # 正文使用的生成结果
├── references/           # 来源与迁移记录
├── scripts/              # 图示同步与内容检查工具
├── CONTRIBUTING.md       # 贡献流程
├── STYLE_GUIDE.md        # 写作和排版规范
├── README.md
├── LICENSE-CONTENT       # 书稿与插图许可证
└── LICENSE-CODE          # 脚本与图源许可证
```

## 本地检查

阅读和修改正文不需要安装依赖。提交前，在仓库根目录用 Node.js 运行只读检查。

```bash
node scripts/check-content.mjs
```

如果修改了 Mermaid 源文件，请按[图示说明](diagrams/README.md)准备 `pnpm` 和本地 Chrome 或 Chromium。下面的命令会用项目锁定的 Mermaid CLI 版本重新生成全部 SVG 图示。生成后再跑一次只读检查。

```bash
node scripts/sync-diagrams.mjs render
```

## 参与贡献

欢迎通过 Issue 或 Pull Request：

- 报告错别字、失效链接和事实错误；
- 提出更清楚的表达建议；
- 补充有代表性的 Agent 产品案例；
- 讨论方法、模板和检查表的适用边界。

提交建议时，请说明对应篇章、章节和问题背景。完整流程和内容边界见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 来源与致谢

本项目是在原书基础上，面向 AI 产品经理重新组织和改写的独立书稿。内容来源与处理方式见[原书内容迁移表](references/source-migration-map.md)，本仓库不是原作者官方仓库。

原书《[深入理解 AI Agent：设计原理与工程实践](https://github.com/bojieli/ai-agent-book)》由[李博杰（Bojie Li）](https://github.com/bojieli)创作，原项目维护于 [`bojieli/ai-agent-book`](https://github.com/bojieli/ai-agent-book)。

## 许可证

本项目采用双许可证：

- 书稿、说明文档和插图采用 [CC BY-SA 4.0](LICENSE-CONTENT)；
- `scripts/`、`diagrams/source/` 及其他代码采用 [Apache License 2.0](LICENSE-CODE)。

使用或改编内容时请保留本项目与原书署名，并注明修改。原书内容仍受其原始许可证约束，来源与改写关系见[原书内容迁移表](references/source-migration-map.md)，保留署名见 [NOTICE](NOTICE)。
