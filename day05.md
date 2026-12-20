# Day05 · Yuma 共识与 commit-reveal

**核心结论**：Yuma 用质押加权中位数截断异常权重，commit-reveal 用时间锁让抄权重只能抄到过期版本。

**模拟器实测**：运行 `python tools/day05_yuma_sim.py`，作弊矿工 Miner_5 的权重在无保护时为 20.0%，经 Yuma 裁剪后降为 0.0%；作弊验证者 Validator_A 的 vTrust 与分红均归零。异常打分不是被“平均掉”，而是被共识截断、且打分者自己受罚。

![Day05 Yuma 模拟器](screenshots/day05-yuma-simulator.png)

*图：Miner_5 无保护 20.0% 被 Yuma 裁剪到 0.0%，Validator_A 的 vTrust 与分红归零。*

**模拟器省略了什么**：它是单轮静态模型，省略了多轮 EMA 与债券（bond）累积、质押动态变化、commit-reveal 延迟、alpha 价格与排放分配。真实 Yuma 以 κ=0.5 的质押加权中位数为截断线，超出共识的部分被削。

**commit-reveal 为什么限制抄权重**：权重提交时用 Drand 时间锁加密，过 commit_reveal_period（默认 1 tempo）才解密公开，抄权重者只能看到过期权重；矿工排名在隐藏期内变化，抄旧权重就会偏离共识、拉低自己的 vTrust 与分红。

**何时防不住**：矿工表现长期静态、排名几乎不变时，过期权重依然准确，抄权重仍划算。官方文档明确这个 caveat，需要靠任务持续变化或 Liquid Alpha 等机制补。

**主网实测（2026-12-20）**：`btcli query commit-reveal-enabled --netuid 64 --network finney` 返回 **False**——SN64 当前未开启 commit-reveal。这说明该机制是子网级开关、不是全网强制：没开的子网权重提交后立即可见，抄权重风险要靠验证者自律与 Yuma 截断兜底；本地教学链（Day11）则开启了 commit-reveal，我的权重提交后长时间读回为空，正是时间锁在起作用。对照查询 SN1 与 SN13 均返回 **True**（已开启），SN64 为 False。同一机制在不同子网一开一关，对比很直观：选子网时 commit-reveal 是否开启，直接决定权重可见性和抄权重空间。

![Day05 commit-reveal 对比](screenshots/day05-commit-reveal-compare.png)

*图：SN64 返回 False，SN1 与 SN13 返回 True。*

**我的收获**：共识机制防的不是“打错分”，而是“串通打分”和“抄作业”；但机制都有边界，边界本身值得写进笔记。

