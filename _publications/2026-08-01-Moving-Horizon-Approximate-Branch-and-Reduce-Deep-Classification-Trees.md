---
title: "A Moving-Horizon Approximate Branch-and-Reduce Method for Deep Classification Trees"
collection: publications
category: manuscripts
permalink: /publication/2026-08-01-Moving-Horizon-Approximate-Branch-and-Reduce-Deep-Classification-Trees
excerpt: 'Despite the importance for interpretability, decision trees face severe scalability challenges. Existing global optimal methods are often limited by binary feature selection and shallow tree depths, whereas traditional heuristic approaches frequently sacrifice predictive accuracy. To overcome these limitations, this paper proposes a moving-horizon approximate branch-and-reduce method to train near-optimal deep classification trees on large-scale datasets with continuous features.'
date: 2026-08-01
venue: 'Transactions on Machine Learning Research'
thumbnail: "pubs/2026-tmlr-mhabr.png"
badge: "TMLR 2026"
authors_short: "Zou C., Ren J., Mao Q., Liu J., Lai M., and Cao Y."
summary: "Trains near-optimal deep classification trees on datasets with up to 60M samples by combining branch-and-reduce on the root split, a CART rollout for the subtrees, and moving-horizon refinement."
authors: 'Chenxuanyin Zou, Jiayang Ren, Qiangqiang Mao, Jing Liu, Marcus Lai, Yankai Cao'
venue_short: 'Transactions on Machine Learning Research (TMLR), 2026'
note: 'J2C Certification'
arxivurl: 'https://arxiv.org/abs/2609.38194'
codeurl: 'https://github.com/YankaiGroup/MHABR.jl'
paperurl: 'https://openreview.net/forum?id=4Sq5Byd4yS'
citation: 'Chenxuanyin Zou, Jiayang Ren, Qiangqiang Mao, Jing Liu, Marcus Lai, & Yankai Cao. (2026). &quot;A Moving-Horizon Approximate Branch-and-Reduce Method for Deep Classification Trees.&quot; <i>Transactions on Machine Learning Research</i>.'
---

Despite the importance for interpretability, decision trees face severe scalability challenges. Existing global optimal methods are often limited by binary feature selection and shallow tree depths, whereas traditional heuristic approaches frequently sacrifice predictive accuracy. To overcome these limitations, this paper proposes a moving-horizon approximate branch-and-reduce method to train near-optimal deep classification trees on large-scale datasets with continuous features. Built on a hierarchical root-subtree optimization framework, the method solves the root-level problem via branch-and-reduce while approximating the induced subtree problem using greedy heuristics. Although the underlying framework is capable of guaranteeing global optimality, the approximation, which functions as a lookahead rollout in a reinforcement learning context, significantly boosts efficiency for deeper structures. A low-cost moving-horizon strategy is then employed to iteratively refine model accuracy. Extensive numerical results demonstrate that our method exceeds the testing accuracy of existing heuristic baselines while offering significantly greater scalability, in terms of both dataset size and tree depth, than global optimal solvers.

[Paper (OpenReview)](https://openreview.net/forum?id=4Sq5Byd4yS) · [arXiv:2609.38194](https://arxiv.org/abs/2609.38194) · [Code](https://github.com/YankaiGroup/MHABR.jl)
