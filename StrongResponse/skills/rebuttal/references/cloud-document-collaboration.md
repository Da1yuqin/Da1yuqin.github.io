<a id="collaboration"></a>
## 3. 用飞书整理回复思路




<a id="collaboration-template-1"></a>
### 飞书 Rebuttal 文档模板

<div class="feishu-source"><div><div style="white-space:pre;">
<span style="background-color:rgba(183,237,177,0.8)">绿色 </span>表示审稿人认为我们好的地方，可以在回复的时候/AC letter 中提一下，帮助他们记忆</div><div><span style="background-color:rgba(186,206,253,0.7)">蓝色</span> 表示写作问题，有余力的时候写清楚怎么改的，没有余力的时候承诺改</div><div><span style="background-color:rgba(255,246,122,0.8)">黄色</span> 是需要重点留意需要补充实验的部分</div><div><span style="background-color:rgb(251,191,188)">红色 </span>是我没看懂的问题/难回答的问题，需要优先处理</div><div><u>下划线 </u>代表理解这个问题需要注意的审稿人原话</div><div><br></div><h1 class="heading-1">TODO</h1><ul class="collaboration-todo"><li><label><input type="checkbox">检查有没有漏答的问题</label></li><li><label><input type="checkbox">核对回复、数据和标注</label></li><li><label><input type="checkbox">修改问题，直到核对无误</label></li><li><label><input type="checkbox">确认中文，再写英文</label></li><li><label><input type="checkbox">让 AI 逐位模拟复审</label></li><li><label><input type="checkbox">人工确认后提交</label></li></ul><h1 class="heading-1">审稿原文</h1>
<p class="lesson-context"><strong>批注</strong> 有几个审稿人写几个。每个审稿人用一样的格式。</p>
<p class="lesson-context">保留原评栏目，按原题号增删。</p>
<h2 class="heading-2">Reviewer [ID]</h2>
<h3 class="heading-3">Paper Summary</h3>
<p>[复制审稿人的原话]</p>
<h3 class="heading-3">Summary Of Strengths</h3>
<p><span style="background-color:rgba(183,237,177,0.8)">[复制审稿人的原话]</span></p>
<h3 class="heading-3">Weaknesses / Questions</h3>
<p><span style="background-color:rgba(186,206,253,0.7)"><strong>W1.</strong> <u>[复制审稿人的原话]</u></span></p>
<p><strong>回复思路</strong> [直接回答，再给依据]</p>
<p><strong>批注</strong> [写清怎么改、改在哪里]</p>
<p><span style="background-color:rgba(255,246,122,0.8)"><strong>W2.</strong> [需要补充实验的问题]</span></p>
<p><strong>回复思路</strong> [现有结果能回答什么]</p>
<p><strong>批注</strong> [补什么实验、比较什么、看什么指标]</p>
<h1 class="heading-1">最终回复</h1><h2 class="heading-2">反驳概要</h2>
<p class="lesson-context">按实际新增工作增删条目。</p>
<p class="lesson-context">初步结果写清范围，无此项则删去。</p>
<pre id="collaboration-openreview-overview" style="white-space:pre;"><code class="language-Markdown">We thank the reviewers for their thoughtful feedback and for recognizing [论文名称] as *“[审稿人的认可原话]”* ([审稿人编号]). We also appreciate their acknowledgement of [认可的具体优点] ([对应审稿人编号]).

The feedback motivated additional experiments and analyses that clarified [主要发现或解释] in the revised manuscript.

**In summary, our rebuttal includes:**

- **[补充实验的主要发现] ([审稿人编号])**: To address [具体关切], we conducted [已完成的实验]. [已核实的结果及适用范围].
- **[补充分析的主要发现] ([审稿人编号])**: We examined [需要解释的现象或替代解释]. [结果如何回应原问题].
- **[稿件修改的要点] ([审稿人编号])**: We clarified [概念、范围或实验设置] and added [已完成的修订及位置].
- **[初步实验的发现] ([审稿人编号])**: Initial results from [实验及评估范围] show [阶段性结果]. [目前能支持的结论].

[概括补充工作支持的具体贡献]. We incorporated [已写入的分析与澄清] into the revised manuscript and shared [仅在逐位回复中报告的初步结果] in our individual responses. We sincerely thank the reviewers for their thoughtful feedback, which helped us improve our work.</code></pre><h2 class="heading-2">To Reviewer [ID]</h2><p class="lesson-context">按原题号增删问题，删去不适用的段落。</p><p class="lesson-context">先认可具体观点，再说据此做了什么。</p><p class="lesson-context">Revision. 句只写真实修改或明确承诺。</p><p class="lesson-context">修订正文含位置，不超过 20 个英文词。</p><pre id="collaboration-openreview-rebuttal" style="white-space:pre;"><code class="language-Markdown">Thank you for recognizing “[审稿人肯定的原话]”. We address your points below:

---

&gt;**W1. [复制审稿人的原话]**

**[一句话直接回答]** [解释定义、原因或操作，给出必要范围及出处。]

$\textcolor{green}{\text{Revision.}}$ We will clarify [具体改动] in sec. [X], L[x]–L[y].

&gt;**W2. [复制审稿人的原话]**

We agree that [审稿人提出的具体观点]. Following the reviewer&#x27;s suggestion, we conducted [已完成的实验或分析] to test [具体关切]. **[定性回答]** [说明比较范围和固定条件。] The table below compares [比较对象] on [指标].

| Setting | [指标及单位] | [样本数或分母] | Source |
|---|---|---|---|
| [对照设置] | [核实后的结果] | [实际数量] | [表号或节号] |
| [实验设置] | [核实后的结果] | [实际数量] | [表号或节号] |

- **[最多六词的直接结论]**: [紧接支持结论的数字、对照与分母，并说明如何回应原问题。]

$\textcolor{green}{\text{Revision.}}$ We will add [具体改动] in sec. [X], L[x]–L[y].

---

We sincerely thank the reviewer for their constructive feedback and for the opportunity to further strengthen the empirical evaluation and argumentation of our paper. We hope that our responses adequately address the concerns raised and would welcome further discussion of any remaining questions or concerns.</code></pre><h2 class="heading-2">AC letter</h2><p class="lesson-context">按实际读者调整称呼，缺失评分则删去。</p><p class="lesson-context">只填真实记录，提交时核对私密读者。</p><pre id="collaboration-openreview-ac" style="white-space:pre;"><code class="language-Markdown">Dear Area Chairs, Senior Area Chairs, and Program Chairs,

Thank you for overseeing our submission and the review discussion. [这里概括真实讨论进展、明确认可及实际改分。]

[这里写有原评支持的亮点。] Reviewer [ID] described [认可的具体内容] as ***“[审稿人的原话]”***. The main concerns focused on [核心关切]. We addressed these through [已完成的实验、分析或修改].

[如有必要，填写评分、Confidence 与评审内容之间的相关事实。]

---

**Reviewer [ID] (Overall [现评分], Confidence [置信度])** [填写真实讨论状态或评分变化。] The reviewer asked [具体问题]. We [已完成的直接回应], showing **[关键结果及其适用范围]** ([对应回复题号或证据位置]). [填写代码或数据的真实开放状态。]

---

[这里概括有记录支持的讨论结果、关键证据与具体贡献。] We trust the Area Chairs to weigh the evidence accordingly.</code></pre><h1 class="heading-1">Rebuttal 初稿</h1><h2 class="heading-2">Reviewer [ID]</h2><h3 class="heading-3"><span style="background-color:rgba(186,206,253,0.7)">W1. [复制审稿人的原话]</span></h3><div>[直接结论与必要解释]</div><div>[证据及出处]</div><h3 class="heading-3"><span style="background-color:rgba(255,246,122,0.8)">W2. [需要补充实验的问题]</span></h3><div>[验证目标、实验动作和比较范围]</div><div>[下表比较什么]</div><table style="border-collapse:collapse;"><thead><tr><th>比较设置</th><th>已核实结果</th><th>样本数或分母</th><th>出处</th></tr></thead><tbody><tr><td>[对照设置]</td><td>[结果与单位]</td><td>[实际数量]</td><td>[原始记录位置]</td></tr><tr><td>[实验设置]</td><td>[结果与单位]</td><td>[实际数量]</td><td>[原始记录位置]</td></tr></tbody></table><ul><li><strong>[直接结论]</strong>：[支持结论的数字与解释]</li></ul><div>[具体修订与核实后的稿件位置]</div><h1 class="heading-1">Drafts</h1><div>[暂存备选表述与待核事项]</div></div></div>

---

Da1yuqin / [StrongResponse](https://da1yuqin.github.io/StrongResponse/)，[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。转载请保留署名、出处及许可，改写注明改动。
