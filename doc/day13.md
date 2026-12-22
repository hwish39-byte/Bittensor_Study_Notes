# Day 13：使用 Docker 容器化部署矿工，完成只读钱包挂载与宿主机链连接

> 学习目标：将此前由 PM2 在宿主机直接运行的矿工迁移到 Docker 容器，掌握构建上下文、`.dockerignore`、钱包只读挂载、容器访问宿主机链的方法，并通过验证者评分确认迁移成功，为后续云 GPU 服务器部署做准备。

## 1. 本次学习内容

本次沿用已有教学链、子网注册身份和 Day 10 修复后的矿工代码，只调整矿工的运行方式。

```text
检查 Docker 与构建文件
          ↓
补齐依赖清单与根目录 .dockerignore
          ↓
停止 PM2 宿主机矿工
          ↓
确认链上矿工端点
          ↓
构建并启动矿工、监控容器
          ↓
验证容器访问宿主机本地链
          ↓
运行验证者，核对评分与容器任务日志
          ↓
检查钱包只读挂载
```

## 2. 理解本次容器化结构

### 2.1 镜像、容器和 Compose 的分工

| 组件 | 本次作用 |
|---|---|
| Dockerfile | 定义 Python 环境、安装依赖、复制代码和默认启动命令 |
| 镜像 | 保存构建后的程序与运行依赖 |
| 容器 | 根据镜像启动的实际运行实例 |
| Compose | 统一声明矿工、监控、端口、环境变量与挂载 |
| `.dockerignore` | 在构建阶段排除不应进入构建上下文的文件 |
| 只读 bind mount | 在运行阶段向容器提供必要的宿主机文件 |

本次 Compose 启动两个服务：

| 服务 | 容器名称 | 用途 |
|---|---|---|
| `camp-miner` | `bittensor-camp-miner` | 接收验证者任务并返回提取结果 |
| `camp-monitor` | `bittensor-camp-monitor` | 持续查询矿工链上状态 |

矿工对外映射宿主机的 `8091` 端口。监控服务不需要发布宿主机端口。

### 2.2 区分两条网络路径

```text
容器矿工查询链
  → host.docker.internal:9944
  → 宿主机发布的教学链 RPC

宿主机验证者请求矿工
  → 链上登记的 192.168.1.57:8091
  → Docker 端口映射
  → 容器内 0.0.0.0:8091
```

**链 RPC 地址与矿工服务地址用途不同，不能混用。**

本次地址 `192.168.1.57` 来自当前宿主机网络。

## 3. 准备环境，补齐构建文件

### 3.1 检查运行环境

检查结果：

| 检查项 | 结果 |
|---|---|
| Docker Engine | `29.10.2` |
| Docker Compose | `v5.8.1` |
| 宿主机 Bittensor | `11.3.11` |
| 教学子网 | `2` |
| 矿工 hotkey 文件 | 存在 |
| coldkey 公钥文件 | 存在 |
| `.localnet/netuid` | 存在 |
| Compose 配置校验 | 通过 |

终端加载环境：

```bash
cd /Users/quanpiao/project/Github/my_project/Bittensor_Study_Notes
source .venv/bin/activate

export BT_NETWORK=local
export BT_WALLET_PATH="$PWD/.localnet/wallets"
export CAMP_NETUID="$(cat .localnet/netuid)"

export NO_PROXY="*"
export no_proxy="*"

set -o pipefail
```

这些环境变量只作用于当前终端。容器内的环境由 Compose 的 `environment` 单独配置。

### 3.2 补齐 requirements.txt

配套 Dockerfile 包含：

```dockerfile
COPY requirements.txt /app/requirements.txt
RUN pip install --no-cache-dir -r /app/requirements.txt
```

但仓库根目录原先没有该文件，因此新增：

```text
bittensor==11.3.11
```

版本与本机已运行的教学环境保持一致。本次矿工和监控脚本使用 Bittensor 及 Python 标准库，无需将宿主机全部开发依赖加入镜像。

当前只固定了 Bittensor 的直接版本；如需更严格地复现生产环境，还应管理传递依赖和基础镜像版本。

### 3.3 将 .dockerignore 放到有效位置

Compose 的构建配置为：

```yaml
build:
  context: ../..
  dockerfile: arena/day13_docker/Dockerfile
```

`context: ../..` 相对于 Compose 文件所在目录解析，实际指向仓库根目录。

因此，仅存在于 `arena/day13_docker/` 的普通 `.dockerignore` 不会作为根构建上下文的忽略文件自动生效。本次在仓库根目录新增 `.dockerignore`：

```dockerignore
# 构建上下文为仓库根目录：排除教学钱包、凭证与本机环境。
.venv/
.localnet/
__pycache__/
*.pyc
.env
*.pem
*.key
wallets/
.bittensor/
.git/
solutions/

# 同时覆盖嵌套目录与环境配置副本。
**/__pycache__/
**/*.pyc
**/.env
**/.env.*
**/*.pem
**/*.key
**/wallets/
**/.bittensor/
```

**`.dockerignore` 负责构建阶段排除文件，Compose 的挂载负责运行阶段提供文件，两者并不冲突。**

## 4. 停止 PM2 矿工，确认链上端点

### 4.1 查看迁移前的进程

执行：

```bash
pm2 list
```

迁移前，`camp-miner`、`camp-bots`、`camp-monitor` 均为 `online`。

![迁移前 PM2 进程状态](images/day13/pm2-before-migration.png)

### 4.2 停止宿主机矿工

执行：

```bash
pm2 stop camp-miner
```

结果显示：

```text
camp-miner → stopped
```

![停止 PM2 宿主机矿工](images/day13/pm2-miner-stopped.png)

应通过 PM2 停止服务，避免只结束子进程后又被 PM2 自动拉起。

### 4.3 停止重复监控

Compose 也会启动监控，因此停止宿主机监控：

```bash
pm2 stop camp-monitor
```

此时：

| 进程 | 状态 |
|---|---|
| `camp-miner` | `stopped` |
| `camp-monitor` | `stopped` |
| `camp-bots` | `online` |

![停止宿主机监控，保留陪练矿工](images/day13/pm2-monitor-stopped.png)

### 4.4 确认链上矿工服务地址

默认 Docker 启动命令只启动矿工，没有添加 `--serve`，不会自动更新链上端点。

在宿主机调用地址检查与发布函数：

```python
import ipaddress
import os

from arena.common.chain import lan_ip, load_wallet
from arena.day09_10_miner.camp_miner import serve_axon_on_chain

ip = lan_ip()
assert not ipaddress.ip_address(ip).is_loopback, \
    "未找到局域网 IP，请设置 CAMP_EXTERNAL_IP 后重试"

print(f"将使用宿主机地址：{ip}:8091")
serve_axon_on_chain(
    load_wallet("miner", "default"),
    "local",
    int(os.environ["CAMP_NETUID"]),
    ip,
    8091,
)
```

实际结果：

```text
将使用宿主机地址：192.168.1.57:8091
链上已登记 192.168.1.57:8091（UID 2），无需重复发布。
```

![确认链上已登记宿主机矿工端点](images/day13/miner-chain-endpoint.png)

该操作只检查并按需发布地址，不启动宿主机矿工。

## 5. 排错：基础镜像拉取失败

### 5.1 报错现象

首次执行：

```bash
docker compose -f arena/day13_docker/docker-compose.yml up -d --build
```

出现：

```text
ERROR [camp-miner internal] load metadata for docker.io/library/python:3.12-slim
```

![获取 Python 基础镜像信息失败](images/day13/python-image-metadata-error.png)

### 5.2 如何理解这个错误？

Dockerfile 的基础镜像为：

```dockerfile
FROM python:3.12-slim
```

报错发生在获取基础镜像元数据阶段，尚未进入：

```text
安装 requirements.txt
复制矿工代码
启动矿工
```

因此，此时应优先检查镜像仓库连接、网络、代理或认证，而不是修改矿工代码。

截图只保留了阶段性错误，没有完整的底层原因，因此不能仅凭这一行认定某一种具体故障。

### 5.3 本次处理过程

先检查 Docker Engine 状态及代理配置，然后单独执行：

```bash
docker pull python:3.12-slim
```

实际拉取成功，终端返回：

```text
Status: Downloaded newer image for python:3.12-slim
docker.io/library/python:3.12-slim
```

说明：

- 镜像名称和标签有效。
- 当次访问 Docker Hub 已成功。
- 基础镜像已缓存到本地。

随后重新执行 Compose 构建与启动命令，容器成功运行。

**本次通过单独拉取镜像并重试解决，未修改 Dockerfile，也未更换镜像源。** 原故障可能与临时网络或代理连接有关，但现有记录不足以确定唯一原因。

若以后再次出现，可获取完整构建日志：

```bash
docker compose --progress plain \
  -f arena/day13_docker/docker-compose.yml \
  build camp-miner
```

重点查看最后的 `failed to solve` 及其后续原因，再判断是超时、DNS、代理、证书还是认证问题。

## 6. 启动容器并验证链连接

### 6.1 查看 Compose 服务状态

执行：

```bash
docker compose -f arena/day13_docker/docker-compose.yml ps
```

实际结果：

| 容器 | 状态 | 宿主机端口映射 |
|---|---|---|
| `bittensor-camp-miner` | `Up` | `8091 → 8091/tcp` |
| `bittensor-camp-monitor` | `Up` | 无 |

![矿工与监控容器正常运行](images/day13/compose-services-running.png)

监控容器显示的 `8091/tcp` 来自共用镜像的 `EXPOSE` 声明，不代表它向宿主机发布了该端口。

### 6.2 查看启动与监控日志

执行：

```bash
docker compose -f arena/day13_docker/docker-compose.yml \
  logs --tail=50 camp-miner camp-monitor
```

矿工日志确认：

```text
网络=ws://host.docker.internal:9944
netuid=2
监听 0.0.0.0:8091
提取引擎=本地规则
```

监控日志中，链上 axon 仍为：

```text
192.168.1.57:8091
```

![容器矿工启动及链上监控日志](images/day13/container-startup-monitor-logs.png)

矿工启动日志还打印了容器内部地址 `172.18.0.3:8091`。这是容器内自动检测的地址；本次启动没有 `--serve`，它没有覆盖此前登记的宿主机地址。

### 6.3 从矿工容器读取真实链状态

执行：

```bash
docker compose -f arena/day13_docker/docker-compose.yml \
  exec -T camp-miner python - <<'PY'
import os
from arena.common.chain import default_netuid, fetch_metagraph

network = os.environ["BT_NETWORK"]
mg = fetch_metagraph(network, default_netuid())

print("链地址：", network)
print("区块高度：", mg.block)
print("节点数量：", len(mg.neurons))
PY
```

实际返回：

```text
链地址：ws://host.docker.internal:9944
区块高度：1222
节点数量：5
```

![矿工容器成功读取宿主机本地链](images/day13/container-local-chain-query.png)

这一步证明了容器内程序确实能访问目标教学链，而不只是进程处于运行状态。

## 7. 运行验证者，确认容器矿工正常得分

### 7.1 执行三轮评分

在宿主机执行：

```bash
python -u arena/day11_validator/camp_validator.py \
  --wallet validator \
  --hotkey default \
  --network local \
  --netuid "$CAMP_NETUID" \
  --rounds 3 \
  --seed 12 \
  --score-only \
  2>&1 | tee .localnet/day13_validator.log
```

本次是一次验证者运行，内部完成三轮评分。

验证者信息：

| 项目 | 结果 |
|---|---|
| 验证者 UID | `1` |
| 验证许可 | `True` |
| 查询区块 | `1224` |
| 自己的矿工 | UID `2` |
| 自己的矿工端点 | `192.168.1.57:8091` |

![验证者对容器矿工完成三轮评分](images/day13/validator-three-round-scores.png)

### 7.2 自己矿工的实际成绩

| 轮次 | 任务 ID | 本轮得分 | 更新后 EMA | 字段检查 |
|---|---|---:|---:|---|
| 1 | `task_7252` | `0.9889` | `0.2967` | 正确 4/4 |
| 2 | `task_4729` | `0.9986` | `0.5073` | 正确 4/4 |
| 3 | `task_3658` | `0.9993` | `0.6549` | 正确 4/4 |

最终归一化比例：

```text
UID 2 = 0.595
UID 3 = 0.000
UID 4 = 0.405
```

本次保留了陪练矿工：

- UID 3 因依据不在原文中被判零分。
- UID 4 因处理耗时和部分字段错误，得分低于自己的矿工。

**自己的矿工三轮均得到正分，且字段检查全部通过，满足容器迁移后的评分验收要求。**

### 7.3 用容器日志对应任务

执行：

```bash
docker compose -f arena/day13_docker/docker-compose.yml \
  logs --tail=50 camp-miner
```

容器日志记录了：

```text
task_7252
task_4729
task_3658
```

与验证者的三个任务 ID 一致。

![容器矿工处理与验证者一致的三个任务](images/day13/container-miner-task-logs.png)

结合此前 PM2 矿工已停止、Docker 端口映射及相同任务记录，可以确认本次请求由容器矿工处理。

### 7.4 区分任务得分与链上激励

本次添加了：

```bash
--score-only
```

因此只计算任务得分、EMA 和归一化比例，没有提交新权重上链。

监控截图中的 `incentive=0.0000` 不影响本次“容器矿工能正常得分”的结论，也不能把本次评分比例直接当作已经生效的链上奖励比例。

## 8. 钱包只读挂载与密钥保护

### 8.1 Compose 配置

当前采用按文件挂载：

```yaml
volumes:
  - ../../.localnet/wallets/miner/hotkeys/default:/root/.bittensor/wallets/miner/hotkeys/default:ro
  - ../../.localnet/wallets/miner/coldkeypub.txt:/root/.bittensor/wallets/miner/coldkeypub.txt:ro
  - ../../.localnet/netuid:/app/.localnet/netuid:ro
```

![Compose 中的只读挂载配置](images/day13/compose-readonly-mounts.png)

这张截图对应文件第 46–49 行，即 `camp-monitor` 的挂载段；`camp-miner` 配置了相同的三项挂载。下方通过实际矿工容器检查结果进一步确认。

| 挂载文件 | 用途 |
|---|---|
| `hotkeys/default` | 提供矿工 hotkey 身份与签名能力 |
| `coldkeypub.txt` | 提供 coldkey 公钥信息 |
| `netuid` | 指定教学子网编号 |

没有将整个钱包目录挂入容器，也没有挂载 coldkey 私钥。

### 8.2 核对矿工实际挂载属性

执行：

```bash
docker inspect bittensor-camp-miner \
  --format '{{range .Mounts}}{{println .Destination "RW=" .RW}}{{end}}'
```

实际结果：

```text
/app/.localnet/netuid RW= false
/root/.bittensor/wallets/miner/coldkeypub.txt RW= false
/root/.bittensor/wallets/miner/hotkeys/default RW= false
```

![矿工容器三个实际挂载均为只读](images/day13/miner-readonly-mount-inspect.png)

`RW=false` 表示对应挂载不可写。

**只读挂载保护的是文件不被容器修改，仍允许容器读取 hotkey。** 因此，容器化和 `:ro` 不能替代对第三方代码的审查。

## 9. 验收题目回答

### 验收题 1：是否停止 PM2 矿工，并成功以容器运行和得分？

已完成。

- PM2 中 `camp-miner` 已变为 `stopped`。
- 执行 Compose 构建与启动后，矿工和监控容器均为 `Up`。
- 矿工发布宿主机 `8091` 端口。
- 验证者对 UID 2 的三轮评分分别为 `0.9889`、`0.9986`、`0.9993`，均字段正确 4/4。
- 容器日志中的任务 ID 与验证者一致。

本次使用 `--score-only`，验证了容器矿工的任务处理与评分，没有提交新权重。

### 验收题 2：钱包如何只读挂载？.dockerignore 防止了什么？

Compose 使用 `:ro`，将矿工 hotkey、coldkey 公钥文件和子网编号按文件只读挂入容器。实际检查显示三个挂载均为 `RW=false`。

根目录 `.dockerignore` 在构建阶段排除教学钱包、`.localnet`、环境凭证、密钥和虚拟环境等文件，避免匹配文件进入构建上下文并被误打包进镜像。

两者分别保护不同阶段：

```text
构建阶段：用 .dockerignore 排除敏感文件
运行阶段：只读挂载必要文件
```

`.dockerignore` 不代替 `.gitignore`，也不阻止 Compose 在运行时显式挂载文件。

### 验收题 3：容器里的矿工连接宿主机本地链，地址应该怎么填？

填写：

```text
ws://host.docker.internal:9944
```

对应配置：

```yaml
environment:
  - BT_NETWORK=ws://host.docker.internal:9944

extra_hosts:
  - "host.docker.internal:host-gateway"
```

容器内的 `127.0.0.1` 指向容器自身。

本次通过上述地址读到了区块 `1222` 和 `5` 个节点，证明连接成功。此前教学链本身也运行在 Docker 中，这里访问的是它发布到宿主机的 `9944` 端口。

迁移至原生 Linux Engine 时，还需要确保 RPC 监听容器可达的接口，并配置相应访问范围。

### 验收题 3：换成需要 GPU 的子网，Compose 要增加什么？

在 `camp-miner` 服务下增加：

```yaml
deploy:
  resources:
    reservations:
      devices:
        - driver: nvidia
          count: all
          capabilities: [gpu]
```

该配置与 `ports`、`volumes` 同级。

- `driver: nvidia`：使用 NVIDIA GPU 驱动。
- `count: all`：申请全部可用 GPU；需要一张时可设为 `1`。
- `capabilities: [gpu]`：声明 GPU 能力，必须填写。
- 若使用 `device_ids` 指定 GPU，不应同时配置 `count`。

服务器还需要安装 NVIDIA 驱动、NVIDIA Container Toolkit，并使用适配 CUDA、推理框架及子网依赖的镜像。

本次 Mac 本地实验保持 GPU 配置注释，未验证 GPU 运行能力。

## 10. 本次学习要点

| 知识点 | 本次结论 |
|---|---|
| 构建上下文 | Compose 的相对构建路径以 Compose 文件位置解析 |
| 忽略文件位置 | 普通 `.dockerignore` 应放在构建上下文根目录 |
| 密钥与镜像 | 钱包不应随应用代码打包进镜像 |
| 只读挂载 | `:ro` 禁止修改挂载文件，但允许读取 |
| 容器连接宿主机 | 本次使用 `host.docker.internal:9944` |
| 验证者访问矿工 | 使用链上登记的宿主机 IP 与发布端口 |
| 迁移验证 | 结合容器状态、链查询、验证者得分和任务日志 |
| 镜像拉取排错 | 先单独拉取基础镜像，保留完整错误再判断原因 |
| 评分与奖励 | 本次只评分，不代表新权重和奖励已上链生效 |
| GPU 部署 | Compose 设备声明还需宿主机驱动和容器运行时配合 |
