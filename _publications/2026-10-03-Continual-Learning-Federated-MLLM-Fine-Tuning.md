---
title: "Continual Learning with Elastic Regularization and Synthetic Replay for Federated MLLM Fine-Tuning"
collection: publications
category: manuscripts
permalink: /publication/2026-10-03-Continual-Learning-Federated-MLLM-Fine-Tuning
excerpt: 'We propose FedCMM (Federated Continual Multimodal Learning), which tackles catastrophic forgetting in federated fine-tuning of multimodal large language models at three levels: modality-aware elastic weight consolidation, local generative replay of embedding-level samples without sharing raw data, and task-similarity-aware gradient aggregation.'
date: 2026-10-03
venue: 'IEEE Journal of Selected Topics in Signal Processing'
topic: "ai"
thumbnail: "pubs/2026-jstsp-fedcmm.png"
badge: "IEEE JSTSP 2026"
authors_short: "Liu J., Zou C., Ren J., Fang G., Li C., Wang Y., Ma Z., and Hu B."
summary: "FedCMM mitigates catastrophic forgetting when fine-tuning multimodal LLMs in federated continual learning, via modality-aware elastic regularization, synthetic replay and similarity-aware aggregation."
authors: 'Jing Liu, Chenxuanyin Zou, Jiayang Ren, Gaoyun Fang, Chengfang Li, Yan Wang, Zhenchao Ma, Bo Hu'
venue_short: 'IEEE Journal of Selected Topics in Signal Processing (JSTSP), 2026'
arxivurl: 'https://arxiv.org/abs/2607.12112'
paperurl: 'https://doi.org/10.1109/JSTSP.2026.3740619'
citation: 'Jing Liu, Chenxuanyin Zou, Jiayang Ren, Gaoyun Fang, Chengfang Li, Yan Wang, Zhenchao Ma, & Bo Hu. (2026). &quot;Continual Learning with Elastic Regularization and Synthetic Replay for Federated MLLM Fine-Tuning.&quot; <i>IEEE Journal of Selected Topics in Signal Processing</i>.'
---

We propose FedCMM (Federated Continual Multimodal Learning), a framework that tackles catastrophic forgetting in federated fine-tuning of multimodal large language models (MLLMs) at three levels. At the parameter level, modality-aware elastic weight consolidation computes separate Fisher information for the vision encoder, the language backbone and the cross-modal projector. At the data level, each client runs a local generative replay module that synthesizes embedding-level replay samples, so raw data is never shared. At the aggregation level, client updates are weighted by gradient cosine similarity to down-weight conflicting directions. Experiments on two benchmarks show gains over recent baselines in accuracy and backward transfer.

[Paper (IEEE)](https://doi.org/10.1109/JSTSP.2026.3740619) · [arXiv:2607.12112](https://arxiv.org/abs/2607.12112)
