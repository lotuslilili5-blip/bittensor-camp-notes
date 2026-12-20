# Day04 · 读懂 Metagraph

**核心结论**：metagraph 是子网的“全班成绩单”，一行一个 UID，角色和表现都写在字段里。

- 判断验证者：`validator_permit=True` 且 `dividends>0` 为活跃验证者。
- 判断纯矿工：`validator_permit=False` 且 `incentive>0`。
- emission 字段通常以 rao/区块计（1 TAO 或 1 alpha = 1e9 rao），表示每块排放量；日产出估算 = emission × 7200 块/天 ÷ 1e9，得到 alpha/天，再乘 alpha 的 TAO 价格得 TAO/天。算法要在文章里注明，字段定义以查询结果为准。

**主网实测（2026-12-20，SN64 Chutes）**：`btcli query metagraph --netuid 64 --network finney`，区块 9,761,754，tempo=360，num_uids=256（满席）。排放字段：alpha_out_emission=1,000,000,000 rao/块（=1 alpha/块），alpha_in_emission=128,598,828，tao_in_emission=6,895,060，pending_alpha_emission=238,622,274,367。按 alpha_out 估算子网每日新发 alpha ≈ 1×7200=7200 alpha/天，再按各 UID 的 incentive/dividends 分配。

![Day04 SN64 metagraph](screenshots/day04-sn64-metagraph.png)

*图：SN64 metagraph 头部字段，num_uids=256。*

**节点级标注（同一份 metagraph 数组按 UID 对齐）**：
- 验证者 UID1：`validator_permit=True`，dividends=17029，emission=38,354,481,780 rao（≈38.35 alpha/epoch），total_stake 居全网前列。permit 与 dividends 同时成立，是活跃验证者。
- 矿工 UID14：`validator_permit=False`，consensus=6655，emission=14,989,614,547 rao（≈14.99 alpha/epoch）。无许可但共识分与排放都高，是纯矿工。按 tempo=360 块、每天 20 个 epoch 估算，日产出≈14.99×20≈300 alpha/天（未扣 alpha 价格与费用）。
- 对照 UID8（consensus=3991、emission≈8.99 alpha/epoch）与 UID21（permit=True、emission≈11.33 alpha/epoch）可见：排放高度集中在少数头部 UID，大量 UID 的 emission 为 0，满席子网里“有席位”不等于“有收入”。

**我的收获**：不要只看排名。permit、incentive、dividends、emission 四个字段连起来看，才知道一个节点是靠什么活着的。

