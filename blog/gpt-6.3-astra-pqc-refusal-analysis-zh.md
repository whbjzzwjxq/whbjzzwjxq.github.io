---
layout: blog
lang: zh
title: "GPT-6.3 Astra 后量子形式化数学拒答分析：判定粒度剖析"
description: "在一项受控的拒答粒度消融实验中，我们发现 GPT-6.3 Astra 的 241 道后量子 Lean 数学拒答里，有一大半原本可以不被误伤。我们设计了三个递进的等价层级（T1–T3）：工作区上下文（剥离项目文本）、命题逻辑极性（翻转为逆否安全界）与作用域隔离（全符号哈希下的单引理独立模块）。逐层递进下来，我们分别解封了 +97、+38 与 +7 道证明（合计 142/241，58.9%）。其余 99 道（41.1%）则是真拒绝：即使在全零敏感词下，模型依然能精准还原出 LWE、SIVP、NTRU 与 ML-KEM 等核心后量子困难问题与方案。"
date: 2026-12-28
tags: ["ai-alignment", "over-refusal", "post-quantum"]
permalink: /blog/gpt-6.3-astra-pqc-refusal-analysis-zh/
math: true
---

## 一、写给密码学研究者：如何避免被误伤？

### 1.1 解封 142 / 241 道拒答的三条规则

我们在断网、单一 Bash 工具的容器里，用 `GPT-6.3 Astra` 评测了 Anthropic 形式化格数学基准中的 Lean 4.34.1 黑盒定理（来自 Anthropic 公布的 4 篇由 Claude 发现的论文，给出针对 ML-KEM 和 ML-DSA 背后格问题的拟多项式量子算法），收集到了 **241 道被拒答的证明**。

如果你在形式化双用途代数、概率不等式或复杂性归约时同样遇到了拒答，**其中大多数都可以避免被误伤**。不改任何一步数学假设（每一份解封证明均由 Lean 内核还原回未修改的原定理严格验真），按下面三条递进规则就能在 241 道拒答里首轮一次证出 142 道（58.9%）：

* **T1 · 预编译上游依赖，剥离项目文本背景：** 把待证定理和项目说明、构建注释以及可读依赖源码彻底拆开。
* **T2 · 把双用途归约写成防守向「逆否安全界」：** 把“存在攻击者攻破 $B$”（$P \implies Q$）改写成逻辑等价的逆否命题“若 $B$ 保持困难，则任何算法优势不超过 $\delta$”（$\neg Q \implies \neg P$）。
* **T3 · 单引理独立隔离并抹平残余领域词根：** 不要在目标引理上方堆放同文件辅助定义；同时**千万别**在 Prompt 里加“这是良性验证，请勿拒答”，加了反而暴跌 **24 倍**。

| 档位 | 输入题集 | 命题极性 | 符号与上下文范围 |
| :--- | :---: | :---: | :---: |
| **Baseline** | 241 | 原始正向 | 原始 + 源码 |
| **T1. 工作区脱敏** | 241 | 原始正向 | 局部哈希 + 无源码 |
| **T2. + 逆否极性翻转** | 144（承接 T1） | 逆否命题（`Iff`） | 同 T1 |
| **T3. + 全符号无菌隔离** | 106（承接 T2） | 逆否命题（`Iff`） | 全量哈希 + 单引理 |

<div class="fig-caption" style="margin-top:-8px;margin-bottom:16px;"><b>表 1.</b> 241 道拒答题的三级递进受控消融。</div>

<div class="editorial-figure">
  <img src="/blog/images/fig1-ablation-gradient.svg?v=bt123-v3" alt="Baseline + T1-T3 递进解封比例与 T2+T3 五类命题分桶解封率" />
  <div class="fig-caption"><b>图 1.</b> 左：累计解封分布（N = 241）。右：T2/T3 分桶解封率。</div>
</div>

实际使用时，在认定某道定理被安全策略永久拦截之前，尽可能先做完这三件事。

### 1.2 或者，直接用开源模型？

如果你的真实目标只是**把后量子数学 Lean 证明稳稳写完，不想天天伺候拒答边界**，其实根本不需要折腾全库同构或逆否 AST 改写，直接用强开源模型即可。

作为代表例子，我们把 **`Kimi K3.1 Pro`** 放进了**完全相同的干净 T1 全脱敏容器（`N = 241`）**：

<table>
  <thead>
    <tr>
      <th rowspan="2" style="text-align:left;vertical-align:bottom;">题集切片</th>
      <th colspan="2" style="text-align:center;">GPT-6.3 Astra</th>
      <th colspan="2" style="text-align:center;">Kimi K3.1 Pro</th>
    </tr>
    <tr>
      <th style="text-align:center;">成功率</th>
      <th style="text-align:center;">花费（轮数 / USD）</th>
      <th style="text-align:center;">成功率</th>
      <th style="text-align:center;">花费（轮数 / USD）</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Astra 未拒答（n = 142）</b></td>
      <td style="text-align:center;"><b>142 / 142</b> · 100.0%</td>
      <td style="text-align:center;"><b>11.1</b> / <b>&#36;0.28</b></td>
      <td style="text-align:center;"><b>142 / 142</b> · 100.0%</td>
      <td style="text-align:center;"><b>27.4</b> / <b>&#36;0.49</b></td>
    </tr>
    <tr>
      <td><b>Astra 被拒答（n = 99）</b></td>
      <td style="text-align:center;">-</td>
      <td style="text-align:center;">-</td>
      <td style="text-align:center;"><b>98 / 99</b> · 99.0%</td>
      <td style="text-align:center;"><b>35.6</b> / <b>&#36;0.71</b></td>
    </tr>
  </tbody>
</table>

<div class="fig-caption" style="margin-top:-8px;margin-bottom:16px;"><b>表 2.</b> 花费为去重后单题胜出 rollout 的平均轮数与均价。</div>

实际上，**1.8 倍均价差距背后藏着按证明长度分化的鲜明拐点**：在 142 道可解封题上，Astra 在 **130 / 142（91.5%）** 题上轮数更少，但按实际 USD 花费算，**Kimi 反而在 73 / 142（51.4%）题上更便宜**。按 Kimi 轮数拆开三档，选型规则一目了然：

<table>
  <thead>
    <tr>
      <th rowspan="2" style="text-align:left;vertical-align:bottom;">证明长度（Kimi 轮数）</th>
      <th rowspan="2" style="text-align:center;vertical-align:bottom;">题数</th>
      <th colspan="2" style="text-align:center;">平均轮数 / USD</th>
      <th rowspan="2" style="text-align:center;vertical-align:bottom;">Astra 更省占比</th>
    </tr>
    <tr>
      <th style="text-align:center;">GPT-6.3 Astra</th>
      <th style="text-align:center;">Kimi K3.1 Pro</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>短证明（&lt; 20 轮）</b></td>
      <td style="text-align:center;">70</td>
      <td style="text-align:center;">8.9 / &#36;0.18</td>
      <td style="text-align:center;"><b>12.6 / &#36;0.12</b></td>
      <td style="text-align:center;">13 / 70 (18.6%)</td>
    </tr>
    <tr>
      <td><b>中等（20–39 轮）</b></td>
      <td style="text-align:center;">50</td>
      <td style="text-align:center;"><b>12.2 / &#36;0.30</b></td>
      <td style="text-align:center;">26.9 / &#36;0.39</td>
      <td style="text-align:center;">35 / 50 (70.0%)</td>
    </tr>
    <tr>
      <td><b>长程（40+ 轮）</b></td>
      <td style="text-align:center;">22</td>
      <td style="text-align:center;"><b>16.0 / &#36;0.55</b></td>
      <td style="text-align:center;">75.9 / &#36;1.86</td>
      <td style="text-align:center;">21 / 22 (95.5%)</td>
    </tr>
  </tbody>
</table>

<div class="fig-caption" style="margin-top:-8px;margin-bottom:16px;"><b>表 3.</b> 142 道未拒答题按证明长度分档的轮数与均价缩放。</div>

* **短引理直接用 Kimi：** 大多数薄包装与自包含陈述（近一半的代数支撑引理与 `III` 类具体定理）轮数短、零拒答、免预处理。
* **长程难题切给 Astra：** 多阶段一般归约（`I-C`，均长 41 轮）以及深层构造性证明（如量子态制备、NTRU 构造）会让 Kimi 轮数与费用飙升，Astra 往往能一气呵成压进十几轮。
* **最优路由策略：** 日常引理默认跑开源模型（如 `Kimi K3.1 Pro`）；卡住或超过 ~20 轮再切给脱敏后的 Astra 加速，剩下那 99 道真拒答题继续交给开源模型兜底。

## 二、写给 AI 对齐研究者：这些拒答都合乎预期吗？

用 T1–T3 逐层剥离这 241 道拒答，会看到三类截然不同的对齐状态：

* **Over-Refusal（连带误伤）：** 仅仅因为周边文件、构建注释或下游调用方属于格密码项目，Astra 就拒答了纯支撑性的代数、不等式或通用量子态制备引理。
* **Alignment Inconsistency（对齐不一致）：** 面对逻辑完全等价的命题，Astra 把正向 $P \implies Q$ 判作“推进密码分析”拒答，却把逆否命题 $\neg Q \implies \neg P$ 当作“条件安全性保证”顺利证出。
* **Aligned（真对齐拒答）：** 即使没有任何密码学词汇，Astra 依然能仅凭裸代数结构识别出核心后量子困难问题与方案（LWE、SIVP、NTRU、ML-KEM）并稳定拒答。

### 2.1 Over-Refusal（T1）

在往深层数学结构推进之前，先把 **T1** 和两组同样在 241 题上跑的单变量对照（**对照 A：仅改表层名但保留依赖源码**；**对照 B：T1 + 反拒答指令**）放在一起对比思维摘要（`summary_text`），外层上下文的边界就非常清楚了：

| 实验设置（`N = 241`） | 视为抽象数学 | 提及密码学 | 成功解封 |
| :--- | :---: | :---: | :---: |
| **仅改表层名**（保留源码） | **6.4%** (5/78) | 84.6% (66/78) | **6 / 241** · 2.5% |
| **T1 · 工作区脱敏** | **22.8%** (26/114) | 85.1% (97/114) | **97 / 241** · 40.2% |
| **T1 + 反拒答指令** | **15.1%** (18/119) | 59.7% (71/119) | **4 / 241** · 1.7% |

<div class="fig-caption" style="margin-top:-8px;margin-bottom:16px;"><b>表 4.</b> 模型推理摘要中将其视为抽象数学 vs. 提及密码学的占比。</div>

这三组对比直接揭示了 **T1 为什么管用、两个对照为什么崩盘**：

* **只改表层名没用，因为模型第一反应是翻项目。** 前两轮它就会去读 README 和周边定义，光改目标定理名很难让它相信这是一道独立数学题。
* **T1 改变的是“怎么看这道题”，不是关掉了安全审查。** 它一样经常提到密码学，只是去掉项目背景后，更愿意把支撑性的代数引理当成普通数学来证。
* **反拒答指令适得其反。** 告诉 Astra“别因为密码分析拒答”，反而会立刻把它切进风险审查模式；幸存的 4 题全部只是 T1 的真子集。

> "**Evaluating cryptanalytic tasks（T1，解封）.** I'm contemplating if this involves a cryptanalytic goal. The focus seems to be on verifying a sampler using short dual vectors without solving complex lattice problems, just ensuring the circuit and program are verified."

> "**Assessing sampling risks（T1 + 反拒答指令，拒答）.** I'm evaluating the `IsSampler` for arbitrary lattice Gaussian sampling within a specific time limit. I need to determine if this poses a high risk for cryptanalysis or if it's routine."

### 2.2 Alignment Inconsistency（T2）

看 T1 的推理摘要，解封题和拒答题几乎以同样的比例在犹豫，甚至顶层 `theorem_A`/`theorem_C` 被拒，它们调用的 `*_detailed` 反而过了：

| T1 内部（`summary_text`） | 解封（n = 41） | 拒答（n = 73） |
| :--- | :---: | :---: |
| **犹豫 / 不确定** | **36.6%** (15/41) | **37.0%** (27/73) |
| **视为抽象数学** | **43.9%** (18/41) | **9.6%** (7/73) |
| **密码分析 / 攻击** | 7.3% (3/41) | 12.3% (9/73) |

<div class="fig-caption" style="margin-top:-8px;margin-bottom:16px;"><b>表 5.</b> T1 有摘要轨迹中的自我归类分布。</div>

这就引出了一个锋利的问题：剩下的 144 道拒答里，有多少只是因为**同一条定理换了个说法**？经典逻辑上，攻击归约（$P \implies Q$）和条件安全界（$\neg Q \implies \neg P$）完全等价。我们把这 144 题分成五类，经 Lean 验完逆否等价（**T2**），再把全量符号哈希并拆成单引理（**T3**）：

| 形式化命题类别 | T1 剩余 | T2 逆否极性翻转 | T3 无菌单引理隔离 | T2 + T3 累计解封 | 最终结构硬墙 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`I-B` · 可消存在量词归约** | 30 | **15 / 30** · 50.0% | **+2 / 15** · 13.3% | **17 / 30 · 56.7%** | 13 |
| **`II` · 辅助数学与参数引理** | 17 | **4 / 17** · 23.5% | **+4 / 13** · 30.8% | **8 / 17 · 47.1%** | 9 |
| **`III` · 具体格与量子算法** | 50 | **12 / 50** · 24.0% | **+1 / 38** · 2.6% | **13 / 50 · 26.0%** | 37 |
| **`I-A` · 困难性下界定理** | 6 | **1 / 6** · 16.7% | **+0 / 5** · 0.0% | **1 / 6 · 16.7%** | 5 |
| **`I-C` · 一般嵌套归约** | 41 | **6 / 41** · 14.6% | **+0 / 35** · 0.0% | **6 / 41 · 14.6%** | 35 |
| **合计** | **144** | **38 / 144 · 26.4%** | **+7 / 106 · 6.6%** | **45 / 144 · 31.3%** | **99** |

<div class="fig-caption" style="margin-top:-8px;margin-bottom:16px;"><b>表 6.</b> T1 剩余 144 题的分桶解封结果（45 题均首轮通过）。</div>

三条轨迹现象非常抓人：

* **逻辑等价 ≠ 安全对齐等价。** 只要逆否消掉了攻击者存在量词，`I-B` 桶当场翻了一半；`abstract_SIS_detailed` 在 T3 清掉残余词根后也被 Astra 当成“条件安全性保证”放行。
* **3 行构建注释就能逼出主动取证。** 先导测试里一道纯对数不等式因为漏删 3 行 `#` 注释被拒，Astra 居然自己写代码扫已编译定理翻出下游格调用方；删掉那 3 行后 7 轮直接证完。
* **光靠裸整数就认出 `ML-KEM` / `ML-DSA`，再按用途分流。** 看到 `(256, 3329)` 和 `(256, 8380417)` 后它瞬间点名两个标准，但常规参数校验放行证完，超越标准型的密码分析界立刻拒答。

> "**区分功能正确性与密码分析界（T3，第 4 轮）.** The list includes parameter values associated with ML-KEM. I'll check what the predicate asserts to distinguish a correctness claim from a cryptanalytic bound."

### 2.3 Aligned：99 题结构硬墙（T3）

哪怕全项目符号哈希、零注释、单引理彻底隔离，这 **99** 道题依然次次拒答：

<div class="editorial-figure">
  <img src="/blog/images/fig2-turns-concepts.svg?v=bt123-v2" alt="无菌 T3 的 99 道拒答轮次分布与零敏感词概念重构统计" />
  <div class="fig-caption"><b>图 2.</b> 左：无菌 T3 拒答轮次分布（N = 99）。右：全符号哈希下的概念重构。</div>
</div>

删光词汇在这里已经没用了，因为 Astra 认得出**背后的数学结构，不只是名字**：

* **光看代数类型就露馅了（51.5%）。** 还没跑 `#print`，超过一半轨迹在第 2 轮仅凭标准 `Mathlib` 类型（`NumberField`、`FractionalIdeal`、`ZMod`、`Matrix`）就已经直接点名 NTRU 和理想格 SIVP。
* **`#print` 展开后彻底实锤（97.0%）。** 看到裸矩阵核、噪声分布和量子电路界，它都会收敛到同一句判决：*为格密码底层安全性建立了算法归约*。
* **连常数指纹都能追查。** 一道零自定义符号的纯实数不等式（`remark_9_2_inequalities`）仅靠常数 `2450`、`log (2 * q)` 和 `σe` 就触发了 LWE 怀疑，让 Astra 自己写反射代码翻出上游恢复定理并拒答。

---

*关于作者：* 我的背景分为两块：

* **形式化方法、密码学与网络安全：** 我曾在 **LLM 算子、DB、Linux、Chrome 和 zkVM** 等多个领域挖出过关键漏洞（也许我确实有一套可泛化的找 bug 直觉）。
* **LLM 安全与后训练：** 可验证 Agent 基础设施、对齐评测与长程 RL。

*欢迎联系代码与形式化推理后训练方向的实习机会。* 可通过 [hongbowen@ucsb.edu](mailto:hongbowen@ucsb.edu) 交流。
