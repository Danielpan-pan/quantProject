# HERMES Trading Bot

[策略实现](strategies/silver_t.py) · [回测入口](back_testing.py) · [运行日志](utils/logger.py) · [English overview](#english-overview)

HERMES 是基于 [vn.py](https://github.com/vnpy/vnpy) 的期货策略研究项目。仓库里的 `SilverT` 示例用白银主连的分钟行情回放策略，记录每次运行的日志，并计算回测统计指标。

第一次阅读代码，建议先跟踪一根 1 分钟 K 线从哪里来、经过哪些处理、最后如何计入回测结果。

| 环节 | 代码入口 | 重点看什么 |
| --- | --- | --- |
| 读入行情 | [back_testing.py](back_testing.py) | `set_parameters` 配置合约与成本，`history_data` 接收本地行情 |
| 处理行情 | [strategies/silver_t.py](strategies/silver_t.py) | `on_bar` 分发行情，`on_1min_bar` 和 `on_day_bar` 分别处理分钟线与日线 |
| 记录运行 | [utils/logger.py](utils/logger.py) | `RunLogger` 为每次实验创建独立日志目录 |
| 汇总结果 | [back_testing.py](back_testing.py) | `calculate_result()` 和 `calculate_statistics()` 汇总回测结果 |

## 本地回测

### 1. 获取项目并检查文件

以下命令使用 Bash 或 Zsh。先在项目根目录检查示例数据是否存在，并用 Python 3.12 检查核心脚本语法。这一步无需连接交易账户，也不会执行策略或加载行情。

```bash
git clone https://github.com/Danielpan-pan/quantProject.git
cd quantProject
conda create -n hermes -c conda-forge python=3.12 ta-lib -y
conda activate hermes
ls -lh "data/白银主连数据/2025年/分钟级/ag88_1m_250101_251027.pkl"
python -m compileall -q back_testing.py strategies/silver_t.py strategies/template.py utils/logger.py
```

`ls` 应列出约 14 MB 的行情文件。语法检查通过时，`compileall` 不会输出内容。

### 2. 安装依赖并运行示例

在已激活的环境里安装回测使用的依赖。其他 vn.py 插件见 [requirements.txt](requirements.txt)。仓库没有锁定完整的回测依赖版本，复现实验时请记录本地版本。

```bash
python -m pip install vnpy vnpy_ctastrategy vnpy_sqlite pandas numpy plotly sqlalchemy
```

> [!WARNING]
> 回测脚本通过 Python 的 `pickle` 读取行情。加载这类文件可能执行代码，请先核实文件来源。首次运行前请检查本地配置，避免使用真实交易凭据或生产数据库。

确认数据可信后，在项目根目录运行以下命令。这里仅为本次运行取消 `PG_DSN`，让日志写入本地。

```bash
env -u PG_DSN python back_testing.py
```

脚本默认使用 `ag9999.SHFE`、1 分钟周期，起止参数为 2025-01-01 至 2025-10-27。每次运行的日志位于 `logs/back_testing/<时间戳>_<实验标识>/back_testing.log`。

### 3. 比较两次实验

先保留默认参数运行一次，再只修改 `set_parameters` 中的 `slippage`，比较两次运行的统计结果。保留对应日志、参数和代码版本，方便复查。更换合约或时间段时，请同步检查脚本实际打开的行情文件，修改日期不会自动下载新数据。

## 其他入口

| 用途 | 入口与准备工作 |
| --- | --- |
| 编写策略 | 从 [CtaTemplate](strategies/template.py) 了解行情、委托和成交回调，再参考 [SilverT](strategies/silver_t.py) 编写新策略 |
| 桌面界面 | [VeighNa Trader 示例](examples/veighna_trader/run.py) 需要桌面环境、CTP 网关和相关应用插件 |
| 模拟交易 | [sim_testing.py](sim_testing.py) 和 [sim_testing2.py](sim_testing2.py) 包含连接网关和启动策略的逻辑。运行前务必确认网关、账号和服务器均指向模拟环境 |
| Web 界面 | [trading_webui/app.py](trading_webui/app.py) 使用 Flask 和 Socket.IO，依赖见 [独立清单](trading_webui/requirements.txt)。建议单独创建环境并仅在本机调试 |
| 容器环境 | [Dockerfile](Dockerfile) 提供基于 Miniforge 的开发环境。构建后需将项目目录挂载到容器中，并检查 vn.py 及插件版本 |

### 可选的开发环境

如需桌面界面，可在安装上述依赖后另装相关插件，再启动示例。

```bash
python -m pip install vnpy_ctp vnpy_ctabacktester vnpy_datamanager
python examples/veighna_trader/run.py
```

如需使用 Docker，在仓库根目录构建镜像并进入容器。进入后检查并补齐上文的回测依赖。

```bash
docker build -t hermes-vnpy .
docker run --rm -it -v "$PWD":/workspace -w /workspace hermes-vnpy /bin/bash
```

## 反馈与贡献

欢迎通过 [Issues](https://github.com/Danielpan-pan/quantProject/issues) 反馈可复现的问题。请附上 Python 和 vn.py 版本、运行入口、合约、时间范围、复现步骤及预期与实际结果。提交日志前请删去账号、密钥和数据库连接信息。

修改策略时，请说明改动涉及哪个回调，以及用什么数据和参数验证了行为变化。请勿提交个人配置、交易凭据或未经授权的行情数据。

## English overview

HERMES is a Python research project built on vn.py. The [backtest runner](back_testing.py) replays one-minute silver futures bars through [SilverT](strategies/silver_t.py), records a log for each run and computes performance statistics. The simulation scripts can connect to a trading gateway. Review the configuration and use a simulation account before running them.

## 维护者与许可

[Danielpan-pan](https://github.com/Danielpan-pan) 创建并维护本项目。作为 [Orca](https://github.com/stablyai/orca) 的外部贡献者，我也修复了 Antigravity 缺少规划模型时的会话恢复问题，并补充了回归测试。详见已合并的 [Orca PR #55445](https://github.com/stablyai/orca/pull/55445)。

项目许可见 [The Unlicense](LICENSE)。
