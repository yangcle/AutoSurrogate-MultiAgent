# AutoSurrogate-MultiAgent: AI for Science

> ⚠️ **Notice**: Core business logic, MCMC spatial samplers, and the multi-agent orchestrator are deployed in private enterprise computing clusters. This repository serves purely as an architectural overview and workflow demonstration.
> 
> **注意**：核心业务逻辑、MCMC 空间采样器及多智能体调度中枢已部署于企业内部私有算力集群，受限于数据保密要求，本公开仓库仅作为多智能体协同架构与数据流转展示。

## 1. 核心痛点 (Core Pain Points Solved)
传统材料多尺度力学仿真（如代表体积元 RVE 分析）极度依赖极其昂贵的高精度有限元计算。为加速分析，构建高保真代理模型（如高斯过程回归 GPR）成为必然。但其中涉及的多维特征空间采样（如 MCMC）、全局敏感性分析（Sobol）与超参调优链路极长，高度依赖算法专家的手工试错与经验黑盒，迭代效率极低。

## 2. 核心逻辑流 (Core Logic Flow)
团队自研了基于大模型驱动的自动化代理模型构建 Multi-Agent 架构（AutoSurrogate-X）：
- **Context-Engine (全要素特征摄入):** 利用大模型超长上下文，直接摄入海量历史有限元仿真日志与材料微观几何拓扑数据，提取隐性物理关联。
- **Manager Agent (动态管线生成):** 调度中枢智能路由至对应底层大模型，自动生成最优的空间采样策略代码及 GPR 训练管线。
- **Critic Agent (红蓝对抗与自愈闭环):** 当沙盒执行 Sobol 敏感性分析时，若发现维度灾难、底层死锁（如并发 Redis lock 报错）或拟合失败，Critic Agent 会抓取 Error Trace 与残差分布，触发内部多模型思维辩论（Debate），自主重写算法逻辑并重试，直至精度达标。

## 3. 多智能体系统架构图 (System Architecture)

```mermaid
graph TD
    A["触发任务: 仿真日志/微观几何拓扑输入"] --> B{"Manager Agent 调度中枢"}
    B -->|海量有限元日志| C["Context-Engine<br/>(长上下文物理特征提取)"]
    B -->|任务拆解| D["Coder / AI for Science Agent"]
    C <--> E[("GPR 历史数据库 / 物理先验知识库")]
    D --> F["Critic Agent<br/>(红蓝对抗与算法交叉验证)"]
    F -->|发现死锁/拟合失败/维度灾难| G["Self-Reflection 自我纠错闭环 (Debate)"]
    G --> D
    F -->|验证通过| H["Sandbox Execution 沙盒执行 (Sobol/MCMC)"]
    H --> I["Final Output: 最优高保真代理模型"]
    
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style F fill:#f96,stroke:#333,stroke-width:2px
    style G fill:#ff9,stroke:#333,stroke-width:2px
```
