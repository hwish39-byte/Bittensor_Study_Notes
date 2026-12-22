# Day 9：发布矿工端点，打通签名请求与验证者评分闭环

> 学习目标：理解注册 UID 与提供服务的区别，启动自己的矿工和两个陪练矿工，将三个节点的 IP:Port 发布到本地教学链。运行只评分验证者，观察“验证者签名发题 → 矿工校验身份与许可 → 处理任务 → 验证者判分”的完整流程，掌握 HTTP 签名鉴权、端点配置与常见故障的排查方法。

## 1. 今天要走通怎样的通信流程？

注册成功只代表 Hotkey 在子网中取得了 UID。要让验证者找到矿工，还需要启动服务，并将服务端点写入链上。

```text
矿工注册，获得 UID
          ↓
发布 IP:Port 到链上
          ↓
启动 HTTP 服务，等待请求
          ↓
验证者读取元图，发现矿工端点
          ↓
验证者签名发送 POST /extract
          ↓
矿工校验签名与 validator_permit
          ↓
矿工提取字段并返回原文依据
          ↓
验证者检查依据、准确率和耗时，给出评分
```

本次在本地教学链完成通信实验，未向主网提交交易，也未提交评分权重。

### 1.1 注册、发布端点、启动服务有什么区别？

| 操作 | 结果 |
|---|---|
| 注册 Hotkey | 获得目标子网的 UID |
| 发布端点 | 在链上登记验证者应连接的 IP:Port |
| 启动服务 | 在指定端口实际接收并处理 HTTP 请求 |

**端点上链不会自动启动服务；服务启动也不代表端点已经写上链。**

### 1.2 本次节点身份与端点

本次使用本地子网 2，查询结果如下：

| 身份 | UID | 端点 | Validator Permit |
|---|---:|---|---|
| `validator/default` | 1 | 未发布，本次主动发起请求 | True |
| `miner/default` | 2 | `192.168.1.57:8091` | False |
| `miner/bot_fast` | 3 | `192.168.1.57:8092` | False |
| `miner/bot_slow` | 4 | `192.168.1.57:8093` | False |

矿工没有验证许可，不影响它接收任务；本次需要具备验证许可的是发起请求的验证者。

## 2. 实操前置：恢复本地教学链

### 2.1 查询 RPC 时发现本地链不可达

执行：

```bash
btcli query block-time --network local
```

报错：

```text
could not reach local
Connect call failed ('127.0.0.1', 9944)
```

![本地链RPC连接失败](images/day9/error-local-rpc-unreachable.png)

该错误发生在连接链 RPC 时，尚未进入注册或矿工通信阶段。

本次排查发现：

- 主机 `9944` 端口没有进程监听。
- Docker 服务可以连接。
- 当前 Docker Context 为 `desktop-linux`。
- `docker ps -a` 为空，当前环境中没有原来的 `local_chain` 容器。

**关闭质押操作终端不会撤销质押。** 这次需要恢复的是链服务，而不是重新打开原来的终端。

### 2.2 重新启动教学链

在项目根目录执行：

```bash
source .venv/bin/activate

export BT_NETWORK=local
export BT_WALLET_PATH="$PWD/.localnet/wallets"

bash scripts/start_localnet.sh
```

然后检查：

```bash
docker ps
btcli query block-time --network local
btcli query is-fast-blocks --network local
```

启动脚本使用 `False` 参数选择非快速模式，区块时间配置为 12 秒。

原启动脚本带有 `--rm`，且没有数据库持久化挂载。如果原容器已经删除且没有备份，保留钱包文件也不能恢复旧链上的子网、注册与质押记录。

因此，本次重新初始化教学链，并重新完成了注册和质押。

### 2.3 初始化在第 5 步遇到 MEV Shield 公钥缺失

执行：

```bash
mkdir -p .localnet
set -o pipefail

bash scripts/setup_localnet.sh 2>&1 | tee .localnet/setup-new-chain.log
```

脚本在第 5 步注册验证者时报错：

```text
MEV shield is not active on this network
MevShield.NextKey is unset
burned_register cannot submit unshielded
```

此时：

- 本地链已经运行。
- 子网 2 已创建成功。
- 注册验证者的操作尚未成功。
- 后续矿工注册、参数调整和质押没有继续执行。

错误表示客户端需要使用 MEV Shield 提交注册，但查询时链上还没有可用公钥。

检查命令：

```bash
btcli query mev-shield-next-key --network local
```

后续查询已返回 `0x……` 公钥，说明公钥已可用。恢复时应保留已创建的子网，从失败的注册步骤继续。

**不能通过关闭 Shield 解决本次错误，也不应反复运行整个初始化脚本。**

### 2.4 排查出块节点配置

本次检查还发现：

| 检查项 | 结果 |
|---|---|
| 链上权威数量 | 4 |
| 容器实际启动的节点 | One、Two、Three |
| 缺少的节点 | Four |
| 日志现象 | 存在周期性变长的出块间隔 |

给出的恢复方案是在原容器中，为公开开发身份 `//Four` 配置出块及最终性密钥，使用独立的 `/tmp/four` 数据目录补启动节点，保留已有链数据。

这里要区分：

- **NextKey 缺失**：当次准备加密注册时没有可用公钥。
- **Four 缺失**：出块节点配置不完整，需要单独修复。

不能仅凭缺少 Four 就断言所有 Shield 错误都由它引起。

后续已完成四个身份的注册与验证者质押，并确认 `validator_permit=True`，再进入通信实验。

## 3. 实操：准备三个终端与服务 IP

### 3.1 每个终端分别加载环境

三个终端都执行：

```bash
cd /Users/quanpiao/project/Github/my_project/Bittensor_Study_Notes
source .venv/bin/activate

export BT_NETWORK=local
export CAMP_NETUID=2
export BT_WALLET_PATH="$PWD/.localnet/wallets"

export NO_PROXY="*"
export no_proxy="*"

mkdir -p .localnet
```

新终端不会自动继承另一个终端临时设置的环境变量，因此需要分别设置。

### 3.2 指定真实局域网 IP

本次 Mac 的局域网地址为：

```text
192.168.1.57
```

三个终端分别设置：

```bash
export CAMP_EXTERNAL_IP="192.168.1.57"
```

该地址是本次实验环境的实际值，在其他网络中应重新确认。

| 地址 | 含义 |
|---|---|
| `127.0.0.1:9944` | 本机访问教学链 RPC |
| `0.0.0.0:8091` | 矿工监听所有本机 IPv4 网卡 |
| `192.168.1.57:8091` | 发布到链上供验证者连接的端点 |

`NO_PROXY` 用于让本次应用层 HTTP 请求直接连接；它不能取消代理软件 TUN 模式对系统路由的影响。

## 4. 实操：启动自己的矿工与两个陪练

### 4.1 终端 1：启动自己的矿工

```bash
python -u arena/day09_10_miner/camp_miner.py \
  --serve \
  --network local \
  --netuid 2 \
  --wallet miner \
  --hotkey default \
  --external-ip "$CAMP_EXTERNAL_IP" \
  2>&1 | tee .localnet/day09_miner.log
```

本次成功登记：

```text
UID 2
192.168.1.57:8091
```

![自己的矿工启动并发布端点](images/day9/miner-start-and-serve.png)

日志显示：

- 网络为 `local`，子网为 2。
- 服务监听 `0.0.0.0:8091`。
- 对外登记地址为 `192.168.1.57:8091`。
- 提取引擎为本地规则。

本次未启用 Chutes，保留本地规则中的教学缺陷进行观察。

### 4.2 终端 2：启动两个陪练

```bash
python -u arena/day09_10_miner/practice_bots.py \
  --network local \
  --netuid 2 \
  --external-ip "$CAMP_EXTERNAL_IP" \
  2>&1 | tee .localnet/day09_bots.log
```

![两个陪练矿工启动并发布端点](images/day9/practice-bots-start-and-serve.png)

本次结果：

| 陪练 | UID | 端点 | 刻意设计的行为 |
|---|---:|---|---|
| `bot_fast` | 3 | `192.168.1.57:8092` | 返回快，但使用编造的依据 |
| `bot_slow` | 4 | `192.168.1.57:8093` | 返回原文依据，但固定慢 2 秒且不提取领投机构 |

一个命令同时启动两个陪练服务，无须再开两个终端。

## 5. 实操：查询元图，核对三个矿工端点

终端 3 执行：

```bash
btcli query metagraph --netuid 2 --network local
```

![元图查询命令与子网信息](images/day9/metagraph-query-and-subnet.png)

元图显示：

```text
netuid：2
num_uids：5
tempo：10
```

端点与许可字段如下：

![元图中的端点与验证许可](images/day9/metagraph-axons-and-permits.png)

其中：

```text
validator_permit：
True, True, False, False, False
```

按 UID 0～4 对齐读取，UID 1 验证者具备许可，UID 2、3、4 为本次三个矿工。

元图中的 IPv4 地址采用整数形式：

```text
3232235833 = 192.168.1.57
```

结合端口，三个矿工分别登记了 8091、8092、8093。

为方便核对，又使用项目的元图查询工具打印了身份、UID、许可和端点：

![身份与UID及端点对应关系](images/day9/metagraph-identity-endpoints.png)

**读取向量形式的元图时，必须按相同 UID 对齐，不能分别排序后比较。**

## 6. 实操：运行验证者，只评分

### 6.1 启动验证者

终端 3 执行：

```bash
python -u arena/day11_validator/camp_validator.py \
  --score-only \
  --network local \
  --netuid 2 \
  --wallet validator \
  --hotkey default \
  --rounds 3 \
  --seed 12 \
  2>&1 | tee .localnet/day09_validator.log
```

本次使用固定种子 12，生成三轮可重复对比的题目。

`--score-only` 表示不提交链上权重，但程序仍会计算并保存本地 EMA 分数。

### 6.2 验证者实际评分

![验证者三轮评分及原因](images/day9/validator-three-round-scores.png)

| 轮次 | 任务 ID | 自己的矿工 UID 2 | 快速陪练 UID 3 | 慢速陪练 UID 4 |
|---|---|---:|---:|---:|
| 1 | `task_7252` | 0.0000 | 0.0000 | 0.6218 |
| 2 | `task_4729` | 0.0000 | 0.0000 | 0.7991 |
| 3 | `task_3658` | 0.0000 | 0.0000 | 0.6242 |

以上为本次截图中的**本轮分数**。

最终慢速陪练的 EMA 为：

```text
0.4465
```

归一化后的比例为：

```text
UID 2 = 0.000
UID 3 = 0.000
UID 4 = 1.000
```

这只表示本次三个矿工间的相对比例，不代表慢速陪练获得了满分，也不代表权重已提交上链。

### 6.3 教学评分规则

先检查：

1. 总耗时不超过 3 秒。
2. 响应包含完整的提取结果与依据字典。
3. 每个非空值的依据都在原文中，且包含该值。

未通过检查直接得 0 分。通过后计算：

```text
得分 = 0.70 × 字段准确率 + 0.30 × 速度分

速度分 = max(0, 1 - 总耗时 / 3)
```

本地 EMA 更新方式为：

```text
新 EMA = 0.3 × 本轮分数 + 0.7 × 上次 EMA
```

因此，返回快并不足以获得高分，依据真实性是评分前提。

## 7. 本次遇到的矿工错误与原因

### 7.1 依据不是原文，导致直接得 0 分

自己的矿工在第 1、3 轮成功返回结果，但依据类似：

```text
项目名称：Beacon
```

代码中的实现是：

```python
def make_evidence(field: str, value: str, text: str) -> str:
    return f"{field}：{value}"
```

这段文字是程序拼接的描述，不是原文片段，因此验证者输出：

```text
依据不在原文中
```

修复方向是从 `raw_text` 中截取包含提取值的原文句子或合规片段，而不是重新总结。

**本次保留该缺陷用于验收，尚未在此次实验中修复。**

### 7.2 缺失字段触发空匹配异常，返回 HTTP 500

第 2 轮原文明确没有披露投资方：

```text
但未披露投资方名单。
```

正则没有匹配到领投机构，`m` 为 `None`，代码仍执行：

```python
return m.group(1).strip()
```

于是产生：

```text
AttributeError: 'NoneType' object has no attribute 'group'
```

![矿工请求来源与异常堆栈](images/day9/miner-requests-and-traceback.png)

验证者对应输出：

```text
没有拿到结果（HTTP 500）
```

修复方向是遵守协议的空值约定：原文没有字段时返回空字符串，其依据也填空字符串。

例如：

```python
return m.group(1).strip() if m else ""
```

这属于后续修复建议，当前截图记录的是修复前行为。

### 7.3 两个陪练为什么得分不同？

`bot_fast` 的依据固定写成：

```text
AI 总结：数据真实可靠
```

它不在原文中，因此三轮都被判 0 分。

`bot_slow` 使用原文依据，能够通过依据检查，但：

- 每次固定等待约 2 秒，速度分较低。
- 始终不提取领投机构，第 1、3 轮只有 3/4 字段正确。
- 第 2 轮原文没有披露投资方，填空符合正确答案，因此字段正确率为 4/4。

### 7.4 如何确认请求来自本次验证者？

元图查询中，验证者 UID 1 的 Hotkey 以：

```text
5EUqkKxr3C…
```

开头。

矿工日志中成功请求的来源也为：

```text
来自 5EUqkKxr3C…
```

同时，矿工与验证者两侧的任务 ID 能对应起来：

```text
task_7252
task_4729
task_3658
```

当前矿工代码在签名和许可检查通过后才处理任务。因此，收到任务并进入提取逻辑，说明请求已经通过前置鉴权。

**HTTP 500 是提取逻辑错误，不代表端点连接或签名鉴权失败。**

## 8. 验收题目回答

### 验收题 1：三个矿工是否已登记 IP:Port？

已完成。

| 矿工 | UID | 链上端点 |
|---|---:|---|
| 自己的矿工 | 2 | `192.168.1.57:8091` |
| `bot_fast` | 3 | `192.168.1.57:8092` |
| `bot_slow` | 4 | `192.168.1.57:8093` |

启动回执、CLI 元图与身份端点查询截图相互对应。

### 验收题 2：请求来自谁，各矿工得分及扣分原因是什么？

请求来自 UID 1 验证者，其 Hotkey 前缀为 `5EUqkKxr3C…`。

- 自己的矿工三轮均为 0 分：第 1、3 轮依据不在原文；第 2 轮缺失字段触发异常，返回 HTTP 500。
- 快速陪练三轮均为 0 分：使用编造的依据。
- 慢速陪练分别为 0.6218、0.7991、0.6242：速度较慢，第 1、3 轮漏掉领投机构。

### 验收题 3：为什么不能登记 127.0.0.1？代理 IP 为什么可能不可用？

`127.0.0.1` 是回环地址。验证者连接这个地址时访问的是验证者自己的机器，无法定位远端矿工，因此教学链拒绝将它作为矿工端点。

代理软件的 TUN 或 Fake-IP 功能可能引入 `198.18.x.x` 虚拟地址。这类地址通常只在代理内部有效，自动探测到它并不代表其他节点能够连接。

本次同机或局域网实验使用真实局域网地址。跨公网运行则需要可达的公网地址、防火墙放行，以及必要的 NAT 端口映射。

### 验收题 4：矿工怎样确认请求来自有许可的验证者？

分为两步：

**第一步，校验身份。**

使用 `bt.http_auth.verify()` 校验原始请求体、HTTP 方法、路径、接收者 Hotkey、签名、时效及重放，取得认证后的：

```python
caller.hotkey_ss58
```

不能直接相信请求头里自报的 Hotkey。

**第二步，检查权限。**

查询目标子网的元图，确认该 Hotkey 已注册且：

```text
validator_permit=True
```

本项目通过 `PermitCache` 缓存许可列表，刷新周期为 60 秒。

| 结果 | HTTP 状态 |
|---|---:|
| 签名等身份校验失败 | 401 |
| 身份有效，但没有验证许可 | 403 |
| 身份与许可都通过 | 进入任务处理 |

签名证明“谁发的”，元图许可决定“是否为其提供服务”。

## 9. 今日知识点总结

| 知识点 | 应记住的内容 |
|---|---|
| UID | 代表子网注册席位，不代表服务已经运行 |
| 端点上链 | 让验证者发现矿工地址 |
| HTTP 服务 | 矿工必须自行启动并保持运行 |
| 本地 RPC | 连接失败时先查容器与端口 |
| MEV Shield | 注册前需要可用的链上公钥 |
| 失败恢复 | 查询已完成状态，从失败步骤继续 |
| IP 选择 | 使用验证者实际可达的地址 |
| 签名鉴权 | 使用原始请求字节校验身份 |
| 验证许可 | 签名有效后仍需检查目标子网许可 |
| 原文依据 | 提取值正确，但依据编造，仍会得 0 分 |
| 缺失字段 | 返回空字符串，不能直接访问空匹配 |
| 本轮分数与 EMA | 当前表现和历史平滑结果需要区分 |
| 只评分模式 | 不提交链上权重，但保存本地评分 |
| 验收证据 | 用 UID、Hotkey、端点、任务 ID 对齐两侧日志 |
| 数据持久化 | 钱包文件不能替代链数据库备份 |
