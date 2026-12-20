# Day13 · Docker 封装：容器矿工得分 0.995

![Day13 Docker 容器、只读挂载与打分](screenshots/day13-docker-score.png)

*图：两容器 Up 约 1 小时、volumes 全部 :ro 只读挂载；复跑一轮容器矿工 0.9996、归一化权重 0.616。*

**核心结论**：停掉 PM2 宿主机矿工后，docker compose 构建并启动 camp-miner 与 camp-monitor 两个容器；验证者打分确认容器矿工本轮 0.9950、字段正确 4/4，为三名矿工最高。

**打分实况（一轮）**：首次 UID2（容器矿工）0.9950 通过，归一化权重 0.615；2026-12-20 13:29 复跑一轮 0.9996、字段正确 4/4，归一化权重 UID2=0.616、UID3=0.000、UID4=0.384（见截图）。

**密钥隔离**：compose 的 volumes 只把矿工 hotkey 目录、coldkeypub.txt 与 netuid 文件以 `:ro` 只读挂载进容器；冷密钥根本不进容器。`.dockerignore` 排除钱包私钥、.localnet 与缓存，防止密钥被打进镜像层随镜像分发泄露；只读挂载保证容器被攻破也不能改写或删除密钥。

**答题**
- 容器连宿主机本地链：用 `host.docker.internal`（macOS/Windows）或宿主机局域网 IP 连 9944 端口，不能用 127.0.0.1（那是容器自身）；Linux 可加 `extra_hosts: ["host.docker.internal:host-gateway"]`。
- GPU 子网 compose 要加什么：`deploy.resources.reservations.devices`（driver: nvidia、capabilities: [gpu]），并装 NVIDIA Container Toolkit。



**我的收获**：封装的重点不是“能跑”，而是“镜像里没有秘密、容器里改不了钥匙、换台机器还能复现”。

