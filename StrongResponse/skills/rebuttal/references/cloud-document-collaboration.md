<a id="collaboration"></a>
## 3. 用飞书整理回复思路

打开模板，先把原评贴进飞书，再把自己想怎么答写在对应问题下。文档开头的 TODO 就是从看原评到核对英文的顺序。


<a id="collaboration-template-1"></a>
### 飞书 Rebuttal 文档模板

<h4>［论文简称］Rebuttal</h4>
<h4>TODO</h4>
<ol>
<li>贴入完整原评，按审稿人整理。保留原栏目和题号，标出审稿人认可的点和需要回答的每个问题。</li>
<li>在问题下写自己的答复思路。先写想给的结论和已有出处，再在对应位置记下待核数据或待补实验。</li>
<li>把原题、思路和证据给 GPT，逐项核验。确定口径后，在 Rebuttal 初稿里先写中文。已完成的结果放在原题下，待确认事项留在 TODO。</li>
<li>确认中文后，按原题号同步英文到「最终回复」，每位审稿人各放一份。等答复齐备后补 AC letter。</li>
<li>让 GPT 按各位审稿人的原评检查最终回复。自己核对检查意见，决定采纳哪些，再修对应段落。</li>
</ol>
<h4>审稿原文</h4>
<h5>Reviewer ［ID］</h5>
<p><strong>Strengths</strong></p>
<blockquote><span style="background-color:rgba(183,237,177,.8);color:#182027">［粘贴审稿人认可的原话］</span></blockquote>
<p><strong>Weaknesses / Questions</strong></p>
<blockquote><span class="question-highlight" style="background-color:rgba(186,206,253,.8);color:#182027"><strong>W1.</strong> ［粘贴问题原话，<u>标出限定范围的词</u>］</span></blockquote>
<p><span style="background-color:#e6d7fa;color:#182027"><strong>我的思路</strong> ［直接结论］。依据见［节、表或原始结果］。</span></p>
<blockquote><span class="question-highlight" style="background-color:rgba(255,246,122,.8);color:#182027"><strong>W2.</strong> ［粘贴需要核验或补实验的原话］</span></blockquote>
<p><span style="background-color:#e6d7fa;color:#182027"><strong>我的思路</strong> 先核对［比较对象、指标和数据来源］，再决定要补什么。</span></p>
<p><strong>批注示例</strong> 这两组分母一样吗？请用原始数据复算，回在这条批注下。</p>
<h4>最终回复</h4>
<h5>To Reviewer ［ID］</h5>
<p>［放入与已确认中文一致的英文回复。每位审稿人各有一个栏目。］</p>
<h5>AC letter</h5>
<p>［逐位回复确认后，汇总各位审稿人的核心关切、真实讨论状态和已经提供的证据。］</p>
<h4>Rebuttal 初稿</h4>
<div class="collaboration-draft">
<h5>Response to Reviewer ［ID］</h5>
<h6><span class="question-highlight" style="background-color:rgba(186,206,253,.8);color:#182027">W1. ［沿用原问题与高亮］</span></h6>
<p>［一句话给出中文结论，再说明可核实的依据。］</p>
<h6><span class="question-highlight" style="background-color:rgba(255,246,122,.8);color:#182027">W2. ［沿用原问题与高亮］</span></h6>
<p>［先答已有结果支持的部分。］</p>
<div class="organization-table-wrap"><table class="organization-table"><thead><tr><th scope="col">比较条件</th><th scope="col">结果与分母</th><th scope="col">来源</th></tr></thead><tbody><tr><td>［对照与实验设置］</td><td>［核实后的数值和单位］</td><td>［结果表或原始记录］</td></tr></tbody></table></div>
<p><span style="background-color:rgba(255,246,122,.8);color:#182027">［待核验或待补实验］</span> ［用什么数据、比较什么、待确认的问题］。</p>
<h6>合并问题</h6>
<p>［原题号与原问题］放入［哪一题的哪一句］。</p>
</div>
<h4>Drafts</h4>
<p>［暂存备选表述和还在核对的结果。］</p>

<a id="collaboration-template-2"></a>
### 怎么和 GPT 交互

<h4>1. 对照原评，检查我漏了什么</h4>
<blockquote>读「审稿原文」和我写在题下的思路。按审稿人和原题号标出每个问题，列出已有证据的具体位置、还缺的证据，以及同一句里被漏掉的追问。把待核事项填到 TODO。</blockquote>
<h4>2. 核验后微调中文</h4>
<blockquote>刷新飞书，读原批注和下面的新跟帖。先回原批注核对我问的数据、分子分母和出处。等我确认后，只改对应中文句子。我的原句、标题和加粗照留。纯修改完成后，在原线程只回「已处理」。</blockquote>
<h4>3. 同步英文</h4>
<blockquote>按我确认的中文逐题同步英文，每位审稿人单独写。保留编号、结论、例子、数据和证据范围。复查两版相应段落的数字和分母。</blockquote>
<h4>4. 代入审稿人复读</h4>
<blockquote>逐位读原评和最终回复，检查有没有漏答、首句能否给出结论，以及实验是否支持主张。说明模拟涨分意愿。如果还不愿涨分，写明最低需要补什么。把意见留在对应句子的批注中，等我确认。</blockquote>

---

Da1yuqin / [StrongResponse](https://da1yuqin.github.io/StrongResponse/)，[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。转载请保留署名、出处及许可，改写注明改动。
