---
permalink: /
title: "Welcome!"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

This is Peixuan Han, a third-year PhD student at **the University of Illinois, Urbana-Champaign**, Siebel School of Computing and Data Science, advised by Prof. [Jiaxuan You](https://jiaxuan.web.illinois.edu/). Before coming to UIUC, I earned my bachelor's degree at Tsinghua University, Department of Computer Science. I've also interned at Carnegie Mellon University in 2023 and at Amazon AWS in 2025 / 2026. 

My research focuses on **Natural Language Processing**. I strive to develop language agents that can adapt to complex environments and solve real-world issues efficiently and safely. Specifically, my current research focuses are: 1) Scalable, long-horizon LLM reasoning; 2) agent interaction, social intelligence, and safety of LLMs.

To learn more about me, check my CV [here](https://hanpx20.github.io/cv/)! **I'm actively looking for research internships in Summer 2027**, feel free to contact me if you think there may be a match.



## Selected Publications
- **Peixuan Han**, Runhui Wang, Ketan Ramaneti, Jie Hao, Gerald Friedland, Chris Kong. [*Cliff: Learning Process Rewards from the First Mistake*](https://arxiv.org/pdf/2609.02817).

- **Peixuan Han**, Hongyi Du, Jiayu Liu, Yihang Sun, Jiaxuan You. [*Ψ-Bench: Evaluating Persona-Sensitive Influencing in Persuasive Dialogues*](https://arxiv.org/pdf/2606.02754).

- **Peixuan Han**, Yingjie Yu, Jingjun Xu, Jiaxuan You. [*DRPG (Decompose, Retrieve, Plan, Generate): An Agentic Framework for Academic Rebuttal*](https://arxiv.org/pdf/2601.18081) *(ACL'26)*.

- **Peixuan Han**, Adit Krishnan, Gerald Friedland, Jiaxuan You, Chris Kong.  [*Self-Aligned Reward: Towards Effective and Efficient Reasoners*](https://arxiv.org/pdf/2509.05489) *(ICLR'26)*

- **Peixuan Han**, Zijia Liu, Jiaxuan You. [*ToMAP: Training Opponent-Aware LLM Persuaders with Theory of Mind*](https://arxiv.org/pdf/2505.22961) *(ICML'26)*

- **Peixuan Han**, Cheng Qian, Xiusi Chen, Yuji Zhang, Denghui Zhang, Heng Ji. [*Internal Activation as the Polar Star for Steering Unsafe LLM Behavior*](https://arxiv.org/pdf/2502.01042) *(EMNLP'25)*

- Tao Feng, Haozhen Zhang, **Peixuan Han**, Zijie Lei, Jiaxuan You. *GraphPlanner: Graph-Based Agentic Routing for LLMs* *(ICLR'26)*

- Hongyi Du, Jiaqi Su, Jisen Li, Lijie Ding, Yingxuan Yang, **Peixuan Han**, Xiangru Tang, Kunlun Zhu, Jiaxuan You. *Which LLM Multi-Agent Protocol to Choose?* *(ICML'26)*

- Xiusi Chen, Shanyong Wang, Cheng Qian, Hongru Wang, **Peixuan Han**, Heng Ji. [*DecisionFlow: Advancing Large Language Model as Principled Decision Maker*](https://arxiv.org/pdf/2505.21397) *(EMNLP'25)*

- Kunlun Zhu, Jiaxun Zhang, Ziheng Qi, Nuoxing Shang, Zijia Liu, **Peixuan Han**, Yue Su, Haofei Yu, Jiaxuan You. [*SafeScientist: Toward Risk-Aware Scientific Discoveries by LLM Agents*](https://arxiv.org/pdf/2505.23559) *(EMNLP'25)*

- Alexi Gladstone, Ganesh Nanduru, Md Mofijul Islam, **Peixuan Han**, Hyeonjeong Ha, Aman Chadha, Yilun Du, Heng Ji, Jundong Li, Tariq Iqbal. [*Energy-Based Transformers are Scalable Learners and Thinkers*](https://arxiv.org/abs/2507.02092) *(ICLR'26)*

- Zijia Liu, **Peixuan Han**, Haofei Yu, Haoru Li, Jiaxuan You.   [*Time-R1: Towards Comprehensive Temporal Reasoning in LLMs*](https://arxiv.org/pdf/2505.13508)

{% if site.goatcounter.code %}
<div class="visitor-stats">
  <span class="visitor-stats__label">Total visitors</span>
  <span id="site-visitor-count" class="visitor-stats__count">Loading...</span>
  <a href="https://{{ site.goatcounter.code }}.goatcounter.com/" target="_blank" rel="noopener">View visit trends</a>
</div>
<script>
  var goatCounterAttempts = 0;
  (function waitForGoatCounter() {
    if (window.goatcounter && window.goatcounter.visit_count) {
      window.goatcounter.visit_count({append: '#site-visitor-count', path: 'TOTAL', no_branding: true});
    } else if (goatCounterAttempts < 50) {
      goatCounterAttempts += 1;
      window.setTimeout(waitForGoatCounter, 100);
    }
  })();
</script>
{% endif %}



