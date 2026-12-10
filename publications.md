---
layout: page2
title: Publications
permalink: /publications/
---

<p class="publication-corrections-note">
  <strong>Science advances through correction.</strong>
  I use AI-assisted review to revisit my published work and share proposed corrections as they become available.
  Links marked ✦ lead to unofficial AI-assisted corrections with documented changes and review status.
  The Lean wordmark links to formalizations of selected results and examples.
  See the <a href="https://github.com/snu-causality-lab/open-causal-science/blob/main/docs/errata.md" style="color: inherit; text-decoration: underline">Open Causal Science index</a> for the sources, assumptions, and proofs.
</p>

## Research Overview
  
My research explores the intersection of **causal inference** and **machine learning** to build robust, explainable, and fair AI systems. Our work is frequently published in top AI/ML venues such as NeurIPS, ICML, AAAI, UAI, and AISTATS.

[[Google Scholar](https://scholar.google.com/citations?hl=en&user=hsxjzdkAAAAJ&view_op=list_works&sortby=pubdate)], 
[[Openreview Profile](https://openreview.net/profile?id=~Sanghack_Lee1)]



Our core research themes include:
<ul style="margin-bottom: 0;">
  <li style="margin-bottom: 0.1em;"><strong>Identifiability &amp; Transportability</strong> <span class="pub-tag tag-id">ID</span> <span class="pub-tag tag-tr">TR</span> : Generalizing causal effect estimations across heterogeneous environments.</li>
  <li style="margin-bottom: 0.1em;"><strong>Causal Decision-Making</strong> <span class="pub-tag tag-dm">DM</span> : Utilizing causality as a first principle to optimize actions under uncertainty.</li>
  <li style="margin-bottom: 0.1em;"><strong>Causal Machine Learning</strong> <span class="pub-tag tag-cml">CML</span> : Developing causal representation learning and causality-inspired AI models.</li>
  <li style="margin-bottom: 0.1em;"><strong>Causal Discovery</strong> <span class="pub-tag tag-cd">CD</span> <span class="pub-tag tag-rel">REL</span> : Recovering underlying causal graphs from complex, observational, or relational data.</li>
</ul>

<!--My collaborators and I have published papers in AI and ML conferences (e.g., UAI, NeurIPS, ICML, AAAI, AISTATS).
Within the scope of causal inference, we investigated the problem of **causal effect identifiability** <span class="pub-tag tag-id">ID</span> allowing causal inference engines to take more diverse sets of data. In parallel, we also studied on the identifiability problem for heterogeneous domains (similar to the underlying ideas of domain adaptation or transfer learning in ML) called **transportability** <span class="pub-tag tag-tr">TR</span>. We also pursue research on **decision-making** <span class="pub-tag tag-dm">DM</span> where causality serves as the first principle to solve the problem.
During my PhD study, I mostly spent time on understanding causal discovery from **relational data** <span class="pub-tag tag-rel">REL</span> such as relational conditional independence, relational Markov equivalence classes, relational causal discovery algorithms both theoretical and practical. Recently, I am interested in the intersection of causality and machine learning <span class="pub-tag tag-cml">CML</span> (e.g., causal representation learning) and <span class="pub-tag tag-cd">CD</span> causal discovery.
-->

<!--**Collaborators**: [Juan D. Correa](http://jdcorrea.me), [Aria Khademi](https://sites.psu.edu/khademi/), [Elias Bareinboim](https://causalai.net), [Vasant Honavar](https://faculty.ist.psu.edu/vhonavar/index.htm)
-->




<p style="margin-bottom:1.25cm;"></p>
<!--
### Working Topics
- Unit Selection Prediction
- Mitigating Popularity bias in Recommender Systems
- Counterfactual Recommender Systems
- Representation Learning for Temporal Causal Discovery 
- LLM-Guided Temporal Causal Discovery (Juhyeon+, _submitted_)
- Citation for Retrieval Augmented Generation (Juhyeon+, _submitted_)
- Representation Learning for Instrumental Variables (Jung Soo+, _submitted_)
- Regularized Synthetic Control (Yeodong, Jeongsup, Inwoo)
- Causality-inspired Domain Generalization (Dong Kyu, Inwoo)
- Sequential Adjustment Criterion (YJ, Minwoo)
-->


<div class="pub-filters">
  <button class="pub-filter-btn active" data-filter="ALL">All</button>
  <button class="pub-filter-btn" data-filter="ID">ID</button>
  <button class="pub-filter-btn" data-filter="TR">TR</button>
  <button class="pub-filter-btn" data-filter="DM">DM</button>
  <button class="pub-filter-btn" data-filter="REL">REL</button>
  <button class="pub-filter-btn" data-filter="CD">CD</button>
  <button class="pub-filter-btn" data-filter="CML">CML</button>
</div>

<script>
document.addEventListener("DOMContentLoaded", function() {
  const filterBtns = document.querySelectorAll('.pub-filter-btn');
  const tags = document.querySelectorAll('.pub-tag');
  const pubItems = new Set();
  
  tags.forEach(tag => {
    const container = tag.closest('p, li');
    if (container && tag.closest('.pub-filters') === null) {
        if (!container.textContent.includes("My research explores") && !container.textContent.includes("I am an Associate Professor")) {
            pubItems.add(container);
        }
    }
  });

  // Get all year headings (h4) to hide/show them
  const yearHeadings = document.querySelectorAll('h4, h3:nth-of-type(n+3)'); // h3 for "before 2020", "Workshops" etc. Maybe just specifically target the year headers. Let's find all headers after pub-filters.
  const allHeadings = Array.from(document.querySelectorAll('h3, h4')).filter(h => {
    // only keep headers that come after the filters div
    const filtersDiv = document.querySelector('.pub-filters');
    return h.compareDocumentPosition(filtersDiv) & Node.DOCUMENT_POSITION_PRECEDING;
  });

  filterBtns.forEach(btn => {
    btn.addEventListener('click', () => {
      filterBtns.forEach(b => b.classList.remove('active'));
      btn.classList.add('active');

      const filter = btn.getAttribute('data-filter');

      // 1. Show/hide items
      pubItems.forEach(item => {
        if (filter === 'ALL') {
          item.style.display = '';
        } else {
          const itemTags = Array.from(item.querySelectorAll('.pub-tag')).map(t => t.innerText.trim());
          if (itemTags.includes(filter)) {
            item.style.display = '';
          } else {
            item.style.display = 'none';
          }
        }
      });

      // 2. Hide/show headings based on filter
      if (filter === 'ALL') {
         allHeadings.forEach(h => {
             h.style.display = '';
             // Also show the spacing divs right before them
             if (h.previousElementSibling && h.previousElementSibling.tagName === 'DIV' && h.previousElementSibling.style.marginTop) {
                 h.previousElementSibling.style.display = '';
             }
         });
      } else {
         allHeadings.forEach(h => {
             h.style.display = 'none';
             if (h.previousElementSibling && h.previousElementSibling.tagName === 'DIV' && h.previousElementSibling.style.marginTop) {
                 h.previousElementSibling.style.display = 'none';
             }
         });
      }
    });
  });
});
</script>

### Preprints

<span class="pub-tag tag-tr">TR</span>
<span class="pub-tag tag-dm">DM</span> Generalizing Causal Decision-Making: Markov Equivalence, Transportability and Counterfactuals \[[arXiv](https://arxiv.org/abs/2611.14066), <a href="https://github.com/snu-causality-lab/open-causal-science/blob/4f79d7207d4f18a040e50239f96680d6351dc0d7/analysis/ctf-scb/README.md#structural-results" aria-label="Lean proofs for Sections 6.2–6.5 of Generalizing Causal Decision-Making, arXiv v1" title="Lean proofs for Sections 6.2–6.5 of arXiv v1"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br>
Min Woo Park, **Sanghack Lee**<br>

<span class="pub-tag tag-dm">DM</span>
 An Introduction to Causal Reinforcement Learning [\[preprint\]](https://causalai.net/r65.pdf)<br>
Elias Bareinboim, Junzhe Zhang, **Sanghack Lee**<br>





<!--
Can We Utilize Pre-trained Language Models within Causal Discovery Algorithms? [\[arXiv\]](https://arxiv.org/abs/2311.11212)<br>
Chanhui Lee, Juhyeon Kim, Yongjun Jeong, Juhyun Lyu, Junghee Kim, Sangmin Lee, Sangjun Han, Hyeokjun Choe, Soyeon Park, Woohyung Lim, Sungbin Lim, **Sanghack Lee**<br>
-->

### Published Papers

\* for joint first authorship or corresponding author

<div style="margin-top: 1.25em;"></div>
#### 2027

<span class="pub-tag tag-dm">DM</span> Causal Imitation Learning under Realizable Counterfactual Actions<br>
Yeahoon Kwon, Yesong Choe, **Sanghack Lee**<br>
AAAI 2027 <span style="font-size:16px;color:gray;">(to appear)</span><br>

<div style="margin-top: 1.25em;"></div>
#### 2026

<span class="pub-tag tag-ml">ML</span> Decomposing Conformal Uncertainty: Calibration- and Instance-Driven Feature Attribution \[<a href="https://github.com/snu-causality-lab/open-causal-science/blob/b7a68c2528397e69b8c7d40ab5a42609b28f908f/docs/papers/cho-et-al-2026-conformal-shapley.md#two-game-decomposition" aria-label="Lean proofs for selected Conformal Uncertainty results" title="Lean proofs of Theorem 1 and finite attribution identities"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br>
Sangyeon Cho, Minyoung Cho, Jungsoo Kim, Sujeong Oh, **Sanghack Lee**\*<br>
NeurIPS 2026 <span style="font-size:16px;color:gray;">(to appear)</span> <span style="font-size:16px;color:gray;">(previously, EIML workshop at ICML 2026 [\[poster\]](/assets/2026-ICML-EIML-two-uncertainties-poster.pdf))</span><br>


<span class="pub-tag tag-id">ID</span> Event-Time Regression Discontinuity for Biomedical Data: LATT Estimation and Covariate Distribution Tests \[<a href="https://github.com/snu-causality-lab/open-causal-science/blob/43d8412c88cb6e2cd0befe1b16c33a5d4d171d00/docs/papers/choe-et-al-2026-event-time-rd.md" aria-label="Lean checks for Event-Time Regression Discontinuity for Biomedical Data: LATT Estimation and Covariate Distribution Tests" title="Lean proofs and verification scope"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br>
Yesong Choe\*, Yeahoon Kwon\*, Minjung Kho, Seunggeun Lee, **Sanghack Lee**\*<br>
American Journal of Epidemiology 2026<br>


<span class="pub-tag tag-cd">CD</span> Don't Test What You Can Deduce: Causal Discovery with Logical Inference \[[paper (revised)](/assets/2026-UAI-dfpc-paper-2026-09-14.pdf), [code](https://github.com/snu-causality-lab/DF-PC), [poster](/assets/2026-UAI-dfpc-poster.pdf), <a href="https://github.com/snu-causality-lab/open-causal-science/blob/4f79d7207d4f18a040e50239f96680d6351dc0d7/docs/errata-reviews/df-pc-revision.md" aria-label="Lean checks for selected results from Don&#x27;t Test What You Can Deduce" title="Lean proofs and verification scope"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br>
Jonghwan Kim, **Sanghack Lee**\*<br>
UAI 2026, <font color="#e41a1c">Oral</font><br>


<span class="pub-tag tag-id">ID</span> Canonical Domain Reduction for Partial Counterfactual Identification \[[paper](/assets/2026-UAI-canonical-domain-reduction-paper.pdf), [poster](/assets/2026-UAI-canonical-domain-reduction-poster.pdf), <a href="https://github.com/snu-causality-lab/open-causal-science/blob/b7a68c2528397e69b8c7d40ab5a42609b28f908f/docs/papers/choe-kwon-park-lee-2026-canonical-domain-reduction.md#proposition-31--constraint-aware-reduction-preserves-sharp-bounds" aria-label="Lean proof of Proposition 3.1 for Canonical Domain Reduction" title="Lean proof of Proposition 3.1 on sharp bounds"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br>
Yesong Choe, Yeahoon Kwon\*, Min Woo Park\*, **Sanghack Lee**\*<br>
UAI 2026<br>


<span class="pub-tag tag-id">ID</span>
<span class="pub-tag tag-dm">DM</span> Beyond Bounds: Quantifying the Probability of Counterfactual Fairness \[[paper](/assets/2026-UAI-counterfactual-fairness-paper.pdf), [poster](/assets/2026-UAI-counterfactual-fairness-poster.pdf), <a href="https://github.com/snu-causality-lab/open-causal-science/blob/4f79d7207d4f18a040e50239f96680d6351dc0d7/docs/papers/kim-cho-lee-2026-beyond-bounds.md" aria-label="Lean proofs of selected Beyond Bounds results" title="Lean proofs of Lemmas 2 and 4 and Proposition 3"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br>
Taehan Kim, Minyoung Cho, **Sanghack Lee**\*<br>
UAI 2026<br>


<span class="pub-tag tag-tr">TR</span>
<span class="pub-tag tag-dm">DM</span> On Transportability for Structural Causal Bandits \[[paper](/assets/2026-UAI-scb-transportability-paper.pdf), [poster](/assets/2026-UAI-scb-transportability-poster.pdf), <a href="https://github.com/snu-causality-lab/open-causal-science/blob/b7a68c2528397e69b8c7d40ab5a42609b28f908f/docs/papers/park-lee-2026-scb-transportability.md#partial-transportability-bounds" aria-label="Lean proofs for selected results in On Transportability for Structural Causal Bandits" title="Lean proofs of partial transport bounds and projected POMIS minimality"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br>
Min Woo Park, **Sanghack Lee**\*<br>
UAI 2026<br>


<span class="pub-tag tag-cml">CML</span> Estimating Interventional Outcomes over Time with Causal Normalizing Flow \[[paper](/assets/2026-UAI-tscnf-paper.pdf), [poster](/assets/2026-UAI-tscnf-poster.pdf), <a href="/ai-corrected/TSCNF_AI_corrected_2026-10-15.pdf" title="Unofficial AI-corrected version · 2026-10-15 · Author review pending" aria-label="Unofficial AI-corrected version, 2026-10-15; author review pending" style="font-size: 0.85em">✦</a>, <a href="https://github.com/snu-causality-lab/open-causal-science/blob/4f79d7207d4f18a040e50239f96680d6351dc0d7/docs/errata-reviews/graphs-and-identification.md#yeom-et-al-2026" aria-label="Lean checks for selected results from Estimating Interventional Outcomes over Time with Causal Normalizing Flow" title="Lean proofs and verification scope"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br>
Yoonseok Yeom\*, Jonghwan Kim\*, Taehui Yun, Juhyun Lyu, Jung-Hee Kim, Sangmin Lee, Jinseok Yang, Hyemin Jung, Woohyung Lim\*, **Sanghack Lee**\*<br>
UAI 2026<br>


<span class="pub-tag tag-cml">CML</span> On Causal Representation Learning with Internal Auxiliaries \[[paper](/assets/2026-UAI-crl-internal-auxiliaries-paper.pdf), [poster](/assets/2026-UAI-crl-internal-auxiliaries-poster.pdf), <a href="/ai-corrected/CRL_internal_auxiliaries_AI_corrected_2026-10-15.pdf" title="Unofficial AI-corrected version · 2026-10-15 · Author review pending" aria-label="Unofficial AI-corrected version, 2026-10-15; author review pending" style="font-size: 0.85em">✦</a>, <a href="https://github.com/snu-causality-lab/open-causal-science/blob/4f79d7207d4f18a040e50239f96680d6351dc0d7/docs/errata-reviews/graphs-and-identification.md#kim-et-al-2026" aria-label="Lean checks for selected results from On Causal Representation Learning with Internal Auxiliaries" title="Lean proofs and verification scope"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br>
Kwonho Kim, Heejeong Nam, Inwoo Hwang, **Sanghack Lee**\*<br>
UAI 2026 <span style="font-size:16px;color:gray;">(previously, Scaling Up Intervention Models workshop at ICML 2025, Causal Abstractions and Representations workshop at UAI 2025)</span><br>


<span class="pub-tag tag-cd">CD</span> Breaking Bad: Component-Wise Parent Deletion for Score-Based Causal Discovery \[[paper](/assets/2026-UAI-breaking-bad-paper.pdf), [poster](/assets/2026-UAI-breaking-bad-poster.pdf), <a href="https://github.com/snu-causality-lab/open-causal-science/blob/b7a68c2528397e69b8c7d40ab5a42609b28f908f/docs/papers/park-et-al-2026-component-parent-deletion.md#theorem-2--component-wise-parent-deletion" aria-label="Lean proof of Theorem 2 for Breaking Bad" title="Lean proof of component-wise parent deletion validity"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br>
Min Woo Park\*, Taehui Yun\*, YoungIn Jang, Yoonseok Yeom, Jonghwan Kim, Jiyeon Kang, Songseong Kim, Hyemin Jung, Sangmin Lee, Jongseong Jang\*, **Sanghack Lee**\*<br>
UAI 2026<br>


<span class="pub-tag tag-dm">DM</span> Counterfactual Structural Causal Bandits \[[paper](https://proceedings.iclr.cc/paper_files/paper/2026/file/da80970c6ca6967f2a4de6f2e13c4bae-Paper-Conference.pdf), [poster](/assets/2026-ICLR-counterfactual-scb-poster.pdf), <a href="https://github.com/snu-causality-lab/open-causal-science/blob/4f79d7207d4f18a040e50239f96680d6351dc0d7/docs/papers/park-lee-2026-ctf-scb.md" aria-label="Lean checks for selected Counterfactual Structural Causal Bandits results" title="Lean counterexamples and corrected structural results"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br>
Min Woo Park, **Sanghack Lee**\*<br>
ICLR 2026<br>


<span class="pub-tag tag-cml">CML</span> Mitigating Length Bias in RLHF through a Causal Lens \[[paper](https://ojs.aaai.org/index.php/AAAI/article/view/38806), [poster](/assets/2026-AAAI-length-bias-poster.pdf), <a href="https://github.com/snu-causality-lab/open-causal-science/blob/43d8412c88cb6e2cd0befe1b16c33a5d4d171d00/docs/papers/kim-oh-lee-2026-rlhf-length-bias.md" aria-label="Lean checks for Mitigating Length Bias in RLHF through a Causal Lens" title="Lean proofs and verification scope"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br>
Hyeonji Kim, Sujeong Oh, **Sanghack Lee**\*<br>
AAAI 2026<br>


<span class="pub-tag tag-ws">ws</span>
<span class="pub-tag tag-cml">CML</span> Causal Foundation Models Perform Better without Post-treatment Variables (FMSD) \[[poster](/assets/2026-ICML-FMSD-causal-foundation-models-poster.pdf), <a href="https://github.com/snu-causality-lab/open-causal-science/blob/ff0f5a118304f1da8d7e9e76267cec893f489d3c/docs/papers/ham-et-al-2026-cfm-post-treatment.md" aria-label="Lean checks for Causal Foundation Models Perform Better without Post-treatment Variables (FMSD)" title="Lean proofs and verification scope"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br>
A Structural View of Query Misspecification in Causal Foundation Models (SPIGM) \[[poster](/assets/2026-ICML-SPIGM-query-misspecification-poster.pdf), <a href="https://github.com/snu-causality-lab/open-causal-science/blob/ff0f5a118304f1da8d7e9e76267cec893f489d3c/docs/papers/ham-et-al-2026-cfm-query-misspecification.md" aria-label="Lean checks for A Structural View of Query Misspecification in Causal Foundation Models (SPIGM)" title="Lean proofs and verification scope"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br>
Junha Ham, Deokgyu Kim, Doeun Kim, Serjin Kim, **Sanghack Lee**\*<br>
ICML 2026 Workshops<br>


<div style="margin-top: 1.25em;"></div>
#### 2025

<span class="pub-tag tag-dm">DM</span>
Structural Causal Bandits under Markov Equivalence \[[paper](https://causalai.net/r122.pdf), [poster](/assets/2025-NeurIPS-scb-mec-poster.pdf)\]<br>
 Min Woo Park, Andy Arditi, Elias Bareinboim\*, **Sanghack Lee**\*<br>
NeurIPS 2025<br>


<span class="pub-tag tag-dm">DM</span>
Non-Stationary Structural Causal Bandits \[[paper](https://openreview.net/pdf?id=F4LhOqhxkk), [poster](/assets/2025-NeurIPS-nonstationary-scb-poster.pdf), <a href="/ai-corrected/NS_SCB_AI_corrected_2026-10-25.pdf" title="Unofficial AI-corrected version · 2026-10-25 · Author review pending" aria-label="Unofficial AI-corrected version, 2026-10-25; author review pending" style="font-size: 0.85em">✦</a>, <a href="https://github.com/snu-causality-lab/open-causal-science/blob/4f79d7207d4f18a040e50239f96680d6351dc0d7/docs/errata-reviews/bandits-and-search.md#kwon-et-al-2025--non-stationary-structural-causal-bandits" aria-label="Lean checks for selected results from Non-Stationary Structural Causal Bandits" title="Lean proofs and verification scope"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br>
Yeahoon Kwon,  Yesong Choe, Soungmin Park, Neil Dhir\*, **Sanghack Lee**\*<br>
NeurIPS 2025<br>





<span class="pub-tag tag-cml">CML</span> On Predicting Post-Click Conversion Rate via Counterfactual Inference \[[paper](https://www.computer.org/csdl/proceedings-article/icdm/2025/959900a011/2eowjjXUamQ), [arXiv](https://arxiv.org/abs/2510.04816), <a href="/ai-corrected/ESCIM_AI_corrected_2026-12-10.pdf" title="Unofficial AI-corrected version · 2026-12-10 · Author review pending" aria-label="Unofficial AI-corrected version, 2026-12-10; author review pending" style="font-size: 0.85em">✦</a>\] <br>
Junhyung Ahn, **Sanghack Lee**\*<br>
ICDM 2025 (<font color="#e41a1c">Best Paper Award Finalist</font>)<br>

<span class="pub-tag tag-cml">CML</span> PEER pressure: Model-to-Model Regularization for Single Source Domain Generalization \[[paper](https://openaccess.thecvf.com/content/CVPR2025/papers/Cho_PEER_Pressure_Model-to-Model_Regularization_for_Single_Source_Domain_Generalization_CVPR_2025_paper.pdf), <a href="https://github.com/snu-causality-lab/open-causal-science/blob/43d8412c88cb6e2cd0befe1b16c33a5d4d171d00/docs/papers/cho-et-al-2025-peer-pressure.md" aria-label="Lean checks for PEER pressure: Model-to-Model Regularization for Single Source Domain Generalization" title="Lean proofs and verification scope"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br>
Dong Kyu Cho, Inwoo Hwang, **Sanghack Lee**\*<br>
CVPR 2025<br>

<span class="pub-tag tag-ws">ws</span>
<span class="pub-tag tag-id">ID</span>
<span class="pub-tag tag-cml">CML</span> Instrumental Variable Representation Learning under Confounded Covariates<br>
Jungsoo Kim, Kwonho Kim, Inwoo Hwang, **Sanghack Lee**\*<br>
NeurIPS 2025 Workshop: CauScien---Uncovering Causality in Science<br>

<div style="margin-top: 1.25em;"></div>
#### 2024

<span class="pub-tag tag-dm">DM</span>
 Toward a Complete Criterion for Value of Information in Insoluble Decision Problems \[[paper](https://openreview.net/pdf?id=0RUzRV05Jn), <a href="https://github.com/snu-causality-lab/open-causal-science/blob/8e2a8089d3b019e0561934afa1b6880465e6406a/docs/papers/carey-lee-evans-2024-value-of-information.md" aria-label="Lean checks for Toward a Complete Criterion for Value of Information in Insoluble Decision Problems" title="Lean checks and counterexamples for the published VoI paper"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br>
Ryan Carey, **Sanghack Lee**, Robin J. Evans<br>
Transactions on Machine Learning 2024<br>





<span class="pub-tag tag-id">ID</span> Complete Graphical Criterion for Sequential Covariate Adjustment in Causal Inference \[[paper](https://openreview.net/forum?id=6gIcnPvw2x&referrer=%5Bthe%20profile%20of%20Yonghan%20Jung%5D(%2Fprofile%3Fid%3D~Yonghan_Jung1)), [poster](/assets/2024-NeurIPS-sequential-adjustment-poster.pdf), <a href="/ai-corrected/SAC_AI_corrected_2026-10-25.pdf" title="Unofficial AI-corrected version · 2026-10-25 · Author review pending" aria-label="Unofficial AI-corrected version, 2026-10-25; author review pending" style="font-size: 0.85em">✦</a>, <a href="https://github.com/snu-causality-lab/open-causal-science/blob/4f79d7207d4f18a040e50239f96680d6351dc0d7/docs/errata-reviews/statistics-and-learning.md#jung-park-and-lee-neurips-2024-sequential-covariate-adjustment" aria-label="Lean checks for selected results from Complete Graphical Criterion for Sequential Covariate Adjustment in Causal Inference" title="Lean proofs and verification scope"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br>
Yonghan Jung, Min Woo Park, **Sanghack Lee**\*<br> 
NeurIPS 2024<br> 

<span class="pub-tag tag-cd">CD</span>
<span class="pub-tag tag-dm">DM</span>
<span class="pub-tag tag-cml">CML</span> Fine-Grained Causal Dynamics Learning with Quantization for Improving Robustness in Reinforcement Learning \[[paper](https://openreview.net/pdf?id=mrd4e8ZJjm), [poster](assets/2024-ICML-CRL-poster.pdf), <a href="/ai-corrected/FGCDL_AI_corrected_2026-10-25.pdf" title="Unofficial AI-corrected version · 2026-10-25 · Author review pending" aria-label="Unofficial AI-corrected version, 2026-10-25; author review pending" style="font-size: 0.85em">✦</a>, <a href="https://github.com/snu-causality-lab/open-causal-science/blob/4f79d7207d4f18a040e50239f96680d6351dc0d7/docs/errata-reviews/statistics-and-learning.md#hwang-et-al-icml-2024-fine-grained-causal-dynamics-learning" aria-label="Lean checks for selected results from Fine-Grained Causal Dynamics Learning with Quantization" title="Lean proofs and verification scope"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\] <br>
Inwoo Hwang, Yunhyeok Kwak, Suhyung Choi, Byoung-Tak Zhang\*, **Sanghack Lee**\*<br>
ICML 2024 <span style="font-size:16px;color:gray;">(previously, GenPlan workshop at NeurIPS 2023, SCIS workshop at ICML 2023)</span><br>

<span class="pub-tag tag-id">ID</span> On Positivity Condition for Causal Inference \[[paper](https://openreview.net/pdf?id=6D0nyemiWk), [poster](assets/2024-ICML-positivity-poster.pdf), <a href="/ai-corrected/positivity_AI_corrected_2026-09-20.pdf" title="Unofficial AI-corrected version · 2026-09-20 · Author review pending" aria-label="Unofficial AI-corrected version, 2026-09-20; author review pending" style="font-size: 0.85em">✦</a>, <a href="https://github.com/snu-causality-lab/open-causal-science/blob/4f79d7207d4f18a040e50239f96680d6351dc0d7/docs/errata-reviews/graphs-and-identification.md#hwang-et-al-2024" aria-label="Lean checks for selected results from On Positivity Condition for Causal Inference" title="Lean proofs and verification scope"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br>
Inwoo Hwang\*, Yesong Choe\*, Yeahoon Kwon,  **Sanghack Lee**\*<br>
ICML 2024 <span style="font-size:16px;color:gray;">(also presented at the Causality workshop at UAI 2024)</span><br>


<span class="pub-tag tag-cd">CD</span>
<span class="pub-tag tag-dm">DM</span>
Efficient Monte Carlo Tree Search via On-the-Fly State-Conditioned Action Abstraction \[[paper](https://openreview.net/pdf?id=UvDsWevxUI), <a href="https://github.com/snu-causality-lab/open-causal-science/blob/43d8412c88cb6e2cd0befe1b16c33a5d4d171d00/docs/papers/kwak-et-al-2024-state-conditioned-mcts.md" aria-label="Lean checks for Efficient Monte Carlo Tree Search via On-the-Fly State-Conditioned Action Abstraction" title="Lean proofs and verification scope"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br>
Yunhyeok Kwak\*, Inwoo Hwang\*, Dooyoung Kim, **Sanghack Lee**\*, Byoung-Tak Zhang\*<br>
UAI 2024, <font color="#e41a1c">Oral</font><br>

<span class="pub-tag tag-cd">CD</span> Causal Discovery with Deductive Reasoning: One Less Problem \[[paper](https://openreview.net/pdf?id=HmhAFOD1Bz), [poster](assets/2024-UAI-deduce-dep-poster.pdf), <a href="/ai-corrected/deduce_dep_AI_corrected_2026-09-20.pdf" title="Unofficial AI-corrected version · 2026-09-20 · Author review pending" aria-label="Unofficial AI-corrected version, 2026-09-20; author review pending" style="font-size: 0.85em">✦</a>, <a href="https://github.com/snu-causality-lab/open-causal-science/blob/4f79d7207d4f18a040e50239f96680d6351dc0d7/docs/errata-reviews/statistics-and-learning.md#kim-hwang-and-lee-uai-2024-deduce-dep" aria-label="Lean checks for selected results from Causal Discovery with Deductive Reasoning" title="Lean proofs and verification scope"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br>
Jonghwan Kim, Inwoo Hwang, **Sanghack Lee**\*<br>
UAI 2024<br>

<span class="pub-tag tag-cd">CD</span> Filter, Rank, and Prune: Learning Linear Cyclic Gaussian Graphical Models \[[paper](https://proceedings.mlr.press/v238/yi24a/yi24a.pdf), [poster](/assets/2024-AISTATS-frp-poster.pdf), <a href="/ai-corrected/FRP_AI_corrected_2026-09-19.pdf" title="Unofficial AI-corrected version · 2026-09-19 · Author review pending" aria-label="Unofficial AI-corrected version, 2026-09-19; author review pending" style="font-size: 0.85em">✦</a>, <a href="https://github.com/snu-causality-lab/open-causal-science/blob/4f79d7207d4f18a040e50239f96680d6351dc0d7/docs/errata-reviews/bandits-and-search.md#yi-and-lee-2024--filter-rank-and-prune" aria-label="Lean checks for selected results from Filter, Rank, and Prune" title="Lean proofs and verification scope"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br>
Soheun Yi, **Sanghack Lee**\*<br>
AISTATS 2024<br>

<span class="pub-tag tag-ws">ws</span>
<span class="pub-tag tag-ml">ML</span> Locality-aware Concept Bottleneck Model<br>
Sujin Jeon, Inwoo Hwang, **Sanghack Lee**\*, Byoung-Tak Zhang\*<br>
UniReps: 2nd Edition of the Workshop on Unifying Representations in Neural Models at NeurIPS 2024<br>

<div style="margin-top: 1.25em;"></div>
#### 2023



<!--
<span class="pub-tag tag-ws">ws</span>
<span class="pub-tag tag-dm">DM</span> Quantized Local Independence Discovery for Fine-Grained Causal Dynamics Learning in Reinforcement Learning<br>
Inwoo Hwang, Yunhyeok Kwak, Suhyung Choi, Byoung-Tak Zhang, **Sanghack Lee**<br> 
GenPlan 2023: Seventh Workshop on Generalization in Planning at NeurIPS 2023 [\[paper\]](https://openreview.net/forum?id=4xGCYC4dFp)<br>


<span class="pub-tag tag-ws">ws</span>
<span class="pub-tag tag-dm">DM</span> Causal Dynamics Learning with Quantized Local Independence Discovery<br>
Inwoo Hwang, Yunhyeok Kwak, Suhyung Choi, Byoung-Tak Zhang, **Sanghack Lee**<br> 
The Second Workshop on Spurious Correlations, Invariance and Stability at ICML 2023 [\[paper\]](https://openreview.net/forum?id=BXiA1YuOb7)
<br>
-->


<span class="pub-tag tag-cd">CD</span>
<span class="pub-tag tag-cml">CML</span> On Discovery of Local Independence over Continuous Variables via Neural Contextual Decomposition \[[paper](https://openreview.net/forum?id=-aFd28Uy9td), <a href="/ai-corrected/NCD_AI_corrected_2026-10-25.pdf" title="Unofficial AI-corrected version · 2026-10-25 · Author review pending" aria-label="Unofficial AI-corrected version, 2026-10-25; author review pending" style="font-size: 0.85em">✦</a>, <a href="https://github.com/snu-causality-lab/open-causal-science/blob/4f79d7207d4f18a040e50239f96680d6351dc0d7/docs/errata-reviews/statistics-and-learning.md#hwang-et-al-clear-2023-neural-contextual-decomposition" aria-label="Lean checks for selected results from Local Independence via Neural Contextual Decomposition" title="Lean proofs and verification scope"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br>
Inwoo Hwang, Yunhyeok Kwak, Yeon-Ji Song, Byoung-Tak Zhang\*, **Sanghack Lee**\*<br> 
CLeaR 2023 <br>

<span class="pub-tag tag-ws">ws</span>
<span class="pub-tag tag-cml">CML</span> Learning to ignore: Single Source Domain Generalization via Oracle Regularization \[[paper](https://openreview.net/forum?id=8btzvHmSfU), <a href="/ai-corrected/LearningToIgnore_erratum_2026-12-10.pdf" title="Unofficial AI-assisted erratum · 2026-12-10 · Author review pending" aria-label="Unofficial AI-assisted erratum, 2026-12-10; author review pending" style="font-size: 0.85em">✦</a>\]<br>
Dong Kyu Cho, **Sanghack Lee**\*<br>
Causal Representation Learning Workshop at NeurIPS 2023<br>

<div style="margin-top: 1.25em;"></div>
#### 2022




<span class="pub-tag tag-tr">TR</span> Counterfactual Transportability: A Formal Approach [\[paper\]](https://proceedings.mlr.press/v162/correa22a.html)<br> Juan D. Correa, **Sanghack Lee** and Elias Bareinboim<br> ICML 2022<br> 


<div style="margin-top: 1.25em;"></div>
#### 2021

<span class="pub-tag tag-id">ID</span> Nested Counterfactual Identification from Arbitrary Surrogate Experiments \[[paper](https://arxiv.org/abs/2107.03190), <a href="https://github.com/snu-causality-lab/open-causal-science/blob/4f79d7207d4f18a040e50239f96680d6351dc0d7/docs/papers/correa-lee-bareinboim-2021-counterfactual-identification.md" aria-label="Lean checks for selected nested counterfactual identification results" title="Lean proofs of unnesting and selected CTFID steps"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br> Juan D. Correa, **Sanghack Lee** and Elias Bareinboim<br> NeurIPS 2021<br>


<span class="pub-tag tag-id">ID</span> Causal Identification with Matrix Equations \[[paper](https://causalai.net/r70.pdf), <a href="/ai-corrected/matrix_equations_AI_corrected_2026-10-25.pdf" title="Unofficial AI-corrected version · 2026-10-25 · Author review pending" aria-label="Unofficial AI-corrected version, 2026-10-25; author review pending" style="font-size: 0.85em">✦</a>, <a href="https://github.com/snu-causality-lab/open-causal-science/blob/4f79d7207d4f18a040e50239f96680d6351dc0d7/docs/errata-reviews/statistics-and-learning.md#lee-and-bareinboim-neurips-2021-causal-identification-with-matrix-equations" aria-label="Lean checks for selected results from Causal Identification with Matrix Equations" title="Lean proofs and verification scope"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br> **Sanghack Lee** and Elias Bareinboim<br>
NeurIPS 2021, <font color="#e41a1c">Oral</font><br> 


<span class="pub-tag tag-ws">ws</span>
<span class="pub-tag tag-cd">CD</span> Partition-based Local Independence Discovery<br> Inwoo Hwang, Byoung-Tak Zhang, and **Sanghack Lee** <br> Causal Inference Challenges in Sequential Decision Making: Bridging Theory and Practice Worksop at NeurIPS 2021<br>



<div style="margin-top: 1.25em;"></div>
### before 2020

<span class="pub-tag tag-dm">DM</span> Characterizing Optimal Mixed Policies: Where to Intervene and What to Observe \[[paper](/assets/r63-reprint.pdf), [slides](/assets/2020-neurips-presentation.pdf), [poster](/assets/2020-neurips-sanghack-poster.pdf), <a href="/ai-corrected/POMPS2020_AI_corrected_2026-09-20.pdf" title="Unofficial AI-corrected version · 2026-09-20 · Author review pending" aria-label="Unofficial AI-corrected version, 2026-09-20; author review pending" style="font-size: 0.85em">✦</a>, <a href="https://github.com/snu-causality-lab/open-causal-science/blob/4f79d7207d4f18a040e50239f96680d6351dc0d7/docs/errata-reviews/bandits-and-search.md#lee-and-bareinboim-2020--optimal-mixed-policies" aria-label="Lean checks for selected results from Characterizing Optimal Mixed Policies" title="Lean proofs and verification scope"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br> **Sanghack Lee** and Elias Bareinboim<br> NeurIPS 2020<br>


<span class="pub-tag tag-id">ID</span> Causal Effect Identifiability under Partial-Observability \[[paper](https://causalai.net/r58.pdf), <a href="/ai-corrected/R58_AI_corrected_2026-10-25.pdf" title="Unofficial AI-corrected version · 2026-10-25 · Author review pending" aria-label="Unofficial AI-corrected version, 2026-10-25; author review pending" style="font-size: 0.85em">✦</a>, <a href="https://github.com/snu-causality-lab/open-causal-science/blob/4f79d7207d4f18a040e50239f96680d6351dc0d7/docs/errata-reviews/graphs-and-identification.md#lee-and-bareinboim-2020" aria-label="Lean checks for selected results from Causal Effect Identifiability under Partial-Observability" title="Lean proofs and verification scope"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\] <br> **Sanghack Lee**, and Elias Bareinboim<br> ICML 2020<br>


<span class="pub-tag tag-tr">TR</span> General Transportability --- Synthesizing Experiments from Heterogeneous Domains [\[paper\]](https://aaai.org/ojs/index.php/AAAI/article/view/6582/6438)<br> **Sanghack Lee**, Juan D. Correa, and Elias Bareinboim<br> AAAI 2020<br> 

<span class="pub-tag tag-id">ID</span> Identifiability from a Combination of Observations and Experiments \[[paper](https://aaai.org/ojs/index.php/AAAI/article/view/7119/6973), [slides](/assets/AAAI2020-GID-key.pdf)\]<br> **Sanghack Lee**, Juan D. Correa, and Elias Bareinboim<br> AAAI 2020 <br> 


<span class="pub-tag tag-id">ID</span> General Identifiability with Arbitrary Surrogate Experiments \[[paper](https://causalai.net/r46.pdf), [errata](https://causalai.net/r46e.pdf), <a href="https://github.com/snu-causality-lab/open-causal-science/blob/4f79d7207d4f18a040e50239f96680d6351dc0d7/docs/errata-reviews/graphs-and-identification.md#lee-correa-and-bareinboim-2019" aria-label="Lean checks for selected results from General Identifiability with Arbitrary Surrogate Experiments" title="Lean proofs and verification scope"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\] <br> **Sanghack Lee**, Juan D. Correa, and Elias Bareinboim<br> UAI 2019, <font color="#e41a1c">Best Paper Award</font> <br>

<span class="pub-tag tag-cd">CD</span> <span class="pub-tag tag-rel">REL</span> Towards Robust Relational Causal Discovery [\[paper\]](http://auai.org/uai2019/proceedings/papers/127.pdf) <br> **Sanghack Lee** and Vasant Honavar <br> UAI 2019<br> 



<span class="pub-tag tag-dm">DM</span> Fairness in Algorithmic Decision Making: An Excursion Through the Lens of Causality [\[paper\]](https://arxiv.org/pdf/1903.11719.pdf)<br> Aria Khademi, **Sanghack Lee**, David Foley, and Vasant Honavar<br> WWW 2019<br> 

<span class="pub-tag tag-dm">DM</span> On Structural Causal Bandit with Non-manipulable Variables \[[paper](https://causalai.net/r40.pdf), [poster](/assets/AAAI2019_poster.pdf), [slides](/assets/AAAI2019_presentation.pdf), <a href="/ai-corrected/SCB2019_AI_corrected_2026-09-19.pdf" title="Unofficial AI-corrected version · 2026-09-19 · Author review pending" aria-label="Unofficial AI-corrected version, 2026-09-19; author review pending" style="font-size: 0.85em">✦</a>, <a href="https://github.com/snu-causality-lab/open-causal-science/blob/4f79d7207d4f18a040e50239f96680d6351dc0d7/docs/papers/lee-bareinboim-2019-scb-non-manipulable.md#pomis-equivalence" aria-label="Lean proofs of Propositions 2–3 and Theorem 4 for Structural Causal Bandits with Non-manipulable Variables" title="Lean proofs of Propositions 2–3 and Theorem 4"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br> **Sanghack Lee** and Elias Bareinboim <br> AAAI 2019, <font color="#e41a1c">Oral</font><br>



<span class="pub-tag tag-dm">DM</span>  Structural Causal Bandits: Where to Intervene? \[[paper](https://causalai.net/r36.pdf), [code](https://github.com/sanghack81/SCMMAB-NIPS2018), [poster](/assets/nips2018-poster.pdf), <a href="/ai-corrected/SCB2018_AI_corrected_2026-11-23.pdf" title="Unofficial AI-corrected version · 2026-11-23 · Author review pending" aria-label="Unofficial AI-corrected version, 2026-11-23; author review pending" style="font-size: 0.85em">✦</a>, <a href="https://github.com/sanghack81/SCMMAB-NIPS2018/blob/49b6c9f285135afafe533913c07c25f8e4db54bc/lean/README.md" aria-label="Lean proofs for selected results from Structural Causal Bandits: Where to Intervene?" title="Lean proofs and verification scope"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br> **Sanghack Lee** and Elias Bareinboim<br> NeurIPS 2018<br>


<span class="pub-tag tag-cd">CD</span> <span class="pub-tag tag-cit">CIT</span> <span class="pub-tag tag-rel">REL</span> A Kernel Conditional Independence Test for Relational Data \[[code](https://github.com/sanghack81/KRCIT), [paper](/assets/krcit.pdf), <a href="https://github.com/snu-causality-lab/open-causal-science/blob/8b284349c1350395a11c868b9f612cd947d7f5ba/docs/papers/lee-honavar-2017-krcit.md" aria-label="Lean checks for A Kernel Conditional Independence Test for Relational Data" title="Lean proofs and verification scope"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br> **Sanghack Lee** and Vasant Honavar<br> UAI 2017<br>


<span class="pub-tag tag-cit">CIT</span> Self-Discrepancy Conditional Independence Test \[[code](https://github.com/sanghack81/SDCIT), [paper](/assets/SDCIT-edited.pdf), <a href="/ai-corrected/SDCIT_AI_corrected_2026-09-19.pdf" title="Unofficial AI-corrected version · 2026-09-19 · Author review pending" aria-label="Unofficial AI-corrected version, 2026-09-19; author review pending" style="font-size: 0.85em">✦</a>, <a href="https://github.com/snu-causality-lab/open-causal-science/blob/4f79d7207d4f18a040e50239f96680d6351dc0d7/docs/errata-reviews/statistics-and-learning.md#lee-and-honavar-uai-2017-self-discrepancy-conditional-independence-test" aria-label="Lean checks for selected results from Self-Discrepancy Conditional Independence Test" title="Lean proofs and verification scope"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>\]<br> **Sanghack Lee** and Vasant Honavar<br> UAI 2017<br>

<span class="pub-tag tag-cd">CD</span> <span class="pub-tag tag-rel">REL</span> A Characterization of Markov Equivalence Classes for Relational Causal Model with Path Semantics \[[code](https://github.com/sanghack81/pyRCDs), [paper](/assets/UAI-2016-RpCD.pdf), [appendix](/assets/UAI-2016-RpCD-supp_fix_june_4.pdf), <a href="https://github.com/snu-causality-lab/open-causal-science/blob/51af06a9f7e0691cbfcc7e9fee8f81c0be8d6f29/docs/papers/lee-honavar-2016-rpcd.md" aria-label="Lean proof of corrected RpCD soundness and completeness" title="Lean proof of corrected RpCD soundness and completeness"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>, <a href="/ai-corrected/RpCD_CUT_AI_corrected_2026-11-27.pdf" title="Unofficial AI-corrected version · 2026-11-27 · Author review pending" aria-label="Unofficial AI-corrected version, 2026-11-27; author review pending" style="font-size: 0.85em">✦</a>\]<br> **Sanghack Lee** and Vasant Honavar<br> UAI 2016, <font color="#e41a1c">Oral</font><br>

<span class="pub-tag tag-cd">CD</span> <span class="pub-tag tag-rel">REL</span> On Learning Causal Models from Relational Data \[[code](https://github.com/sanghack81/rcd-light), [paper](https://www.aaai.org/ocs/index.php/AAAI/AAAI16/paper/view/11972/12089), <a href="https://github.com/snu-causality-lab/open-causal-science/blob/51af06a9f7e0691cbfcc7e9fee8f81c0be8d6f29/docs/papers/lee-honavar-2016-rcd-light.md" aria-label="Lean proofs of corrected Lemma 5 and RCD-Light soundness" title="Lean proofs of corrected Lemma 5 and RCD-Light soundness"><img src="/assets/lean-logo-official.svg" alt="" height="12" style="vertical-align: baseline" /></a>, <a href="/ai-corrected/RCDLight_AI_corrected_2026-11-27.pdf" title="Unofficial AI-corrected version · 2026-11-27 · Author review pending" aria-label="Unofficial AI-corrected version, 2026-11-27; author review pending" style="font-size: 0.85em">✦</a>\]<br> **Sanghack Lee** and Vasant Honavar<br> AAAI 2016, <font color="#e41a1c">Oral</font> <br>


<span class="pub-tag tag-social">social</span> "Teens are from Mars, Adults are from Venus": Analyzing and Predicting Age Groups with Behavioral Characteristics in Instagram [\[paper\]](http://dl.acm.org/citation.cfm?id=2908160)<br> Kyungsik Han, **Sanghack Lee**, Jin Yea Jang, Yong Jung, and Dongwon Lee<br> WebSci 2016<br> 



<span class="pub-tag tag-ws">ws</span>
<span class="pub-tag tag-cd">CD</span> <span class="pub-tag tag-rel">REL</span> Lifted Representation of Relational Causal Models Revisited: Implications for Reasoning and Structure Learning \[[paper](http://dl.acm.org/citation.cfm?id=3020273), <a href="/ai-corrected/LiftedRCM_Revisited_AI_corrected_2026-12-10.pdf" title="Unofficial AI-corrected version · 2026-12-10 · Author review pending" aria-label="Unofficial AI-corrected version, 2026-12-10; author review pending" style="font-size: 0.85em">✦</a>\]<br> **Sanghack Lee** and Vasant Honavar<br> UAI 2015 Workshop on Advances in Causal Inference<br>


<span class="pub-tag tag-tr">TR</span>  Transportability from Multiple Environments with Limited Experiments [\[paper\]](https://ftp.cs.ucla.edu/pub/stat_ser/r419.pdf)<br> Elias Bareinboim\*, **Sanghack Lee**\*, Vasant Honavar, and Judea Pearl<br> NeurIPS 2013<br> 


<span class="pub-tag tag-tr">TR</span> Causal Transportability of Experiments on Controllable Subsets of Variables: z-Transportability [\[paper\]](http://dl.acm.org/citation.cfm?id=3023675)<br> **Sanghack Lee** and Vasant Honavar<br> UAI 2013<br> 


<span class="pub-tag tag-tr">TR</span> m-Transportability: Transportability of a Causal Effect from Multiple Environments<br> **Sanghack Lee** and Vasant Honavar<br> AAAI 2013<br>


<span class="pub-tag tag-ml">ML</span> Learning Classifiers from Distributional Data<br> Harris Lin\*, **Sanghack Lee**\*, Ngot Bui\*, and Vasant Honavar<br> IEEE International Congress on Big Data





<!-- - (pre-PhD) A New Polynimial Time Algorithm for Bayesian Network Structure Learning
In Proceedings of the Second International Conference on Advanced Data Mining and Applications (ADMA 2006). pp. 501-508. (LNAI 4093)
- (pre-PhD) Discovery of Hidden Similarity on Collaborative Filtering to Overcome Sparsity Problem
In Proceedings of the Seventh International Conference on Discovery Science (DS 2004). Padova, Italy. pp. 396-402. (LNAI 3245)
 -->
