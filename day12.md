# Day12 · PM2 守护：kill -9 后自动重启

![Day12 PM2 logrotate 配置](screenshots/day12-pm2-logrotate.png)

*图：复核时 pm2-logrotate online、max_size 50M；宿主机三进程此时已切到 Day13 Docker 容器，故 PM2 主表为空，原始全 online 与 kill -9 自动重启记录见正文。*

**核心结论**：PM2 守护三进程（camp-miner、camp-bots、camp-monitor）全 online；kill -9 杀掉矿工后自动重启，重启计数 ↺ 变为 1；pm2-logrotate 配置为单日志最大 50M。

**过程**：`pm2 start arena/day12_pm2/ecosystem.config.js` 拉起三进程；`pm2 list` 确认全 online；kill -9 矿工进程后 PM2 自动拉起；安装 pm2-logrotate 并设置 `max_size 50M`。

**真实卡点**：Mac 上原本没有 pm2（`pm2 not found`），先 `npm i -g pm2` 才继续。环境缺件要在开跑前查，不要等脚本中途断。



**我的收获**：矿工的可用性不靠“别崩”，靠“崩了能自己回来 + 日志不把磁盘写满”。守护与轮转是生产环境的最低配置。

