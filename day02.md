# Day02 · 钱包与 btcli 11.x

**核心结论**：coldkey 管钱，hotkey 管身份，两者分离是 Bittensor 钱包安全的第一原则。

- coldkey：持有 TAO、质押、转账，必须强保护、尽量离线。
- hotkey：注册 UID、发布端点、提交权重等日常链上操作，本身不持有大额资产。
- 矿工服务器 24 小时在线、暴露面大，只放 hotkey；即使被攻破，损失也限于该身份与未提取的小额收益，coldkey 不上服务器。

**环境实测**：`btcli --version` 显示 11.3.15（bittensor 11.x 工具链）。注意不要装旧版 bittensor-cli 9.x，命令结构完全不同。

**旧命令改写示例**：`btcli wallet overview --wallet.name camp --subtensor.network test --no-prompt` → 11.x：`btcli -n test wallet overview -w camp`（以 `--help` 实际参数为准）。



**我的收获**：钱包不是一个钥匙，而是一套分工；先想清楚哪把钥匙能暴露，再谈跑矿工。

