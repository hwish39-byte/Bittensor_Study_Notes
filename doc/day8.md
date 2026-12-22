# Day 8：启动本地教学链，完成子网注册、验证者质押与测试网实践

> 学习目标：启动采用 12 秒出块模式的本地 Subtensor 教学链，创建教学子网，完成验证者、自己的矿工和两个陪练矿工的链上注册。通过质押与 Metagraph 查询理解验证许可，通过注册回执观察动态注册价格。记录 MEV Shield、签名桥和容器状态相关问题，并使用 Talisman 完成公开测试网注册实践。

## 1. 今天要走通怎样的链上流程？

前七天主要学习网络角色、钱包、注册费用、Metagraph、共识与运行环境。今天开始把这些知识连接成一次实际操作。

```text
启动本地 Subtensor 链
          ↓
准备钱包并分配教学 TAO
          ↓
创建教学子网
          ↓
注册验证者和三个矿工
          ↓
给验证者质押
          ↓
查询 Metagraph，核对验证许可
          ↓
使用 Talisman 参与公开测试网注册
```

本次主要完成身份、注册、质押和链上状态查询。节点注册成功后，还需要运行对应的矿工与验证者程序，才能实际提供子网服务和评价工作。

### 1.1 三种网络怎样区分？

| 网络 | 命令参数 | 本次用途 |
|---|---|---|
| 本地教学链 | `--network local` | 创建子网、注册与质押实验 |
| 公开测试网 | `--network test` | 领取测试 TAO，完成一次公开网络注册 |
| 主网 | `--network finney` | 本次未进行主网注册交易 |

**同一个 Netuid 或 UID，必须结合网络理解。**

本地链的子网 2，与公开测试网的子网 334，是两个独立的实验环境。

### 1.2 两层“验证者”不能混淆

排查过程中遇到了两类不同的节点。

| 节点类型 | 本次名称 | 职责 |
|---|---|---|
| 基础链出块节点 | One、Two、Three、Four | 维护 Subtensor 链、出块及处理交易 |
| 子网验证者 | `validator/default` | 在教学子网中持有身份、质押并取得验证许可 |

补启动 Four 是修复基础链节点配置，不是在教学子网里增加一个评分验证者。

## 2. 实操：启动 12 秒出块的本地教学链

### 2.1 准备 Python 环境与钱包目录

在项目根目录执行：

```bash
source .venv/bin/activate

export BT_WALLET_PATH="$PWD/.localnet/wallets"
export BT_NETWORK=local

btcli --version
docker info
```

本次使用的 btcli 版本为：

```text
11.3.11
```

`BT_WALLET_PATH` 指向教学钱包目录。后续手动执行注册和质押命令时，也需要使用相同目录，避免选中其他钱包。

### 2.2 启动本地链

执行：

```bash
bash scripts/start_localnet.sh
```

脚本使用教学链镜像，并通过参数 `False` 选择 12 秒出块模式。

![本地教学链启动成功](images/day8/localnet-start.png)

脚本提示本地 RPC 已就绪：

```text
ws://127.0.0.1:9944
```

### 2.3 核对出块模式

执行：

```bash
btcli query is-fast-blocks --network local
btcli query block-time --network local
```

本次返回：

```text
False
12.0
```

![确认非快速模式与12秒区块时间](images/day8/localnet-block-time.png)

这说明链配置为非快速出块模式，区块时间参数为 12 秒。

**配置为 12 秒，不代表每个槽位都一定成功出块。** 后续还需要结合节点日志判断是否存在漏槽。

[官方本地开发指南](https://www.bittensor.com/docs/guides/local-development)

## 3. 实操：创建子网并注册四个节点

### 3.1 执行初始化脚本

执行：

```bash
set -o pipefail
bash scripts/setup_localnet.sh 2>&1 | tee .localnet/setup.log
```

脚本准备以下身份：

| 钱包或 Hotkey | 用途 |
|---|---|
| Alice | 提供本地教学资金与管理员操作 |
| `owner/default` | 子网所有者 |
| `validator/default` | 教学验证者 |
| `miner/default` | 我的矿工 |
| `miner/bot_fast` | 陪练矿工一 |
| `miner/bot_slow` | 陪练矿工二 |

![初始化钱包与分配教学资金](images/day8/localnet-wallets.png)

脚本输出的资金分配为：

```text
owner：2000 TAO
validator：500 TAO
miner：100 TAO
```

这些是本地教学链资金，不是主网资产。

### 3.2 创建教学子网

子网创建成功回执显示：

```text
netuid：2
price：1000 TAO
registered block：10
registration tx：10-0006
```

![子网2创建成功与首次验证者注册预览](images/day8/subnet-created.png)

这里的 **1000 TAO 是创建子网的价格**，不能与后续节点注册费用混为一谈。

本次脚本执行在后续注册阶段遇到错误，因此最终结果由分步补执行完成，不能将首次脚本运行描述为一次性全部成功。

### 3.3 分步完成节点注册

本次验证者注册使用：

```bash
btcli tx burned-register \
  --netuid 2 \
  -w validator -H default \
  --network local \
  --mev-shield -y
```

三个矿工分别使用：

```bash
btcli tx burned-register \
  --netuid 2 -w miner -H default \
  --network local --mev-shield -y

btcli tx burned-register \
  --netuid 2 -w miner -H bot_fast \
  --network local --mev-shield -y

btcli tx burned-register \
  --netuid 2 -w miner -H bot_slow \
  --network local --mev-shield -y
```

这些命令用于记录本次操作。实际恢复执行时，应先查询注册状态，只补执行尚未成功的项目。

### 3.4 查询最终注册记录

执行：

```bash
btcli wallet registrations -w validator --network local
btcli wallet registrations -w miner --network local
```

![验证者注册记录UID1](images/day8/validator-registrations.png)

![我的矿工与两个陪练矿工注册记录](images/day8/miner-registrations.png)

本次结果为：

| 角色 | Hotkey | Netuid | UID |
|---|---|---:|---:|
| 子网所有者 | `owner/default` | 2 | 0 |
| 验证者 | `validator/default` | 2 | 1 |
| **我的矿工** | **`miner/default`** | **2** | **2** |
| 陪练矿工一 | `miner/bot_fast` | 2 | 3 |
| 陪练矿工二 | `miner/bot_slow` | 2 | 4 |

所有者 UID 0 的对应关系由后续 Metagraph 的 Hotkey 顺序核对。

**我的矿工 UID 是 2，验证者 UID 是 1，两者不能混淆。**

## 4. 实操：验证者质押与验证许可查询

### 4.1 调整教学参数

初始化脚本计划将教学周期与操作间隔调整为：

| 参数 | 教学目标值 |
|---|---:|
| Tempo | 10 块 |
| 最大验证者数量 | 2 |
| 设置权重间隔 | 5 块 |
| 更新服务端点间隔 | 1 块 |

这些是脚本中的设置目标。若需要核实最终值，应读取：

```bash
btcli query subnet-hyperparameters --netuid 2 --network local
```

按每块 12 秒计算，10 块约为 2 分钟；存在漏槽时，实际等待时间可能更长。

### 4.2 给验证者质押 30 TAO

在验证者注册成功后执行：

```bash
btcli tx add-stake \
  --netuid 2 \
  --amount-tao 30 \
  --rate-tolerance 0.2 \
  -w validator -H default \
  --network local \
  --mev-shield -y
```

![验证者质押30TAO成功](images/day8/validator-stake-success.png)

成功回执显示：

```text
operation：add_stake
netuid：2
amount_tao：30
extrinsic：402-0007
```

质押时会涉及子网池兑换，因此输入 30 TAO，不代表最终得到 30 个子网 Alpha。

截图中的兑换数量属于当时的报价；不能将报价或后续仓位直接当作固定不变的兑换结果。

### 4.3 查询 Metagraph

执行：

```bash
btcli query metagraph --netuid 2 --network local
```

本次重点读取：

| 字段 | 用途 |
|---|---|
| `hotkeys` | 核对节点身份 |
| `validator_permit` | 判断是否拥有验证许可 |
| `alpha_stake` | 查看子网 Alpha 质押 |
| `tao_stake` | 查看返回的 TAO 质押字段 |
| `total_stake` | 查看返回的总质押字段 |

以下为本次查询保存的局部截图。

![Metagraph中的Hotkey顺序](images/day8/metagraph-hotkeys.png)

![Metagraph验证许可结果](images/day8/metagraph-validator-permits.png)

![Metagraph质押字段](images/day8/metagraph-stakes.png)

返回的验证许可向量为：

```text
True, True, False, False, False
```

按照 UID 0～4 对照：

| UID | 角色 | Validator Permit |
|---:|---|---|
| 0 | 子网所有者 | **True** |
| 1 | 验证者 | **True** |
| 2 | 我的矿工 | False |
| 3 | 陪练矿工一 | False |
| 4 | 陪练矿工二 | False |

这些截图采用向量形式，读取时必须对齐同一 UID 的 Hotkey、质押和许可，不能分别排序后比较。

### 4.4 为什么矿工没有验证许可？

**注册获得席位，验证许可则由另一套规则决定。**

普通节点需要满足链上的有效质押规则，并进入子网允许的验证者名额。许可在周期更新时重新计算，钱包名称不会决定链上角色。

本次 UID 2、3、4 的质押字段为零，且许可为 `False`。UID 1 已完成质押，查询时获得了许可。

UID 0 的子网所有者属于特殊情况。官方验证者指南说明，所有者 UID 对普通质押门槛与名额规则存在例外。因此，不能将本次结果简化为“只有 UID 1 有许可”，也不能照搬主网门槛解释本地链。

[官方验证许可说明](https://www.bittensor.com/docs/guides/validating)

## 5. 观察注册价格如何变化

### 5.1 本次注册回执中的价格

验证者注册回执：

![验证者注册价格与成功回执](images/day8/validator-registration-success.png)

我的矿工注册回执：

![我的矿工注册价格与成功回执](images/day8/miner-registration-success.png)

陪练矿工注册回执：

![陪练矿工注册价格与成功回执](images/day8/bot-fast-registration-success.png)

回执展示的注册成本为：

| 注册节点 | 回执展示的成本 |
|---|---:|
| `validator/default` | 0.740548707 TAO |
| `miner/default` | 0.906528061 TAO |
| `miner/bot_fast` | 1.135646621 TAO |

这组记录显示，连续注册过程中，后续节点面对的价格上升了。

截图中的 `maximum registration cost` 或 `fails above` 是接受的价格上限，不能与 `cost` 混为一谈。

### 5.2 为什么下一个人的价格不固定？

价格变化同时受到两种作用影响：

```text
成功注册 → 价格上调

区块推进 → 价格衰减
```

因此，下一个人紧接着注册通常更贵；如果等待足够多区块，也可能比前一个人的价格更低。

官方文档介绍的默认参数为每次成功注册乘以 1.26、每 360 块衰减一半，实际实验应以所运行链的子网参数为准。

这三次注册之间经过了多个区块，不能直接用相邻报价比例反推精确上涨倍率。

[官方注册价格机制](https://www.bittensor.com/docs/guides/mining/burn)

## 6. 本次遇到的问题与处理过程

### 6.1 MEV Shield 公钥尚不可用

最初注册时报错：

```text
MEV shield is not active on this network
MevShield.NextKey is unset
```

![MEV Shield公钥缺失错误](images/day8/error-shield-key-unset.png)

含义是当时没有可用的 Shield 公钥，无法准备加密提交。

本次曾尝试使用 `--no-mev-shield`，但客户端进一步提示：

```text
burned_register must be submitted MEV-shielded
```

这说明当前环境中的注册操作要求 Shield，关闭保护并不适用。后续保留 Shield，继续检查公钥发布与基础链节点运行情况。

**经验：不能将关闭 Shield 当作所有本地链错误的通用处理方式。**

### 6.2 未注册就质押，出现 HotKeyAccountNotExists

报错：

```text
HotKeyAccountNotExists
```

![验证者未注册时质押失败](images/day8/error-hotkey-not-registered.png)

原因是初始化脚本进入第 5 步后，验证者注册实际未完成。

本地已经存在 Hotkey 文件，不等于链上存在该 Hotkey 的注册账户。

处理顺序改为：

```text
查询 registrations
        ↓
补注册验证者
        ↓
确认目标子网出现具体 UID
        ↓
再提交质押
```

原脚本使用 `set -euo pipefail`，首条注册失败后，后续注册不会自动继续。恢复时需要从缺失的操作补起，而不是直接跳到质押。

### 6.3 Shield 外层成功，内层注册过期

多次遇到：

```text
ShieldInnerExpired
```

![加密内层注册交易过期](images/day8/error-shield-inner-expired.png)

该错误说明外层加密交易已被接收并支付手续费，但内层注册交易没有在有效期内入块。

因此：

- 外层成功不等于节点注册成功。
- 应先查询 UID，再决定是否重试。
- 连续失败时应检查节点，而不是无限重试。

本次进一步诊断发现：

| 检查项 | 结果 |
|---|---|
| 链上出块权威 | One、Two、Three、Four |
| 实际启动进程 | One、Two、Three |
| 缺席节点 | Four |
| 日志表现 | 反复出现周期性的 24 秒出块间隔 |

链上有四个权威，但启动脚本只运行三个节点，存在明确的配置不一致。

处理方案是在原容器内使用独立目录 `/tmp/four`，补启动 Four，让它同步现有链，不重建子网、不清空前三个节点的数据。随后三个矿工的最终注册记录已补齐。

本次未保存 Four 启动与恢复后的完整日志截图，因此这里只记录已核实的配置问题和处理过程，不据此宣称消除了所有 Shield 过期原因。

### 6.4 Talisman 签名桥端口冲突

报错：

```text
127.0.0.1:39295 is already in use by another process
```

![Talisman签名桥端口被占用](images/day8/error-extension-bridge-port.png)

这是本机签名桥端口冲突，与测试网余额和子网注册开关无关。

处理方法是检查备用端口：

```bash
lsof -nP -iTCP:39296 -sTCP:LISTEN
```

确认空闲后，在预演和正式注册命令中统一增加：

```bash
--extension-bridge http://127.0.0.1:39296
```

换端口不需要导出私钥，也不需要停止本地教学链。

### 6.5 本地链 RPC 无法连接，原容器不存在

后续查询出现：

```text
Connect call failed ('127.0.0.1', 9944)
```

![本地RPC连接失败](images/day8/error-local-rpc-unreachable.png)

检查容器时返回：

```text
No such container: local_chain
```

![原本地链容器不存在](images/day8/error-local-container-missing.png)

这证明查询时，当前 Docker 环境里没有该容器。但截图不能单独确定容器退出原因，也不能排除切换 Docker Context 的情况。

排查顺序是：

```bash
docker context show
docker context ls
docker ps -a
docker --context desktop-linux ps -a
```

原启动命令包含 `--rm`，且没有持久化挂载；如果原容器确实已删除，又没有备份，钱包文件无法恢复链上的子网与质押状态。

后续补充的 Metagraph 截图已记录许可结果，但没有保存恢复链服务的过程，不能据此断言发生过哪一种恢复操作。

**本次应改进：后续使用持久化数据目录、恢复时传入 `--no-purge`，并确保启动全部权威节点。仅移除 `--rm` 不足以防止启动脚本主动清空数据库。**

## 7. 选做实操：使用 Talisman 完成公开测试网注册

### 7.1 使用 Talisman 管理身份

本次采用：

```text
终端查询和准备交易
        ↓
本机 Extension Bridge
        ↓
Talisman 审核并签名
        ↓
提交到公开测试网
```

Coldkey 用于领取测试 TAO、支付注册费用与签名；Hotkey 用于获得注册 UID。

终端命令只使用公共地址，不需要导出助记词或私钥。

### 7.2 领取测试 TAO

在 TaoSwap 水龙头领取测试代币。

![测试网水龙头发送成功](images/day8/testnet-faucet-success.png)

随后查询余额：

```bash
btcli query balance \
  --coldkey "$TEST_COLDKEY" \
  --network test
```

![测试钱包到账1TAO](images/day8/testnet-balance.png)

本次查询返回：

```text
1.000000000 TAO
```

[测试网水龙头](https://taoswap.org/testnet-faucet)

### 7.3 选择开放注册的子网

执行：

```bash
btcli query subnets --network test

btcli query subnet-hyperparameters \
  --netuid "$TEST_NETUID" \
  --network test

btcli query burn \
  --netuid "$TEST_NETUID" \
  --network test
```

本次选择公开测试网子网：

```text
Netuid：334
```

当时保存的注册开关局部截图显示 `registration_allowed=True`，Burn 查询返回：

```text
0.000500000 TAO
```

这属于当时的查询价格，不代表未来价格固定。

### 7.4 通过签名桥连接 Talisman

执行：

```bash
btcli extension accounts --extension-browser chrome
```

![Talisman通过Extension Bridge连接btcli](images/day8/talisman-bridge-connected.png)

页面显示 Talisman 已连接。

连接成功只代表签名通道可用，不等于交易完成。

### 7.5 预演与正式注册

下面记录本次使用的命令形式。变量分别保存实际子网编号、公共 Hotkey 地址和公共 Coldkey 地址。

```bash
btcli tx burned-register \
  --netuid "$TEST_NETUID" \
  --hotkey "$TEST_HOTKEY" \
  --network test \
  --signer extension \
  --signer-address "$TEST_COLDKEY" \
  --extension-source talisman \
  --extension-browser chrome \
  --extension-bridge http://127.0.0.1:39296 \
  --mev-shield \
  --dry-run
```

预演确认网络、地址、费用无误后，去掉 `--dry-run` 正式提交，在 Talisman 中批准签名。

Shield 提交流程可能包含内层交易和外层加密载体两次签名，需要保持扩展解锁并及时确认。

[官方扩展签名指南](https://preview.bittensor.com/docs/guides/extension-signing)

### 7.6 查询公开测试网注册结果

执行：

```bash
printf '测试网子网：%s\n测试网 Hotkey：%s\n' \
  "$TEST_NETUID" "$TEST_HOTKEY"

btcli query uid \
  --netuid "$TEST_NETUID" \
  --hotkey "$TEST_HOTKEY" \
  --network test
```

![公开测试网子网334注册UID17](images/day8/testnet-registration-uid.png)

本次结果：

| 项目 | 结果 |
|---|---|
| 网络 | 公开测试网 `test` |
| 子网 | **334** |
| Hotkey | `5ED9yTHtz4wZbokMnjhMadjimUBfFNG8GTj7VqhqnByuNsVW` |
| UID | **17** |

该查询证明此 Hotkey 在测试网子网 334 有注册记录。

**当前材料尚未包含注册交易成功回执。** 若严格按照选做题“截图交易结果”的要求提交，还应补充原终端成功回执或测试网浏览器中的成功交易详情，无需重复注册。

## 8. 本次验收总结

### 验收题 1　启动本地链，注册四个节点并给验证者质押

本次已有截图证明：

| 要求 | 本次结果 |
|---|---|
| 启动本地教学链 | 启动脚本提示 RPC 就绪 |
| 12 秒模式 | `is-fast-blocks=False`，`block-time=12.0` |
| 创建教学子网 | Netuid 2 |
| 注册验证者 | UID 1 |
| 注册我的矿工 | **UID 2** |
| 注册两个陪练矿工 | UID 3、4 |
| 给验证者质押 | 30 TAO，成功回执 `402-0007` |

首次初始化脚本在注册阶段中断，后续通过排查与分步补执行完成。

### 验收题 2　哪些 UID 拥有验证许可？为什么矿工没有？

本次查询结果为：

```text
UID 0：True
UID 1：True
UID 2：False
UID 3：False
UID 4：False
```

**UID 0 和 UID 1 拥有验证许可。**

UID 1 是本次质押后的验证者。UID 0 为子网所有者，存在特殊许可规则。

我的矿工 UID 2 和两个陪练矿工的质押字段为零，查询时没有验证许可。注册获得席位，并不会自动使普通节点获得参与验证的许可。

### 验收题 3　下一个人注册时，价格会怎样变化？

> 每成功注册一次，价格按子网参数上调；随着区块推进，价格逐步衰减，并受到最低价和最高价限制。所以下一个人紧接着注册通常更贵，但如果等待足够久，也可能低于前一次注册的价格。

本次验证者、我的矿工和陪练矿工的回执展示价格依次上升，与连续注册推动价格上涨的机制一致。

### 验收题 4　公开测试网注册

本次已保存：

- 水龙头发送成功截图；
- 测试账户到账 1 TAO 的查询；
- Talisman 签名桥连接截图；
- 测试网子网 334、UID 17 的注册查询。

**注册状态已验证；交易成功回执截图待补。**

## 9. 今日知识点总结

| 知识点 | 应记住的内容 |
|---|---|
| 本地链与公开测试网 | 状态和资金相互独立，查询必须指定网络 |
| Coldkey 与 Hotkey | Coldkey 管资金与注册签名，Hotkey 对应节点身份 |
| 注册成功 | 以目标子网中的具体 UID 为证据 |
| 验证许可 | 与有效质押、名额及特殊角色规则有关 |
| 子网所有者 | 不能完全套用普通验证者门槛解释 |
| 质押兑换 | 输入 TAO 不等于相同数量的子网 Alpha |
| 动态注册价格 | 注册推动上涨，区块推进带来衰减 |
| MEV Shield | 外层入块不代表内层注册已完成 |
| 基础链权威 | 缺席节点可能影响出块及 Shield 处理 |
| Talisman 签名 | 公共地址交给 CLI，密钥保留在扩展 |
| Docker 持久化 | 钱包备份不能代替链数据库备份 |
| 验收证据 | 预览、失败回执、注册状态和交易成功结果需要分别判断 |

> **第一，先确认目标网络、账户和子网，再进行交易。**
>
> **第二，注册、质押和许可分别核验，不能用前一步的成功推断后一步已完成。**
>
> **第三，保留关键成功回执与链数据库，遇到持续失败时先诊断节点，再决定是否重试。**
