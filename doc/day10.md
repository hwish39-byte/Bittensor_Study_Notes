# Day 10：诊断矿工节点，修复提取缺陷并完成三轮评分验收

> 学习目标：针对 Day 9 暴露出的“依据不在原文中”和 HTTP 500 问题，检查矿工端口监听、链上端点、文件描述符上限及无许可请求拦截，修复字段提取与原文依据生成逻辑，再通过连续三轮评分验证修复效果。

## 1. 今天要解决什么问题？

Day 9 已经打通“验证者发题 → 矿工处理 → 验证者评分”的流程，但自己的矿工三轮均为 0 分。

原因分为两类：

| 问题 | Day 9 表现 | 本次修复方向 |
|---|---|---|
| 依据由程序拼接，并非原文 | 第 1、3 轮被判“依据不在原文中” | 从原文截取包含提取值的句子 |
| 正则无匹配时仍读取分组 | 第 2 轮返回 HTTP 500 | 字段不存在时返回空字符串 |

本次按照以下流程排查和验证：

```text
确认链与节点身份
          ↓
检查端口、端点、文件句柄限制
          ↓
验证无许可请求返回 403
          ↓
修复字段提取与原文依据生成
          ↓
重启矿工，运行三轮评分
          ↓
对比两个陪练，完成验收
```

本次在本地教学链的子网 2 完成，使用本地规则提取，未启用 Chutes，未向主网提交交易，也未提交链上评分权重。

## 2. 实操前置：确认链、IP 与节点身份

### 2.1 准备终端环境

沿用 Day 9 的三个终端分工：

| 终端 | 用途 |
|---|---|
| 终端 1 | 运行自己的矿工 |
| 终端 2 | 运行两个陪练 |
| 终端 3 | 查询元图、诊断和评分 |

每个终端分别加载环境：

```bash
cd /Users/quanpiao/project/Github/my_project/Bittensor_Study_Notes
source .venv/bin/activate

export BT_NETWORK=local
export CAMP_NETUID=2
export BT_WALLET_PATH="$PWD/.localnet/wallets"

export NO_PROXY="*"
export no_proxy="*"

mkdir -p .localnet
set -o pipefail
```

### 2.2 确认链可达和局域网地址

执行：

```bash
btcli query block-time --network local
ipconfig getifaddr en0
```

本次返回：

```text
区块时间：12.0
局域网 IP：192.168.1.57
```

三个终端分别设置：

```bash
export CAMP_EXTERNAL_IP="192.168.1.57"
```

该地址为本次实验实际使用的局域网地址，更换网络后应重新确认。

### 2.3 查询节点身份、许可和端点

执行：

```bash
python - <<'PY'
from arena.common.chain import fetch_metagraph, load_wallet, hotkey_ss58

mg = fetch_metagraph("local", 2)
print("当前区块：", mg.block)

for wallet_name, hotkey_name in [
    ("validator", "default"),
    ("miner", "default"),
    ("miner", "bot_fast"),
    ("miner", "bot_slow"),
]:
    hk = hotkey_ss58(load_wallet(wallet_name, hotkey_name))
    neuron = next((n for n in mg.neurons if n.hotkey == hk), None)
    if neuron is None:
        print(f"{wallet_name}/{hotkey_name}: 未注册")
    else:
        print(
            f"{wallet_name}/{hotkey_name}: UID={neuron.uid}, "
            f"permit={neuron.validator_permit}, axon={neuron.axon}"
        )
PY
```

![链连接、局域网IP与节点身份查询](images/day10/metagraph-identity-endpoints.png)

区块 `417` 的查询结果：

| 身份 | UID | Validator Permit | 端点 |
|---|---:|---|---|
| `validator/default` | 1 | True | 未发布，主动发起请求 |
| `miner/default` | 2 | False | `192.168.1.57:8091` |
| `miner/bot_fast` | 3 | False | `192.168.1.57:8092` |
| `miner/bot_slow` | 4 | False | `192.168.1.57:8093` |

**发题的验证者需要验证许可；自己的矿工没有验证许可，不影响其接收合法验证者的任务。**

## 3. 实操：检查节点健康与无许可请求拦截

### 3.1 设置文件描述符上限

在矿工启动终端和诊断终端分别设置：

```bash
ulimit -Hn
ulimit -Sn 65535
ulimit -Sn
```

如果目标值超过系统硬上限，需要先处理系统限制，或选择硬上限以内的值。诊断脚本的通过标准为软上限至少 `4096`。

文件描述符用于管理网络连接、打开的文件等资源。限制过低时，即使矿工进程仍在，也可能无法继续接受新连接。

**限制由子进程继承。只提高诊断终端的限制，不会修改已经运行的矿工进程。**

### 3.2 启动自己的矿工

终端 1 执行：

```bash
python -u arena/day09_10_miner/camp_miner.py \
  --wallet miner \
  --hotkey default \
  --network local \
  --netuid 2 \
  --port 8091 \
  --external-ip "$CAMP_EXTERNAL_IP" \
  --serve \
  2>&1 | tee .localnet/day10_miner_before.log
```

![矿工启动与链上端点核对](images/day10/miner-start-and-serve.png)

启动日志显示：

```text
链上已登记 192.168.1.57:8091（UID 2），无需重复发布。
监听 0.0.0.0:8091
对外 192.168.1.57:8091
提取引擎：本地规则
```

`--serve` 会核对链上端点；端点已经一致时，无须重复发布。

### 3.3 运行完整诊断

保持矿工运行，终端 3 执行：

```bash
python arena/day09_10_miner/diagnose_node.py \
  --wallet miner \
  --hotkey default \
  --network local \
  --netuid 2 \
  --port 8091 \
  --test-403 \
  2>&1 | tee .localnet/day10_diagnose.log
```

默认配置一致时，也可以执行题目要求的短命令：

```bash
python arena/day09_10_miner/diagnose_node.py --test-403
```

![诊断报告：端口、端点、文件句柄限制及403拦截](images/day10/diagnose-node-test-403.png)

区块 `432` 的诊断结果：

| 检查项 | 实际结果 | 结论 |
|---|---|---|
| 本机端口监听 | `127.0.0.1:8091`，OPEN | 正常 |
| 链上登记端点 | 链上与本机均为 `192.168.1.57:8091` | 一致 |
| 文件描述符上限 | `Soft=65535` | 够用 |
| 无验证许可请求 | `HTTP 403 Forbidden` | 成功拦截 |

其中，端口检查通过回环地址确认本机服务；链上发布的是局域网地址，两者用途不同。

诊断脚本检查的是诊断进程自身的文件描述符限制。因此，矿工也应从已设置限制的终端启动。

### 3.4 确认 403 的来源与含义

本次探测使用 `miner/default` 的 hotkey，向自己的矿工发送合法签名请求。

元图查询已确认：

```text
miner/default：permit=False
```

返回：

```text
HTTP 403 Forbidden
{"error": "caller has no validator permit on this subnet"}
```

矿工侧同时输出：

![矿工侧拒绝无验证许可调用者](images/day10/miner-reject-unpermitted.png)

```text
403 拒绝：5Hoq5puFtV… 没有验证许可
```

这说明请求通过了前置签名校验，随后被验证许可检查拒绝。

| 状态 | 含义 |
|---|---|
| 401 | 身份认证失败，例如签名、接收者或时效校验失败 |
| 403 | 身份认证通过，但调用者没有所需权限 |
| 500 | 请求进入任务处理后发生内部错误 |

诊断报告中的 `permit=False` 标签由脚本固定打印，实际权限应结合元图查询确认，不能只依赖该标签。

## 4. 修复两个 Bug

### 4.1 Bug 一：缺失字段触发 HTTP 500

原 `extract_field()` 的关键代码为：

```python
m = None
for p in PATTERNS.get(field, []):
    m = re.search(p, text)
    if m:
        break
return m.group(1).strip()
```

当原文没有领投机构时，所有正则匹配均失败，`m` 为 `None`。原第 60 行仍调用：

```python
m.group(1)
```

从而触发：

```text
AttributeError: 'NoneType' object has no attribute 'group'
```

HTTP 处理逻辑捕获异常后返回 500。

修复后的第 54～59 行：

```python
def extract_field(field: str, text: str) -> str:
    for pattern in PATTERNS.get(field, []):
        match = re.search(pattern, text)
        if match:
            return match.group(1).strip()
    return ""
```

修改后，只有匹配成功才读取分组；无匹配时返回空字符串，符合协议中的缺失字段约定。

现有 `extract_local()` 会在提取值为空时，将对应依据也设为空字符串。

### 4.2 Bug 二：拼接依据导致直接得 0 分

原 `make_evidence()` 为：

```python
def make_evidence(field: str, value: str, text: str) -> str:
    return f"{field}：{value}"
```

例如返回：

```text
项目名称：Beacon
```

即使 `Beacon` 提取正确，这段拼接文字也不一定存在于原文，因此评分器判定：

```text
依据不在原文中
```

修复后的第 62～71 行：

```python
def make_evidence(field: str, value: str, text: str) -> str:
    if not value:
        return ""

    for match in re.finditer(r"[^。！？\n]+[。！？]?", text):
        sentence = match.group(0)
        if value in sentence:
            return sentence

    return ""
```

修改后，从原文截取包含提取值的句子，保留原文字词和标点；没有值或找不到对应句子时返回空字符串。

![修复后的两个函数与行号](images/day10/miner-fixed-functions.png)

### 4.3 查看代码差异

执行：

```bash
git diff -- arena/day09_10_miner/camp_miner.py
```

![两个Bug的代码修改差异](images/day10/miner-fix-diff.png)

两项修改对应关系如下：

| 修改位置 | 原行为 | 修复后行为 |
|---|---|---|
| 原第 60 行；修复后第 54～59 行 | 对空匹配读取分组 | 无匹配返回 `""` |
| 原第 64 行；修复后第 62～71 行 | 拼接字段名与值作为依据 | 返回包含值的原文句子 |

这些规则已覆盖本次教学题库的文本格式；真实子网仍需根据任务格式验证提取与句子切分逻辑。

## 5. 实操：加载修复并连续评分三轮

### 5.1 重启矿工

当前服务不会因源码保存而自动更新。修改后需要停止旧进程，再加载修复后的代码。

在矿工终端按 `Ctrl+C`，重新启动：

```bash
python -u arena/day09_10_miner/camp_miner.py \
  --wallet miner \
  --hotkey default \
  --network local \
  --netuid 2 \
  --port 8091 \
  --external-ip "$CAMP_EXTERNAL_IP" \
  --serve \
  2>&1 | tee .localnet/day10_miner_fixed.log
```

本次使用本地规则，不添加 `--use-chutes`。

两个陪练继续使用 8092、8093 端口。如需启动，执行：

```bash
python -u arena/day09_10_miner/practice_bots.py \
  --network local \
  --netuid 2 \
  --external-ip "$CAMP_EXTERNAL_IP"
```

### 5.2 运行只评分验证者

终端 3 执行：

```bash
python -u arena/day11_validator/camp_validator.py \
  --score-only \
  --wallet validator \
  --hotkey default \
  --network local \
  --netuid 2 \
  --rounds 3 \
  --seed 12 \
  2>&1 | tee .localnet/day10_validator_fixed.log
```

本次使用与 Day 9 相同的种子 `12`，便于在同一批题目上对比修复前后的表现。

未添加 `--keep-ema`，本次 EMA 从零开始计算。

### 5.3 三轮实际得分

![修复后连续三轮评分结果](images/day10/validator-three-round-scores.png)

评分开始时，验证者具备验证许可，并发现三个矿工端点。

实际**本轮分数**如下：

| 轮次 | 任务 ID | 自己的矿工 UID 2 | 快速陪练 UID 3 | 慢速陪练 UID 4 |
|---|---|---:|---:|---:|
| 1 | `task_7252` | **0.9953** | 0.0000 | 0.6230 |
| 2 | `task_4729` | **0.9996** | 0.0000 | 0.7995 |
| 3 | `task_3658` | **0.9997** | 0.0000 | 0.6245 |

自己的矿工三轮均显示：

```text
通过（字段正确 4/4）
```

第二轮原文明确写着：

```text
但未披露投资方名单。
```

该轮正常返回，并获得字段正确 `4/4`，说明缺失字段没有再触发原先的 HTTP 500。

三轮均通过依据检查，也说明原先拼接依据导致的扣分问题已在本次任务中解决。

### 5.4 与 Day 9 对比

| 轮次 | Day 9 自己的矿工 | Day 10 自己的矿工 | 验证结果 |
|---|---:|---:|---|
| 1 | 0.0000 | 0.9953 | 原文依据检查通过 |
| 2 | 0.0000 | 0.9996 | 缺失字段正常处理 |
| 3 | 0.0000 | 0.9997 | 原文依据检查通过 |

两个陪练的表现符合其教学设计：

- `bot_fast` 返回快，但依据是编造的文字，三轮均为 0 分。
- `bot_slow` 固定等待约 2 秒，且不提取领投机构，第 1、3 轮只有 `3/4` 字段正确。
- 第二轮没有披露领投机构，慢速陪练填空符合答案，因此该轮达到 `4/4`，但仍因耗时损失速度分。

### 5.5 区分本轮分数、EMA 与归一化权重

最终 EMA：

| 节点 | 最终 EMA |
|---|---:|
| 自己的矿工 UID 2 | 0.6561 |
| 快速陪练 UID 3 | 0.0000 |
| 慢速陪练 UID 4 | 0.4468 |

归一化比例：

```text
UID 2 = 0.595
UID 3 = 0.000
UID 4 = 0.405
```

归一化比例表示本次矿工间的相对权重，不是本轮正确率。

程序最后显示：

```text
--score-only：本次不提交权重
```

因此，上述比例仅在本地计算，没有提交到链上。

## 6. 验收题目回答

### 验收题 1：节点诊断和 403 拦截是否通过？

已通过。

| 验收项 | 实测结果 |
|---|---|
| 本机端口监听 | `127.0.0.1:8091` 为 OPEN |
| 链上登记端点一致性 | 链上与本机均为 `192.168.1.57:8091` |
| `ulimit -n` | `Soft=65535` |
| 无许可 hotkey 请求拦截 | 返回 `HTTP 403 Forbidden` |

元图查询确认调用者 `miner/default` 的验证许可为 False，矿工日志也记录了对应拒绝信息。

### 验收题 2：修复了什么，三轮是否高于两个陪练？

已完成两项修复：

1. `extract_field()` 在正则匹配失败时返回空字符串，避免空匹配引发 HTTP 500。
2. `make_evidence()` 从原文截取包含提取值的句子，避免拼接依据被判不在原文中。

修复后，自己的矿工连续三轮得分为：

```text
0.9953
0.9996
0.9997
```

三轮均字段正确 `4/4`，且每轮得分均高于两个陪练。

### 验收题 3：真实子网里，矿工在线却一直收不到请求，按什么顺序检查？

**第一步：检查本机服务与资源。**

确认矿工进程正常，服务监听了正确端口，绑定地址允许外部访问。查看运行日志，检查矿工进程继承的文件描述符上限，排除连接资源不足等问题。

**第二步：检查链上发现信息和网络可达性。**

确认 hotkey 注册在正确网络和子网，链上登记的 IP、端口与实际服务一致。从验证者所在机器检查连通性，排查防火墙、安全组、NAT、端口映射和代理，并确认验证者已刷新元图。

**第三步：检查验证者选取、请求协议与鉴权。**

确认验证者会选取自己的矿工发题，请求路径及协议正确；核对签名接收者、时间、原始请求体，以及调用者是否具备目标子网的验证许可。结合双方日志，区分“未发出或未送达”“401 身份认证失败”“403 无权限”和“500 处理失败”。

## 7. 今日知识点总结

| 知识点 | 应记住的内容 |
|---|---|
| 服务监听 | 进程存在不等于正确端口正在提供服务 |
| 链上端点 | 登记地址必须与实际可达的服务地址一致 |
| 文件描述符 | 高并发连接依赖足够的句柄额度 |
| 限制继承 | 诊断进程的限制不能代表已运行矿工的限制 |
| 401 与 403 | 身份认证失败和权限不足属于不同阶段 |
| 许可缓存 | 本项目许可缓存刷新周期为 60 秒 |
| 缺失字段 | 值和依据按协议填空字符串 |
| 原文依据 | 必须来自原文，且包含提取值 |
| 评分顺序 | 先通过格式、时限和依据检查，再计算准确率与速度 |
| 重启加载 | 修改源码后需要重启当前服务 |
| 连续验证 | 三轮应覆盖正常字段和缺失字段场景 |
| 分数与权重 | 本轮得分、EMA、归一化比例不能混为一谈 |
| 只评分模式 | 保存本地评分，但不提交链上权重 |
