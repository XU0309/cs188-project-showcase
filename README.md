# CS188 Search & Multi-Agent — Project Showcase

> **导师指导的课程项目作品展示。** 本仓库只包含项目说明、结果图表和实验数据，**不包含 CS188 解答代码**。代码受 UC Berkeley CS188 课程许可限制，不公开分发；可在面试中共享屏幕演示。

## 一分钟概览

| 项目 | 我实现的内容 | 结果 |
|---|---|---|
| **Project 1 — Search** | DFS、BFS、UCS、A*；启发式设计与搜索性能对比 | 官方 q1–q4 全部 3/3；独立测试 28 项通过（24 + 4 回归） |
| **Project 2 — Multi-Agent** | Minimax、Alpha-Beta 剪枝、Expectimax、评价函数 | 官方 q2/q3 各 34 个用例全部通过（5/5 分），q4 5/5，q5 6/6；q1 ReflexAgent 未做（任务不要求） |

**技术栈：** Python · 搜索算法 · 博弈搜索 · Minimax / Alpha-Beta / Expectimax · pytest · 自动化评分器 · 性能基准

## 项目背景

这是我在导师指导下完成的 UC Berkeley CS188（人工智能）项目实践。Pacman 框架、autograder 和测试用例来自课程；我负责算法实现、独立测试、性能实验、报告和文档。

Project 1 的重点是状态空间搜索：在迷宫/吃豆场景中比较不同搜索策略的路径代价、扩展节点数和运行时间。本次完成的是 q1–q4（DFS/BFS/UCS/A*）；Corners/Food/ClosestDot 不在任务范围。Project 2 的重点是多智能体对抗与随机决策：在幽灵参与的 Pacman 环境中实现 Minimax、Alpha-Beta 剪枝、Expectimax 及评价函数；q1 ReflexAgent 未做（任务不要求）。

## 我做了什么

- **Search**：实现 DFS / BFS / UCS / A*；理解 frontier、visited、路径重建、启发式可采纳性与一致性。
- **Multi-Agent**：实现 Minimax、Alpha-Beta、Expectimax 与改进评价函数；处理多幽灵轮次、深度限制、剪枝与期望计算。
- **测试**：用官方 autograder 做回归验证；为 Project 1 额外编写 24 个独立测试和 4 个回归测试，覆盖不同图/网格、边界与真实 bug。
- **实验**：采集路径代价、扩展节点数、耗时；对 Minimax 与 Alpha-Beta 做同深度对比。
- **文档**：架构、接口、改动记录、源码导读、阶段报告和最终报告。

## 结果

### Search：节点扩展数

![Search expanded nodes](assets/expanded-nodes.png)

![Search runtime](assets/runtime-ms.png)

在 `mediumMaze` 上，A*（Manhattan）把扩展节点从 BFS/UCS 的 269 降到 221，路径代价不变；`bigMaze` 上从 620 降到 549。DFS 在某些地图上扩展少只是碰巧走对，不代表更优。详见 `data/project1-search-benchmark.csv`。

### Multi-Agent：Minimax vs Alpha-Beta

同深度下两者得分一致，Alpha-Beta 通过剪枝减少节点和耗时。例如 `smallClassic` 深度 3：节点数 **498 → 380**，耗时 **48.6 → 33.6 ms**。详见 `data/project2-minimax-vs-alphabeta.csv`。

Minimax 在 `minimaxClassic` 深度 1–4 的根值为 **9 / 8 / 7 / −492**，与官方预期一致。详见 `data/project2-root-values.csv`。

## 代码为什么不公开

UC Berkeley CS188 的文件头许可明确要求：

> You are free to use or extend these projects for educational purposes provided that (1) you do not distribute or publish solutions...

因此我不会公开解答代码。仓库中不包含任何 `.py` 解答文件；代码私有，面试可现场演示。课程框架、autograder 和测试用例的版权归 UC Berkeley CS188 作者所有，本仓库仅作个人作品展示。

## 相关公开项目

- **Pytest API 自动化测试框架**：<https://github.com/XU0309/pytest-api-test-framework>（公开代码）
- GitHub：<https://github.com/XU0309>

## 声明

- 本仓库内容为个人项目展示，不是 CS188 官方资料。
- 项目为导师指导下的课程/训练项目，不是生产系统。
- 未复制或发布他人的解答；代码中的实现为个人完成。
