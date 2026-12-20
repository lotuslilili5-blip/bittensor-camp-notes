# Day07 · 复盘与本地链预热：环境自检全 PASS

![Day07 环境自检 5 项 PASS](screenshots/day07-env-check.png)

*图：Day07 自检 5 项全 PASS；图顶 docker-credential-desktop 不在 PATH 的报错，正是下文卡点的现场证据。*

**核心结论**：第二周实操前先跑环境自检，能省掉 Day08 一半的排错时间——我亲测如此。

**实测结果**：Mac 上运行 `python tools/day07_check_env.py --pull-image`，5 项全 PASS：Python 3.14.7、SDK 与 btcli 11.3.15、Docker 正常、第二周代码包齐全、钱包与提取引擎配置正常。输出提示可直接截图提交 Day07 作业。

**真实卡点**：Docker Desktop 已安装、守护进程正常（29.10.2），自检第 3 项却一直 FAIL。逐层排查后定位：`docker` 命令不在 PATH 里，Python 子进程找不到它；把 docker 与 docker-credential-desktop 软链到 `/usr/local/bin` 后恢复。教训是：终端里能跑，不等于子进程能找到；先查 PATH，再怀疑服务本身。



**我的收获**：自检脚本的价值不是“通过”，而是把环境问题和链上问题分开。混在一起查，半天都不知道卡在哪一层。

