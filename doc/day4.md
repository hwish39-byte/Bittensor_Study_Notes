# Day 4：读懂 Metagraph，识别矿工与验证者，计算每日产出

> 学习目标：掌握 Metagraph 中 UID、Hotkey、Incentive、Dividends、Validator Permit 和 Emission 的含义。通过 Taostats 与 btcli 查询 SN64 的节点数据，找到同一个节点在网页与命令行中的对应关系，判断节点角色，并根据结算周期估算矿工的每日 Alpha 产出。

## 1. Metagraph 是什么？

**Metagraph 是一个子网中所有注册节点及其链上状态的数据集合。**

它包含节点身份、质押、验证许可、激励、分红与排放等信息。通过这些字段，可以观察谁参与了子网、谁获得矿工激励、谁拥有验证许可，以及各节点最近一次获得多少奖励。[官方 Metagraph 查询文档](https://www.bittensor.com/docs/query/metagraph)

可以从四个角度阅读 Metagraph。

| 观察角度 | 关键字段 | 能回答的问题 |
|---|---|---|
| 节点身份 | UID、Hotkey、Coldkey | 这是哪个注册节点？ |
| 质押状态 | Stake、Alpha Stake、Tao Stake | 节点关联多少质押？ |
| 角色与表现 | Incentive、Dividends、Validator Permit | 节点获得哪类激励？是否拥有验证许可？ |
| 奖励结算 | Emission | 最近一次结算了多少 Alpha？ |

**Metagraph 是子网状态的快照。** 节点注册、质押变化和新的 epoch 结算都可能改变查询结果。

### 1.1 Metagraph 与 Taostats、btcli 的关系

```text
                  Subtensor 链上状态
                          ↓
                  Metagraph 数据
                    ↙          ↘
               Taostats        btcli
                  ↓              ↓
             网页表格展示     终端数据展示
                    ↘          ↙
                  核对同一节点
```

Taostats 提供便于浏览的页面，btcli 可以查询链上数据。二者可能采用不同的排序、显示单位和更新时间。对照时需要确认网络、Netuid、UID、Hotkey 和查询时点。[Taostats Metagraph 说明](https://docs2.taostats.io/concepts/metagraph/) [Bittensor 客户端说明](https://www.bittensor.com/docs/concepts/client)

## 2. 先认清节点身份：Netuid、UID、Hotkey、Coldkey

| 字段 | 含义 | 容易混淆的地方 |
|---|---|---|
| Netuid | 子网编号，例如 `64` | 不同子网可以有相同 UID |
| UID | 节点在子网中的注册槽位编号 | UID 不是收益排名 |
| Hotkey | 节点运行身份的公开地址 | 用于核对节点身份 |
| Coldkey | 拥有该 Hotkey 的账户公开地址 | 不代表全部委托质押都属于该账户 |

本次矿工节点为

```text
Netuid：64
UID：254
Hotkey：5CXtLcdfx14eBZbZvpqXjPPrknw2rgwwGBnHZcZJr34wJdfu
Coldkey：5C8WW14SqWCoc468Pdu8tffzSm2bE9encRxT9uSHbVg4adej
```

### 2.1 为什么不能只看 UID？

子网满员后，新的注册可能替换原有节点。UID 槽位可以继续使用，但对应 Hotkey 会发生变化。

```text
某时刻：SN64 → UID 254 → Hotkey A
节点被替换后：SN64 → UID 254 → Hotkey B
```

跨时间比较节点收益时，应同时核对 Hotkey。关于席位替换机制，可以复习 Day 3 的保护期与淘汰机制。

## 3. 四个关键字段怎样读？

### 3.1 Incentive：矿工激励份额

**Incentive 表示矿工在矿工激励分配中的相对份额。** 验证者根据子网规则评价矿工，链上机制汇总评价权重，计算矿工的激励份额。

本次提供的 UID 254 的 Incentive 为 `0.1186`，换算为约 `11.86%`。这个比例对应矿工奖励部分。

若子网当期分给矿工的 Alpha 为 \(M\)，则该节点的矿工奖励可近似表示为

\[
R_{\text{miner}}=M\times Incentive
\]

实际结算还可能受到协议规则和取整影响。[官方激励计算说明](https://www.bittensor.com/docs/concepts/emissions)

### 3.2 Dividends：验证者分红份额

**Dividends 表示验证者在相应分红分配中的相对份额。** 本次提供的 UID 252 的 Dividends 为 `0.2818`，约为 `28.18%`。

该数值反映验证者在相应分红分配中的份额。验证者奖励的计算与质押、评价行为、Bonds 和共识机制有关。验证者相关奖励可能继续分配给委托质押者，节点的全部 Emission 不能直接视为运营者个人收入。

### 3.3 Validator Permit：验证许可

**Validator Permit 表示节点是否拥有参与相应验证权重设置的许可。**

| 值 | 含义 |
|---|---|
| `true` 或 `1` | 拥有验证许可 |
| `false` 或 `0` | 当前没有验证许可 |

验证许可会按子网规则重新计算，与质押权重和允许的验证者数量等条件有关。拥有许可不保证当前一定获得分红。判断验证者是否在最近结算中获得奖励，还要查看 Dividends 和 Emission。

同一个节点也可能同时具有矿工激励和验证许可，因此角色判断需要结合多个字段。

### 3.4 Emission：最近一次结算的奖励数量

**Metagraph 中的 Emission 记录节点在最近一次 epoch 结算中获得的奖励数量。**

底层原始值以该子网 Alpha 的 rao 为单位，一个 Alpha 等于十亿个最小单位。

\[
1\ Alpha=10^9\ rao
\]

例如，假设原始值为 `17510200000`。

\[
17510200000\div10^9=17.5102\ Alpha
\]

如果工具已经把数值转换为 Alpha，就可以直接使用显示值。

| 数据形式 | 示例 | 处理方法 |
|---|---|---|
| 原始 rao | `17510200000` | 除以 \(10^9\) |
| 已换算的 Alpha | `17.5102` | 直接使用 |
| 网页日估算 | `350.204 Alpha/day` | 核对网页采用的周期与估算口径 |

本次提供的 `17.5102` 在以下计算中按已换算为 Alpha 处理。正式记录时应核对原始输出的单位标识。[官方 Emissions 文档](https://www.bittensor.com/docs/concepts/emissions)

## 4. 实操：用 Taostats 和 btcli 对照 SN64

### 4.1 在 Taostats 查看矿工

1. 打开 [SN64 Chutes 页面](https://taostats.io/subnets/64)。
2. 进入 **Metagraph**，选择 **Miners**。
3. 搜索 UID `254`，核对 Hotkey。
4. 记录需要的字段并截图。

![SN64 Taostats Miners 页面](images/day4/taostats-miners-64.png)

截图中 UID 254 的 Hotkey 显示为 `5CXtLc...4wJdfu`，与本次记录的完整地址首尾相符。截图中的第 1 行表示当时的表格排序位置，节点 UID 为 254。

**表格行号、UID、激励排名是三个不同概念。** 网页按什么字段排序，需要查看表头和排序状态。

### 4.2 在 Taostats 查看验证者

1. 在同一个页面选择 **Validators**。
2. 搜索 UID `252`。
3. 核对 Hotkey，记录验证许可、分红及奖励数据。

![SN64 Taostats Validators 页面](images/day4/taostats-validators-64.png)

截图中 UID 252 的 Hotkey 显示为 `5E2LP6...TKeZ5u`。网页里的 Validators 分类可以帮助定位节点，链上验证许可仍需结合相应快照中的 `validator_permit` 核对。

完整 Hotkey 为

```text
5E2LP6EnZ54m3wS8s1yPvD5c3xo71kQroBw7aUVK32TKeZ5u
```

### 4.3 使用 btcli 查询链上数据

```bash
btcli query metagraph --netuid 64
```

![SN64 btcli Metagraph 原始输出](images/day4/btcli-metagraph-64.png)

截图展示了部分子网参数和 Hotkey 数组。查询前确认 CLI 连接的网络与 Taostats 相同。

需要保存数据时，可以使用

```bash
btcli query metagraph --netuid 64 --json > metagraph-64.json
```

查看版本和命令帮助

```bash
btcli --version
btcli query metagraph --help
```

不同版本的 btcli 可能采用不同的展示格式。并行数组和逐节点记录需要分别处理。[官方版本迁移说明](https://www.bittensor.com/docs/migration)

### 4.4 只查看目标 UID

本次仓库中的 `metagraph-64.json` 使用并行数组，包含

- `hotkeys`
- `coldkeys`
- `incentives`
- `dividends`
- `validator_permit`
- `emission`

在这份数据中，可以按数组位置读取相应节点。

```bash
python3 - <<'PY'
import json

with open("metagraph-64.json") as f:
    graph = json.load(f)

uid = 254
print("Netuid:", graph["netuid"])
print("Block:", graph["block"])
print("UID:", uid)

for field in [
    "hotkeys",
    "coldkeys",
    "incentives",
    "dividends",
    "validator_permit",
    "emission",
]:
    print(f"{field}: {graph[field][uid]}")
PY
```

将 `uid = 254` 改为 `uid = 252`，即可查询本次验证者。这段代码直接读取本次文件的结构。若换用其他版本的 JSON，应先检查字段结构和数值单位。原始 Incentive、Dividends 可能采用整数编码，比较前需确认归一化方式。

### 4.5 为什么要记录区块高度？

本次 JSON 中记录的区块高度为

```text
netuid = 64
block = 9720399
tempo = 360
```

区块高度可以帮助解释数据差异。

![UID 0 的 Hotkey 地址对照](images/day4/hotkey-uid-0.png)

图中将 CLI 的 Hotkey 数组第一项与 Taostats 的 UID 0 对照，地址首尾相符。这张图提供了身份对应示例，尚未展示 UID 254 或 252 的完整 CLI 字段行。

| 差异来源 | 可能出现的现象 |
|---|---|
| 查询区块不同 | Incentive、Dividends 或 Emission 不同 |
| 网页缓存 | Taostats 与刚执行的 CLI 查询暂时不同 |
| 单位不同 | 一边显示 rao，另一边显示 Alpha |
| 节点被替换 | UID 相同，Hotkey 已变化 |
| 数值编码不同 | 原始整数与归一化小数不同 |

**核对同一个节点时，先确认地址，再比较数值。**

## 5. 本次案例：识别一个矿工和一个验证者

### 5.1 本次提供的节点数据

| 字段 | UID 254 | UID 252 |
|---|---:|---:|
| 子网 | SN64 | SN64 |
| Incentive | 0.1186 | 0 |
| Dividends | 0 | 0.2818 |
| Validator Permit | 0 | 1 |
| Emission（按 Alpha 理解） | 17.5102 | 41.594 |
| 本次角色判断 | 矿工 | 验证者 |

### 5.2 UID 254 为什么判断为矿工？

1. Incentive 大于零，说明该节点获得矿工激励。
2. Dividends 为零，说明本次没有验证者分红份额。
3. Validator Permit 为零，说明按本次提供的快照没有验证许可。

因此，按本次提供的数据，可以将 UID 254 识别为获得激励的矿工。

### 5.3 UID 252 为什么判断为验证者？

1. Validator Permit 为 `1`，表示拥有验证许可。
2. Dividends 大于零，说明该节点具有验证者分红份额。
3. Incentive 为零，表示本次没有矿工激励份额。

因此，可以将 UID 252 识别为本次案例中的验证者。

## 6. 从 Emission 估算矿工每日产出

### 6.1 Tempo 是什么？

**Tempo 是子网自动结算所使用的区块周期参数。** 本次 SN64 的 Tempo 为 `360 blocks`。按约 12 秒一个区块估算

\[
360\times12=4320\text{ 秒}=72\text{ 分钟}
\]

每天约有

\[
86400\div12=7200\text{ blocks}
\]

对应的周期数量约为

\[
7200\div360=20
\]

即每天约 20 个 epoch。实际区块时间和结算调度可能有变化。[官方 Epoch 说明](https://www.bittensor.com/docs/concepts/emissions)

### 6.2 用本次数据计算 UID 254 的日均产出

| 参数 | 数值 |
|---|---:|
| 每次结算 Emission | 17.5102 Alpha |
| Tempo | 360 blocks |
| 估算区块时间 | 12 秒 |
| 每日预计结算次数 | 20 |

\[
\boxed{每日预计产出=每次结算奖励\times每日预计结算次数}
\]

代入本次数值

\[
17.5102\times20=350.204
\]

**UID 254 的预计每日产出约为 350.204 Alpha。**

这一估算假设未来的每次结算奖励与最近一次相同，实际产出会随激励份额、子网参数和结算情况变化。Taostats 的矿工奖励说明也采用每次结算奖励乘以约 20 的方法，对应约 360 区块的周期。[Taostats Miner Emission](https://docs2.taostats.io/concepts/consensus-for-miners/)

### 6.3 如果 Tempo 改成 720，会怎样？

假设另一个子网的 Tempo 为 `720`，每次结算奖励仍为 `17.5102 Alpha`。

\[
720\times12=8640\text{ 秒}=144\text{ 分钟}
\]

每天约结算 \(7200\div720=10\) 次，按固定单次奖励计算

\[
17.5102\times10=175.102\ Alpha/天
\]

这里仅用于说明周期换算。实际协议会在周期内累计排放，Tempo 改变后，每次结算金额也可能变化。

### 6.4 日均产出等于真实盈利吗？

需要区分三种数据。

| 指标 | 含义 |
|---|---|
| 单次 Emission | 最近一次结算的奖励数量 |
| 预计每日产出 | 根据单次奖励和周期推算的日均数量 |
| 实际每日盈利 | 实际取得的奖励价值扣除相关运营成本后的结果 |

矿工可能需要承担 GPU、服务器、电力、运维和注册等成本。此外，SN64 Alpha 的市场价格也会变化。即使 Alpha 数量增加，兑换成 TAO 后的价值仍可能下降。

**计算真实盈利需要实际奖励记录、资产价格和运营成本。** 单次 Metagraph 查询主要用于观察最近一次奖励及估算产出。

## 7. 进一步理解：Incentive、Dividends 与 Emission 怎样连接？

```text
子网参与者完成工作
          ↓
验证者评价矿工并提交权重
          ↓
链上尤马共识汇总评价
          ↓
计算矿工 Incentive
          ↓
结合 Bonds 等机制计算验证者 Dividends
          ↓
按子网奖励规则结算
          ↓
Metagraph 记录节点 Emission
```

### 7.1 为什么 Incentive 高，Emission 也可能下降？

Incentive 是相对份额。节点份额不变时，分配给矿工的奖励总量仍可能变化。

假设某节点的 Incentive 始终为 `10%`。

| 情形 | 矿工奖励池 | 节点奖励 |
|---|---:|---:|
| A | 100 Alpha | 10 Alpha |
| B | 80 Alpha | 8 Alpha |
| C | 120 Alpha | 12 Alpha |

同样的激励份额，可以对应不同的奖励数量。因此，比较节点表现时，需要同时查看 Incentive 和 Emission。

### 7.2 为什么验证者的 Emission 可能高于矿工？

本次记录中，矿工 UID 254 为 `17.5102 Alpha`，验证者 UID 252 为 `41.594 Alpha`。

两类节点参与不同的奖励分配过程。矿工主要通过工作评价获得激励，验证者通过评价贡献及相关质押机制取得分红。验证者相关奖励还涉及委托质押者的分配。不能仅凭 Emission 大小判断哪类节点的运营利润更高。

### 7.3 默认奖励比例怎样影响节点奖励？

官方文档介绍的历史默认比例为

| 接收方 | 默认份额 |
|---|---:|
| 子网拥有者 | 18% |
| 矿工 | 41% |
| 验证者及相关质押者 | 41% |

子网可以在协议约束内调整奖励配置。验证者分配还涉及 Root 质押相关份额等规则。分析具体子网时，应查询实际配置。[官方奖励权重说明](https://www.bittensor.com/docs/concepts/emission-weights)

## 8. 本次验收总结

### 验收题 1　找到同一个节点

对照 Taostats 与 CLI，确认 Netuid、UID 和完整 Hotkey。本次已有网页截图及 UID 0 的地址匹配示例。正式截图中仍需补充 UID 254 或 UID 252 对应的 CLI 字段行。

### 验收题 2　判断矿工和验证者

| 节点 | 判断依据 |
|---|---|
| UID 254 | 本次提供的 Incentive 为 0.1186，Dividends 为 0，Permit 为 0，符合矿工激励特征 |
| UID 252 | 本次提供的 Incentive 为 0，Dividends 为 0.2818，Permit 为 1，符合验证者特征 |

如使用仓库 JSON 的另一份记录，应按该文件中的实际许可状态重新描述 UID 254。

### 验收题 3　解释 Emission 并估算日均产出

原始 Emission 单位为子网 Alpha 的 rao，记录最近一次 epoch 的结算量。本次按 `17.5102 Alpha`、`tempo = 360` 和约 12 秒区块时间计算

\[
\boxed{17.5102\times20=350.204\ Alpha/天}
\]

该结果为基于最近一次结算的估算值。

## 9. 今日知识点总结

| 知识点 | 应记住的内容 |
|---|---|
| Metagraph | 子网节点身份与状态的数据集合 |
| Netuid | 确定查询哪个子网 |
| UID | 子网内的注册槽位 |
| Hotkey | 核对节点运行身份 |
| Coldkey | 对应节点拥有者的账户身份 |
| Incentive | 矿工激励份额 |
| Dividends | 验证者分红份额 |
| Validator Permit | 是否拥有验证许可 |
| Emission | 最近一次结算的奖励金额 |
| Tempo | 结算周期的区块参数 |
| 日均产出 | 单次奖励乘以预计每日结算次数 |

今天最重要的三个判断原则

> **第一，核对身份看 Netuid、UID 和 Hotkey。**

> **第二，判断角色结合 Incentive、Dividends 和 Validator Permit。**

> **第三，计算产出先确认 Emission 的单位，再根据 Tempo 换算。**

完成这些步骤后，就可以用同样的方法分析其他子网的 Metagraph。
