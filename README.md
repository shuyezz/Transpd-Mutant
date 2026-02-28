
# Transpd-Mutant

## 基于 Transformer 与 PPO 的肿瘤新抗原疫苗设计强化学习框架

🎥 项目演示视频：
[https://b23.tv/BV1QBASznE2i](https://b23.tv/BV1QBASznE2i)

---

## 一、项目简介

Transpd-Mutant 将肿瘤新抗原疫苗设计问题建模为**序列决策优化问题**，
通过深度序列建模 + 强化学习搜索，在仿真环境中自动生成高质量候选肽段组合。

核心思想：

* 将抗原肽设计视为一个多步突变决策过程
* 使用 Transformer / RetNet 进行亲和度建模
* 使用 Actor-Critic（PPO）进行序列级优化
* 构建奖励模型实现多目标约束对齐

目标是：

在满足免疫相关约束（亲和度、同源性等）的前提下，
自动搜索最优突变肽序列。

---

## 二、问题建模

### 1. 状态空间（State）

状态由以下部分构成：

* 原始抗原肽序列
* HLA / TCR 序列
* 预测模型生成的：

  * Self-Attention / Self-Retention 矩阵
  * Contrib 贡献矩阵
  * Binding Score

其中注意力矩阵作为结构特征输入强化学习环境。

---

### 2. 动作空间（Action）

动作定义为：

> 对抗原肽某个位置进行氨基酸突变

支持：

* 单点突变
* 最多 4 位点突变（保证 >50% 同源性）

属于离散高维动作空间。

---

### 3. 环境反馈（Reward）

奖励函数由多目标构成：

* 亲和度得分（来自预测模型）
* 同源性约束
* 免疫相关指标

形式上可表示为：

Reward = f(BindingScore, Homology, Constraint)

预测模型在强化学习中充当“环境评估器”。

---

## 三、预测模型设计

项目设计了两个序列建模结构：

### 1. HLA-Pep-TCR Transformer

核心结构：

* Embedding Block（氨基酸嵌入 + 位置编码）
* Encoder Block（Multi-Head Self-Attention）
* Decoder Block（Concat 后再建模）
* Projection Block（亲和度预测）

输出：

* Binding Score
* Self-Attention Score
* Concat Multi-Head Attention Score
* Contrib 贡献矩阵

其中 Multi-Head Self-Attention 结果将作为强化学习输入特征。

---

### 2. HLA-Pep-TCR RetNet

在 Transformer 基础上引入：

* RoPE 旋转位置编码
* Multi-Scale Self-Retention
* 显式衰减建模长序列关系

相比传统 Transformer：

* 更适合长序列建模
* 引入空间距离先验
* 提供更稳定特征矩阵

输出：

* Multi-Scale Self-Retention Score
* Concat Self-Retention Score

用于强化学习优化。

---

## 四、强化学习框架（PPO / Actor-Critic）

强化学习模块结构：

* Critic：Mutation Model
* Actor：Predict Model（用于生成奖励反馈）

流程：

1. 使用预测模型生成 Attention / Retention 特征
2. 作为环境状态输入 PPO
3. Actor 输出突变策略
4. 预测模型计算新序列亲和度
5. 作为 Reward 更新策略网络

训练目标：

最大化期望奖励：

max E[R]

其中 R 由亲和度与生物约束共同构成。

---

## 五、核心创新点

1. 将新抗原疫苗设计建模为强化学习序列决策问题
2. 将 Self-Attention / Self-Retention 显式作为 RL 状态特征
3. 设计 Contrib 矩阵增强可解释性
4. 构建多目标奖励函数进行免疫约束对齐
5. 将 Transformer 与 RetNet 结构对比实验引入抗原预测领域

---

## 六、项目结构

model/ —— Transformer & RetNet
rl/ —— PPO / Actor-Critic
reward/ —— 奖励模型与约束设计

---

## 七、总结

Transpd-Mutant 本质是一个：

> 序列建模 + 强化学习优化 + 多目标奖励建模

的 AI for Science 系统。

它将生物抗原设计转化为可计算的决策问题，
通过深度模型与强化学习自动搜索最优解。

