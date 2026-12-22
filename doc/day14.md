# Day 14：结营交卷——从本地链注册到矿工容器部署的完整实战记录

> 学习目标：汇总 Day 8–13 的实操成果，通过注册与端点、修复前后评分、验证者提交与链上读回、部署与持续监控四组证据，完成结营验收，并沉淀本次排错经验。

## 1. 我的实战成果

本次围绕本地教学链完成了以下流程：

```text
创建子网、注册节点并质押
            ↓
发布矿工端点，打通验证者请求
            ↓
定位零分与 HTTP 500，修复后连续三轮高分
            ↓
验证者提交权重，读回生效结果与矿工 incentive
            ↓
PM2 守护与崩溃恢复
            ↓
Docker 部署矿工与监控，完成迁移后评分
```

实验网络为本地教学链 `local`，子网为 `2`。验证者为 `validator/default`、UID 1，自己的矿工为 `miner/default`、UID 2，两个陪练矿工分别为 UID 3、4。

**记录说明：** Day 9 因原教学链容器丢失，重新初始化并完成注册和质押。以下是各阶段保存的历史结果，不能将它们理解为同一条未重建链上的连续快照。本次完成本地部署与运维验证，未进行公网生产环境或 GPU 部署验收。

## 2. 验收 A1：本地教学链注册与元图端点

Day 8 保存了验证者与三个矿工的注册查询。Day 9 重建教学链并重新注册后，又通过元图核对身份、许可和服务端点。

| 身份 | UID | Day 9 链上端点 |
|---|---:|---|
| `validator/default` | 1 | 主动发起请求，本次未发布服务端点 |
| `miner/default` | 2 | `192.168.1.57:8091` |
| `miner/bot_fast` | 3 | `192.168.1.57:8092` |
| `miner/bot_slow` | 4 | `192.168.1.57:8093` |

**01｜Day 8：验证者注册查询**

![01 Day 8：验证者注册查询](images/day8/validator-registrations.png)

**02｜Day 8：矿工注册查询**

![02 Day 8：矿工注册查询](images/day8/miner-registrations.png)

**03｜Day 9：元图身份与端点对应关系**

![03 Day 9：元图身份与端点对应关系](images/day9/metagraph-identity-endpoints.png)

## 3. 验收 A2：矿工修复前后的得分对比

Day 9 的矿工三轮均为零分，主要存在两个问题：

1. `make_evidence()` 将字段名和值拼成依据，返回内容不在原文中。
2. `extract_field()` 在正则无匹配时仍调用 `group()`，缺失字段触发 HTTP 500。

Day 10 修复后，缺失字段按协议返回空字符串，依据改为截取包含提取值的原文句子。重启矿工后，使用相同种子 `12` 和相同三个任务重新评分。

| 轮次 | 任务 ID | Day 9 修复前 | Day 10 修复后 | 修复后检查 |
|---|---|---:|---:|---|
| 1 | `task_7252` | 0.0000 | **0.9953** | 字段正确 4/4 |
| 2 | `task_4729` | 0.0000 | **0.9996** | 字段正确 4/4 |
| 3 | `task_3658` | 0.0000 | **0.9997** | 字段正确 4/4 |

修复后三轮得分均高于两个陪练；其中第二轮覆盖了“未披露投资方”的缺失字段场景，没有再次出现原先的 HTTP 500。

<a id="score-before-fix"></a>

**04｜Day 9：修复前三轮评分**

![04 Day 9：修复前三轮评分](images/day9/validator-three-round-scores.png)

**05｜Day 10：修复后三轮评分**

![05 Day 10：修复后三轮评分](images/day10/validator-three-round-scores.png)

这里比较的是**本轮任务得分**。Day 10 使用 `--score-only`，本地计算出的 EMA 与归一化比例尚未提交上链。

## 4. 验收 A3：验证者提交、生效权重与矿工 incentive

Day 11 去掉 `--score-only`，完成三轮评分并提交权重。当天保存了两次独立提交，以下采用文档中第二次运行的数据。

提交日志显示 Commit-Reveal 开启、链上已接受，并返回区块哈希：

```text
0xeffc69892435fc3e9515feda52ed7a088916c26430d261326f7d9ae77348004c
```

后续在区块 `702` 查询验证者 UID 1 的链上生效权重：

| 矿工 UID | 提交时显示比例 | 链上读回比例 |
|---|---:|---:|
| 2 | 0.595 | 0.5948318114981757 |
| 3 | 0.000 | 返回结果中省略零权重项 |
| 4 | 0.405 | 0.4051681885018244 |

链上读回结果按三位小数显示，与提交日志一致。

随后监控自己的矿工 UID 2：

| 区块 | 排名 | incentive | 上个 epoch 排放 |
|---:|---|---:|---|
| 705 | 1/5 | 0.5948 | 2.438824041β |
| 706 | 1/5 | 0.5948 | 2.438824041β |
| 707 | 1/5 | 0.5948 | 2.438824041β |

**06｜Day 11：三轮评分与第二次提交成功**

![06 Day 11：三轮评分与第二次提交成功](images/day11/validator-three-round-scores-and-submission.png)

**07｜Day 11：读回链上生效权重**

![07 Day 11：读回链上生效权重](images/day11/revealed-on-chain-weights.png)

**08｜Day 11：连续三次矿工状态监控**

![08 Day 11：连续三次矿工状态监控](images/day11/miner-three-snapshot-monitor.png)

这组实验需要区分三个阶段：提交被链接受、权重解密生效、epoch 排放结算。三次查询读到相同的上个 epoch 排放，也不能将其相加当作三次新增奖励。

## 5. 验收 A4：Docker 运行矿工，监控持续输出

Day 12 先完成 PM2 守护与异常退出恢复。Day 13 停止 PM2 管理的宿主机矿工和监控，迁移为两个 Docker 服务：

| 容器 | 用途 | 保存的状态 |
|---|---|---|
| `bittensor-camp-miner` | 运行自己的矿工 | `Up`，映射宿主机 8091 端口 |
| `bittensor-camp-monitor` | 持续读取矿工链上状态 | `Up`，日志持续输出 |

容器通过 `ws://host.docker.internal:9944` 访问宿主机教学链。验证者通过链上登记的 `192.168.1.57:8091` 请求矿工。

容器部署后的三轮评分为：

| 任务 ID | 本轮得分 | 字段检查 |
|---|---:|---|
| `task_7252` | 0.9889 | 正确 4/4 |
| `task_4729` | 0.9986 | 正确 4/4 |
| `task_3658` | 0.9993 | 正确 4/4 |

**09｜Day 13：Compose 服务运行状态**

![09 Day 13：Compose 服务运行状态](images/day13/compose-services-running.png)

**10｜Day 13：容器启动与持续监控日志**

日志显示矿工监听 `0.0.0.0:8091`，监控连续读取区块 `1214–1219`。启动日志中的 `172.18.0.3:8091` 是容器内部地址；本次未使用 `--serve`，没有覆盖监控读回的链上端点 `192.168.1.57:8091`。

![10 Day 13：容器启动与持续监控日志](images/day13/container-startup-monitor-logs.png)

**11｜Day 13：容器矿工三轮评分**

![11 Day 13：容器矿工三轮评分](images/day13/validator-three-round-scores.png)

**12｜Day 13：容器矿工任务日志**

![12 Day 13：容器矿工任务日志](images/day13/container-miner-task-logs.png)

截图 09 中矿工与监控分别为 `Up 38 seconds`、`Up 39 seconds`，截图 10 展示连续六次监控，截图 11–12 对应三次成功任务。这些证据覆盖部署、持续监控与业务验证；如验收另有连续运行时长要求，仍需补充对应时长记录。

Day 12、13 监控中的 `incentive=0.0000` 与 Day 11 的非零结果属于不同区块状态。Day 13 使用 `--score-only`，未提交新权重，不能将此次任务得分视为链上 incentive。

## 6. 额外材料：排错、进程自愈与只读挂载

### 6.1 我遇到的报错与处理方法

以下问题均来自 Day 8–13 的实际记录。排查时，我先确认失败发生在哪个环节，再查询已完成的状态，从失败步骤继续。

**报错 01｜Day 8–9：连接本地链**

报错或现象：`Connect call failed ('127.0.0.1', 9944)`，检查时提示 `No such container: local_chain`。

处理方法：当前 Docker 环境中没有原教学链容器。先检查 Docker Context、容器和 9944 端口；Day 9 重新启动并初始化教学链，再完成注册和质押。钱包文件保留，并不能恢复旧链状态。

![报错 01：本地 RPC 连接失败](images/day8/error-local-rpc-unreachable.png)

![报错 01：原本地链容器不存在](images/day8/error-local-container-missing.png)

**报错 02｜Day 8–9：注册节点**

报错或现象：`MEV shield is not active on this network`、`MevShield.NextKey is unset`。

处理方法：当时链上没有可用的 Shield 公钥。使用 `btcli query mev-shield-next-key --network local` 检查，后续返回公钥后从失败的注册步骤继续；本环境要求 Shield，关闭保护不适用。

![报错 02：MEV Shield 公钥缺失错误](images/day8/error-shield-key-unset.png)

**报错 03｜Day 8：验证者质押**

报错或现象：`HotKeyAccountNotExists`。

处理方法：前面的验证者注册失败，链上尚无对应注册账户。先查询 registrations，补注册并确认目标子网中的 UID，再提交质押。

![报错 03：验证者未注册时质押失败](images/day8/error-hotkey-not-registered.png)

**报错 04｜Day 8：注册交易**

报错或现象：`ShieldInnerExpired`。

处理方法：外层加密交易已被接收，但内层注册交易未在有效期内入块。先查 UID，避免重复注册；进一步检查发现四个权威只启动了三个，随后在原容器内使用独立目录补启动 Four，最终补齐矿工注册。现有记录不足以认定所有过期都由缺少 Four 导致。

![报错 04：加密内层注册交易过期](images/day8/error-shield-inner-expired.png)

**报错 05｜Day 8：Talisman 签名桥**

报错或现象：`127.0.0.1:39295 is already in use by another process`。

处理方法：本机签名桥端口被占用。用 `lsof -nP -iTCP:39296 -sTCP:LISTEN` 确认备用端口空闲，再在预演和正式注册命令中统一指定 `--extension-bridge http://127.0.0.1:39296`。

![报错 05：Talisman 签名桥端口被占用](images/day8/error-extension-bridge-port.png)

**报错 06｜Day 9–10：矿工处理任务**

报错或现象：`AttributeError: 'NoneType' object has no attribute 'group'`，验证者收到 HTTP 500。

处理方法：无匹配时返回空字符串，避免读取空匹配的分组；重启后复测 `task_4729`，正常通过（见截图 05）。

![报错 06：矿工请求来源与空匹配异常堆栈](images/day9/miner-requests-and-traceback.png)

**报错 07｜Day 9–10：验证者评分**

报错或现象：`依据不在原文中`，得分为 0。

处理方法：将 `make_evidence()` 的拼接依据改为截取原文句子，修复逻辑见第 3 节及下方代码差异图。

对应截图复用第 3 节的[截图 04：修复前三轮评分](#score-before-fix)，其中第 1、3 轮明确显示“依据不在原文中”；修复结果见截图 05。

**报错 08｜Day 13：Docker 构建**

报错或现象：`ERROR [camp-miner internal] load metadata for docker.io/library/python:3.12-slim`。

处理方法：失败发生在获取基础镜像元数据阶段。检查 Docker Engine 和代理配置，单独执行 `docker pull python:3.12-slim` 成功后，重新运行 Compose 构建与启动，容器正常运行。未修改 Dockerfile，现有日志不足以确定最初失败的唯一原因。

![报错 08：Docker 获取 Python 基础镜像信息失败](images/day13/python-image-metadata-error.png)

### 6.2 进程自愈与只读挂载截图

**补充 01｜Day 10：节点诊断与 403 拦截**

展示端口、端点、文件描述符与无许可请求检查。

![补充 01 Day 10：节点诊断与 403 拦截](images/day10/diagnose-node-test-403.png)

**补充 02｜Day 10：两个 Bug 的代码差异**

将修复原因与评分提升对应起来。

![补充 02 Day 10：两个 Bug 的代码差异](images/day10/miner-fix-diff.png)

**补充 03｜Day 12：PM2 持续监控日志**

展示多次轮询、区块推进与保护期变化。

![补充 03 Day 12：PM2 持续监控日志](images/day12/continuous-monitor-logs.png)

**补充 04｜Day 12：强杀前的矿工状态**

三个应用均为 `online`；矿工 PID 为 91868，重启次数为 0。

![补充 04 Day 12：强杀前的矿工状态](images/day12/miner-before-kill.png)

**补充 05｜Day 12：强杀后自动重启**

新 PID 为 95434，重启次数增至 1。

![补充 05 Day 12：强杀后自动重启](images/day12/miner-auto-restart-after-kill.png)

**补充 06｜Day 12：重启后三轮评分**

重启后得分为 `0.9959`、`0.9997`、`0.9996`，三轮均字段正确 4/4；本次为只评分复测。

![补充 06 Day 12：重启后三轮评分](images/day12/validator-three-rounds-after-restart.png)

**补充 07｜Day 13：矿工容器实际只读挂载**

`netuid`、`coldkeypub.txt` 和矿工 hotkey 三项实际挂载均为 `RW=false`。只读挂载禁止修改文件，仍允许容器读取 hotkey。

![补充 07 Day 13：矿工容器实际只读挂载](images/day13/miner-readonly-mount-inspect.png)

## 7. 最值得留下的踩坑经验

**按故障发生的环节定位。** 先查链 RPC，再查矿工监听、链上端点与可达性，最后结合双方任务 ID 排查鉴权和提取逻辑。进程在线后，还应使用实际请求验证服务。

**按区块和阶段解释结果。** 注册、提交被接受、权重生效和奖励结算需要分别查询。保留网络、Netuid、UID、Hotkey、任务 ID 和区块高度，才能把日志与链上状态对应起来。

**提前准备数据与密钥管理。** 持久化链数据库，构建镜像时排除钱包和凭证，运行时只挂载必要文件；不能依赖钱包备份恢复链状态，也不能依赖只读挂载防止密钥被读取。

## 8. 结营验收对照

| 验收要求 | 对应证据 | 记录结果 |
|---|---|---|
| 本地注册与元图端点 | 01–03 | 已记录 |
| 修复前后得分对比 | 04–05 | 从三轮零分提升至三轮约 0.995–1.000 |
| 提交、生效权重与 incentive | 06–08 | 已接受提交、读回生效权重并记录非零 incentive |
| PM2 或 Docker 运行与持续监控 | 09–12；第 6.2 节补充 03–06 | 已记录短时运行、连续监控、业务评分与 PM2 自愈；长期稳定性需另补时长证据 |
