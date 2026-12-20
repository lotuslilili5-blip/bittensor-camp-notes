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

**Taostats 页面对照（2026-12-20，SN64 分布页长屏）**：taostats 是 Bittensor 官方区块浏览器，SN64 Chutes 排名 #2、NETUID 64，价格 τ0.053623。分布图显示矿工激励从约 0.01 爬升到 0.14，非豁免期最低激励 0.01123——低于这条线的矿工就是新注册时下一个被淘汰的 UID，和 metagraph 里大量 UID emission 为 0 的观察互相印证。eTao 分配：所有者 18%、验证者/Alpha 35.73%、验证者/Root 5.27%、矿工 41%；排放约 τ386.08/天，其中矿工约 τ158.29/天。Coldkey 分布共 185 条记录，头部一个 Coldkey 占 18 个矿工席位，说明“256 个 UID”不等于 256 个独立矿工。

![Day04 Taostats SN64 分布页长屏](screenshots/day04-taostats-sn64.png)

*图：Taostats SN64 Chutes 分布页全页长屏（2026-12-20 截取），含激励分布、财务数据、eTao 分配与 Coldkey/IP 分布。*

**我的收获**：不要只看排名。permit、incentive、dividends、emission 四个字段连起来看，才知道一个节点是靠什么活着的。

