# Day 5：理解 Yuma 共识与 Commit-Reveal，观察异常权重如何影响奖励

> 学习目标：理解 Yuma 共识如何根据质押加权的共识上限裁剪异常评分，观察偏离共识对验证者分红的影响；理解 Commit-Reveal 如何限制权重复制，以及它在什么情况下无法有效防止抄袭。

## 1. Yuma 共识是什么？

**Yuma 共识负责将验证者提交的评分权重，转化为矿工激励和验证者分红。**

验证者按照子网规则评价矿工，并向链上提交权重。Yuma 汇总这些评价，根据质押权重确定共识，再对超过共识上限的评分进行裁剪。[Yuma 共识说明](https://learnbittensor.org/concepts/scoring-rewards/yuma-consensus)

```text
验证者评价矿工
      ↓
提交评分权重
      ↓
按质押权重确定共识上限
      ↓
裁剪超过上限的评分
      ↓
计算矿工 Incentive
      ↓
结合 Bonds 等机制计算验证者 Dividends
```

与 Day 4 的内容连接起来：

| 字段或机制 | 作用 |
|---|---|
| Weights | 验证者提交的矿工评分权重 |
| Consensus | 每个矿工对应的共识上限 |
| Clipping | 裁剪超过共识上限的权重 |
| Incentive | 矿工获得的激励份额 |
| Bonds | 验证者与矿工之间随时间更新的奖励关系 |
| Dividends | 验证者获得的分红份额 |

## 2. Yuma 如何削减异常评分？

### 2.1 “多数”按质押权重计算

Yuma 中的多数共识取决于验证者代表的质押权重。

本次模拟器设置了三个验证者：

| 验证者 | 质押占比 | 行为 |
|---|---:|---|
| Validator_A | 20% | 将全部权重分给作弊小号 |
| Validator_B | 45% | 正常评价矿工 |
| Validator_C | 35% | 正常评价矿工 |

B 和 C 合计代表 `80%` 的质押权重。A 只有 `20%`，无法单独决定 Miner_5 的共识评分。

**分析共识时，需要关注各方代表多少质押权重。**

### 2.2 共识上限与 Kappa

每个矿工都有一个共识上限。可以理解为：获得足够质押权重支持的评分，才能成为该矿工的共识阈值。

Kappa（κ）控制所需的质押支持门槛。本次模拟器固定采用：

```python
kappa = 0.5
```

因此，本次实验使用的是 `50%` 门槛。学习资源中介绍的典型门槛约为 `51%`；分析真实子网时应核对实际参数。[Kappa 说明](https://learnbittensor.org/concepts/scoring-rewards/yuma-consensus)

### 2.3 Clipping：将过高评分压到共识上限

裁剪规则可以表示为：

\[
W'_{ij}=\min(W_{ij},C_j)
\]

其中：

| 符号 | 含义 |
|---|---|
| \(W_{ij}\) | 验证者 \(i\) 提交给矿工 \(j\) 的归一化权重 |
| \(C_j\) | 矿工 \(j\) 的共识上限 |
| \(W'_{ij}\) | 裁剪后的有效权重 |

例如，A 给 Miner_5 的权重是 `1.00`，而共识上限是 `0.00`：

\[
\min(1.00,0.00)=0.00
\]

这个异常高分会被全部裁掉。低于共识上限的评分则保持原值。

## 3. 实操：运行异常权重模拟器

### 3.1 执行命令

在项目根目录运行：

```bash
python tools/day05_yuma_sim.py
```

模拟器的默认异常场景已经满足验收要求：

```text
Validator_A → Miner_5：1.00
Validator_B → Miner_5：0.00
Validator_C → Miner_5：0.00
```

A 将所有评分权重集中给自己的作弊小号，其他两个验证者都认为这个矿工不应获得激励。

### 3.2 查看矿工权重裁剪结果

![Yuma 模拟器：异常评分裁剪与验证者分红结果](images/day5/yuma-simulator-results.png)

本次输出中，Miner_5 的结果为：

| 观察项 | 数值 |
|---|---:|
| A 提交的权重 | 1.00 |
| B 提交的权重 | 0.00 |
| C 提交的权重 | 0.00 |
| 未裁剪时的简单加权得分 | 20.0% |
| Yuma 共识上限 | 0.00 |
| 裁剪后的最终矿工激励份额 | 0.0% |

如果直接按质押加权求和：

\[
0.20\times1.00+0.45\times0+0.35\times0=0.20
\]

作弊小号会取得 `20%` 的加权得分。

裁剪后，A 给 Miner_5 的权重降为零，Miner_5 的最终激励也为零。

**在本次少数质押权重刷分场景中，A 无法通过单方面打满分提高小号的奖励。**

### 3.3 为什么其他矿工的最终份额增加？

本次模拟器输出为：

| 矿工 | 未裁剪的加权得分 | 裁剪后的最终激励份额 |
|---|---:|---:|
| Miner_1 | 30.2% | 36.8% |
| Miner_2 | 25.8% | 31.6% |
| Miner_3 | 16.0% | 21.1% |
| Miner_4 | 8.0% | 10.5% |
| Miner_5 | 20.0% | 0.0% |

这里包含两个步骤：

1. 裁剪超过共识上限的权重。
2. 将裁剪后剩余的矿工加权得分重新归一化。

因此，最终激励份额反映的是**裁剪后重新分配的比例**。上表两列分别对应处理前与处理后的不同阶段。

## 4. 实操：观察验证者分红下降

### 4.1 对比正常评分与异常评分

运行以下代码，分别计算两种场景下 A 的分红：

```bash
python - <<'PY'
from tools.day05_yuma_sim import (
    run_yuma_simulation,
    WEIGHT_MATRIX_NORMAL,
    WEIGHT_MATRIX_ANOMALY,
)

for name, matrix in [
    ("正常评分", WEIGHT_MATRIX_NORMAL),
    ("异常评分", WEIGHT_MATRIX_ANOMALY),
]:
    result = run_yuma_simulation(matrix)
    print(f"{name}：A 的分红占比 = {result['dividends'][0]:.1%}")
PY
```

![正常与异常评分下，A 的分红占比对比](images/day5/validator-dividends-comparison.png)

本次运行结果：

```text
正常评分：A 的分红占比 = 20.0%
异常评分：A 的分红占比 = 0.0%
```

| 场景 | A 的验证者分红占比 |
|---|---:|
| 正常评价矿工 | 20.0% |
| 全部权重给作弊小号 | 0.0% |

这展示了模拟器中的经济约束：异常评分被裁剪后，A 自己的分红也随之下降。

### 4.2 模拟器中的 vTrust 与分红

模拟器用裁剪后保留的权重比例表示 vTrust：

$$
\mathrm{vTrust}_i = \frac{\sum_j W'_{ij}}{\sum_j W_{ij}}
$$

A 的全部权重都被裁掉，因此：

$$
\mathrm{vTrust}_A = 0
$$

随后，模拟器用下面的简化关系计算分红：

$$
D_i = \frac{S_i \times \mathrm{vTrust}_i}{\sum_k S_k \times \mathrm{vTrust}_k}
$$

其中 $S_i$ 是验证者的质押占比。

本次异常场景中：

| 验证者 | 质押占比 | vTrust | 分红占比 |
|---|---:|---:|---:|
| A | 20% | 0.0% | 0.0% |
| B | 45% | 95.0% | 约 56.2% |
| C | 35% | 95.0% | 约 43.7% |

终端显示采用有限小数位，比例合计可能出现尾差。

**本实验中的经济惩罚表现为分红减少，没有模拟扣除验证者质押本金。**

### 4.3 模拟器省略了哪项真实机制？

**本次模拟器省略了 Bonds 的历史累积和 EMA（指数移动平均）更新。**

真实机制通过 Bonds 记录验证者与矿工之间的奖励关系，并随时间更新，再结合矿工激励计算分红。模拟器直接用“质押占比 × vTrust”归一化计算分红。[Bonds 与分红说明](https://learnbittensor.org/concepts/scoring-rewards/yuma-consensus)

因此：

> 模拟器适合展示“异常权重被裁剪，验证者收益受到影响”的方向。真实链上的分红变化还取决于历史 Bonds 等机制，不能据此断言异常评分会让真实分红在一轮内立即归零。

## 5. Commit-Reveal 为什么能限制抄权重？

### 5.1 为什么验证者会想“抄作业”？

矿工评价可能需要计算资源、测试任务与持续运维。

当权重已经公开时，其他验证者可以复制这些评价，甚至根据已公开的评分估计共识，从而减少独立评价成本。

Yuma 奖励与共识一致的评价，因此权重复制会削弱独立评测的动力。[官方 Validating 文档](https://www.bittensor.com/docs/guides/validating#commit-reveal)

### 5.2 加密提交，延迟揭示

当前官方文档介绍的流程是：

```text
验证者独立评价矿工
          ↓
提交时间锁加密后的权重
          ↓
隐藏周期内，权重明文不可见
          ↓
指定的 Drand 随机数轮次到达
          ↓
链上自动解密并应用权重
```

提交时，其他验证者无法直接读取本轮评分。等到权重公开，它们已经落后至少一个隐藏周期。

如果矿工表现发生变化，复制旧评分就可能偏离当前共识，影响复制者的 vTrust 与分红。[Commit-Reveal 工作原理](https://www.bittensor.com/docs/guides/validating#commit-reveal)

当前时间锁流程由链上自动揭示。文档中的手动 `reveal` 命令用于旧版盐值提交流程。

### 5.3 什么情况下防不住？

**如果矿工表现和排名在隐藏周期内基本不变，旧权重仍然准确，复制仍然可能获利。**

| 隐藏周期内的情况 | 对复制旧权重的影响 |
|---|---|
| 矿工表现变化明显 | 旧权重更容易偏离当前共识 |
| 矿工表现长期稳定 | 旧权重仍可能有效 |

Commit-Reveal 通过延迟公开，让复制者更难及时获得有效评分。它的效果依赖矿工表现随时间发生变化。[官方限制说明](https://www.bittensor.com/docs/guides/validating#commit-reveal)

## 6. 实操：查询 SN64 的 Commit-Reveal 状态

### 6.1 执行命令

```bash
btcli query commit-reveal-enabled --netuid 64 --network finney
```

| 参数 | 含义 |
|---|---|
| `commit-reveal-enabled` | 查询是否启用 Commit-Reveal |
| `--netuid 64` | 查询 64 号子网 |
| `--network finney` | 连接 Bittensor 主网 |

该查询读取子网的 Commit-Reveal 开关。[官方查询文档](https://www.bittensor.com/docs/query/commit-reveal-enabled)

### 6.2 本次查询结果

![SN64 主网 Commit-Reveal 查询结果](images/day5/btcli-commit-reveal-64.png)

返回值：

```text
False
```

**根据本次截图，主网 Finney 的 SN64 在查询时未开启 Commit-Reveal。**

这是本次查询的状态记录。截图未包含区块高度，后续对照时需要留意查询时点与配置变化。

## 7. 本次验收总结

### 验收题 1　观察异常权重与分红下降

已运行 `python tools/day05_yuma_sim.py`。

A 占 `20%` 质押，将全部权重给 Miner_5；B、C 合计占 `80%` 质押，均给 Miner_5 零分。Miner_5 的共识上限为零，A 的异常评分被全部裁剪，Miner_5 的最终激励为零。

正常与异常场景对比显示，A 的模拟分红占比由 `20.0%` 降至 `0.0%`。

**省略机制：**模拟器未实现真实 Bonds 的历史累积与 EMA 更新，而是采用质押占比乘以 vTrust 的简化分红模型。

### 验收题 2　查询 SN64 开关

已执行：

```bash
btcli query commit-reveal-enabled --netuid 64 --network finney
```

返回 `False`，说明 SN64 在本次主网查询时未开启 Commit-Reveal。

### 验收题 3　解释防抄原理与局限

Commit-Reveal 隐藏本轮提交的权重，延迟后再公开，使复制者只能使用过时评分。

如果矿工表现和排名在隐藏周期内保持稳定，旧评分仍然准确，复制仍可能获利。

## 8. 今日知识点总结

| 知识点 | 应记住的内容 |
|---|---|
| Yuma 共识 | 汇总验证者权重，计算矿工激励与验证者分红 |
| 质押加权共识 | 共识支持按质押权重衡量 |
| Kappa | 控制共识所需的质押支持门槛 |
| Clipping | 将超过共识上限的权重裁到上限 |
| vTrust | 本模拟器用裁剪后保留的权重比例衡量 |
| Bonds | 记录随时间更新的验证者与矿工奖励关系 |
| 模型局限 | 简化分红公式省略了 Bonds 与 EMA |
| Commit-Reveal | 加密提交权重，延迟后自动揭示 |
| 防复制条件 | 隐藏周期内矿工表现需要发生足够变化 |
| SN64 本次结果 | 主网查询返回 `False`，查询时未开启 |

今天最重要的三个判断原则：

> **第一，判断异常评分能否影响共识，要看它背后的质押权重。**

> **第二，分析真实分红，要考虑 Bonds 等历史机制。**

> **第三，Commit-Reveal 的防复制效果，取决于旧权重是否已经过时。**
