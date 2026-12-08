# ArtiCheck 术语

| 术语 | 含义 |
|---|---|
| Draft / Record | Agent 只能提交 Draft；校验通过后，才由 Runtime 写成不可变的 Record |
| `ReleaseGateStatus` | 审查报告能否发布；与论文是否有问题无关 |
| `ClaimVerdict` | 单条主张是否成立：`SUPPORTED` / `ISSUE` / `INCONCLUSIVE` |
| `StageCacheKey` | 由容器镜像摘要、运行时后端、论文摘要、相关代码子树、环境锁、权重资产、命令、随机种子、输入数据、上游产物与校验器版本算出的阶段指纹；补丁后据此按依赖图精确判断哪些结果失效 |
| O1–O9 | Runtime 提供给 Supervisor 的 9 层结构化观察 |
| ACP（Agent Capability Profile） | 冻结的专业 Agent 能力档案：模型版本、模板、采样参数与工具版本；Supervisor RL 在固定 ACP 下进行 |
| `CONFIRMED` / `SUSPECTED` | 失败定位的可信度：来自日志与退出码 / 来自模型推断 |
| Recorded Replay / Live Sandbox | RL 环境中的缓存回放 / 实时执行 |
| 规划模型 / 停止模型 | Supervisor 的两个决策模型：规划模型（Qwen3-8B）选择下一步获取何种信息；停止模型（Qwen3-1.7B）判断继续取证还是终止 |
| 删失标签（censored label） | 停止模型训练中「剩余预算内能否得出正确结论」无法由已有轨迹判定的状态；训练时屏蔽，交给反事实分支 |
| 反事实分支 | 从同一环境快照分别执行「终止」与「继续」两条 rollout，以两者的价值差作为停止模型的监督信号 |
| 两值组 | GRPO 同组 rollout 只出现两种回报的情况；此时标准差归一化后的优势与奖励差距无关 |
| Recall@FPR≤5% | 先在校准集上把判定阈值调到误报率不超过 5%，再在测试集上比较缺陷召回率 |
| TIS | 截断重要性采样：以截断后的概率比修正异步 rollout 的策略滞后与训推不一致 |
