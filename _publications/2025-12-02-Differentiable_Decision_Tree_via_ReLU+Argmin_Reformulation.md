---
title: "Differentiable Decision Tree via ReLU+Argmin Reformulation"
collection: publications
category: conferences
permalink: /publication/2025-12-02-Differentiable_Decision_Tree_via_ReLU+Argmin_Reformulation
excerpt: 'Decision tree, despite its unmatched interpretability and lightweight structure, faces two key issues that limit its broader applicability: non-differentiability and low testing accuracy. This study addresses these issues by developing a differentiable oblique tree that optimizes the entire tree using gradient-based optimization. We propose an exact reformulation of hard-split trees based on "ReLU+Argmin" mechanism, and then cast the reformulated tree training as an unconstrained optimization task. The ReLU-based sample branching, expressed as exact-zero or non-zero values, preserve a unique decision path, in contrast to soft decision trees with probabilistic routing. The subsequent Argmin operation identifies the unique zero-violation path, enabling deterministic predictions. For effective gradient flow, we approximate Argmin behaviors by scaling softmin function. To ameliorate numerical instability, we propose a warm-start annealing scheme that solves multiple optimization tasks with increasingly accurate approximations. This reformulation alongside distributed GPU parallelism offers strong scalability, supporting 12-depth tree even on million-scale datasets where most baselines fail. Extensive experiments demonstrate that our optimized tree achieves a superior testing accuracy against 14 baselines, including an average improvement of 7.54% over CART.'
date: 2025-12-02
venue: '39th Conference on Neural Information Processing Systems'
topic: "trees"
thumbnail: "pubs/2025-neurips-raddt.png"
badge: "NeurIPS 2025"
authors_short: "Mao Q., Ren J., Wang Y., Zou C., Zheng J., and Cao Y."
summary: "RADDT: an exact \"ReLU+Argmin\" reformulation of hard-split oblique trees that enables gradient-based training of deep trees on million-scale datasets with multi-GPU parallelism."
authors: 'Qiangqiang Mao, Jiayang Ren, Yixiu Wang, Chenxuanyin Zou, Jingjing Zheng, Yankai Cao'
venue_short: 'NeurIPS 2025'
note: 'Spotlight'
paperurl: 'https://openreview.net/forum?id=F11iEhKoYp'
citation: 'Qiangqiang Mao, Jiayang Ren, Yixiu Wang, Chenxuanyin Zou, Jingjing Zheng, & Yankai Cao.  &quot;Differentiable Decision Tree via ReLU+Argmin Reformulation.&quot; In <i>Advances in Neural Information Processing Systems</i>, volume 38, pp. 166874–166909, 2025.'
# Using [MathJax](https://www.mathjax.org/) in the description is supported - $$E=mc^2$$ - however, the use must be mindful that the default delimiters are `$$...$$` and `\\[...\\]` which differs from the `$...$` that is typically expected.
---

Decision tree, despite its unmatched interpretability and lightweight structure, faces two key issues that limit its broader applicability: non-differentiability and low testing accuracy. This study addresses these issues by developing a differentiable oblique tree that optimizes the entire tree using gradient-based optimization. We propose an exact reformulation of hard-split trees based on "ReLU+Argmin" mechanism, and then cast the reformulated tree training as an unconstrained optimization task. The ReLU-based sample branching, expressed as exact-zero or non-zero values, preserve a unique decision path, in contrast to soft decision trees with probabilistic routing. The subsequent Argmin operation identifies the unique zero-violation path, enabling deterministic predictions. For effective gradient flow, we approximate Argmin behaviors by scaling softmin function. To ameliorate numerical instability, we propose a warm-start annealing scheme that solves multiple optimization tasks with increasingly accurate approximations. This reformulation alongside distributed GPU parallelism offers strong scalability, supporting 12-depth tree even on million-scale datasets where most baselines fail. Extensive experiments demonstrate that our optimized tree achieves a superior testing accuracy against 14 baselines, including an average improvement of 7.54% over CART.




