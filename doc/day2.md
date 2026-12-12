# Day 2：创建钱包，理解冷热密钥分离与子网查询

> 学习目标：创建插件钱包与命令行钱包，掌握 Bittensor 最重要的安全基石——冷热密钥分离机制：Coldkey 管资产，Hotkey 管运行签名。学会使用新版 btcli 和区块浏览器 Taostats，查询账户资产、Metagraph 及子网的基础运行参数。

## 1. 两个主要工具：Talisman 与 Taostats

### 1.1 Talisman：管理账户与签名的钱包

**Talisman 是支持 Bittensor 等网络的自托管钱包，提供浏览器插件。** 它帮助我们创建账户、保管密钥、查看资产，并在用户授权后签署交易。[Talisman 官方介绍](https://docs.talisman.xyz/talisman)

可以把钱包理解成“管理钥匙和签字的工具”：

- 资产与质押状态记录在区块链上。
- 钱包保存或连接控制账户所需的密钥。
- 转账、质押等操作需要相应密钥签名，证明操作经过授权。

删除插件不等于删除链上资产；但失去密钥及恢复备份，可能让我们永久失去资产控制权。

### 1.2 Taostats：观察链上状态的浏览器

**Taostats 是 Bittensor 的区块浏览器与数据平台。** 本节主要用它查看账户余额、质押记录、子网信息，以及记录矿工和验证者状态的 Metagraph。[Taostats](https://taostats.io/)、[Metagraph 文档](https://docs2.taostats.io/concepts/metagraph/)

| 工具 | 本节用途 | 是否需要秘密信息 |
|---|---|---|
| Talisman | 创建账户、保管密钥、授权签名 | 创建或恢复账户涉及助记词 |
| Taostats | 按公开地址查询账户和子网 | 查询只需公开地址，不需要助记词 |

**在 Taostats 搜索地址和查看数据，无须连接钱包，也无须签名。**

## 2. 主要操作：安装插件，新建教学账户

### 2.1 安装 Talisman 钱包插件

1. 打开 [Talisman 官方网站](https://talisman.xyz/)。
2. 从官网的下载入口进入对应浏览器的扩展商店。
3. 核对扩展名称、发布者及来源后安装。
4. 将插件固定到浏览器工具栏，方便后续打开。

安装入口以官网为准，避免通过广告或陌生人发来的链接安装。[官方安装指南](https://docs.talisman.xyz/talisman/start/installing-talisman)

### 2.2 新建教学账户

首次使用时，按照插件引导完成以下操作；不同版本的按钮名称和顺序可能略有变化。

1. **设置插件解锁密码。** 使用独立的强密码。
2. **创建新账户。** 如果已经使用 Talisman，则从添加账户入口创建。
3. **选择适用于 Bittensor 的账户类型。** 本节使用原生 Substrate 账户。
4. **设置账户名称。** 例如 `Test01`。
5. **离线备份助记词。** 按顺序抄写，并完成插件要求的确认。
6. **查看 Bittensor / TAO 资产及收款地址。** 核对所选网络为 Bittensor 原生网络。

Talisman 官方的 Bittensor 账户操作说明使用 Substrate 账户类型。[账户创建指南](https://docs.talisman.xyz/talisman/start/installing-talisman/create-a-new-account)、[官方 Bittensor 账户说明](https://www.youtube.com/watch?v=3Q17TBm0g50)

**不要将助记词放进截图、聊天、云笔记或 Git 仓库。** 助记词只在可信钱包的创建或恢复流程中使用，不能交给浏览器查询页面或所谓客服。[助记词备份指南](https://docs.talisman.xyz/talisman/start/installing-talisman/back-up-your-secret-phrase)

## 3. 账户名称、解锁密码、助记词有什么区别？

这三者分别解决“怎么称呼账户”“怎么打开本机钱包”“怎么恢复密钥”三个问题。

| 项目 | 是什么 | 有什么用 | 能否恢复账户 |
|---|---|---|---|
| 账户名称 | 自己设置的标签，如 `day2-talisman` | 区分多个账户 | 不能 |
| 解锁密码 | 保护本机钱包数据的密码 | 解锁插件或解密本地密钥文件 | 单独持有密码不能恢复丢失的密钥 |
| 助记词 | 按固定顺序排列的一组恢复词 | 在兼容钱包中恢复密钥 | 可以，须使用正确的账户类型及派生设置 |

**账户名称是标签，解锁密码保护本机副本，助记词用于恢复控制权。** 助记词持有者通常可以在其他设备恢复密钥，不需要知道你原来的本机解锁密码。[Bittensor 密钥说明](https://guides.learnbittensor.org/keys/wallets)

几个常见情境：

- **改账户名称：** 只是改标签，不会因此改变链上地址。
- **换电脑：** 需要恢复资料；仅记得旧电脑上的密码不够。
- **忘记解锁密码：** 如助记词备份完整，可以按钱包恢复流程重新导入，并设置新密码。
- **助记词泄露：** 修改插件解锁密码无法撤销别人已经获得的密钥控制权。

另外，**公开地址不属于秘密信息**。它用于收款和查询，也会让他人看到该地址的公开链上活动。

## 4. 冷热密钥分离：Coldkey 管资产，Hotkey 管运行签名

### 4.1 两把钥匙分别负责什么？

Bittensor 把资产管理与节点运行分成两类密钥角色：

| 角色 | 主要用途 | 典型操作 | 保存原则 |
|---|---|---|---|
| **Coldkey** | 管理资产及所有权 | 转账、质押、解除质押、注册等授权 | 尽量减少接触运行环境 |
| **Hotkey** | 作为节点运行身份签名 | 验证者提交权重、发布服务端点等 | 按节点需要部署并严格保护 |

> **Coldkey 管资产，Hotkey 管运行签名；Coldkey 本身也会为资产操作签名。**

一个 Coldkey 可以拥有多个 Hotkey。创建钱包与密钥后，还需要完成相应的链上注册，节点才能取得子网中的身份。[冷热密钥介绍](https://guides.learnbittensor.org/keys/wallets)

### 4.2 为什么要分开？

矿工或验证者程序通常需要长时间在线，还会运行子网代码和依赖。

如果把资产密钥也放在同一环境中，运行环境一旦被攻破，资产控制权就可能一起暴露。分离后，服务器可以使用 Hotkey 执行运行任务，资产操作则由受保护的 Coldkey 授权。

**Hotkey 泄露仍然严重。** 攻击者可能冒用节点身份、提交错误权重或破坏运行，但 Hotkey 不能仅凭自身权限转走所属 Coldkey 的 TAO。[官方安全模型](https://www.bittensor.com/docs/concepts/wallets)

### 4.3 Coldkey 不等于物理冷钱包

这里的“Cold”首先表示 **Bittensor 中的权限角色**。

如果 Coldkey 私钥保存在联网电脑的浏览器插件中，它仍然承受该设备的安全风险。硬件签名设备或离线设备，才提供进一步的隔离保护。

本节先建立角色分离的概念。后面的命令行练习会创建两套独立密钥，不能把同一份助记词同时用于 Coldkey 和 Hotkey。

## 5. 账户资产：理解可用 TAO 与质押份额

### 5.1 可用 TAO 是什么？

钱包或浏览器中的 Available、Transferable、Free 等字段，都与未质押 TAO 余额有关，但定义可能不同。

- **Free balance：** 链上自由余额字段。
- **Transferable / Available：** 通常进一步反映锁定、冻结等约束后的可操作余额。
- 实际转账或质押时，还要考虑手续费及账户最低余额等要求。

看到 `Free TAO` 不代表可以把同样数量全部转出。应以钱包交易预览中计算的可操作金额为准。[余额查询说明](https://www.bittensor.com/docs/query)、[CLI 与交易预览](https://www.bittensor.com/docs/cli)

### 5.2 质押份额是什么？

在普通子网的 dTAO 机制下，质押通常会将 TAO 兑换为该子网的 Alpha，并记录在对应的质押仓位中。

```text
Coldkey：这份质押资产归谁控制
Hotkey：质押关联哪个运行身份或验证者
Netuid：属于哪个子网
```

**关联验证者 Hotkey，不等于把自己的 Coldkey 私钥交给验证者。** 普通子网仓位以 Alpha 计量；根网络 `netuid = 0` 是特殊情况，以 TAO 计量。[质押仓位说明](https://www.bittensor.com/docs/query/stake-for-coldkey)

### 5.3 Alpha 数量与 TAO 估值不能混为一谈

假设某账户有：

- 可用资产：`2 TAO`；
- 某普通子网质押：`100 Alpha`；
- 假设当前参考价格：`0.03 TAO / Alpha`。

那么该仓位的现价估值约为：

```text
100 Alpha × 0.03 TAO / Alpha = 3 TAO
```

这并不代表账户有 `5 TAO` 可以立即转账，也不保证解除质押后收到恰好 `3 TAO`。实际兑换结果会受到价格影响、滑点和费用等因素影响。[质押池与估值说明](https://www.bittensor.com/docs/concepts/staking-pools)

### 5.4 用 Taostats 查看账户

1. 打开 [Taostats](https://taostats.io/)。
2. 在搜索栏粘贴教学账户的完整公开地址。
3. 进入账户详情，查看余额、质押仓位和交易记录。
4. 对每个金额确认：**单位是什么，是余额还是估值，是否已经质押。**

新建账户通常没有资金和交易；浏览器也可能暂时没有该地址的活动记录。这不代表本地钱包创建失败。

本节可以另选一个公开地址观察已有质押仓位，不需要为了完成学习而充值。

## 6. 查看 Metagraph：重点认识 UID、Hotkey 和 Coldkey

### 6.1 Metagraph 是什么？

**Metagraph 是描述子网参与者及其状态的数据集合。** Taostats 将这些信息显示为表格，便于观察矿工、验证者及相关指标。[Taostats Metagraph 说明](https://docs2.taostats.io/concepts/metagraph/)

打开 Taostats 的子网列表，选择一个子网，进入 **Metagraph** 页面。首先确认子网编号 Netuid，再查看以下三列：

| 字段 | 含义 | 需要记住的边界 |
|---|---|---|
| **UID** | 节点在这个子网中的注册槽位编号 | 不是全网永久编号，也不是收益排名 |
| **Hotkey** | 该注册节点的运行身份地址 | 用于识别执行工作的节点身份 |
| **Coldkey** | 拥有该 Hotkey 的资产管理身份地址 | 这里显示的是公开地址，不是私钥 |

UID 必须结合子网理解。不同子网中的相同 UID，不代表同一个节点；槽位也可能在节点被注销后由其他注册者占用。

### 6.2 怎样读一行记录？

下面是教学示意，省略地址不是可用地址：

```text
Netuid：1
UID：42
Hotkey：5H…示意地址
Coldkey：5C…示意地址
```

它表达的是：在子网 1 中，UID 42 当前对应这个 Hotkey，而这个 Hotkey 由相应 Coldkey 拥有。

还要区分：

- **节点所属 Coldkey：** 拥有这个运行身份。
- **向节点质押的 Coldkey：** 持有相关质押仓位的账户，可能有很多个。

不能把一行中的全部质押权重都理解为该节点拥有者的个人资产。

### 6.3 再观察哪些指标？

| 指标 | 入门时如何理解 |
|---|---|
| Incentive | 矿工激励分配指标 |
| Dividends | 验证者分红分配指标 |
| Emission | 奖励发行相关数值，须核对单位和统计周期 |
| Validator Permit | 是否具备相应验证者许可 |
| Stake / Stake Weight | 质押或共识权重相关指标，须查看具体定义 |

浏览器与命令行可能采用不同的单位、统计周期或区块快照，不能直接只比较数字大小。[Metagraph 字段说明](https://docs2.taostats.io/concepts/metagraph/)

## 7. 命令行操作步骤：创建钱包与查询子网

### 7.1 先确认版本

**本节命令面向 Bittensor 11，实际截图版本为 `11.3.11`。**

新版将 SDK 和 `btcli` 合并在 `bittensor` 包中；旧教程中的独立 `bittensor-cli` 安装方式，以及部分命令参数，不能直接混用。[官方迁移说明](https://www.bittensor.com/docs/migration)

本节使用 macOS、Linux 或 Windows 的 WSL 终端。

### 7.2 安装新版 btcli

准备 Python 3.10～3.14，在独立目录中执行：

```bash

python3 -m venv .venv
source .venv/bin/activate

python -m pip install --upgrade pip
python -m pip install "bittensor>=11,<12"

btcli --version
btcli --help
```

版本约束将本教程限定在 v11。安装后同时获得 Python SDK 和 `btcli`。[官方安装说明](https://www.bittensor.com/docs)

以后重新打开终端，先激活环境：

```bash
source ~/bittensor-day2/.venv/bin/activate
```

**实操截图 1：版本检查**

```bash
btcli --version
```

输出为 `11.3.11`，确认当前使用 11.x。

![btcli --version 输出 11.3.11](images/day2/btcli-version.png)

### 7.3 创建独立的命令行教学钱包

本节分别创建插件账户 `day2-talisman` 和命令行钱包 `camp`，命令行 Hotkey 命名为 `worker1`。钱包名 `camp` 与本次实操配置一致。

**名称相似不会让它们成为同一个账户。** 本节分别生成密钥，不导入插件账户的助记词。若已经有 `camp` 钱包，直接检查现有钱包，不要覆盖已有密钥。

先查看帮助，再创建：

```bash
btcli wallet create --help

btcli wallet create \
  --wallet camp \
  --wallet-hotkey worker1
```

按照交互提示设置 Coldkey 加密密码，并分别备份生成的 Coldkey 和 Hotkey 助记词。创建时不要录屏或共享终端画面。[新版钱包创建说明](https://www.bittensor.com/docs/concepts/wallets)

### 7.4 查看本地钱包与公开地址

```bash
btcli wallet list
btcli wallet show --wallet camp --wallet-hotkey worker1
```

检查输出，确认钱包名、Coldkey、Hotkey，以及两者是不同地址。本次四张截图中没有 `wallet list` 的输出，因此这里仅保留操作命令。

默认目录结构为：

```text
~/.bittensor/wallets/camp/
├── coldkey
├── coldkeypub.txt
└── hotkeys/
    └── worker1
```

其中，`coldkeypub.txt` 保存公开信息；`coldkey` 与 Hotkey 文件包含秘密材料。默认 Hotkey 文件可能以明文保存，不能上传或提交进仓库。[密钥文件说明](https://www.bittensor.com/docs/concepts/wallets)

### 7.5 设置并检查默认配置

```bash
btcli config set wallet camp
btcli config set network finney
btcli config get
```

- `wallet = camp`：默认使用本地 `camp` 钱包。
- `network = finney`：默认查询 Bittensor 主网。
- 配置文件为 `~/.bittensor/btcli.json`。
- 单次命令显式传入的参数会覆盖配置文件中的默认值。[CLI 配置说明](https://www.bittensor.com/docs/cli)

**实操截图 2：设置默认钱包**

截图实际执行的是 `btcli config set wallet camp`，显示 `key = wallet`、`value = camp`；不是 `btcli wallet list`。

![设置默认钱包为 camp](images/day2/btcli-config-wallet.png)

**实操截图 3：设置默认网络**

截图实际执行的是 `btcli config set network finney`，显示 `key = network`、`value = finney`；不是 `btcli config get`。执行上面的 `config get` 可再查看完整配置。

![设置默认网络为 finney](images/day2/btcli-config-network.png)

### 7.6 查询余额与质押仓位

以下命令显式指定主网 `finney`，便于区分主网和测试网：

```bash
# 查询教学账户的自由 TAO 余额
btcli query balance \
  --coldkey camp \
  --network finney \
  --json

# 查询教学账户的质押仓位
btcli query stake-for-coldkey \
  --coldkey camp \
  --network finney \
  --json
```

新建账户出现零余额或空仓位属于正常情况。查询公开链上数据不需要 Coldkey 解锁密码，也不会支付链上手续费。[查询说明](https://www.bittensor.com/docs/query)、[仓位查询参数](https://www.bittensor.com/docs/query/stake-for-coldkey)

### 7.7 实操：查看 64 号子网的运行参数

```bash
btcli -n finney subnets show 64
```

这里的 `-n finney` 指定主网，`64` 是子网编号 Netuid。本次查询返回 **Chutes**。

![主网 64 号子网 Chutes 的运行参数](images/day2/btcli-subnet-64.png)

根据 **2026 年 12 月 12 日提供的截图**，读取到：

| 项目 | 截图字段与数值 | 含义 |
|---|---|---|
| 子网编号与名称 | `subnet 64 (Chutes)` | 主网 64 号子网 |
| Tempo | `tempo 360` | 子网 epoch 的区块间隔为 360 个区块 |
| 节点注册价格 | `burn τ0.000500000` | 本次查询时，加入该子网的节点注册成本为 **0.0005 TAO**；不是创建新子网的成本 |
| 席位数 | `neurons 256/256` | **已注册 256 个席位，容量 256 个席位，当前已满** |
| 运行状态 | `state started` | 子网已启动 |
| 池发行状态 | `pool emission on` | 池发行处于开启状态 |

按约 12 秒一个区块估算，360 个区块约为 72 分钟。这只是区块间隔的时间换算，不代表所有任务都每 72 分钟执行一次。

**以上是截图时的状态，不是固定参数或实时价格。** 注册价格会变化，实际注册还应查看交易预览与费用。席位已满不等于永久不能加入；是否能注册以及是否触发替换，取决于当时的链上注册与淘汰规则。

截图中的 `registered block 4,531,295` 是子网注册时的区块高度，不能当作本次查询的快照区块高度。

### 7.8 查询 Metagraph 与超参数

```bash
# 查看子网列表
btcli query subnets --network finney --json

# 查询 64 号子网的 Metagraph
btcli query metagraph --netuid 64 --network finney --json

# 查询 64 号子网的超参数
btcli query subnet-hyperparameters --netuid 64 --network finney --json

# 单独查询当前节点注册成本
btcli query burn --netuid 64 --network finney --json
```

从 Metagraph 中找到一条节点记录，定位 `uid`、`hotkey`、`coldkey`，然后到 Taostats 的 **64 号子网**中核对。[Metagraph 查询](https://www.bittensor.com/docs/query/metagraph)

**创建本地 Hotkey 不会自动获得 UID。** 如果教学钱包尚未注册，不应期待在子网 Metagraph 中找到它。

除 Tempo、注册价格和席位数外，本节再认识以下参数：

| 参数或概念 | 含义 | 为什么要看 |
|---|---|---|
| Immunity Period | 新注册节点的免淘汰保护期，按区块计 | 理解新节点保护窗口 |
| Weights Rate Limit | 权重更新的最小区块间隔 | 理解验证者提交频率约束 |
| Min Allowed Weights | 通常提交权重时需要覆盖的最少目标数 | 理解权重提交要求 |

基础信息、Metagraph 和超参数返回的数据各有侧重。**超参数查询可能返回链上原始值，字段集合也随版本变化**，应查对应参数定义后再解读；不要把所有整数直接当作 TAO 或百分比。[超参数查询](https://www.bittensor.com/docs/query/subnet-hyperparameters)、[参数参考](https://www.bittensor.com/docs/hyperparameters)

### 7.9 旧版教程命令改写为 11.x

旧版命令：

```bash
btcli wallet overview --wallet.name camp --subtensor.network test --no-prompt
```

对应的 11.x 写法：

```bash
btcli --wallet camp --network test --yes wallet overview
```

| 旧参数 | 11.x 参数 | 含义 |
|---|---|---|
| `--wallet.name camp` | `--wallet camp`，简写 `-w camp` | 选择本地钱包 camp |
| `--subtensor.network test` | `--network test`，简写 `-n test` | 查询测试网 |
| `--no-prompt` | `--yes`，简写 `-y` | 跳过确认提示 |

`wallet overview` 命令名保留。这里显式指定 `test`，会覆盖前面配置的默认网络 `finney`，但不会改写默认配置。[11.x 参数迁移对照](https://www.bittensor.com/docs/migration)

本命令是只读查询，日常使用也可以省略 `--yes`：

```bash
btcli -w camp -n test wallet overview
```

`overview` 展示钱包余额与质押组合；若要检查本地 Hotkey 的注册位置和 UID，可使用：

```bash
btcli -w camp -n test wallet registrations
```

不要把 `--yes` 无条件套用到转账、质押等写入命令，因为它会跳过确认步骤。[新版钱包命令说明](https://www.bittensor.com/docs/concepts/wallets)

### 7.10 遇到问题时怎样排查？

| 现象 | 优先检查 |
|---|---|
| `btcli: command not found` | 是否激活虚拟环境 |
| 不认识 `query` 命令 | `btcli --version` 是否为 v11，是否误用了旧环境 |
| 找不到钱包 | 钱包名称和目录是否正确 |
| 余额为零 | 地址、网络是否正确；账户是否从未收款 |
| Metagraph 找不到自己的 Hotkey | 是否完成该子网的链上注册 |
| 浏览器与 CLI 数据不同 | 网络、Netuid、区块高度、单位及缓存更新时间 |

查看具体命令帮助：

```bash
btcli query metagraph --help
btcli query subnet-hyperparameters --help
```
**学习记录不得包含密码、助记词、私钥或秘密密钥文件。**