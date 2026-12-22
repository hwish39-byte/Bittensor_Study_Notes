# Day 12：使用 PM2 守护矿工，验证崩溃自愈并配置日志轮转

> 学习目标：使用 PM2 配置文件统一管理矿工、陪练和监控服务，通过 `kill -9` 验证矿工异常退出后的自动重启，再使用验证者确认服务恢复。配置 pm2-logrotate，控制单个日志文件的轮转阈值、历史文件数量和压缩方式。

## 1. 今天要完成什么？

Day 11 已完成验证者评分、链上权重提交和矿工状态监控。今天将长期运行的服务交给 PM2 管理，减少对前台终端的依赖，并验证进程退出后的自动恢复能力。

```text
确认教学链、钱包和矿工端点
                  ↓
停止原来手动运行的服务
                  ↓
使用 ecosystem 配置启动三个应用
                  ↓
检查进程在线状态和实际运行日志
                  ↓
kill -9 强杀自己的矿工
                  ↓
检查新 PID 和重启次数
                  ↓
运行验证者，确认矿工恢复响应
                  ↓
配置日志轮转，限制历史日志积累
```

本次在本地教学链 `local`、子网 `2` 完成，矿工沿用 Day 10 修复后的代码。

## 2. 实操前置：环境与服务交接

### 2.1 准备终端环境

在项目根目录执行：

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

复现前确认教学链可以访问：

```bash
btcli query epoch-status --netuid 2 --network local
```

如果原来的矿工、陪练或持续监控仍在手动运行，先停止它们，再交给 PM2 管理。

前台运行的脚本可在对应终端按 `Ctrl+C`。后台进程应先核对 PID，再停止，避免同一服务重复运行。

### 2.2 检查 Node.js、npm 和 PM2

检查 Node.js：

```bash
node -v
```

![检查 Node.js 版本](images/day12/node-version.png)

本次版本为 `v24.15.0`。

检查 npm：

```bash
npm -v
```

![检查 npm 版本](images/day12/npm-version.png)

本次版本为 `11.12.1`。

如果尚未安装 PM2，可执行：

```bash
npm install -g pm2@latest
```

检查 PM2：

```bash
pm2 -v
```

![PM2 首次启动守护进程并显示版本](images/day12/pm2-version-and-daemon.png)

本次版本为 `7.1.4`。PM2 首次运行时会启动自己的后台守护进程，本次显示：

```text
PM2 Successfully daemonized
```

本次实际环境：

| 工具 | 版本 |
|---|---|
| Node.js | `v24.15.0` |
| npm | `11.12.1` |
| PM2 | `7.1.4` |

### 2.3 确认矿工端点已经发布

配套配置没有给自己的矿工添加 `--serve`，因此先确认链上端点正确：

```bash
python -u arena/day09_10_miner/camp_miner.py \
  --network local \
  --netuid 2 \
  --port 8091 \
  --serve
```

![核对链上矿工端点并停止前台进程](images/day12/miner-endpoint-and-handoff.png)

本次输出：

```text
链上已登记 192.168.1.57:8091（UID 2），无需重复发布。
网络=local  netuid=2
监听 0.0.0.0:8091
对外 192.168.1.57:8091
提取引擎=本地规则
```

确认后按 `Ctrl+C`，终端显示“已停止”，再使用 PM2 启动。

`192.168.1.57` 是本次实验使用的局域网 IP。复现时需要使用实际地址；更换网络后，应重新核对链上登记端点。

## 3. 读懂 PM2 配套配置

配置文件：

```text
arena/day12_pm2/ecosystem.config.js
```

### 3.1 三个应用分别负责什么？

| PM2 应用名 | 脚本 | 用途 |
|---|---|---|
| `camp-miner` | `arena/day09_10_miner/camp_miner.py` | 运行自己的矿工，监听 8091 |
| `camp-bots` | `arena/day09_10_miner/practice_bots.py` | 在一个进程中运行两个陪练，监听 8092、8093 |
| `camp-monitor` | `arena/day11_validator/uid_monitor.py` | 持续读取自己的矿工状态 |

因此，PM2 应用列表中有三行，但实际提供服务的矿工包括自己的矿工和两个陪练。

验证者是本次按需执行的验收脚本，没有放入持续守护列表。

### 3.2 工作目录与 Python 解释器

配置根据自身所在位置计算项目根目录，并将其作为三个应用的 `cwd`。

Python 解释器优先使用：

```text
项目根目录/.venv/bin/python
```

如果该文件不存在，则回退到：

```text
python3
```

因此，启动前应确认项目虚拟环境已安装运行所需的依赖。

### 3.3 关键守护参数

| 配置项 | 当前值 | 含义 |
|---|---|---|
| `autorestart` | `true` | 进程退出后自动重启 |
| `watch` | `false` | 不因项目文件变化自动重启 |
| `restart_delay` | 矿工、陪练为 `2000`；监控为 `3000` | 自动重启前的等待时间，单位为毫秒 |
| `max_memory_restart` | 矿工、陪练为 `1G`；监控为 `500M` | 内存超过阈值时触发重启 |
| `PYTHONUNBUFFERED` | `"1"` | 减少 Python 输出缓冲，便于及时查看日志 |
| `BT_NETWORK` | `"local"` | 使用本地教学链 |

矿工参数：

```js
args: "--port 8091"
```

监控参数：

```js
args: "--rounds 0 --interval 12"
```

其中，`--rounds 0` 表示持续轮询，`--interval 12` 表示每次轮询间隔 12 秒。

**配置中的矿工重启延迟是 2000 毫秒，实际恢复服务还需要 Python 初始化和端口监听时间，不能将其记录为毫秒级恢复。**

## 4. 实操：统一启动矿工、陪练和监控

### 4.1 使用配置文件启动

执行：

```bash
pm2 start arena/day12_pm2/ecosystem.config.js
```

![使用 ecosystem 配置启动三个应用](images/day12/ecosystem-start.png)

本次 PM2 输出三个应用均已启动：

```text
App [camp-miner] launched
App [camp-bots] launched
App [camp-monitor] launched
```

### 4.2 检查持续在线状态

随后执行：

```bash
sleep 10
pm2 list
```

![三个应用运行 79 秒后仍全部在线](images/day12/pm2-list-online.png)

本次截图中的实际状态：

| 应用 | PID | uptime | 重启次数 `↺` | 状态 |
|---|---:|---|---:|---|
| `camp-miner` | 91868 | 79s | 0 | `online` |
| `camp-bots` | 91869 | 79s | 0 | `online` |
| `camp-monitor` | 91870 | 79s | 0 | `online` |

这里的 `79s` 是截图时的进程运行时长，不是 `sleep 10` 的实际等待时长。

### 4.3 检查自己的矿工日志

执行：

```bash
pm2 logs camp-miner --lines 30 --nostream
```

![矿工在 PM2 管理下正常启动](images/day12/miner-startup-logs.png)

`--nostream` 表示显示最近日志后返回终端，不持续等待新输出。

截图确认：

| 项目 | 实际结果 |
|---|---|
| 网络 | `local` |
| 子网 | `2` |
| 监听地址 | `0.0.0.0:8091` |
| 对外端点 | `192.168.1.57:8091` |
| 提取引擎 | 本地规则 |

错误日志区域没有显示错误内容，标准输出中已出现矿工启动信息。

### 4.4 检查两个陪练日志

执行：

```bash
pm2 logs camp-bots --lines 30 --nostream
```

![两个陪练完成端点核对并启动](images/day12/practice-bots-startup-logs.png)

截图确认：

| 陪练 | UID | 链上端点 | 监听地址 |
|---|---:|---|---|
| `bot_fast` | 3 | `192.168.1.57:8092` | `0.0.0.0:8092` |
| `bot_slow` | 4 | `192.168.1.57:8093` | `0.0.0.0:8093` |

两个端点均已登记，无须重复发布。PM2 虽然只显示一个 `camp-bots` 应用，但日志证明两个陪练都已启动。

### 4.5 检查持续监控日志

执行：

```bash
pm2 logs camp-monitor --lines 10 --nostream
```

![PM2 管理下的连续链上监控](images/day12/continuous-monitor-logs.png)

截图展示了第 5～14 次监控输出：

| 项目 | 首条记录 | 末条记录 |
|---|---|---|
| 区块 | 836 | 845 |
| 矿工 UID | 2 | 2 |
| 排名 | 3/5 | 3/5 |
| incentive | 0.0000 | 0.0000 |
| 保护期剩余 | 4207 块 | 4198 块 |
| 端点 | `192.168.1.57:8091` | `192.168.1.57:8091` |
| 脚本状态提示 | 正常 | 正常 |

区块持续推进，保护期相应减少，说明监控正在循环读取链状态。

本次排名和 incentive 与 Day 11 截图不同，按当天实际结果记录。脚本显示“正常”也不等于矿工已经通过业务请求测试，服务恢复仍由后面的验证者评分确认。

**`online` 表示进程在运行，仍需结合日志和实际请求确认服务功能。**

## 5. 实操：强杀矿工并验证自动恢复

### 5.1 记录强杀前的状态

执行：

```bash
pm2 list
pm2 pid camp-miner
```

![强杀前的矿工 PID 与重启次数](images/day12/miner-before-kill.png)

本次矿工状态：

```text
PID：91868
uptime：3m
重启次数：0
状态：online
```

注意区分：

| 字段 | 本次值 | 用途 |
|---|---:|---|
| PM2 应用 `id` | 0 | PM2 内部管理编号 |
| 操作系统 `pid` | 91868 | `kill` 命令使用的进程编号 |
| 链上 UID | 2 | 矿工在教学子网中的身份 |

### 5.2 使用 `kill -9` 模拟进程崩溃

本次执行：

```bash
kill -9 91868
sleep 5
pm2 list
```

复现时应重新运行 `pm2 pid camp-miner`，使用当时的 PID，不能直接照抄 `91868`。

![强杀后 PM2 自动重启矿工](images/day12/miner-auto-restart-after-kill.png)

强杀前后对比：

| 项目 | 强杀前 | 自动重启后 |
|---|---|---|
| PID | 91868 | 95434 |
| 重启次数 `↺` | 0 | 1 |
| uptime | 3m | 3s |
| 状态 | `online` | `online` |

两个陪练所在进程和监控进程的 PID 均未变化，重启次数仍为 0。

这说明本次只强杀了自己的矿工，PM2 随后自动创建新进程。

**截图证明了自动恢复和重启次数增加，但没有记录精确的服务中断时长。**

### 5.3 再次运行验证者

执行：

```bash
python -u arena/day11_validator/camp_validator.py \
  --wallet validator \
  --hotkey default \
  --network local \
  --netuid 2 \
  --rounds 3 \
  --seed 12 \
  --score-only \
  2>&1 | tee .localnet/day12_validator_after_restart.log
```

![重启后三轮验证者评分](images/day12/validator-three-rounds-after-restart.png)

本次开始评分时：

| 项目 | 实际结果 |
|---|---|
| 验证者 UID | 1 |
| 质押 | `339.928871339β` |
| 验证许可 | `True` |
| 元图区块 | 866 |
| 已发现矿工 | UID 2、3、4 |

三轮本轮得分：

| 轮次 | 任务 ID | 自己的矿工 UID 2 | 快速陪练 UID 3 | 慢速陪练 UID 4 |
|---|---|---:|---:|---:|
| 1 | `task_7252` | **0.9959** | 0.0000 | 0.6221 |
| 2 | `task_4729` | **0.9997** | 0.0000 | 0.7991 |
| 3 | `task_3658` | **0.9996** | 0.0000 | 0.6237 |

自己的矿工三轮均显示：

```text
通过（字段正确 4/4）
```

UID 2 的 EMA 变化：

```text
0.0000 → 0.2988 → 0.5091 → 0.6562
```

最终显示的归一化权重：

```text
UID 2 = 0.595
UID 3 = 0.000
UID 4 = 0.405
```

本次使用 `--score-only`，完成评分后没有提交链上权重。

快速陪练因依据不在原文中被判零分，属于教学对照行为。自己的矿工连续三轮正常响应，证明重启后的服务已恢复。

## 6. 实操：配置日志自动轮转

### 6.1 安装与设置

操作命令：

```bash
pm2 install pm2-logrotate

pm2 set pm2-logrotate:max_size 50M
pm2 set pm2-logrotate:retain 10
pm2 set pm2-logrotate:compress true
```

模块通过 `pm2 install` 安装。

配置含义：

| 参数 | 设置值 | 含义 |
|---|---|---|
| `max_size` | `50M` | 日志超过该大小时触发轮转 |
| `retain` | `10` | 每个日志保留最多 10 个历史切片 |
| `compress` | `true` | 使用 gzip 压缩轮转后的日志 |

### 6.2 查看配置结果

执行：

```bash
pm2 conf
```

![pm2-logrotate 的实际配置](images/day12/logrotate-configuration.png)

本次输出的配置值：

```text
Module: pm2-logrotate

max_size       50M
retain         10
compress       true
dateFormat     YYYY-MM-DD_HH-mm-ss
workerInterval 30
rotateInterval 0 0 * * *
rotateModule   true
```

其中：

- `workerInterval 30`：每 30 秒检查一次日志大小。
- `rotateInterval 0 0 * * *`：默认每天午夜触发一次定时轮转。
- `retain 10`：每个日志最多保留 10 个历史切片，此外还有当前日志文件。

**`50M` 是轮转触发阈值，并非严格的文件大小上限。两次检查之间，日志可能短暂超过该值。**

本次截图已确认配置结果，没有通过写入 50MB 日志测试实际切片，也没有单独展示模块的在线状态。

### 6.3 日志保存位置与管理范围

矿工日志截图显示实际路径：

```text
/Users/quanpiao/.pm2/logs/camp-miner-out.log
/Users/quanpiao/.pm2/logs/camp-miner-error.log
```

可通过以下命令查询应用的实际日志位置：

```bash
pm2 describe camp-miner
```

PM2 接管的是应用标准输出和标准错误。本次验证者使用 `tee` 另存的：

```text
.localnet/day12_validator_after_restart.log
```

以及以前手动生成的其他 `.localnet/*.log`，不会因为安装该模块就自动纳入轮转。

## 7. 验收题目回答

### 验收题 1：是否使用配置文件同时守护矿工、陪练和监控？

已完成。

执行：

```bash
pm2 start arena/day12_pm2/ecosystem.config.js
```

随后 `pm2 list` 显示：

```text
camp-miner    online
camp-bots     online
camp-monitor  online
```

运行 79 秒后的截图中，三个应用仍全部在线，重启次数均为 0。日志还确认了矿工、两个陪练和持续监控均已启动。

### 验收题 2：强杀后是否自动重启，矿工是否恢复服务？

已完成。

| 验收项 | 实测结果 |
|---|---|
| 强杀命令 | `kill -9 91868` |
| 新 PID | 95434 |
| 重启次数 | 从 0 增加到 1 |
| 重启后状态 | `online` |
| 验证者复测 | UID 2 连续三轮正常响应 |
| 字段正确率 | 三轮均为 4/4 |
| 本轮得分 | 0.9959、0.9997、0.9996 |

这同时验证了进程恢复和实际服务恢复。

### 验收题 3：是否配置单个日志 50MB 轮转阈值？

已完成配置并截图。

`pm2 conf` 显示：

```text
max_size 50M
retain 10
compress true
```

现有证据满足配置结果要求。若需要进一步展示模块正在运行，可补充 `pm2 list` 中 `pm2-logrotate` 为 `online` 的截图。

## 8. 后续运维：保存进程列表与开机恢复

以下是后续操作说明，**不计入本次已完成的截图验收结果**。

保存当前进程列表：

```bash
pm2 save
```

配置开机启动：

```bash
pm2 startup
```

根据终端输出执行对应系统的安装命令，再保存：

```bash
pm2 save
```

PM2 后台守护、异常退出自动重启和机器重启后的恢复，需要分别配置和验证。本次只完成了应用进程被强杀后的恢复测试。

## 9. 今日知识点总结

| 知识点 | 应记住的内容 |
|---|---|
| PM2 守护 | 将应用交给后台进程管理，减少对前台终端的依赖 |
| ecosystem 配置 | 用一个文件统一声明多个服务 |
| Python 解释器 | 优先使用项目 `.venv/bin/python` |
| `args` | 配置文件中的脚本参数，不能单独作为终端命令执行 |
| 持续监控 | `--rounds 0` 表示一直运行 |
| 自动重启 | `autorestart: true` 允许进程退出后重新启动 |
| 重启延迟 | `restart_delay` 单位为毫秒，本次矿工设置为 2000 |
| PID 与编号 | 操作系统 PID、PM2 id、链上 UID 各有用途 |
| 故障注入 | 使用 `kill -9` 模拟进程突然退出 |
| 自愈证据 | 对照新 PID、重启次数和实际业务响应 |
| `online` | 只能证明进程在运行，仍需验证服务功能 |
| 日志轮转 | 配置大小阈值、保留数量和压缩方式 |
| 大小阈值 | 轮询检查可能让当前日志短暂超过 50M |
| 日志范围 | 单独通过 `tee` 保存的文件需另外管理 |
| 验收边界 | 本次完成本地链进程恢复，没有测量精确恢复耗时 |
| 开机恢复 | 后续通过 `pm2 startup` 和 `pm2 save` 配置并验证 |
