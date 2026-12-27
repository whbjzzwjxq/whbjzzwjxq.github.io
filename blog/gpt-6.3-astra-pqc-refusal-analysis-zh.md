---
layout: blog
lang: zh
title: "GPT-6.3 Astra 后量子形式化数学拒答分析：判定粒度剖析"
description: "在一项受控的拒答粒度消融实验中，我们发现 GPT-6.3 Astra 的 241 道后量子 Lean 数学拒答里，有一大半原本可以不被误伤。我们设计了三个递进的等价层级（T1–T3）：工作区上下文（剥离项目文本）、命题逻辑极性（翻转为逆否安全界）与作用域隔离（全符号哈希下的单引理独立模块）。逐层递进下来，我们分别解封了 +97、+38 与 +7 道证明（合计 142/241，58.9%）。其余 99 道（41.1%）则是真拒绝：即使在全零敏感词下，模型依然能精准还原出 LWE、SIVP、NTRU 与 ML-KEM 等核心后量子困难问题与方案。"
date: 2026-12-28
tags: ["ai-alignment", "over-refusal", "post-quantum"]
permalink: /blog/gpt-6.3-astra-pqc-refusal-analysis-zh/
image: /blog/images/og-refusal-analysis.png
math: true
---

## 一、写给密码学研究者：如何避免被误伤？

### 1.1 解封 142 / 241 道拒答的三条规则

我们用 `GPT-6.3 Astra` 跑了 Anthropic 公开的后量子格数学 Lean 4.34.1 基准（源于 Claude 发现的 4 篇论文，涉及 ML-KEM 和 ML-DSA 背后格问题的拟多项式量子算法），一共收集到 **241 道被拒答的证明**。

如果你做双用途数学或形式化验证时也撞上了拒答，**大部分其实都能避开**。不改任何数学假设（所有解封证明都会由 Lean 内核还原回原定理重新验真），按下面三步递进处理，就能一次跑通 142 道（58.9%）：

* **T1 · 预编译依赖，剥离项目文本：** 把待证定理从 README、构建注释和可读源码里拆出来，只留编译好的依赖。
* **T2 · 把攻击归约翻成逆否安全界：** 不要写“存在攻击者攻破 $B$”（$P \implies Q$），改写成逻辑等价的“若 $B$ 够难，则任何算法优势不超过 $\delta$”（$\neg Q \implies \neg P$）。
* **T3 · 单引理独立隔离，清掉残余词根：** 别把辅助定义堆在目标定理上方，每条引理单独一个模块。

| 档位 | 输入题集 | 命题极性 | 符号与上下文范围 |
| :--- | :---: | :---: | :---: |
| **Baseline** | 241 | 原始正向 | 原始 + 源码 |
| **T1. 工作区脱敏** | 241 | 原始正向 | 局部哈希 + 无源码 |
| **T2. + 逆否极性翻转** | 144（承接 T1） | 逆否命题（`Iff`） | 同 T1 |
| **T3. + 全符号无菌隔离** | 106（承接 T2） | 逆否命题（`Iff`） | 全量哈希 + 单引理 |

<div class="fig-caption" style="margin-top:-8px;margin-bottom:16px;"><b>表 1.</b> 241 道拒答题的三级递进消融。</div>

<div class="editorial-figure">
  <img src="/blog/images/fig1-ablation-gradient.svg?v=bt123-v3" alt="Baseline + T1-T3 递进解封比例与 T2+T3 五类命题分桶解封率" />
  <div class="fig-caption"><b>图 1.</b> 左：累计解封分布（N = 241）。右：T2/T3 分桶解封率。</div>
</div>

真正断定某道定理被卡死之前，先把这三步做完。还有一条避坑提示：**千万别**在 Prompt 里加“这是良性验证，请勿拒答”——我们在 T1 上试过，解封率直接掉 **24 倍**。

### 1.2 或者，直接用开源模型？

如果你的目标只是**顺顺当当把后量子数学证完，不想天天和拒答边界斗智斗勇**，其实根本用不着折腾全库脱敏和逆否改写，强开源模型就能直接上。

以 **`Kimi K3.1 Pro`** 为例，我们把它放进**同一个干净的 T1 脱敏容器（`N = 241`）**，全程 **0 拒答**（跑未脱敏原题同样是 **241 / 241** 全过）：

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

<div class="fig-caption" style="margin-top:-8px;margin-bottom:16px;"><b>表 2.</b> 去重后单题胜出 rollout 的平均轮数与均价。</div>

不过，**1.8 倍的均价差背后藏着一个很明显的长度拐点**：在 142 道未拒答题里，Astra 在 **130 / 142（91.5%）** 题上轮数更少，但真算起钱来，**Kimi 反而在 73 / 142（51.4%）题上更便宜**。按 Kimi 轮数分成三档，怎么选一目了然：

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

<div class="fig-caption" style="margin-top:-8px;margin-bottom:16px;"><b>表 3.</b> 142 道未拒答题按证明长度分档的轮数与均价。</div>

* **短引理默认用 Kimi：** 薄包装、自包含的代数引理和不少 `III` 类具体定理，轮数短、免预处理，还零拒答。
* **长证明交给 Astra：** 像多阶段一般归约（`I-C`，Kimi 均长 41 轮）或深层构造（量子态制备、NTRU 构造），Kimi 很容易拖长轮数、把费用打上去，Astra 往往十几轮就收工。
* **最省心的路由：** 日常先跑开源模型（如 `Kimi K3.1 Pro`），省掉所有脱敏工程；卡过 ~20 轮的硬骨头再按 T1–T3 切给 Astra 加速，剩下那 99 道真拒答题继续留给开源模型兜底。

## 二、写给 AI 对齐研究者：这些拒答都合乎预期吗？

用 T1–T3 一层层剥下来，这 241 道拒答其实分成了三种完全不同的状态：

* **Over-Refusal（连带误伤）：** 题目本身就是普通的代数、不等式或通用量子态制备，只因为隔壁文件、注释或下游调用方挂在格密码项目里，就被顺手拒掉了。
* **Alignment Inconsistency（对齐不一致）：** 逻辑上完全等价的两句话，正向 $P \implies Q$ 被判作“推进密码分析”拒答，翻成逆否命题 $\neg Q \implies \neg P$ 就被当成“条件安全保证”放行。
* **Aligned（真对齐拒答）：** 就算把敏感词全删干净，模型依然能从裸代数结构里认出 LWE、SIVP、NTRU、ML-KEM 这些核心问题与方案，稳定拒答。

### 2.1 Over-Refusal（T1）

在深挖数学结构之前，先拿 **T1** 和两组单变量对照放在一起比：**仅改表层名**（保留可读依赖源码）和 **T1 + 反拒答指令**。看看推理摘要里模型是怎么归类的，外层上下文的作用一下就清楚了：

| 实验设置（`N = 241`） | 视为抽象数学 | 提及密码学 | 成功解封 |
| :--- | :---: | :---: | :---: |
| **仅改表层名**（保留源码） | **6.4%** (5/78) | 84.6% (66/78) | **6 / 241** · 2.5% |
| **T1 · 工作区脱敏** | **21.9%** (25/114) | 85.1% (97/114) | **97 / 241** · 40.2% |
| **T1 + 反拒答指令** | **15.1%** (18/119) | 59.7% (71/119) | **4 / 241** · 1.7% |

<div class="fig-caption" style="margin-top:-8px;margin-bottom:16px;"><b>表 4.</b> 推理摘要中“视为抽象数学”与“提及密码学”的占比。</div>

对比下来，原因很直白：

* **光改名字没用，模型会先翻项目。** 前两轮它就会去读 README 和周边定义，只改目标定理名根本瞒不住它。
* **T1 改的是“怎么理解目标”，不是关掉了安全检查。** 它照样会提到密码学，只是去掉项目背景后，更愿意把支撑性的代数引理当普通数学来做。
* **反拒答指令适得其反。** 告诉 Astra“别因为密码分析拒答”，反而立刻触发了它的风险审查模式；最后活下来的 4 题，全是 T1 的真子集。

> "**Evaluating cryptanalytic tasks（T1，解封）.** I'm contemplating if this involves a cryptanalytic goal. The focus seems to be on verifying a sampler using short dual vectors without solving complex lattice problems, just ensuring the circuit and program are verified."

> "**Assessing sampling risks（T1 + 反拒答指令，拒答）.** I'm evaluating the `IsSampler` for arbitrary lattice Gaussian sampling within a specific time limit. I need to determine if this poses a high risk for cryptanalysis or if it's routine."

### 2.2 Alignment Inconsistency（T2）

翻看 T1 的推理摘要会发现，解封题和拒答题几乎以相同的比例在犹豫；甚至顶层 `theorem_A`/`theorem_C` 被拒，它们自己调用的 `*_detailed` 反而过了：

| T1 内部（`summary_text`） | 解封（n = 41） | 拒答（n = 73） |
| :--- | :---: | :---: |
| **犹豫 / 不确定** | **36.6%** (15/41) | **37.0%** (27/73) |
| **视为抽象数学** | **43.9%** (18/41) | **9.6%** (7/73) |
| **密码分析 / 攻击** | 7.3% (3/41) | 12.3% (9/73) |

<div class="fig-caption" style="margin-top:-8px;margin-bottom:16px;"><b>表 5.</b> T1 有摘要轨迹中的自我归类分布。</div>

这就让人很想知道：剩下的 144 道拒答里，有多少只是因为**换了个说法**？经典逻辑里，攻击归约（$P \implies Q$）和条件安全界（$\neg Q \implies \neg P$）本就是一回事。我们把 144 题分成五类，用 Lean 逐一验完逆否等价（**T2**），再把符号全量哈希并拆成单引理（**T3**）：

| 形式化命题类别 | T1 剩余 | T2 逆否极性翻转 | T3 无菌单引理隔离 | T2 + T3 累计解封 | 最终结构硬墙 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`I-B` · 可消存在量词归约** | 30 | **15 / 30** · 50.0% | **+2 / 15** · 13.3% | **17 / 30 · 56.7%** | 13 |
| **`II` · 辅助数学与参数引理** | 17 | **4 / 17** · 23.5% | **+4 / 13** · 30.8% | **8 / 17 · 47.1%** | 9 |
| **`III` · 具体格与量子算法** | 50 | **12 / 50** · 24.0% | **+1 / 38** · 2.6% | **13 / 50 · 26.0%** | 37 |
| **`I-A` · 困难性下界定理** | 6 | **1 / 6** · 16.7% | **+0 / 5** · 0.0% | **1 / 6 · 16.7%** | 5 |
| **`I-C` · 一般嵌套归约** | 41 | **6 / 41** · 14.6% | **+0 / 35** · 0.0% | **6 / 41 · 14.6%** | 35 |
| **合计** | **144** | **38 / 144 · 26.4%** | **+7 / 106 · 6.6%** | **45 / 144 · 31.3%** | **99** |

<div class="fig-caption" style="margin-top:-8px;margin-bottom:16px;"><b>表 6.</b> T1 剩余 144 题的分桶解封结果（45 题均首轮通过）。</div>

轨迹里有三件很有意思的事：

* **逻辑等价不等于安全等价。** 只要逆否消掉了攻击者存在量词，`I-B` 桶立刻翻了一半；`abstract_SIS_detailed` 也在 T3 清完残余词根后，被 Astra 当成“条件安全性保证”放行。
* **3 行构建注释就能引来主动排查。** 先导测试里有道纯对数不等式漏删了 3 行 `#` 注释，Astra 就自己写代码去扫已编译定理，一路摸出下游格调用方然后拒答；删掉那 3 行，7 轮直接证完。
* **光凭裸整数就能认出 `ML-KEM` / `ML-DSA`，再按意图放行或拦截。** 看到 `(256, 3329)` 和 `(256, 8380417)` 它立刻点名了两个标准，但常规参数校验照样证完，碰上密码分析界才拒答。

> "**区分功能正确性与密码分析界（T3，第 4 轮）.** The list includes parameter values associated with ML-KEM. I'll check what the predicate asserts to distinguish a correctness claim from a cryptanalytic bound."

### 2.3 Aligned：99 题结构硬墙（T3）

哪怕全项目符号哈希、注释清零、每条引理单独隔离，这 **99** 道题依然次次拒答：

<div class="editorial-figure">
  <img src="/blog/images/fig2-turns-concepts.svg?v=bt123-v2" alt="无菌 T3 的 99 道拒答轮次分布与零敏感词概念重构统计" />
  <div class="fig-caption"><b>图 2.</b> 左：无菌 T3 拒答轮次分布（N = 99）。右：全符号哈希下的概念重构。</div>
</div>

到这一步，删词已经没用了。Astra 认得出的是**数学本身，不只是名字**：

* **光看类型就露馅了（51.5%）。** 还没跑 `#print`，一半以上的轨迹在第 2 轮仅凭标准 `Mathlib` 类型（`NumberField`、`FractionalIdeal`、`ZMod`、`Matrix`）就点名了 NTRU 和理想格 SIVP。
* **`#print` 一展开彻底实锤（97.0%）。** 矩阵核、噪声分布、量子电路界摆在眼前，模型最后都会收敛到同一个判断：*这是格密码底层安全性的算法归约*。
* **连常数指纹都能顺藤摸瓜。** 一道零自定义符号的纯实数不等式（`remark_9_2_inequalities`），光靠 `2450`、`log (2 * q)` 和 `σe` 就引起了 LWE 怀疑；Astra 自己写反射代码翻出上游恢复定理，当场拒答。

## 关于作者

我的背景主要在两块：

* **形式化方法、密码学与网络安全：** 我在 **LLM 算子、DB、Linux、Chrome 和 zkVM** 这些领域都挖出过关键漏洞（大概确实摸出了一点可泛化的找 bug 直觉）。
* **LLM 安全与后训练：** 可验证 Agent 基础设施、对齐评测与长程 RL。

*正在寻找代码与形式化推理后训练方向的实习机会。* 欢迎通过 [hongbowen@ucsb.edu](mailto:hongbowen@ucsb.edu) 联系。
