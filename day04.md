# Day04 · 读懂 Metagraph

**核心结论**：metagraph 是子网的“全班成绩单”，一行一个 UID，角色和表现都写在字段里。

- 判断验证者：`validator_permit=True` 且 `dividends>0` 为活跃验证者。
- 判断纯矿工：`validator_permit=False` 且 `incentive>0`。
- emission 字段通常以 rao/区块计（1 TAO 或 1 alpha = 1e9 rao），表示每块排放量；日产出估算 = emission × 7200 块/天 ÷ 1e9，得到 alpha/天，再乘 alpha 的 TAO 价格得 TAO/天。算法要在文章里注明，字段定义以查询结果为准。



**我的收获**：不要只看排名。permit、incentive、dividends、emission 四个字段连起来看，才知道一个节点是靠什么活着的。

