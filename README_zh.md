# autoresearch

给 code agent 用的自动实验框架。你丢进去一个有可量化指标的问题，它在你睡觉的时候自己迭代出最优解。

## 工作原理

autoresearch 把任何优化问题变成一个循环：改代码、跑、量分、保留或丢弃、重复。整个过程由 coding agent（比如 Claude Code）驱动，agent 把 `framework.md` 当作可执行指令来跟。你负责搭好问题，剩下的事 agent 全干。

唯一要求：**你的问题必须有一个可计算的标量分数。** 能写出 `evaluate(solution) -> float` 就能用。如果解的好坏需要人来判断，就不适用。

"solution" 的形态故意没限定。训练好的模型、排序算法、prompt 模板、编译器优化 pass、调度策略、配置文件，只要 evaluate 函数知道怎么打分就行。

## 搭建

```bash
mkdir my-experiment && cd my-experiment
git init
```

把原始数据（或问题描述）放到 `data/` 目录：

```bash
mkdir data
cp /path/to/your/stuff data/
```

把 `framework.md` 复制到项目根目录：

```bash
cp /path/to/framework.md .
```

提交：

```bash
git add -A && git commit -m "init"
```

## 启动

打开你的 coding agent，给它一句话：

```
读 framework.md，分析 data/ 里的内容，搭建实验环境，然后开始跑实验循环。
```

结束。agent 会自动完成以下步骤：

1. 探测硬件环境（GPU、内存、磁盘、包管理器）
2. 理解问题，确定 "solution" 是什么形态、"evaluate" 怎么算
3. 写 `prepare.py`（数据加载 + 评估函数，写完后冻结）
4. 写一个最简单的 `train.py` baseline 并验证能跑通
5. 进入无限实验循环：改 `train.py`、跑、量分、保留或丢弃

启动之后不需要你介入。agent 会一直跑到你手动停为止。

## 你会得到什么

**`results.tsv`** 记录每一次实验，包括失败的：

```
commit    score       status    description
a3f1e2c   0.7234      keep      baseline
b8d4f1a   0.7189      discard   larger hidden dim
93847261  NaN         crash     tried bf16 on MPS
c9e2a1b   0.7412      keep      add dropout 0.3
```

**`git log`** 保存每个被 keep 的版本的完整代码快照。你可以 checkout 到任意历史版本。

**`train.py`** 始终代表当前最优解。

**`env_profile.md`** 记录 agent 运行时的硬件约束。

## 你需要提供什么

最低要求：在 `data/` 里放够 agent 理解问题的信息。可以是：

- ML 任务的 CSV、JSON 或其他数据文件
- 算法优化的 benchmark 输入集
- 没有外部数据的话，一个描述问题的文本文件
- 如果问题领域比较专业，可以放参考实现或论文

你给的上下文越多，agent 写 `prepare.py` 的第一版就越准。如果 agent 判断不了 solution 的形态或评估指标，它会问你。

## 搭建完成后的项目结构

```
my-experiment/
  framework.md        # agent 的操作指令（只读参考）
  program.md           # 生成的实验协议
  env_profile.md       # 硬件环境档案
  prepare.py           # 数据 + 评估（冻结，永不修改）
  train.py             # 解法（agent 唯一可编辑的文件）
  results.tsv          # 完整实验日志
  run.log              # 最近一次运行的输出
  data/                # 你的原始数据或问题输入
  pyproject.toml       # 依赖声明
```

## 核心约束

**`prepare.py` 不可变。** 评估函数和数据加载在创建后锁定，防止 agent 通过改评估来刷指标。

**`train.py` 是唯一可变文件。** 每次实验都是对这一个文件的修改。diff 小、`git checkout` 一条命令就能撤销。

**时间预算固定。** 每次运行 `train.py` 必须在 `TIME_BUDGET` 秒内完成（默认 300 秒），保证所有实验直接可比。

**结果只追加不删除。** 每次实验无论结果如何（keep、discard、crash）都会写入 `results.tsv`。discard 只回退 `train.py`，不回退日志。

## 什么时候不适用

- **没有可计算的指标。** 质量需要人来判断（创意写作、UI 设计、主观偏好），写不出 evaluate 函数。
- **评估太慢。** 单次 evaluate 要跑几个小时，一晚上只能跑几轮，迭代次数不够。
- **搜索空间太小。** 只有 3 个参数可以调，grid search 更快更简单。autoresearch 的优势在代码级的大空间搜索。

## 使用建议

**把问题描述写清楚。** 如果 agent 得猜你在优化什么，它可能猜错。在 `data/` 里放一个 `problem.txt` 写两句话就够了。

**走之前看一眼 baseline。** 框架要求 baseline 跑通才进循环，但你应该瞄一眼第一个 score 是不是合理的。一个 "能跑" 但产出退化解的 baseline（永远预测同一个类、返回常数）会浪费 agent 整晚的时间。

**在 agent 冻结 `prepare.py` 之前看一眼。** 这个文件之后永远不会被改。如果 train/val split 不对、指标算错了、数据加载漏了重要列，后面所有实验都继承这个错误。花 30 秒读一遍。

**让它跑。** autoresearch 的价值在复利式迭代。10 轮很少出惊喜，50 轮以上才是非显然改进开始出现的地方。
