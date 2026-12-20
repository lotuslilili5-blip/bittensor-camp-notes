# Day08 · 启动本地教学链并注册身份

![Day08 registrations](screenshots/day08-registrations.png)

*图：netuid=3 registrations——验证者 UID1、学员矿工 UID2、陪练 UID3/UID4。*

**核心结论**：本地教学链 netuid=3 上注册全齐：owner UID0、验证者 UID1、学员矿工 UID2、陪练矿工 UID3 与 UID4。全程本地链，不触主网。

**过程**：`bash scripts/start_localnet.sh` 启动本地链（12 秒出块，is-fast-blocks=False）；setup 依次准备 alice/owner/validator/miner 钱包、Alice 转测试 TAO（owner 2000 / validator 500 / miner 100）、owner 创建教学子网并启动排放、注册验证者与三名矿工、调短教学周期（tempo=10 等）、验证者质押。

**真实卡点一：MEV shield 死结**。配套仓用 `btcli tx burned-register` 注册，但 btcli 11.3.15 强制 burned_register 必须 MEV-shielded 提交，本地链又没有启用 MevShield（NextKey 未设置），关 shield 被拒、开 shield 无 key。绕法是改用 SDK 直发注册意图并显式 `shielded=False`。验证者先注册成功（UID1），三名矿工随后逐个重试注册成功；期间出现 era expired 类间歇报错，属本地链已知问题，重试可通。注意：不要重跑 setup_localnet.sh，会再建一个子网，netuid 就对不上了。

**真实卡点二：重跑 setup 的代价**。第一次 setup 建出 netuid=2，注册卡住后重跑又建出 netuid=3，最终以 3 为准。教训：setup 类脚本先看它有没有幂等保护，再决定能不能重跑。

**答题**
- 谁有 validator_permit：验证者 UID1 因质押达标获得许可；矿工无质押、未申请许可，只有激励份额，没有权重提交权。许可数量受 max_allowed_validators 限制。
- 注册价如何变化：每块按衰减因子下降，每成功注册一次按倍数上涨，形成“越多人抢越贵、无人注册慢慢降价”的动态定价。



**我的收获**：工具版本与配套脚本不兼容时，先分清是链的问题、CLI 的问题还是脚本的问题；这次三者都对，唯独组合不对。

