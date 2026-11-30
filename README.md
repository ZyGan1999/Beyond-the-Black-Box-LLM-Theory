# Beyond the Black Box: A Survey on the Theory and Mechanism of Large Language Models

[![arXiv](https://img.shields.io/badge/arXiv-2601.02907-b31b1b.svg)](https://arxiv.org/abs/2601.02907)

---

## Overview

<p align="center">
  <img src="assets/pipeline.png" width="100%" alt="The roadmap of LLM theory and mechanisms">
</p>

Despite the monumental engineering successes of Large Language Models (LLMs), theoretical understanding of their internal mechanisms remains fragmented across disparate subfields. This repository accompanies the survey **["Beyond the Black Box: A Survey on the Theory and Mechanism of Large Language Models"](https://arxiv.org/abs/2601.02907)**, providing:

1. **Lifecycle-Based Literature Index:** A structured collection of **509** foundational and frontier works organized across the six stages of the LLM lifecycle: **Data Preparation**, **Model Preparation**, **Training**, **Alignment**, **Inference**, and **Evaluation**, together with **Cross-Stage Synthesis**.
2. **Structured Evidence Tables (`[T1]`–`[T4]`):** Claim-level comparison tables pairing representative findings with their unified mathematical notation, assumptions, regimes of validity, known limitations, and evidence categories (see [`tables/evidence-tables.md`](tables/evidence-tables.md)).
3. **Reproducible Bibliographic Resources:** The complete BibTeX database ([`bibliography/reference.bib`](bibliography/reference.bib)) and corpus-statistics script ([`scripts/corpus_stats.py`](scripts/corpus_stats.py)) corresponding to Section 2 of the paper.

### Evidence Categories (Section 2.2)

| Tag | Category | Summary Criterion |
| :---: | :--- | :--- |
| `[T1]` | **Formal guarantee** | Proved result with explicit assumptions outside deliberately reduced toy settings |
| `[T2]` | **Simplified-model analysis** | Formal analysis in a reduced setting (e.g., 1–2 layers, linear attention, Gaussian inputs, infinite width/precision) |
| `[T3]` | **Empirical regularity** | Pattern or mechanistic observation supported by controlled experiments rather than proof |
| `[T4]` | **Conjecture** | Hypothesis or provisional formalization framing an open theoretical question |

Full definitions, unified notation, and all stage-wise comparison tables are available in **[`tables/evidence-tables.md`](tables/evidence-tables.md)**.

---

## Table of Contents

- [Foundations & General Context](#foundations--general-context)
- [Stage 1: Data Preparation Stage](#stage-1-data-preparation-stage)
  - [Data Mixture Efficacy](#data-mixture-efficacy) | [Data Deduplication & Filtering](#data-deduplication--filtering) | [Memorization](#memorization) | [Synthetic Data Generation](#synthetic-data-generation) | [Data Contamination](#data-contamination)
- [Stage 2: Model Preparation Stage](#stage-2-model-preparation-stage)
  - [Representability of Models](#representability-of-models) | [Optimization Characteristics of Models](#optimization-characteristics-of-models) | [Theoretical Design of Models](#theoretical-design-of-models) | [Linear Models & No Free Lunch](#linear-models--no-free-lunch) | [Recurrent Models & Looped Transformers](#recurrent-models--looped-transformers)
- [Stage 3: Training Stage](#stage-3-training-stage)
  - [Analysis on Pre-Training](#analysis-on-pre-training) | [Guarantees of Model Tuning](#guarantees-of-model-tuning) | [Hyperparameter Transfer](#hyperparameter-transfer) | [The Evolution of Optimization Algorithms](#the-evolution-of-optimization-algorithms)
- [Stage 4: Alignment Stage](#stage-4-alignment-stage)
  - [Foundations for AI Alignment](#foundations-for-ai-alignment) | [Reinforcement Learning for Alignment](#reinforcement-learning-for-alignment) | [Relationship between Training and Alignment](#relationship-between-training-and-alignment) | [The Frontier of RL](#the-frontier-of-rl)
- [Stage 5: Inference Stage](#stage-5-inference-stage)
  - [Prompt Engineering](#prompt-engineering) | [In-Context Learning](#in-context-learning) | [Inference-Time Scaling](#inference-time-scaling) | [The Overthinking Phenomenon](#the-overthinking-phenomenon) | [Latent Reasoning](#latent-reasoning)
- [Stage 6: Evaluation Stage](#stage-6-evaluation-stage)
  - [Benchmark Theory](#benchmark-theory) | [Safety and Trustworthiness](#safety-and-trustworthiness) | [Linear Representation Hypothesis](#linear-representation-hypothesis) | [Failures in LLM Usage](#failures-in-llm-usage)
- [Cross-Stage Synthesis: An Information-Flow View](#cross-stage-synthesis-an-information-flow-view)
- [Repository Structure & Reproducibility](#repository-structure--reproducibility)

---

## Foundations & General Context

- **Introducing ChatGPT.** *OpenAI.* 2022.
- **Deepseek-r1: Incentivizing reasoning capability in llms via reinforcement learning.** *Daya Guo, Dejian Yang, Haowei Zhang, et al.* arXiv preprint arXiv:2501.12948, 2025. [[Paper]](https://arxiv.org/abs/2501.12948)
- **Qwen technical report.** *Jinze Bai, Shuai Bai, Yunfei Chu, et al.* arXiv preprint arXiv:2309.16609, 2023. [[Paper]](https://arxiv.org/abs/2309.16609)
- **Llama 2: Open foundation and fine-tuned chat models.** *Hugo Touvron, Louis Martin, Kevin Stone, et al.* arXiv preprint arXiv:2307.09288, 2023. [[Paper]](https://arxiv.org/abs/2307.09288)
- **Gemini: a family of highly capable multimodal models.** *Gemini Team, Rohan Anil, Sebastian Borgeaud, et al.* arXiv preprint arXiv:2312.11805, 2023. [[Paper]](https://arxiv.org/abs/2312.11805)
- **Claude 2.0 large language model: Tackling a real-world classification problem with a new iterative prompt engineering approach.** *Loredana Caruccio, Stefano Cirillo, Giuseppe Polese, et al.* Intelligent Systems with Applications, 2024.
- **Attention is all you need.** *Ashish Vaswani, Noam Shazeer, Niki Parmar, et al.* Advances in neural information processing systems, 2017.
- **Chain-of-thought prompting elicits reasoning in large language models.** *Jason Wei, Xuezhi Wang, Dale Schuurmans, et al.* Advances in neural information processing systems, 2022.
- **Does the inertia of a body depend upon its energy-content.** *Albert Einstein.* Annalen der physik, 1905.
- **The making of the atomic bomb.** *Richard Rhodes.* Simon and Schuster, 2012.
- **Critical assembly: A technical history of Los Alamos during the Oppenheimer years, 1943-1945.** *Lillian Hoddeson, Gordon Baym.* Cambridge University Press, 1993.
- **Multilayer feedforward networks are universal approximators.** *Kurt Hornik, Maxwell Stinchcombe, Halbert White.* Neural networks, 1989.
- **The principles of deep learning theory.** *Daniel A Roberts, Sho Yaida, Boris Hanin.* Cambridge University Press Cambridge, MA, USA, 2022.
- **Scaling laws for neural language models.** *Jared Kaplan, Sam McCandlish, Tom Henighan, et al.* arXiv preprint arXiv:2001.08361, 2020. [[Paper]](https://arxiv.org/abs/2001.08361)
- **Explainable ai: A review of machine learning interpretability methods.** *Pantelis Linardatos, Vasilis Papastefanopoulos, Sotiris Kotsiantis.* Entropy, 2020.
- **Explainability for large language models: A survey.** *Haiyan Zhao, Hanjie Chen, Fan Yang, et al.* ACM Transactions on Intelligent Systems and Technology, 2024.
- **Training compute-optimal large language models.** *Jordan Hoffmann, Sebastian Borgeaud, Arthur Mensch, et al.* arXiv preprint arXiv:2203.15556, 2022. [[Paper]](https://arxiv.org/abs/2203.15556)
- **Hallucination is inevitable: An innate limitation of large language models.** *Ziwei Xu, Sanjay Jain, Mohan Kankanhalli.* arXiv preprint arXiv:2401.11817, 2024. [[Paper]](https://arxiv.org/abs/2401.11817)
- **Language models are few-shot learners.** *Tom Brown, Benjamin Mann, Nick Ryder, et al.* Advances in neural information processing systems, 2020.

---

## Stage 1: Data Preparation Stage

<p align="center"><img src="assets/data-preparation-stage.png" width="92%" alt="Data Preparation Stage"></p>

> **Structured Evidence Summary:** See [Table 3: Data Preparation](tables/evidence-tables.md#table-3-data-preparation-stage) for assumption-by-assumption comparisons and `[T1]`–`[T4]` classifications.

### Stage Overview & Fundamental Context

- **Language models are unsupervised multitask learners.** *Alec Radford, Jeffrey Wu, Rewon Child, et al.* OpenAI blog, 2019.
- **Efficient online data mixing for language model pre-training.** *Alon Albalak, Liangming Pan, Colin Raffel, William Yang Wang.* arXiv preprint arXiv:2312.02406, 2023. [[Paper]](https://arxiv.org/abs/2312.02406)
- **Pushing LLMs to Their Logical Reasoning Bound: The Role of Data Reasoning Intensity.** *Zhen Bi, Zhenlin Hu, Jinnan Yang, et al.* arXiv preprint arXiv:2509.24836, 2025. [[Paper]](https://arxiv.org/abs/2509.24836)
- **Optimizing Pre-Training Data Mixtures with Mixtures of Data Expert Models.** *Lior Belenki, Alekh Agarwal, Tianze Shi, Kristina Toutanova.* Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), 2025. [[Paper]](https://aclanthology.org/2025.acl-long.1564/)
- **Scaling data-constrained language models.** *Niklas Muennighoff, Alexander Rush, Boaz Barak, et al.* Advances in Neural Information Processing Systems, 2023.

### Core Theories & Methods

#### Data Mixture Efficacy

- **Rethinking Data Mixture for Large Language Models: A Comprehensive Survey and New Perspectives.** *Yajiao Liu, Congliang Chen, Junchi Yang, Ruoyu Sun.* arXiv preprint arXiv:2505.21598, 2025. [[Paper]](https://arxiv.org/abs/2505.21598)
- **A theory of learning from different domains.** *Shai Ben-David, John Blitzer, Koby Crammer, et al.* Machine learning, 2010.
- **Domain adaptation with multiple sources.** *Yishay Mansour, Mehryar Mohri, Afshin Rostamizadeh.* Advances in neural information processing systems, 2008.
- **Optimal transport for domain adaptation.** *Nicolas Courty, Rémi Flamary, Devis Tuia, Alain Rakotomamonjy.* IEEE transactions on pattern analysis and machine intelligence, 2016.
- **From low intrinsic dimensionality to non-vacuous generalization bounds in deep multi-task learning.** *Hossein Zakerinia, Dorsa Ghobadi, Christoph H Lampert.* arXiv preprint arXiv:2501.19067, 2025. [[Paper]](https://arxiv.org/abs/2501.19067)
- **A Theory for Conditional Generative Modeling on Multiple Data Sources.** *Rongzhen Wang, Yan Zhang, Chenyu Zheng, Chongxuan Li, Guoqiang Wu.* Proceedings of the 42nd International Conference on Machine Learning, 2025. [[Paper]](https://proceedings.mlr.press/v267/wang25eu.html)
- **Data mixing laws: Optimizing data mixtures by predicting language modeling performance.** *Jiasheng Ye, Peiju Liu, Tianxiang Sun, et al.* arXiv preprint arXiv:2403.16952, 2024. [[Paper]](https://arxiv.org/abs/2403.16952)
- **BiMix: A Bivariate Data Mixing Law for Language Model Pretraining.** *Ce Ge, Zhijian Ma, Daoyuan Chen, Yaliang Li, Bolin Ding.* arXiv preprint arXiv:2405.14908, 2024. [[Paper]](https://arxiv.org/abs/2405.14908)
- **RegMix: Data Mixture as Regression for Language Model Pre-training.** *Qian Liu, Xiaosen Zheng, Niklas Muennighoff, et al.* The Thirteenth International Conference on Learning Representations, 2025. [[Paper]](https://openreview.net/forum?id=5BjQOUXq7i)
- **Optimizing pretraining data mixtures with llm-estimated utility.** *William Held, Bhargavi Paranjape, Punit Singh Koura, et al.* arXiv preprint arXiv:2501.11747, 2025. [[Paper]](https://arxiv.org/abs/2501.11747)
- **Doremi: Optimizing data mixtures speeds up language model pretraining.** *Sang Michael Xie, Hieu Pham, Xuanyi Dong, et al.* Advances in Neural Information Processing Systems, 2023.
- **DOGE: Domain Reweighting with Generalization Estimation.** *Simin Fan, Matteo Pagliardini, Martin Jaggi.* Proceedings of the 41st International Conference on Machine Learning, 2024. [[Paper]](https://proceedings.mlr.press/v235/fan24e.html)
- **ScaleBiO: Scalable Bilevel Optimization for LLM Data Reweighting.** *Rui Pan, Dylan Zhang, Hanning Zhang, et al.* Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), 2025. [[Paper]](https://aclanthology.org/2025.acl-long.1543/)

#### Data Deduplication & Filtering

- **Deduplicating Training Data Makes Language Models Better.** *Katherine Lee, Daphne Ippolito, Andrew Nystrom, et al.* Proceedings of the 60th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), 2022. [[Paper]](https://aclanthology.org/2022.acl-long.577/)
- **Deduplicating training data mitigates privacy risks in language models.** *Nikhil Kandpal, Eric Wallace, Colin Raffel.* International Conference on Machine Learning, 2022.
- **The pile: An 800gb dataset of diverse text for language modeling.** *Leo Gao, Stella Biderman, Sid Black, et al.* arXiv preprint arXiv:2101.00027, 2020. [[Paper]](https://arxiv.org/abs/2101.00027)
- **Approximate nearest neighbors: towards removing the curse of dimensionality.** *Piotr Indyk, Rajeev Motwani.* Proceedings of the thirtieth annual ACM symposium on Theory of computing, 1998.
- **FED: Fast and Efficient Dataset Deduplication Framework with GPU Acceleration.** *Youngjun Son, Chaewon Kim, Jaejin Lee.* arXiv preprint arXiv:2501.01046, 2025. [[Paper]](https://arxiv.org/abs/2501.01046)
- **The refinedweb dataset for falcon llm: Outperforming curated corpora with web data only.** *Guilherme Penedo, Quentin Malartic, Daniel Hesslow, et al.* Advances in Neural Information Processing Systems, 2023.
- **D4: Improving llm pretraining via document de-duplication and diversification.** *Kushal Tirumala, Daniel Simig, Armen Aghajanyan, Ari Morcos.* Advances in Neural Information Processing Systems, 2023.
- **SoftDedup: an Efficient Data Reweighting Method for Speeding Up Language Model Pre-training.** *Nan He, Weichen Xiong, Hanwen Liu, et al.* Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), 2024. [[Paper]](https://aclanthology.org/2024.acl-long.220/)

#### Memorization

- **Memorization in deep learning: A survey.** *Jiaheng Wei, Yanjun Zhang, Leo Zhang, et al.* ACM Computing Surveys, 2024.
- **The Mosaic Memory of Large Language Models.** *Igor Shilov, Matthieu Meeus, Yves-Alexandre de Montjoye.* arXiv preprint arXiv:2405.15523, 2024. [[Paper]](https://arxiv.org/abs/2405.15523)
- **Rethinking llm memorization through the lens of adversarial compression.** *Avi Schwarzschild, Zhili Feng, Pratyush Maini, Zachary Lipton, J Zico Kolter.* Advances in Neural Information Processing Systems, 2024.
- **Quantifying memorization across neural language models.** *Nicholas Carlini, Daphne Ippolito, Matthew Jagielski, et al.* The Eleventh International Conference on Learning Representations, 2022.
- **Scaling Laws for Fact Memorization of Large Language Models.** *Xingyu Lu, Xiaonan Li, Qinyuan Cheng, et al.* Findings of the Association for Computational Linguistics: EMNLP 2024. [[Paper]](https://aclanthology.org/2024.findings-emnlp.658/)
- **Entropy-Memorization Law: Evaluating Memorization Difficulty of Data in LLMs.** *Yizhan Huang, Zhe Yang, Meifang Chen, et al.* arXiv preprint arXiv:2507.06056, 2025. [[Paper]](https://arxiv.org/abs/2507.06056)
- **Emergent and predictable memorization in large language models.** *Stella Biderman, Usvsn Prashanth, Lintang Sutawika, et al.* Advances in Neural Information Processing Systems, 2023.
- **Memorization or Interpolation? Detecting LLM Memorization through Input Perturbation Analysis.** *Albérick Euraste Djiré, Abdoul Kader Kaboré, Earl T Barr, Jacques Klein, Tegawendé F Bissyandé.* arXiv preprint arXiv:2505.03019, 2025. [[Paper]](https://arxiv.org/abs/2505.03019)
- **Generalization v.s. Memorization: Tracing Language Models' Capabilities Back to Pretraining Data.** *Xinyi Wang, Antonis Antoniades, Yanai Elazar, et al.* The Thirteenth International Conference on Learning Representations, 2025. [[Paper]](https://openreview.net/forum?id=IQxBDLmVpT)
- **Memorization Sinks: Isolating Memorization during LLM Training.** *Gaurav Rohit Ghosal, Pratyush Maini, Aditi Raghunathan.* Proceedings of the 42nd International Conference on Machine Learning, 2025. [[Paper]](https://proceedings.mlr.press/v267/ghosal25a.html)

### Advanced Topics & Open Questions

#### Synthetic Data Generation

- **Position: Will we run out of data? Limits of LLM scaling based on human-generated data.** *Pablo Villalobos, Anson Ho, Jaime Sevilla, et al.* Forty-first International Conference on Machine Learning, 2024.
- **On LLMs-Driven Synthetic Data Generation, Curation, and Evaluation: A Survey.** *Lin Long, Rui Wang, Ruixuan Xiao, et al.* Findings of the Association for Computational Linguistics ACL 2024.
- **Datadreamer: A tool for synthetic data generation and reproducible llm workflows.** *Ajay Patel, Colin Raffel, Chris Callison-Burch.* arXiv preprint arXiv:2402.10379, 2024. [[Paper]](https://arxiv.org/abs/2402.10379)
- **ChatGPT outperforms crowd workers for text-annotation tasks.** *Fabrizio Gilardi, Meysam Alizadeh, Maël Kubli.* Proceedings of the National Academy of Sciences, 2023.
- **Knowledge-infused prompting: Assessing and advancing clinical text data generation with large language models.** *Ran Xu, Hejie Cui, Yue Yu, et al.* arXiv preprint arXiv:2311.00287, 2023. [[Paper]](https://arxiv.org/abs/2311.00287)
- **Better Synthetic Data by Retrieving and Transforming Existing Datasets.** *Saumya Gandhi, Ritu Gala, Vijay Viswanathan, Tongshuang Wu, Graham Neubig.* Findings of the Association for Computational Linguistics ACL 2024.
- **Best Practices and Lessons Learned on Synthetic Data.** *Ruibo Liu, Jerry Wei, Fangyu Liu, et al.* First Conference on Language Modeling, 2024.
- **Towards a Theoretical Understanding of Synthetic Data in LLM Post-Training: A Reverse-Bottleneck Perspective.** *Zeyu Gan, Yong Liu.* Proceedings of the Thirteenth International Conference on Learning Representations, 2025.
- **Rl on incorrect synthetic data scales the efficiency of llm math reasoning by eight-fold.** *Amrith Setlur, Saurabh Garg, Xinyang Geng, et al.* Advances in Neural Information Processing Systems, 2024.
- **The curse of recursion: Training on generated data makes models forget.** *Ilia Shumailov, Zakhar Shumaylov, Yiren Zhao, et al.* arXiv preprint arXiv:2305.17493, 2023. [[Paper]](https://arxiv.org/abs/2305.17493)
- **Synthetic Data Generation with Large Language Models for Text Classification: Potential and Limitations.** *Zhuoyan Li, Hangxiao Zhu, Zhuoran Lu, Ming Yin.* Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing. [[Paper]](https://aclanthology.org/2023.emnlp-main.647/)
- **The Parrot Dilemma: Human-Labeled vs. LLM-augmented Data in Classification Tasks.** *Anders Giovanni Møller, Arianna Pera, Jacob Dalsgaard, Luca Aiello.* Proceedings of the 18th Conference of the European Chapter of the Association for Computational Linguistics (Volume 2: Short Papers), 2024. [[Paper]](https://aclanthology.org/2024.eacl-short.17/)
- **Is Model Collapse Inevitable? Breaking the Curse of Recursion by Accumulating Real and Synthetic Data.** *Matthias Gerstgrasser, Rylan Schaeffer, Apratim Dey, et al.* First Conference on Language Modeling, 2024. [[Paper]](https://openreview.net/forum?id=5B2K4LRgmz)
- **Collapse or thrive? perils and promises of synthetic data in a self-generating world.** *Joshua Kazdan, Rylan Schaeffer, Apratim Dey, et al.* arXiv preprint arXiv:2410.16713, 2024. [[Paper]](https://arxiv.org/abs/2410.16713)
- **How bad is training on synthetic data? A statistical analysis of language model collapse.** *Mohamed El Amine Seddik, Suei-Wen Chen, Soufiane Hayou, Pierre Youssef, Merouane Abdelkader DEBBAH.* First Conference on Language Modeling, 2024. [[Paper]](https://openreview.net/forum?id=t3z6UlV09o)

#### Data Contamination

- **Unveiling the Spectrum of Data Contamination in Language Model: A Survey from Detection to Remediation.** *Chunyuan Deng, Yilun Zhao, Yuzhao Heng, et al.* Findings of the Association for Computational Linguistics: ACL 2024. [[Paper]](https://aclanthology.org/2024.findings-acl.951/)
- **A survey on data contamination for large language models.** *Yuxing Cheng, Yi Chang, Yuan Wu.* arXiv preprint arXiv:2502.14425, 2025. [[Paper]](https://arxiv.org/abs/2502.14425)
- **Benchmark data contamination of large language models: A survey.** *Cheng Xu, Shuhao Guan, Derek Greene, M Kechadi, et al.* arXiv preprint arXiv:2406.04244, 2024. [[Paper]](https://arxiv.org/abs/2406.04244)
- **Overestimation in LLM Evaluation: A Controlled Large-Scale Study on Data Contamination’s Impact on Machine Translation.** *Muhammed Yusuf Kocyigit, Eleftheria Briakou, Daniel Deutsch, et al.* Proceedings of the 42nd International Conference on Machine Learning, 2025. [[Paper]](https://proceedings.mlr.press/v267/kocyigit25a.html)
- **Task contamination: language models may not be few-shot anymore.** *Changmao Li, Jeffrey Flanigan.* Proceedings of the Thirty-Eighth AAAI Conference on Artificial Intelligence and Thirty-Sixth Conference on Innovative Applications of Artificial Intelligence and Fourteenth Symposium on Educational Advances in Artificial Intelligence, 2024.
- **Competition-Level Problems are Effective LLM Evaluators.** *Yiming Huang, Zhenghao Lin, Xiao Liu, et al.* Findings of the Association for Computational Linguistics: ACL 2024.
- **A taxonomy for data contamination in large language models.** *Medha Palavalli, Amanda Bertsch, Matthew R Gormley.* arXiv preprint arXiv:2407.08716, 2024. [[Paper]](https://arxiv.org/abs/2407.08716)
- **Privauditor: Benchmarking data protection vulnerabilities in llm adaptation techniques.** *Derui Zhu, Dingfan Chen, Xiongfei Wu, et al.* Advances in Neural Information Processing Systems, 2024.
- **How Contaminated Is Your Benchmark? Measuring Dataset Leakage in Large Language Models with Kernel Divergence.** *Hyeong Kyu Choi, Maxim Khanov, Hongxin Wei, Yixuan Li.* Proceedings of the 42nd International Conference on Machine Learning, 2025. [[Paper]](https://proceedings.mlr.press/v267/choi25b.html)
- **Investigating Data Contamination in Modern Benchmarks for Large Language Models.** *Chunyuan Deng, Yilun Zhao, Xiangru Tang, Mark Gerstein, Arman Cohan.* Proceedings of the 2024 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies (Volume 1: Long Papers).
- **Speak, Memory: An Archaeology of Books Known to ChatGPT/GPT-4.** *Kent Chang, Mackenzie Cramer, Sandeep Soni, David Bamman.* Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing.
- **Documenting Large Webtext Corpora: A Case Study on the Colossal Clean Crawled Corpus.** *Jesse Dodge, Maarten Sap, Ana Marasović, et al.* Proceedings of the 2021 Conference on Empirical Methods in Natural Language Processing.
- **Exploring the limits of transfer learning with a unified text-to-text transformer.** *Colin Raffel, Noam Shazeer, Adam Roberts, et al.* Journal of machine learning research, 2020.
- **Detecting Data Contamination from Reinforcement Learning Post-training for Large Language Models.** *Yongding Tao, Tian Wang, Yihong Dong, et al.* arXiv preprint arXiv:2510.09259, 2025. [[Paper]](https://arxiv.org/abs/2510.09259)

---

## Stage 2: Model Preparation Stage

<p align="center"><img src="assets/model-preparation-stage.png" width="92%" alt="Model Preparation Stage"></p>

> **Structured Evidence Summary:** See [Table 4: Model Preparation](tables/evidence-tables.md#table-4-model-preparation-stage) for assumption-by-assumption comparisons and `[T1]`–`[T4]` classifications.

### Core Theories & Methods

#### Representability of Models

- **Are transformers universal approximators of sequence-to-sequence functions?.** *Chulhee Yun, Srinadh Bhojanapalli, Ankit Singh Rawat, Sashank J Reddi, Sanjiv Kumar.* arXiv preprint arXiv:1912.10077, 2019. [[Paper]](https://arxiv.org/abs/1912.10077)
- **Approximation rate of the transformer architecture for sequence modeling.** *Haotian Jiang, Qianxiao Li.* Advances in Neural Information Processing Systems, 2024.
- **Are transformers with one layer self-attention using low-rank weight matrices universal approximators?.** *Tokio Kajitsuka, Issei Sato.* arXiv preprint arXiv:2307.14023, 2023. [[Paper]](https://arxiv.org/abs/2307.14023)
- **Sparsity is Combinatorial Depth: Quantifying MoE Expressivity via Tropical Geometry.** *Ye Su, Huayi Tang, Zixuan Gong, Yong Liu.* arXiv preprint arXiv:2602.03204, 2026. [[Paper]](https://arxiv.org/abs/2602.03204)
- **Variational Inference, Entropy, and Orthogonality: A Unified Theory of Mixture-of-Experts.** *Ye Su, Yong Liu.* arXiv preprint arXiv:2601.03577, 2026. [[Paper]](https://arxiv.org/abs/2601.03577)
- **Universal transformers.** *Mostafa Dehghani, Stephan Gouws, Oriol Vinyals, Jakob Uszkoreit, Łukasz Kaiser.* arXiv preprint arXiv:1807.03819, 2018. [[Paper]](https://arxiv.org/abs/1807.03819)
- **Attention is turing-complete.** *Jorge Pérez, Pablo Barceló, Javier Marinkovic.* Journal of Machine Learning Research, 2021.
- **Statistically meaningful approximation: a case study on approximating turing machines with transformers.** *Colin Wei, Yining Chen, Tengyu Ma.* Advances in Neural Information Processing Systems, 2022.
- **What formal languages can transformers express? a survey.** *Lena Strobl, William Merrill, Gail Weiss, David Chiang, Dana Angluin.* Transactions of the Association for Computational Linguistics, 2024.
- **Theoretical limitations of self-attention in neural sequence models.** *Michael Hahn.* Transactions of the Association for Computational Linguistics, 2020.
- **On the ability of self-attention networks to recognize counter languages.** *Satwik Bhattamishra, Kabir Ahuja, Navin Goyal.* Conference on Empirical Methods in Natural Language Processing, 2020.
- **Self-attention networks can process bounded hierarchical languages.** *Shunyu Yao, Binghui Peng, Christos Papadimitriou, Karthik Narasimhan.* arXiv preprint arXiv:2105.11115, 2021. [[Paper]](https://arxiv.org/abs/2105.11115)
- **Transformers are uninterpretable with myopic methods: a case study with bounded dyck grammars.** *Kaiyue Wen, Yuchen Li, Bingbin Liu, Andrej Risteski.* Advances in Neural Information Processing Systems, 2023.
- **Transformers learn shortcuts to automata.** *Bingbin Liu, Jordan T Ash, Surbhi Goel, Akshay Krishnamurthy, Cyril Zhang.* arXiv preprint arXiv:2210.10749, 2022. [[Paper]](https://arxiv.org/abs/2210.10749)
- **The parallelism tradeoff: Limitations of log-precision transformers.** *William Merrill, Ashish Sabharwal.* Transactions of the Association for Computational Linguistics, 2023.
- **Chain of thought empowers transformers to solve inherently serial problems.** *Zhiyuan Li, Hong Liu, Denny Zhou, Tengyu Ma.* arXiv preprint arXiv:2402.12875, 2024. [[Paper]](https://arxiv.org/abs/2402.12875)
- **Formal language recognition by hard attention transformers: Perspectives from circuit complexity.** *Yiding Hao, Dana Angluin, Robert Frank.* Transactions of the Association for Computational Linguistics, 2022.
- **Representational strengths and limitations of transformers.** *Clayton Sanford, Daniel J Hsu, Matus Telgarsky.* Advances in Neural Information Processing Systems, 2023.
- **Transformers, parallel computation, and logarithmic depth.** *Clayton Sanford, Daniel Hsu, Matus Telgarsky.* arXiv preprint arXiv:2402.09268, 2024. [[Paper]](https://arxiv.org/abs/2402.09268)
- **On limitations of the transformer architecture.** *Binghui Peng, Srini Narayanan, Christos Papadimitriou.* Collegium Beatus Rhenanus, 2024.
- **Theoretical limitations of multi-layer transformer.** *Lijie Chen, Binghui Peng, Hongxun Wu.* arXiv preprint arXiv:2412.02975, 2024. [[Paper]](https://arxiv.org/abs/2412.02975)
- **Just read twice: closing the recall gap for recurrent language models.** *Simran Arora, Aman Timalsina, Aaryan Singhal, et al.* arXiv preprint arXiv:2407.05483, 2024. [[Paper]](https://arxiv.org/abs/2407.05483)

#### Optimization Characteristics of Models

- **Trained transformers learn linear models in-context.** *Ruiqi Zhang, Spencer Frei, Peter L Bartlett.* arXiv preprint arXiv:2306.09927, 2023. [[Paper]](https://arxiv.org/abs/2306.09927)
- **On the Training Convergence of Transformers for In-Context Classification of Gaussian Mixtures.** *Wei Shen, Ruida Zhou, Jing Yang, Cong Shen.* Forty-second International Conference on Machine Learning, 2025.
- **Trained Transformers Learn Linear Models In-Context.** *Ruiqi Zhang, Spencer Frei, Peter L. Bartlett.* Journal of Machine Learning Research, 2024.
- **Unveiling Induction Heads: Provable Training Dynamics and Feature Learning in Transformers.** *Siyu Chen, Heejune Sheen, Tianhao Wang, Zhuoran Yang.* Advances in Neural Information Processing Systems, 2024.
- **Disentangling Feature Structure: A Mathematically Provable Two-Stage Training Dynamics in Transformers.** *Zixuan Gong, Jiaye Teng, Yong Liu.* arXiv preprint arXiv:2502.20681, 2025. [[Paper]](https://arxiv.org/abs/2502.20681)
- **On Mesa-Optimization in Autoregressively Trained Transformers: Emergence and Capability.** *Chenyu Zheng, Wei Huang, Rongzhen Wang, et al.* Advances in Neural Information Processing Systems, 2024.
- **Training Dynamics of Multi-Head Softmax Attention for In-Context Learning: Emergence, Convergence, and Optimality.** *Siyu Chen, Heejune Sheen, Tianhao Wang, Zhuoran Yang.* The Thirty Seventh Annual Conference on Learning Theory, 2024.
- **In-context Convergence of Transformers.** *Yu Huang, Yuan Cheng, Yingbin Liang.* Forty-first International Conference on Machine Learning, 2024.
- **Transformers Learn Nonlinear Features In Context: Nonconvex Mean-field Dynamics on the Attention Landscape.** *Juno Kim, Taiji Suzuki.* Forty-first International Conference on Machine Learning, 2024.
- **Understanding Factual Recall in Transformers via Associative Memories.** *Eshaan Nichani, Jason D. Lee, Alberto Bietti.* The Thirteenth International Conference on Learning Representations, 2025.
- **Scan and Snap: Understanding Training Dynamics and Token Composition in 1-layer Transformer.** *Yuandong Tian, Yiping Wang, Beidi Chen, Simon S. Du.* Advances in Neural Information Processing Systems, 2023.
- **Learning and Transferring Sparse Contextual Bigrams with Linear Transformers.** *Yunwei Ren, Zixuan Wang, Jason D. Lee.* Advances in Neural Information Processing Systems, 2024.
- **Understanding LLM Behaviors via Compression: Data Generation, Knowledge Acquisition and Scaling Laws.** *Zhixuan Pan, Shaowen Wang, Jian Li.* arXiv preprint arXiv:2504.09597, 2025. [[Paper]](https://arxiv.org/abs/2504.09597)
- **Understanding Warmup-Stable-Decay Learning Rates: A River Valley Loss Landscape View.** *Kaiyue Wen, Zhiyuan Li, Jason S. Wang, et al.* The Thirteenth International Conference on Learning Representations, 2025.
- **Neural Thermodynamic Laws for Large Language Model Training.** *Ziming Liu, Yizhou Liu, Jeff Gore, Max Tegmark.* arXiv preprint arXiv:2505.10559, 2025. [[Paper]](https://arxiv.org/abs/2505.10559)
- **What Makes Looped Transformers Perform Better Than Non-Recursive Ones (Provably).** *Zixuan Gong, Jiaye Teng, Yong Liu.* arXiv preprint arXiv:2510.10089, 2025. [[Paper]](https://arxiv.org/abs/2510.10089)

#### Theoretical Design of Models

- **Learning fast approximations of sparse coding.** *Karol Gregor, Yann LeCun.* Proceedings of the 27th international conference on international conference on machine learning, 2010.
- **Stable and interpretable unrolled dictionary learning.** *Bahareh Tolooshams, Demba Ba.* arXiv preprint arXiv:2106.00058, 2021. [[Paper]](https://arxiv.org/abs/2106.00058)
- **The forward-forward algorithm: Some preliminary investigations.** *Geoffrey Hinton.* arXiv preprint arXiv:2212.13345, 2022. [[Paper]](https://arxiv.org/abs/2212.13345)
- **Algorithm unrolling: Interpretable, efficient deep learning for signal and image processing.** *Vishal Monga, Yuelong Li, Yonina C Eldar.* IEEE Signal Processing Magazine, 2021.
- **ISTA-Net: Interpretable optimization-inspired deep network for image compressive sensing.** *Jian Zhang, Bernard Ghanem.* Proceedings of the IEEE conference on computer vision and pattern recognition, 2018.
- **Contranorm: A contrastive learning perspective on oversmoothing and beyond.** *Xiaojun Guo, Yifei Wang, Tianqi Du, Yisen Wang.* arXiv preprint arXiv:2303.06562, 2023. [[Paper]](https://arxiv.org/abs/2303.06562)
- **White-box transformers via sparse rate reduction.** *Yaodong Yu, Sam Buchanan, Druv Pai, et al.* Advances in Neural Information Processing Systems, 2023.
- **White-Box Transformers via Sparse Rate Reduction: Compression Is All There Is?.** *Yaodong Yu, Sam Buchanan, Druv Pai, et al.* Journal of Machine Learning Research, 2024.
- **Emergence of segmentation with minimalistic white-box transformers.** *Yaodong Yu, Tianzhe Chu, Shengbang Tong, et al.* arXiv preprint arXiv:2308.16271, 2023. [[Paper]](https://arxiv.org/abs/2308.16271)
- **Understanding the robustness in vision transformers.** *Daquan Zhou, Zhiding Yu, Enze Xie, et al.* International conference on machine learning, 2022.
- **Attention-Only Transformers via Unrolled Subspace Denoising.** *Peng Wang, Yifu Lu, Yaodong Yu, et al.* arXiv preprint arXiv:2506.03790, 2025. [[Paper]](https://arxiv.org/abs/2506.03790)
- **Transformers from an optimization perspective.** *Yongyi Yang, David P Wipf, et al.* Advances in Neural Information Processing Systems, 2022.
- **Transformers as Intrinsic Optimizers: Forward Inference through the Energy Principle.** *Ruifeng Ren, Sheng Ouyang, Huayi Tang, Yong Liu.* arXiv preprint arXiv:2511.00907, 2025. [[Paper]](https://arxiv.org/abs/2511.00907)
- **Segmentation of multivariate mixed data via lossy data coding and compression.** *Yi Ma, Harm Derksen, Wei Hong, John Wright.* IEEE transactions on pattern analysis and machine intelligence, 2007.
- **Learning diverse and discriminative representations via the principle of maximal coding rate reduction.** *Yaodong Yu, Kwan Ho Ryan Chan, Chong You, Chaobing Song, Yi Ma.* Advances in neural information processing systems, 2020.
- **ReduNet: A white-box deep network from the principle of maximizing rate reduction.** *Kwan Ho Ryan Chan, Yaodong Yu, Chong You, et al.* Journal of machine learning research, 2022.
- **Hopfield networks is all you need.** *Hubert Ramsauer, Bernhard Schäfl, Johannes Lehner, et al.* arXiv preprint arXiv:2008.02217, 2020. [[Paper]](https://arxiv.org/abs/2008.02217)
- **Energy transformer.** *Benjamin Hoover, Yuchen Liang, Bao Pham, et al.* Advances in neural information processing systems, 2023.
- **On sparse modern hopfield model.** *Jerry Yao-Chieh Hu, Donglin Yang, Dennis Wu, et al.* Advances in neural information processing systems, 2023.
- **STanhop: Sparse tandem hopfield model for memory-enhanced time series prediction.** *Dennis Wu, Jerry Yao-Chieh Hu, Weijian Li, Bo-Yu Chen, Han Liu.* arXiv preprint arXiv:2312.17346, 2023. [[Paper]](https://arxiv.org/abs/2312.17346)
- **Hyper-SET: Designing Transformers via Hyperspherical Energy Minimization.** *Yunzhe Hu, Difan Zou, Dong Xu.* arXiv preprint arXiv:2502.11646, 2025. [[Paper]](https://arxiv.org/abs/2502.11646)
- **Learning to (learn at test time): Rnns with expressive hidden states.** *Yu Sun, Xinhao Li, Karan Dalal, et al.* arXiv preprint arXiv:2407.04620, 2024. [[Paper]](https://arxiv.org/abs/2407.04620)
- **Gated linear attention transformers with hardware-efficient training.** *Songlin Yang, Bailin Wang, Yikang Shen, Rameswar Panda, Yoon Kim.* arXiv preprint arXiv:2312.06635, 2023. [[Paper]](https://arxiv.org/abs/2312.06635)
- **MesaNet: Sequence Modeling by Locally Optimal Test-Time Training.** *Johannes von Oswald, Nino Scherrer, Seijin Kobayashi, et al.* arXiv preprint arXiv:2506.05233, 2025. [[Paper]](https://arxiv.org/abs/2506.05233)
- **Test-time regression: a unifying framework for designing sequence models with associative memory.** *Ke Alexander Wang, Jiaxin Shi, Emily B Fox.* arXiv preprint arXiv:2501.12352, 2025. [[Paper]](https://arxiv.org/abs/2501.12352)
- **Titans: Learning to memorize at test time.** *Ali Behrouz, Peilin Zhong, Vahab Mirrokni.* arXiv preprint arXiv:2501.00663, 2024. [[Paper]](https://arxiv.org/abs/2501.00663)
- **It's All Connected: A Journey Through Test-Time Memorization, Attentional Bias, Retention, and Online Optimization.** *Ali Behrouz, Meisam Razaviyayn, Peilin Zhong, Vahab Mirrokni.* arXiv preprint arXiv:2504.13173, 2025. [[Paper]](https://arxiv.org/abs/2504.13173)
- **Transformers are rnns: Fast autoregressive transformers with linear attention.** *Angelos Katharopoulos, Apoorv Vyas, Nikolaos Pappas, François Fleuret.* International conference on machine learning, 2020.
- **Rethinking attention with performers.** *Krzysztof Choromanski, Valerii Likhosherstov, David Dohan, et al.* arXiv preprint arXiv:2009.14794, 2020. [[Paper]](https://arxiv.org/abs/2009.14794)
- **Towards understanding how transformers learn in-context through a representation learning lens.** *Ruifeng Ren, Yong Liu.* Advances in Neural Information Processing Systems, 2024.
- **Retentive network: A successor to transformer for large language models.** *Yutao Sun, Li Dong, Shaohan Huang, et al.* arXiv preprint arXiv:2307.08621, 2023. [[Paper]](https://arxiv.org/abs/2307.08621)
- **Resurrecting recurrent neural networks for long sequences.** *Antonio Orvieto, Samuel L Smith, Albert Gu, et al.* International Conference on Machine Learning, 2023.
- **Rwkv: Reinventing rnns for the transformer era.** *Bo Peng, Eric Alcaide, Quentin Anthony, et al.* arXiv preprint arXiv:2305.13048, 2023. [[Paper]](https://arxiv.org/abs/2305.13048)
- **Transformers are SSMs: Generalized models and efficient algorithms through structured state space duality.** *Tri Dao, Albert Gu.* arXiv preprint arXiv:2405.21060, 2024. [[Paper]](https://arxiv.org/abs/2405.21060)
- **Demystify Mamba in Vision: A Linear Attention Perspective.** *Dongchen Han, Ziyi Wang, Zhuofan Xia, et al.* arXiv preprint arXiv:2405.16605, 2024. [[Paper]](https://arxiv.org/abs/2405.16605)
- **Exploring the Limitations of Mamba in COPY and CoT Reasoning.** *Ruifeng Ren, Zhicong Li, Yong Liu.* arXiv preprint arXiv:2410.03810, 2024. [[Paper]](https://arxiv.org/abs/2410.03810)
- **Learning to control fast-weight memories: An alternative to dynamic recurrent networks.** *Jürgen Schmidhuber.* Neural Computation, 1992.
- **Gated delta networks: Improving mamba2 with delta rule.** *Songlin Yang, Jan Kautz, Ali Hatamizadeh.* arXiv preprint arXiv:2412.06464, 2024. [[Paper]](https://arxiv.org/abs/2412.06464)
- **Longhorn: State space models are amortized online learners.** *Bo Liu, Rui Wang, Lemeng Wu, et al.* arXiv preprint arXiv:2407.14207, 2024. [[Paper]](https://arxiv.org/abs/2407.14207)
- **Gated delta networks: Improving mamba2 with delta rule.** *Songlin Yang, Jan Kautz, Ali Hatamizadeh.* arXiv preprint arXiv:2412.06464, 2024. [[Paper]](https://arxiv.org/abs/2412.06464)

### Advanced Topics & Open Questions

#### Linear Models & No Free Lunch

- **Attention is all you need.** *Ashish Vaswani, Noam Shazeer, Niki Parmar, et al.* Advances in neural information processing systems, 2017.
- **Retentive network: A successor to transformer for large language models.** *Yutao Sun, Li Dong, Shaohan Huang, et al.* arXiv preprint arXiv:2307.08621, 2023. [[Paper]](https://arxiv.org/abs/2307.08621)
- **Rwkv: Reinventing rnns for the transformer era.** *Bo Peng, Eric Alcaide, Quentin Anthony, et al.* arXiv preprint arXiv:2305.13048, 2023. [[Paper]](https://arxiv.org/abs/2305.13048)
- **Gated linear attention transformers with hardware-efficient training.** *Songlin Yang, Bailin Wang, Yikang Shen, Rameswar Panda, Yoon Kim.* arXiv preprint arXiv:2312.06635, 2023. [[Paper]](https://arxiv.org/abs/2312.06635)
- **Learning to (learn at test time): Rnns with expressive hidden states.** *Yu Sun, Xinhao Li, Karan Dalal, et al.* arXiv preprint arXiv:2407.04620, 2024. [[Paper]](https://arxiv.org/abs/2407.04620)
- **Mamba: Linear-time sequence modeling with selective state spaces.** *Albert Gu, Tri Dao.* arXiv preprint arXiv:2312.00752, 2023. [[Paper]](https://arxiv.org/abs/2312.00752)
- **Transformers are SSMs: Generalized models and efficient algorithms through structured state space duality.** *Tri Dao, Albert Gu.* arXiv preprint arXiv:2405.21060, 2024. [[Paper]](https://arxiv.org/abs/2405.21060)
- **Longhorn: State space models are amortized online learners.** *Bo Liu, Rui Wang, Lemeng Wu, et al.* arXiv preprint arXiv:2407.14207, 2024. [[Paper]](https://arxiv.org/abs/2407.14207)
- **Gated delta networks: Improving mamba2 with delta rule.** *Songlin Yang, Jan Kautz, Ali Hatamizadeh.* arXiv preprint arXiv:2412.06464, 2024. [[Paper]](https://arxiv.org/abs/2412.06464)
- **Gated delta networks: Improving mamba2 with delta rule.** *Songlin Yang, Jan Kautz, Ali Hatamizadeh.* arXiv preprint arXiv:2412.06464, 2024. [[Paper]](https://arxiv.org/abs/2412.06464)
- **Test-time regression: a unifying framework for designing sequence models with associative memory.** *Ke Alexander Wang, Jiaxin Shi, Emily B Fox.* arXiv preprint arXiv:2501.12352, 2025. [[Paper]](https://arxiv.org/abs/2501.12352)
- **Repeat after me: Transformers are better than state space models at copying.** *Samy Jelassi, David Brandfonbrener, Sham M Kakade, Eran Malach.* arXiv preprint arXiv:2402.01032, 2024. [[Paper]](https://arxiv.org/abs/2402.01032)
- **Rnns are not transformers (yet): The key bottleneck on in-context retrieval.** *Kaiyue Wen, Xingyu Dang, Kaifeng Lyu.* arXiv preprint arXiv:2402.18510, 2024. [[Paper]](https://arxiv.org/abs/2402.18510)
- **Separations in the representational capabilities of transformers and recurrent architectures.** *Satwik Bhattamishra, Michael Hahn, Phil Blunsom, Varun Kanade.* Advances in Neural Information Processing Systems, 2024.
- **The illusion of state in state-space models.** *William Merrill, Jackson Petty, Ashish Sabharwal.* arXiv preprint arXiv:2404.08819, 2024. [[Paper]](https://arxiv.org/abs/2404.08819)
- **Unlocking state-tracking in linear rnns through negative eigenvalues.** *Riccardo Grazzi, Julien Siems, Arber Zela, et al.* arXiv preprint arXiv:2411.12537, 2024. [[Paper]](https://arxiv.org/abs/2411.12537)
- **Deltaproduct: Improving state-tracking in linear rnns via householder products.** *Julien Siems, Timur Carstensen, Arber Zela, et al.* arXiv preprint arXiv:2502.10297, 2025. [[Paper]](https://arxiv.org/abs/2502.10297)
- **An Empirical Study of Mamba-based Language Models.** *Roger Waleffe, Wonmin Byeon, Duncan Riach, et al.* arXiv preprint arXiv:2406.07887, 2024. [[Paper]](https://arxiv.org/abs/2406.07887)
- **Jamba: A hybrid transformer-mamba language model.** *Opher Lieber, Barak Lenz, Hofit Bata, et al.* arXiv preprint arXiv:2403.19887, 2024. [[Paper]](https://arxiv.org/abs/2403.19887)
- **Zamba: A compact 7b ssm hybrid model.** *Paolo Glorioso, Quentin Anthony, Yury Tokpanov, et al.* arXiv preprint arXiv:2405.16712, 2024. [[Paper]](https://arxiv.org/abs/2405.16712)
- **Understanding Transformer from the Perspective of Associative Memory.** *Shu Zhong, Mingyu Xu, Tenglong Ao, Guang Shi.* arXiv preprint arXiv:2505.19488, 2025. [[Paper]](https://arxiv.org/abs/2505.19488)
- **DeltaFormer: Unlock the state space of Transformer.** *Mingyu Xu, Tenglong Ao, Jiaao He, et al.* The Thirty-ninth Annual Conference on Neural Information Processing Systems, 2025.

#### Recurrent Models & Looped Transformers

- **Chain-of-thought prompting elicits reasoning in large language models.** *Jason Wei, Xuezhi Wang, Dale Schuurmans, et al.* Advances in neural information processing systems, 2022.
- **Towards revealing the mystery behind chain of thought: a theoretical perspective.** *Guhao Feng, Bohang Zhang, Yuntian Gu, et al.* Advances in Neural Information Processing Systems, 2024.
- **Auto-regressive next-token predictors are universal learners.** *Eran Malach.* arXiv preprint arXiv:2309.06979, 2023. [[Paper]](https://arxiv.org/abs/2309.06979)
- **The expressive power of transformers with chain of thought.** *William Merrill, Ashish Sabharwal.* arXiv preprint arXiv:2310.07923, 2023. [[Paper]](https://arxiv.org/abs/2310.07923)
- **Chain of thought empowers transformers to solve inherently serial problems.** *Zhiyuan Li, Hong Liu, Denny Zhou, Tengyu Ma.* arXiv preprint arXiv:2402.12875, 2024. [[Paper]](https://arxiv.org/abs/2402.12875)
- **Enhancing auto-regressive chain-of-thought through loop-aligned reasoning.** *Qifan Yu, Zhenyu He, Sijie Li, et al.* arXiv preprint arXiv:2502.08482, 2025. [[Paper]](https://arxiv.org/abs/2502.08482)
- **Scaling laws for neural language models.** *Jared Kaplan, Sam McCandlish, Tom Henighan, et al.* arXiv preprint arXiv:2001.08361, 2020. [[Paper]](https://arxiv.org/abs/2001.08361)
- **Training compute-optimal large language models.** *Jordan Hoffmann, Sebastian Borgeaud, Arthur Mensch, et al.* arXiv preprint arXiv:2203.15556, 2022. [[Paper]](https://arxiv.org/abs/2203.15556)
- **Scaling llm test-time compute optimally can be more effective than scaling model parameters.** *Charlie Snell, Jaehoon Lee, Kelvin Xu, Aviral Kumar.* arXiv preprint arXiv:2408.03314, 2024. [[Paper]](https://arxiv.org/abs/2408.03314)
- **Scaling up test-time compute with latent reasoning: A recurrent depth approach.** *Jonas Geiping, Sean McLeish, Neel Jain, et al.* arXiv preprint arXiv:2502.05171, 2025. [[Paper]](https://arxiv.org/abs/2502.05171)
- **Scaling Latent Reasoning via Looped Language Models.** *Rui-Jie Zhu, Zixuan Wang, Kai Hua, et al.* arXiv preprint arXiv:2510.25741, 2025. [[Paper]](https://arxiv.org/abs/2510.25741)
- **Parallel Loop Transformer for Efficient Test-Time Computation Scaling.** *Bohong Wu, Mengzhao Chen, Xiang Luo, et al.* arXiv preprint arXiv:2510.24824, 2025. [[Paper]](https://arxiv.org/abs/2510.24824)
- **Universal transformers.** *Mostafa Dehghani, Stephan Gouws, Oriol Vinyals, Jakob Uszkoreit, Łukasz Kaiser.* arXiv preprint arXiv:1807.03819, 2018. [[Paper]](https://arxiv.org/abs/1807.03819)
- **Looped transformers as programmable computers.** *Angeliki Giannou, Shashank Rajput, Jy-yong Sohn, et al.* International Conference on Machine Learning, 2023.
- **Looped transformers are better at learning learning algorithms.** *Liu Yang, Kangwook Lee, Robert Nowak, Dimitris Papailiopoulos.* arXiv preprint arXiv:2311.12424, 2023. [[Paper]](https://arxiv.org/abs/2311.12424)
- **Can looped transformers learn to implement multi-step gradient descent for in-context learning?.** *Khashayar Gatmiry, Nikunj Saunshi, Sashank J Reddi, Stefanie Jegelka, Sanjiv Kumar.* arXiv preprint arXiv:2410.08292, 2024. [[Paper]](https://arxiv.org/abs/2410.08292)
- **Looped transformers for length generalization.** *Ying Fan, Yilun Du, Kannan Ramchandran, Kangwook Lee.* arXiv preprint arXiv:2409.15647, 2024. [[Paper]](https://arxiv.org/abs/2409.15647)
- **Enhancing auto-regressive chain-of-thought through loop-aligned reasoning.** *Qifan Yu, Zhenyu He, Sijie Li, et al.* arXiv preprint arXiv:2502.08482, 2025. [[Paper]](https://arxiv.org/abs/2502.08482)
- **Reasoning with latent thoughts: On the power of looped transformers.** *Nikunj Saunshi, Nishanth Dikkala, Zhiyuan Li, Sanjiv Kumar, Sashank J Reddi.* arXiv preprint arXiv:2502.17416, 2025. [[Paper]](https://arxiv.org/abs/2502.17416)
- **Scaling Latent Reasoning via Looped Language Models.** *Rui-Jie Zhu, Zixuan Wang, Kai Hua, et al.* arXiv preprint arXiv:2510.25741, 2025. [[Paper]](https://arxiv.org/abs/2510.25741)
- **Parallel Loop Transformer for Efficient Test-Time Computation Scaling.** *Bohong Wu, Mengzhao Chen, Xiang Luo, et al.* arXiv preprint arXiv:2510.24824, 2025. [[Paper]](https://arxiv.org/abs/2510.24824)
- **Mixture-of-recursions: Learning dynamic recursive depths for adaptive token-level computation.** *Sangmin Bae, Yujin Kim, Reza Bayat, et al.* arXiv preprint arXiv:2507.10524, 2025. [[Paper]](https://arxiv.org/abs/2507.10524)

---

## Stage 3: Training Stage

<p align="center"><img src="assets/training-stage.png" width="92%" alt="Training Stage"></p>

> **Structured Evidence Summary:** See [Tables 5 & 6: Pre-Training and Model Tuning](tables/evidence-tables.md#table-5-training-stage--pre-training) for assumption-by-assumption comparisons and `[T1]`–`[T4]` classifications.

### Core Theories & Methods

#### Analysis on Pre-Training

- **Scaling laws for neural language models.** *Jared Kaplan, Sam McCandlish, Tom Henighan, et al.* arXiv preprint arXiv:2001.08361, 2020. [[Paper]](https://arxiv.org/abs/2001.08361)
- **A mathematical exploration of why language models help solve downstream tasks.** *Nikunj Saunshi, Sadhika Malladi, Sanjeev Arora.* arXiv preprint arXiv:2010.03648, 2020. [[Paper]](https://arxiv.org/abs/2010.03648)
- **Why do pretrained language models help in downstream tasks? an analysis of head and prompt tuning.** *Colin Wei, Sang Michael Xie, Tengyu Ma.* Advances in Neural Information Processing Systems, 2021.
- **Blessing of class diversity in pre-training.** *Yulai Zhao, Jianshu Chen, Simon Du.* International Conference on Artificial Intelligence and Statistics, 2023.
- **On the generalization ability of unsupervised pretraining.** *Yuyang Deng, Junyuan Hong, Jiayu Zhou, Mehrdad Mahdavi.* International Conference on Artificial Intelligence and Statistics, 2024.
- **Contextures: Representations from Contexts.** *Runtian Zhai, Kai Yang, Burak Varıcı, et al.* Proceedings of the 42nd International Conference on Machine Learning, 2025. [[Paper]](https://proceedings.mlr.press/v267/zhai25c.html)
- **Assessing Pre-Trained Models for Transfer Learning Through Distribution of Spectral Components.** *Tengxue Zhang, Yang Shu, Xinyang Chen, et al.* Proceedings of the AAAI Conference on Artificial Intelligence, 2025.
- **Training compute-optimal large language models.** *Jordan Hoffmann, Sebastian Borgeaud, Arthur Mensch, et al.* Proceedings of the 36th International Conference on Neural Information Processing Systems, 2022.
- **A tale of tails: model collapse as a change of scaling laws.** *Elvis Dohmatob, Yunzhen Feng, Pu Yang, Francois Charton, Julia Kempe.* Proceedings of the 41st International Conference on Machine Learning, 2024.
- **Observational scaling laws and the predictability of langauge model performance.** *Yangjun Ruan, Chris J Maddison, Tatsunori B Hashimoto.* Advances in Neural Information Processing Systems, 2024.
- **U-shaped and Inverted-U Scaling behind Emergent Abilities of Large Language Models.** *Tung-Yu Wu, Melody Lo.* The Thirteenth International Conference on Learning Representations, 2025. [[Paper]](https://openreview.net/forum?id=jjfve2gIXe)
- **Explaining neural scaling laws.** *Yasaman Bahri, Ethan Dyer, Jared Kaplan, Jaehoon Lee, Utkarsh Sharma.* Proceedings of the National Academy of Sciences, 2024.
- **Understanding scaling laws with statistical and approximation theory for transformer neural networks on intrinsically low-dimensional data.** *Alexander Havrilla, Wenjing Liao.* Advances in Neural Information Processing Systems, 2024.
- **Pre-training under infinite compute.** *Konwoo Kim, Suhas Kotha, Percy Liang, Tatsunori Hashimoto.* arXiv preprint arXiv:2509.14786, 2025. [[Paper]](https://arxiv.org/abs/2509.14786)
- **Relative Scaling Laws for LLMs.** *William Held, David Hall, Percy Liang, Diyi Yang.* arXiv preprint arXiv:2510.24626, 2025. [[Paper]](https://arxiv.org/abs/2510.24626)
- **Superposition Yields Robust Neural Scaling.** *Yizhou Liu, Ziming Liu, Jeff Gore.* The Thirty-ninth Annual Conference on Neural Information Processing Systems, 2025. [[Paper]](https://openreview.net/forum?id=knPz7gtjPW)
- **Effective Frontiers: A Unification of Neural Scaling Laws.** *Jiaxuan Zou, Zixuan Gong, Ye Su, Huayi Tang, Yong Liu.* arXiv preprint arXiv:2602.02593, 2026. [[Paper]](https://arxiv.org/abs/2602.02593)
- **An Observation on Generalization.** *Ilya Sutskever.* Large Language Models and Transformers Workshop, Simons Institute, 2023.
- **Language modeling is compression.** *Grégoire Delétang, Anian Ruoss, Paul-Ambroise Duquenne, et al.* arXiv preprint arXiv:2309.10668, 2023. [[Paper]](https://arxiv.org/abs/2309.10668)
- **Compression represents intelligence linearly.** *Yuzhen Huang, Jinghan Zhang, Zifei Shan, Junxian He.* arXiv preprint arXiv:2404.09937, 2024. [[Paper]](https://arxiv.org/abs/2404.09937)
- **Understanding LLM Behaviors via Compression: Data Generation, Knowledge Acquisition and Scaling Laws.** *Zhixuan Pan, Shaowen Wang, Jian Li.* arXiv preprint arXiv:2504.09597, 2025. [[Paper]](https://arxiv.org/abs/2504.09597)
- **A mathematical theory of communication.** *Claude E Shannon.* The Bell system technical journal, 1948.
- **Revisiting transformers through the lens of low entropy and dynamic sparsity.** *Ruifeng Ren, Yong Liu.* arXiv preprint arXiv:2504.18929, 2025. [[Paper]](https://arxiv.org/abs/2504.18929)
- **Universal artificial intelligence: Sequential decisions based on algorithmic probability.** *Marcus Hutter.* Springer Science & Business Media, 2005.

#### Guarantees of Model Tuning

- **Training language models to follow instructions with human feedback.** *Long Ouyang, Jeffrey Wu, Xu Jiang, et al.* Advances in neural information processing systems, 2022.
- **Learning Dynamics of LLM Finetuning.** *Yi Ren, Danica J. Sutherland.* The Thirteenth International Conference on Learning Representations, 2025. [[Paper]](https://openreview.net/forum?id=tPNHOoZFl9)
- **Towards a unified view of parameter-efficient transfer learning.** *Junxian He, Chunting Zhou, Xuezhe Ma, Taylor Berg-Kirkpatrick, Graham Neubig.* arXiv preprint arXiv:2110.04366, 2021. [[Paper]](https://arxiv.org/abs/2110.04366)
- **Exploring the limits of transfer learning with a unified text-to-text transformer.** *Colin Raffel, Noam Shazeer, Adam Roberts, et al.* Journal of machine learning research, 2020.
- **When Do Prompting and Prefix-Tuning Work? A Theory of Capabilities and Limitations.** *Aleksandar Petrov, Philip Torr, Adel Bibi.* The Twelfth International Conference on Learning Representations, 2024. [[Paper]](https://openreview.net/forum?id=JewzobRhay)
- **On the role of attention in prompt-tuning.** *Samet Oymak, Ankit Singh Rawat, Mahdi Soltanolkotabi, Christos Thrampoulidis.* International Conference on Machine Learning, 2023.
- **ADePT: Adaptive Decomposed Prompt Tuning for Parameter-Efficient Fine-tuning.** *Pengwei Tang, Xiaolin Hu, Yong Liu.* The Thirteenth International Conference on Learning Representations, 2025. [[Paper]](https://openreview.net/forum?id=fswihJIYbd)
- **LoRA: Low-Rank Adaptation of Large Language Models.** *Edward J Hu, yelong shen, Phillip Wallis, et al.* International Conference on Learning Representations, 2022. [[Paper]](https://openreview.net/forum?id=nZeVKeeFYf9)
- **A survey on lora of large language models.** *Yuren Mao, Yuhang Ge, Yijiang Fan, et al.* Frontiers of Computer Science, 2025.
- **A kernel-based view of language model fine-tuning.** *Sadhika Malladi, Alexander Wettig, Dingli Yu, Danqi Chen, Sanjeev Arora.* International Conference on Machine Learning, 2023.
- **The Expressive Power of Low-Rank Adaptation.** *Yuchen Zeng, Kangwook Lee.* The Twelfth International Conference on Learning Representations, 2024. [[Paper]](https://openreview.net/forum?id=likXVjmh3E)
- **LoRA Training in the NTK Regime has No Spurious Local Minima.** *Uijeong Jang, Jason D Lee, Ernest K Ryu.* International Conference on Machine Learning, 2024.
- **LoRA Training Provably Converges to a Low-Rank Global Minimum Or It Fails Loudly (But it Probably Won’t Fail).** *Junsu Kim, Jaeyeon Kim, Ernest K. Ryu.* Proceedings of the 42nd International Conference on Machine Learning, 2025. [[Paper]](https://proceedings.mlr.press/v267/kim25n.html)
- **Asymmetry in low-rank adapters of foundation models.** *Jiacheng Zhu, Kristjan Greenewald, Kimia Nadjahi, et al.* Proceedings of the 41st International Conference on Machine Learning, 2024.
- **The impact of initialization on lora finetuning dynamics.** *Soufiane Hayou, Nikhil Ghosh, Bin Yu.* Advances in Neural Information Processing Systems, 2024.
- **Beyond Zero Initialization: Investigating the Impact of Non-Zero Initialization on LoRA Fine-Tuning Dynamics.** *Shiwei Li, Xiandi Luo, Xing Tang, et al.* Proceedings of the 42nd International Conference on Machine Learning, 2025. [[Paper]](https://proceedings.mlr.press/v267/li25bm.html)
- **LoRA-One: One-Step Full Gradient Could Suffice for Fine-Tuning Large Language Models, Provably and Efficiently.** *Yuanhe Zhang, Fanghui Liu, Yudong Chen.* Proceedings of the 42nd International Conference on Machine Learning, 2025. [[Paper]](https://proceedings.mlr.press/v267/zhang25ax.html)
- **LoRA+ efficient low rank adaptation of large models.** *Soufiane Hayou, Nikhil Ghosh, Bin Yu.* Proceedings of the 41st International Conference on Machine Learning, 2024.
- **DoRA: Weight-Decomposed Low-Rank Adaptation.** *Shih-Yang Liu, Chien-Yi Wang, Hongxu Yin, et al.* International Conference on Machine Learning, 2024.
- **ETHER: efficient finetuning of large-scale models with hyperplane reflections.** *Massimo Bini, Karsten Roth, Zeynep Akata, Anna Khoreva.* Proceedings of the 41st International Conference on Machine Learning, 2024.
- **Bridging the gap between low-rank and orthogonal adaptation via householder reflection adaptation.** *Shen Yuan, Haotian Liu, Hongteng Xu.* Advances in Neural Information Processing Systems, 2024.
- **GaLore: Memory-Efficient LLM Training by Gradient Low-Rank Projection.** *Jiawei Zhao, Zhenyu Zhang, Beidi Chen, et al.* International Conference on Machine Learning, 2024.
- **Subspace Optimization for Large Language Models with Convergence Guarantees.** *Yutong He, Pengrui Li, Yipeng Hu, Chuyan Chen, Kun Yuan.* Proceedings of the 42nd International Conference on Machine Learning, 2025. [[Paper]](https://proceedings.mlr.press/v267/he25i.html)
- **The Expressive Power of Tuning Only the Normalization Layers.** *Angeliki Giannou, Shashank Rajput, Dimitris Papailiopoulos.* The Thirty Sixth Annual Conference on Learning Theory, 2023.
- **On the Optimization Landscape of Low Rank Adaptation Methods for Large Language Models.** *Xu-Hui Liu, Yali Du, Jun Wang, Yang Yu.* The Thirteenth International Conference on Learning Representations, 2025. [[Paper]](https://openreview.net/forum?id=pxclAomHat)
- **Understanding the Learning Dynamics of LoRA: A Gradient Flow Perspective on Low-Rank Adaptation in Matrix Factorization.** *Ziqing Xu, Hancheng Min, Lachlan Ewen MacDonald, et al.* Proceedings of The 28th International Conference on Artificial Intelligence and Statistics, 2025. [[Paper]](https://proceedings.mlr.press/v258/xu25h.html)
- **Theoretical Insights into Fine-Tuning Attention Mechanism: Generalization and Optimization.** *Xinhao Yao, Hongjin Qian, Xiaolin Hu, et al.* Proceedings of the Thirty-Fourth International Joint Conference on Artificial Intelligence, IJCAI-25, 2025. [[Paper]](https://doi.org/10.24963/ijcai.2025/760)
- **Memory Limitations of Prompt Tuning in Transformers.** *Maxime Meyer, Mario Michelessa, Caroline Chaux, Vincent YF Tan.* arXiv preprint arXiv:2509.00421, 2025. [[Paper]](https://arxiv.org/abs/2509.00421)
- **On Zero-Initialized Attention: Optimal Prompt and Gating Factor Estimation.** *Nghiem Tuong Diep, Huy Nguyen, Chau Nguyen, et al.* Proceedings of the 42nd International Conference on Machine Learning, 2025. [[Paper]](https://proceedings.mlr.press/v267/diep25a.html)
- **SMT: Fine-Tuning Large Language Models with Sparse Matrices.** *Haoze He, Juncheng B Li, Xuan Jiang, Heather Miller.* The Thirteenth International Conference on Learning Representations, 2025. [[Paper]](https://openreview.net/forum?id=GbgCRJedQ7)
- **How do transformers learn topic structure: Towards a mechanistic understanding.** *Yuchen Li, Yuanzhi Li, Andrej Risteski.* International Conference on Machine Learning, 2023.
- **Diffora: Enabling parameter-efficient LLM fine-tuning via differential low-rank matrix adaptation.** *Tangyu Jiang, Haodi Wang, Chun Yuan.* arXiv e-prints, 2025.

### Advanced Topics & Open Questions

#### Hyperparameter Transfer

- **Tuning large neural networks via zero-shot hyperparameter transfer.** *Ge Yang, Edward Hu, Igor Babuschkin, et al.* Advances in Neural Information Processing Systems, 2021.
- **An Empirical Study of $\mu$P Learning Rate Transfer.** *Lucas Lingle.* arXiv:2404.05728, 2025. [[Paper]](https://arxiv.org/abs/2404.05728)
- **Predictable Scale: Part I–Optimal Hyperparameter Scaling Law in Large Language Model Pretraining.** *Houyi Li, Wenzhen Zheng, Jingcheng Hu, et al.* arXiv e-prints, 2025.
- **Optimal scaling needs optimal norm.** *Oleg Filatov, Jiangtao Wang, Jan Ebert, Stefan Kesselheim.* arXiv preprint arXiv:2510.03871, 2025. [[Paper]](https://arxiv.org/abs/2510.03871)
- **A stochastic approach to Bi-Level optimization for hyperparameter optimization and meta learning.** *Minyoung Kim, Timothy Hospedales.* Proceedings of the AAAI Conference on Artificial Intelligence, 2025.

#### The Evolution of Optimization Algorithms

- **Attention is all you need.** *Ashish Vaswani, Noam Shazeer, Niki Parmar, et al.* Advances in neural information processing systems, 2017.
- **Language models are unsupervised multitask learners.** *Alec Radford, Jeffrey Wu, Rewon Child, et al.* OpenAI blog, 2019.
- **Language models are few-shot learners.** *Tom Brown, Benjamin Mann, Nick Ryder, et al.* Advances in neural information processing systems, 2020.
- **Adam: A method for stochastic optimization.** *Diederik P Kingma, Jimmy Ba.* arXiv preprint arXiv:1412.6980, 2014. [[Paper]](https://arxiv.org/abs/1412.6980)
- **Acceleration of stochastic approximation by averaging.** *Boris T Polyak, Anatoli B Juditsky.* SIAM journal on control and optimization, 1992.
- **Efficient estimations from a slowly convergent Robbins-Monro process.** *David Ruppert.* 1988.
- **Adaptive subgradient methods for online learning and stochastic optimization.** *John Duchi, Elad Hazan, Yoram Singer.* Journal of machine learning research, 2011.
- **rmsprop: Divide the gradient by a running average of its recent magnitude.** *Geoffrey Hinton.* 2012. [[Paper]](https://www.cs.toronto.edu/~tijmen/csc321/slides/lecture_slides_lec6.pdf)
- **On the convergence of adam and beyond.** *Sashank J Reddi, Satyen Kale, Sanjiv Kumar.* arXiv preprint arXiv:1904.09237, 2019. [[Paper]](https://arxiv.org/abs/1904.09237)
- **Adam can converge without any modification on update rules.** *Yushun Zhang, Congliang Chen, Naichen Shi, Ruoyu Sun, Zhi-Quan Luo.* Advances in neural information processing systems, 2022.
- **Why are adaptive methods good for attention models?.** *Jingzhao Zhang, Sai Praneeth Karimireddy, Andreas Veit, et al.* Advances in Neural Information Processing Systems, 2020.
- **Heavy-tailed class imbalance and why adam outperforms gradient descent on language models.** *Frederik Kunstner, Alan Milligan, Robin Yadav, Mark Schmidt, Alberto Bietti.* Advances in Neural Information Processing Systems, 2024.
- **On the convergence of adam under non-uniform smoothness: Separability from sgdm and beyond.** *Bohan Wang, Huishuai Zhang, Qi Meng, et al.* arXiv preprint arXiv:2403.15146, 2024. [[Paper]](https://arxiv.org/abs/2403.15146)
- **Why transformers need adam: A hessian perspective.** *Yushun Zhang, Congliang Chen, Tian Ding, et al.* Advances in neural information processing systems, 2024.
- **The Rich and the Simple: On the Implicit Bias of Adam and SGD.** *Bhavya Vasudeva, Jung Whan Lee, Vatsal Sharan, Mahdi Soltanolkotabi.* arXiv preprint arXiv:2505.24022, 2025. [[Paper]](https://arxiv.org/abs/2505.24022)
- **Adam with model exponential moving average is effective for nonconvex optimization.** *Kwangjun Ahn, Ashok Cutkosky.* Advances in Neural Information Processing Systems, 2024.
- **Shampoo: Preconditioned stochastic tensor optimization.** *Vineet Gupta, Tomer Koren, Yoram Singer.* International Conference on Machine Learning, 2018.
- **Decoupled Weight Decay Regularization.** *Ilya Loshchilov, Frank Hutter.* arXiv:1711.05101, 2019. [[Paper]](https://arxiv.org/abs/1711.05101)
- **Muon is Scalable for LLM Training.** *Jingyuan Liu, Jianlin Su, Xingcheng Yao, et al.* arXiv preprint arXiv:2502.16982, 2025. [[Paper]](https://arxiv.org/abs/2502.16982)
- **Muon Optimizes Under Spectral Norm Constraints.** *Lizhang Chen, Jonathan Li, Qiang Liu.* arXiv preprint arXiv:2506.15054, 2025. [[Paper]](https://arxiv.org/abs/2506.15054)
- **SOAP: Improving and Stabilizing Shampoo using Adam.** *Nikhil Vyas, Depen Morwani, Rosie Zhao, et al.* arXiv:2409.11321, 2024. [[Paper]](https://arxiv.org/abs/2409.11321)
- **Modular Duality in Deep Learning.** *Jeremy Bernstein, Laker Newhouse.* International Conference on Machine Learning, 2025.
- **Old Optimizer, New Norm: An Anthology.** *Jeremy Bernstein, Laker Newhouse.* arXiv:2409.20325, 2024. [[Paper]](https://arxiv.org/abs/2409.20325)
- **Training Deep Learning Models with Norm-Constrained LMOs.** *Thomas Pethick, Wanyun Xie, Kimon Antonakopoulos, et al.* International Conference on Machine Learning, 2025.
- **PolarGrad: A Class of Matrix-Gradient Optimizers from a Unifying Preconditioning Perspective.** *Tim Tsz-Kit Lau, Qi Long, Weijie Su.* arXiv preprint arXiv:2505.21799, 2025. [[Paper]](https://arxiv.org/abs/2505.21799)

---

## Stage 4: Alignment Stage

<p align="center"><img src="assets/alignment-stage.png" width="92%" alt="Alignment Stage"></p>

> **Structured Evidence Summary:** See [Table 7: Alignment](tables/evidence-tables.md#table-7-alignment-stage) for assumption-by-assumption comparisons and `[T1]`–`[T4]` classifications.

### Core Theories & Methods

#### Foundations for AI Alignment

- **Fundamental limitations of alignment in large language models.** *Yotam Wolf, Noam Wies, Oshri Avnery, Yoav Levine, Amnon Shashua.* Proceedings of the 41st International Conference on Machine Learning, 2024.
- **The Alignment Game: A Theory of Long-Horizon Alignment Through Recursive Curation.** *Ali Falahati, Mohammad Mohammadi Amiri, Kate Larson, Lukasz Golab.* arXiv preprint arXiv:2511.12804, 2025. [[Paper]](https://arxiv.org/abs/2511.12804)
- **Language models resist alignment: Evidence from data compression.** *Jiaming Ji, Kaile Wang, Tianyi Alex Qiu, et al.* Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), 2025.
- **Safety Alignment Should be Made More Than Just a Few Tokens Deep.** *Xiangyu Qi, Ashwinee Panda, Kaifeng Lyu, et al.* The Thirteenth International Conference on Learning Representations, 2025. [[Paper]](https://openreview.net/forum?id=6Mxhg9PtDE)
- **Unintentional Unalignment: Likelihood Displacement in Direct Preference Optimization.** *Noam Razin, Sadhika Malladi, Adithya Bhaskar, et al.* The Thirteenth International Conference on Learning Representations, 2025. [[Paper]](https://openreview.net/forum?id=uaMSBJDnRv)
- **Introducing Superalignment.** *OpenAI.* 2023. [[Paper]](https://openai.com/index/introducing-superalignment/)
- **Measuring progress on scalable oversight for large language models.** *Samuel R Bowman, Jeeyoon Hyun, Ethan Perez, et al.* arXiv preprint arXiv:2211.03540, 2022. [[Paper]](https://arxiv.org/abs/2211.03540)
- **Ai alignment: A comprehensive survey.** *Jiaming Ji, Tianyi Qiu, Boyuan Chen, et al.* arXiv preprint arXiv:2310.19852, 2023. [[Paper]](https://arxiv.org/abs/2310.19852)
- **Large language model alignment: A survey.** *Tianhao Shen, Renren Jin, Yufei Huang, et al.* arXiv preprint arXiv:2309.15025, 2023. [[Paper]](https://arxiv.org/abs/2309.15025)
- **Weak-to-Strong Generalization: Eliciting Strong Capabilities With Weak Supervision.** *Collin Burns, Pavel Izmailov, Jan Hendrik Kirchner, et al.* Forty-first International Conference on Machine Learning, 2024.
- **Super (ficial)-alignment: Strong models may deceive weak models in weak-to-strong generalization.** *Wenkai Yang, Shiqi Shen, Guangyao Shen, et al.* The Thirteenth International Conference on Learning Representations, 2025.
- **Great Models Think Alike and this Undermines AI Oversight.** *Shashwat Goel, Joschka Strüber, Ilze Amanda Auzina, et al.* Forty-second International Conference on Machine Learning, 2025.
- **Vision superalignment: Weak-to-strong generalization for vision foundation models.** *Jianyuan Guo, Hanting Chen, Chengcheng Wang, et al.* arXiv preprint arXiv:2402.03749, 2024. [[Paper]](https://arxiv.org/abs/2402.03749)
- **Weak-to-Strong Reasoning.** *Yuqing Yang, Yan Ma, Pengfei Liu.* Findings of the Association for Computational Linguistics: EMNLP 2024.
- **Generalizing Trust: Weak-to-Strong Trustworthiness in Language Models.** *Martin Pawelczyk, Lillian Sun, Zhenting Qi, Aounon Kumar, Himabindu Lakkaraju.* arXiv preprint arXiv:2501.00418, 2024. [[Paper]](https://arxiv.org/abs/2501.00418)
- **Weak to strong generalization for large language models with multi-capabilities.** *Yucheng Zhou, Jianbing Shen, Yu Cheng.* The Thirteenth International Conference on Learning Representations, 2025.
- **MACPO: Weak-to-Strong Alignment via Multi-Agent Contrastive Preference Optimization.** *Yougang Lyu, Lingyong Yan, Zihan Wang, et al.* The Thirteenth International Conference on Learning Representations, 2025.
- **Iterative Label Refinement Matters More than Preference Optimization under Weak Supervision.** *Yaowen Ye, Cassidy Laidlaw, Jacob Steinhardt.* The Thirteenth International Conference on Learning Representations, 2025.
- **Debate helps weak-to-strong generalization.** *Hao Lang, Fei Huang, Yongbin Li.* Proceedings of the AAAI Conference on Artificial Intelligence, 2025.
- **EnsemW2S: Can an Ensemble of LLMs be Leveraged to Obtain a Stronger LLM?.** *Aakriti Agrawal, Mucong Ding, Zora Che, et al.* arXiv preprint arXiv:2410.04571, 2024. [[Paper]](https://arxiv.org/abs/2410.04571)
- **Improving weak-to-strong generalization with scalable oversight and ensemble learning.** *Jitao Sang, Yuhang Wang, Jing Zhang, et al.* arXiv preprint arXiv:2402.00667, 2024. [[Paper]](https://arxiv.org/abs/2402.00667)
- **Co-supervised learning: Improving weak-to-strong generalization with hierarchical mixture of experts.** *Yuejiang Liu, Alexandre Alahi.* arXiv preprint arXiv:2402.15505, 2024. [[Paper]](https://arxiv.org/abs/2402.15505)
- **Bayesian WeakS-to-Strong from Text Classification to Generation.** *Ziyun Cui, Ziyang Zhang, Guangzhi Sun, Wen Wu, Chao Zhang.* The Thirteenth International Conference on Learning Representations, 2025.
- **Quantifying the Gain in Weak-to-Strong Generalization.** *Moses Charikar, Chirag Pabbaraju, Kirankumar Shiragur.* Advances in neural information processing systems, 2024.
- **Relating Misfit to Gain in Weak-to-Strong Generalization Beyond the Squared Loss.** *Abhijeet Mulgund, Chirag Pabbaraju.* Forty-second International Conference on Machine Learning, 2025.
- **Understanding the Capabilities and Limitations of Weak-to-Strong Generalization.** *Wei Yao, Wenkai Yang, Ziqiao Wang, Yankai Lin, Yong Liu.* Scaling Self-Improving Foundation Models without Human Supervision, 2025.
- **Revisiting Weak-to-Strong Generalization in Theory and Practice: Reverse KL vs. Forward KL.** *Wei Yao, Wenkai Yang, Ziqiao Wang, Yankai Lin, Yong Liu.* Findings of the Association for Computational Linguistics: ACL 2025.
- **On the Emergence of Weak-to-Strong Generalization: A Bias-Variance Perspective.** *Gengze Xu, Wei Yao, Ziqiao Wang, Yong Liu.* arXiv preprint arXiv:2505.24313, 2025. [[Paper]](https://arxiv.org/abs/2505.24313)
- **Theoretical Analysis of Weak-to-Strong Generalization.** *Hunter Lang, David Sontag, Aravindan Vijayaraghavan.* The Thirty-eighth Annual Conference on Neural Information Processing Systems, 2024.
- **Weak-to-strong generalization through the data-centric lens.** *Changho Shin, John Cooper, Frederic Sala.* The Thirteenth International Conference on Learning Representations, 2025.
- **High-dimensional Analysis of Knowledge Distillation: Weak-to-Strong Generalization and Scaling Laws.** *Muhammed Emrullah Ildiz, Halil Alperen Gozeten, Ege Onur Taga, Marco Mondelli, Samet Oymak.* The Thirteenth International Conference on Learning Representations, 2025.
- **A transfer learning framework for weak to strong generalization.** *Seamus Somerstep, Felipe Maia Polo, Moulinath Banerjee, et al.* The Thirteenth International Conference on Learning Representations, 2025.
- **Discrepancies are Virtue: Weak-to-Strong Generalization through Lens of Intrinsic Dimension.** *Yijun Dong, Yicheng Li, Yunai Li, Jason D. Lee, Qi Lei.* Forty-second International Conference on Machine Learning, 2025.
- **Representations Shape Weak-to-Strong Generalization: Theoretical Insights and Empirical Predictions.** *Yihao Xue, Jiping Li, Baharan Mirzasoleiman.* Forty-second International Conference on Machine Learning, 2025.
- **Provable weak-to-strong generalization via benign overfitting.** *David X Wu, Anant Sahai.* The Thirteenth International Conference on Learning Representations, 2025.
- **From Linear to Nonlinear: Provable Weak-to-Strong Generalization through Feature Learning.** *Junsoo Oh, Jerry Song, Chulhee Yun.* High-dimensional Learning Dynamics 2025. [[Paper]](https://openreview.net/forum?id=llHl4XN0yV)
- **On the Mechanisms of Weak-to-Strong Generalization: A Theoretical Perspective.** *Behrad Moniri, Hamed Hassani.* arXiv preprint arXiv:2505.18346, 2025. [[Paper]](https://arxiv.org/abs/2505.18346)
- **Weak-to-Strong Generalization Even in Random Feature Networks, Provably.** *Marko Medvedev, Kaifeng Lyu, Dingli Yu, et al.* Forty-second International Conference on Machine Learning, 2025.

#### Reinforcement Learning for Alignment

- **Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model?.** *Yang Yue, Zhiqi Chen, Rui Lu, et al.* arXiv:2504.13837, 2025. [[Paper]](https://arxiv.org/abs/2504.13837)
- **Spurious rewards: Rethinking training signals in rlvr.** *Rulin Shao, Shuyue Stella Li, Rui Xin, et al.* arXiv preprint arXiv:2506.10947, 2025. [[Paper]](https://arxiv.org/abs/2506.10947)
- **Echo Chamber: RL Post-training Amplifies Behaviors Learned in Pretraining.** *Rosie Zhao, Alexandru Meterez, Sham M. Kakade, et al.* Second Conference on Language Modeling, 2025. [[Paper]](https://openreview.net/forum?id=dp4KWuSDzj)
- **ProRL: Prolonged Reinforcement Learning Expands Reasoning Boundaries in Large Language Models.** *Mingjie Liu, Shizhe Diao, Ximing Lu, et al.* The Thirty-ninth Annual Conference on Neural Information Processing Systems, 2025. [[Paper]](https://openreview.net/forum?id=YPsJha5HXQ)
- **The Path Not Taken: RLVR Provably Learns Off the Principals.** *Hanqing Zhu, Zhenyu Zhang, Hanxian Huang, et al.* arXiv preprint arXiv:2511.08567, 2025. [[Paper]](https://arxiv.org/abs/2511.08567)
- **Towards a Theoretical Understanding to the Generalization of RLHF.** *Zhaochun Li, Mingyang Yi, Yue Wang, Shisheng Cui, Yong Liu.* arXiv preprint arXiv:2601.16403, 2026. [[Paper]](https://arxiv.org/abs/2601.16403)
- **A general theoretical paradigm to understand learning from human preferences.** *Mohammad Gheshlaghi Azar, Zhaohan Daniel Guo, Bilal Piot, et al.* International Conference on Artificial Intelligence and Statistics, 2024.
- **DPO Meets PPO: Reinforced Token Optimization for RLHF.** *Han Zhong, Zikang Shan, Guhao Feng, et al.* Proceedings of the 42nd International Conference on Machine Learning, 2025. [[Paper]](https://proceedings.mlr.press/v267/zhong25b.html)
- **Iterative Preference Learning from Human Feedback: Bridging Theory and Practice for RLHF under KL-constraint.** *Wei Xiong, Hanze Dong, Chenlu Ye, et al.* International Conference on Machine Learning, 2024.
- **DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models.** *Zhihong Shao, Peiyi Wang, Qihao Zhu, et al.* arXiv:2402.03300, 2024. [[Paper]](https://arxiv.org/abs/2402.03300)
- **Scaling laws for reward model overoptimization.** *Leo Gao, John Schulman, Jacob Hilton.* International Conference on Machine Learning, 2023.
- **Murphys Laws of AI Alignment: Why the Gap Always Wins.** *Madhava Gaikwad.* arXiv preprint arXiv:2509.05381, 2025. [[Paper]](https://arxiv.org/abs/2509.05381)
- **Inform: Mitigating reward hacking in rlhf via information-theoretic reward modeling.** *Yuchun Miao, Sen Zhang, Liang Ding, et al.* Advances in Neural Information Processing Systems, 2024.
- **Mitigating the Alignment Tax of RLHF.** *Yong Lin, Hangyu Lin, Wei Xiong, et al.* Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing. [[Paper]](https://aclanthology.org/2024.emnlp-main.35/)
- **Towards reward fairness in rlhf: From a resource allocation perspective.** *Sheng Ouyang, Yulan Hu, Ge Chen, et al.* Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), 2025.

### Advanced Topics & Open Questions

#### Relationship between Training and Alignment

- **SFT Memorizes, RL Generalizes: A Comparative Study of Foundation Model Post-training.** *Tianzhe Chu, Yuexiang Zhai, Jihan Yang, et al.* Proceedings of the 42nd International Conference on Machine Learning, 2025. [[Paper]](https://proceedings.mlr.press/v267/chu25c.html)
- **All roads lead to likelihood: The value of reinforcement learning in fine-tuning.** *Gokul Swamy, Sanjiban Choudhury, Wen Sun, Zhiwei Steven Wu, J Andrew Bagnell.* arXiv preprint arXiv:2503.01067, 2025. [[Paper]](https://arxiv.org/abs/2503.01067)
- **Scaling Test-Time Compute Without Verification or RL is Suboptimal.** *Amrith Setlur, Nived Rajaraman, Sergey Levine, Aviral Kumar.* Forty-second International Conference on Machine Learning, 2025. [[Paper]](https://openreview.net/forum?id=beeNgQEfe2)
- **DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models.** *Zhihong Shao, Peiyi Wang, Qihao Zhu, et al.* arXiv:2402.03300, 2024. [[Paper]](https://arxiv.org/abs/2402.03300)
- **Direct preference optimization: Your language model is secretly a reward model.** *Rafael Rafailov, Archit Sharma, Eric Mitchell, et al.* Advances in neural information processing systems, 2023.
- **Proximal policy optimization algorithms.** *John Schulman, Filip Wolski, Prafulla Dhariwal, Alec Radford, Oleg Klimov.* arXiv preprint arXiv:1707.06347, 2017. [[Paper]](https://arxiv.org/abs/1707.06347)
- **Learning Dynamics of LLM Finetuning.** *Yi Ren, Danica J. Sutherland.* The Thirteenth International Conference on Learning Representations, 2025. [[Paper]](https://openreview.net/forum?id=tPNHOoZFl9)

#### The Frontier of RL

- **The Debate on RLVR Reasoning Capability Boundary: Shrinkage, Expansion, or Both? A Two-Stage Dynamic View.** *Xinhao Yao, Lu Yu, Xiaolin Hu, et al.* arXiv:2510.04028, 2025. [[Paper]](https://arxiv.org/abs/2510.04028)
- **The Surprising Effectiveness of Negative Reinforcement in LLM Reasoning.** *Xinyu Zhu, Mengzhou Xia, Zhepei Wei, et al.* arXiv:2506.01347, 2025. [[Paper]](https://arxiv.org/abs/2506.01347)
- **Do Not Let Low-Probability Tokens Over-Dominate in RL for LLMs.** *Zhihe Yang, Xufang Luo, Zilong Wang, et al.* arXiv:2505.12929, 2025. [[Paper]](https://arxiv.org/abs/2505.12929)
- **The Markovian Thinker: Architecture-Agnostic Linear Scaling of Reasoning.** *Milad Aghajohari, Kamran Chitsaz, Amirhossein Kazemnejad, et al.* arXiv:2510.06557, 2025. [[Paper]](https://arxiv.org/abs/2510.06557)
- **Planning and acting in partially observable stochastic domains.** *Leslie Pack Kaelbling, Michael L Littman, Anthony R Cassandra.* Artificial intelligence, 1998.
- **DPO Meets PPO: Reinforced Token Optimization for RLHF.** *Han Zhong, Zikang Shan, Guhao Feng, et al.* Proceedings of the 42nd International Conference on Machine Learning, 2025. [[Paper]](https://proceedings.mlr.press/v267/zhong25b.html)
- **Agent Learning via Early Experience.** *Kai Zhang, Xiangchao Chen, Bo Liu, et al.* arXiv:2510.08558, 2025. [[Paper]](https://arxiv.org/abs/2510.08558)
- **Beyond Turn Limits: Training Deep Search Agents with Dynamic Context Window.** *Qiaoyu Tang, Hao Xiang, Le Yu, et al.* arXiv:2510.08276, 2025. [[Paper]](https://arxiv.org/abs/2510.08276)
- **The Why Behind the Action: Unveiling Internal Drivers via Agentic Attribution.** *Chen Qian, Peng Wang, Dongrui Liu, et al.* arXiv preprint arXiv:2601.15075, 2026. [[Paper]](https://arxiv.org/abs/2601.15075)

---

## Stage 5: Inference Stage

<p align="center"><img src="assets/inference-stage.png" width="92%" alt="Inference Stage"></p>

> **Structured Evidence Summary:** See [Table 8: Inference](tables/evidence-tables.md#table-8-inference-stage) for assumption-by-assumption comparisons and `[T1]`–`[T4]` classifications.

### Core Theories & Methods

#### Prompt Engineering

- **The power of scale for parameter-efficient prompt tuning.** *Brian Lester, Rami Al-Rfou, Noah Constant.* arXiv preprint arXiv:2104.08691, 2021. [[Paper]](https://arxiv.org/abs/2104.08691)
- **A systematic survey of prompt engineering in large language models: Techniques and applications.** *Pranab Sahoo, Ayush Kumar Singh, Sriparna Saha, et al.* arXiv preprint arXiv:2402.07927, 2024. [[Paper]](https://arxiv.org/abs/2402.07927)
- **The prompt report: a systematic survey of prompt engineering techniques.** *Sander Schulhoff, Michael Ilie, Nishant Balepur, et al.* arXiv preprint arXiv:2406.06608, 2024. [[Paper]](https://arxiv.org/abs/2406.06608)
- **Language models are few-shot learners.** *Tom Brown, Benjamin Mann, Nick Ryder, et al.* Advances in neural information processing systems, 2020.
- **Exploiting cloze-questions for few-shot text classification and natural language inference.** *Timo Schick, Hinrich Schütze.* Proceedings of the 16th conference of the European chapter of the association for computational linguistics: main volume, 2021.
- **Unleashing the potential of prompt engineering in large language models: a comprehensive review.** *Banghao Chen, Zhaofeng Zhang, Nicolas Langrené, Shengxin Zhu.* arXiv preprint arXiv:2310.14735, 2023. [[Paper]](https://arxiv.org/abs/2310.14735)
- **Calibrate before use: Improving few-shot performance of language models.** *Zihao Zhao, Eric Wallace, Shi Feng, Dan Klein, Sameer Singh.* International conference on machine learning, 2021.
- **Do prompt-based models really understand the meaning of their prompts?.** *Albert Webson, Ellie Pavlick.* Proceedings of the 2022 conference of the north american chapter of the association for computational linguistics: Human language technologies.
- **Rethinking the role of demonstrations: What makes in-context learning work?.** *Sewon Min, Xinxi Lyu, Ari Holtzman, et al.* arXiv preprint arXiv:2202.12837, 2022. [[Paper]](https://arxiv.org/abs/2202.12837)
- **Autoprompt: Eliciting knowledge from language models with automatically generated prompts.** *Taylor Shin, Yasaman Razeghi, Robert L Logan IV, Eric Wallace, Sameer Singh.* arXiv preprint arXiv:2010.15980, 2020. [[Paper]](https://arxiv.org/abs/2010.15980)
- **Rlprompt: Optimizing discrete text prompts with reinforcement learning.** *Mingkai Deng, Jianyu Wang, Cheng-Ping Hsieh, et al.* Proceedings of the 2022 Conference on Empirical Methods in Natural Language Processing.
- **Large language models as optimizers.** *Chengrun Yang, Xuezhi Wang, Yifeng Lu, et al.* The Twelfth International Conference on Learning Representations, 2023.
- **Connecting large language models with evolutionary algorithms yields powerful prompt optimizers.** *Qingyan Guo, Rui Wang, Junliang Guo, et al.* arXiv preprint arXiv:2309.08532, 2023. [[Paper]](https://arxiv.org/abs/2309.08532)
- **Promptbreeder: Self-referential self-improvement via prompt evolution.** *Chrisantha Fernando, Dylan Banarse, Henryk Michalewski, Simon Osindero, Tim Rocktäschel.* arXiv preprint arXiv:2309.16797, 2023. [[Paper]](https://arxiv.org/abs/2309.16797)
- **Unleashing the potential of large language models as prompt optimizers: Analogical analysis with gradient-based model optimizers.** *Xinyu Tang, Xiaolei Wang, Wayne Xin Zhao, et al.* Proceedings of the AAAI Conference on Artificial Intelligence, 2025.
- **Ampo: Automatic multi-branched prompt optimization.** *Sheng Yang, Yurong Wu, Yan Gao, et al.* arXiv preprint arXiv:2410.08696, 2024. [[Paper]](https://arxiv.org/abs/2410.08696)
- **Dspy: Compiling declarative language model calls into state-of-the-art pipelines.** *Omar Khattab, Arnav Singhvi, Paridhi Maheshwari, et al.* The Twelfth International Conference on Learning Representations, 2024.
- **Align-pro: A principled approach to prompt optimization for llm alignment.** *Prashant Trivedi, Souradip Chakraborty, Avinash Reddy, et al.* Proceedings of the AAAI Conference on Artificial Intelligence, 2025.
- **Gepa: Reflective prompt evolution can outperform reinforcement learning.** *Lakshya A Agrawal, Shangyin Tan, Dilara Soylu, et al.* arXiv preprint arXiv:2507.19457, 2025. [[Paper]](https://arxiv.org/abs/2507.19457)
- **Promptomatix: An automatic prompt optimization framework for large language models.** *Rithesh Murthy, Ming Zhu, Liangwei Yang, et al.* arXiv preprint arXiv:2507.14241, 2025. [[Paper]](https://arxiv.org/abs/2507.14241)
- **Fundamental limits of prompt tuning transformers: Universality, capacity and efficiency.** *Jerry Yao-Chieh Hu, Wei-Po Wang, Ammar Gilani, et al.* arXiv preprint arXiv:2411.16525, 2024. [[Paper]](https://arxiv.org/abs/2411.16525)
- **A systematic survey of automatic prompt optimization techniques.** *Kiran Ramnath, Kang Zhou, Sheng Guan, et al.* arXiv preprint arXiv:2502.16923, 2025. [[Paper]](https://arxiv.org/abs/2502.16923)
- **In-context learning and induction heads.** *Catherine Olsson, Nelson Elhage, Neel Nanda, et al.* arXiv preprint arXiv:2209.11895, 2022. [[Paper]](https://arxiv.org/abs/2209.11895)
- **The mechanistic basis of data dependence and abrupt learning in an in-context classification task.** *Gautam Reddy.* arXiv preprint arXiv:2312.03002, 2023. [[Paper]](https://arxiv.org/abs/2312.03002)
- **What needs to go right for an induction head? a mechanistic study of in-context learning circuits and their formation.** *Aaditya K Singh, Ted Moskovitz, Felix Hill, Stephanie CY Chan, Andrew M Saxe.* arXiv preprint arXiv:2404.07129, 2024. [[Paper]](https://arxiv.org/abs/2404.07129)
- **Selective induction heads: How transformers select causal structures in context.** *Francesco D'Angelo, Francesco Croce, Nicolas Flammarion.* The Thirteenth International Conference on Learning Representations, 2025.
- **Unveiling and manipulating prompt influence in large language models.** *Zijian Feng, Hanzhang Zhou, Zixiao Zhu, Junlang Qian, Kezhi Mao.* arXiv preprint arXiv:2405.11891, 2024. [[Paper]](https://arxiv.org/abs/2405.11891)
- **Towards automated circuit discovery for mechanistic interpretability.** *Arthur Conmy, Augustine Mavor-Parker, Aengus Lynch, Stefan Heimersheim, Adrià Garriga-Alonso.* Advances in Neural Information Processing Systems, 2023.
- **Circuit tracing: Revealing computational graphs in language models.** *Emmanuel Ameisen, Jack Lindsey, Adam Pearce, et al.* Transformer Circuits Thread, 2025.
- **Inferring functionality of attention heads from their parameters.** *Amit Elhelo, Mor Geva.* Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), 2025.
- **Representation engineering: A top-down approach to ai transparency.** *Andy Zou, Long Phan, Sarah Chen, et al.* arXiv preprint arXiv:2310.01405, 2023. [[Paper]](https://arxiv.org/abs/2310.01405)
- **Steering language models with activation engineering.** *Alexander Matt Turner, Lisa Thiergart, Gavin Leech, et al.* arXiv preprint arXiv:2308.10248, 2023. [[Paper]](https://arxiv.org/abs/2308.10248)
- **Theoretical Foundations of Prompt Engineering: From Heuristics to Expressivity.** *Dongseok Kim, Hyoungsun Choi, Mohamed Jismy Aashik Rasool, Gisung Oh.* arXiv preprint arXiv:2512.12688, 2025. [[Paper]](https://arxiv.org/abs/2512.12688)
- **Jailbreak Attack for Large Language Models: A Survey.** *L Nan, D Yidong, J Haoyu, N Jiafei, Y Ping.* Journal of Computer Research and Development, 2024.
- **Revisiting jailbreaking for large language models: A representation engineering perspective.** *Tianlong Li, Zhenghua Wang, Wenhao Liu, et al.* Proceedings of the 31st International Conference on Computational Linguistics, 2025.
- **The instruction hierarchy: Training llms to prioritize privileged instructions.** *Eric Wallace, Kai Xiao, Reimar Leike, et al.* arXiv preprint arXiv:2404.13208, 2024. [[Paper]](https://arxiv.org/abs/2404.13208)
- **Defending large language models against jailbreaking attacks through goal prioritization.** *Zhexin Zhang, Junxiao Yang, Pei Ke, et al.* Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), 2024.
- **Attention tracker: Detecting prompt injection attacks in llms.** *Kuo-Han Hung, Ching-Yun Ko, Ambrish Rawat, et al.* Findings of the Association for Computational Linguistics: NAACL 2025.
- **Robustkv: Defending large language models against jailbreak attacks via kv eviction.** *Tanqiu Jiang, Zian Wang, Jiacheng Liang, et al.* arXiv preprint arXiv:2410.19937, 2024. [[Paper]](https://arxiv.org/abs/2410.19937)
- **Understanding jailbreak success: A study of latent space dynamics in large language models.** *Sarah Ball, Frauke Kreuter, Nina Panickssery.* arXiv preprint arXiv:2406.09289, 2024. [[Paper]](https://arxiv.org/abs/2406.09289)
- **What features in prompts jailbreak llms? investigating the mechanisms behind attacks.** *Nathalie Maria Kirch, Constantin Niko Weisser, Severin Field, Helen Yannakoudakis, Stephen Casper.* Proceedings of the 8th BlackboxNLP Workshop: Analyzing and Interpreting Neural Networks for NLP, 2025.
- **An early categorization of prompt injection attacks on large language models.** *Sippo Rossi, Alisia Marianne Michel, Raghava Rao Mukkamala, Jason Bennett Thatcher.* arXiv preprint arXiv:2402.00898, 2024. [[Paper]](https://arxiv.org/abs/2402.00898)
- **A survey on large language model (llm) security and privacy: The good, the bad, and the ugly.** *Yifan Yao, Jinhao Duan, Kaidi Xu, et al.* High-Confidence Computing, 2024.
- **Memory Limitations of Prompt Tuning in Transformers.** *Maxime Meyer, Mario Michelessa, Caroline Chaux, Vincent YF Tan.* arXiv preprint arXiv:2509.00421, 2025. [[Paper]](https://arxiv.org/abs/2509.00421)

#### In-Context Learning

- **Attention is all you need.** *Ashish Vaswani, Noam Shazeer, Niki Parmar, et al.* Advances in neural information processing systems, 2017.
- **Language models are few-shot learners.** *Tom Brown, Benjamin Mann, Nick Ryder, et al.* Advances in neural information processing systems, 2020.
- **Emergent abilities of large language models.** *Jason Wei, Yi Tay, Rishi Bommasani, et al.* arXiv preprint arXiv:2206.07682, 2022. [[Paper]](https://arxiv.org/abs/2206.07682)
- **A survey for in-context learning.** *Qingxiu Dong, Lei Li, Damai Dai, et al.* arXiv preprint arXiv:2301.00234, 2022. [[Paper]](https://arxiv.org/abs/2301.00234)
- **Pre-train, prompt, and predict: A systematic survey of prompting methods in natural language processing.** *Pengfei Liu, Weizhe Yuan, Jinlan Fu, et al.* ACM Computing Surveys, 2023.
- **Transformers as Algorithms: Generalization and Stability in In-context Learning.** *Yingcong Li, M. Emrullah Ildiz, Dimitris Papailiopoulos, Samet Oymak.* arXiv preprint arXiv:2301.07067, 2023. [[Paper]](https://arxiv.org/abs/2301.07067)
- **Trained transformers learn linear models in-context.** *Ruiqi Zhang, Spencer Frei, Peter L Bartlett.* arXiv preprint arXiv:2306.09927, 2023. [[Paper]](https://arxiv.org/abs/2306.09927)
- **Transformers as Statisticians: Provable In-Context Learning with In-Context Algorithm Selection.** *Yu Bai, Fan Chen, Huan Wang, Caiming Xiong, Song Mei.* arXiv preprint arXiv:2306.04637, 2023. [[Paper]](https://arxiv.org/abs/2306.04637)
- **Why can gpt learn in-context? language models secretly perform gradient descent as meta optimizers.** *Damai Dai, Yutao Sun, Li Dong, et al.* arXiv preprint arXiv:2212.10559, 2022. [[Paper]](https://arxiv.org/abs/2212.10559)
- **Theoretical foundations of the potential function method in pattern recognition.** *MA Aiserman, Emmanuil M Braverman, Lev I Rozonoer.* Avtomat. i Telemeh, 1964.
- **The dual form of neural networks revisited: Connecting test time predictions to training patterns via spotlights of attention.** *Kazuki Irie, Róbert Csordás, Jürgen Schmidhuber.* International Conference on Machine Learning, 2022.
- **What learning algorithm is in-context learning? investigations with linear models.** *Ekin Akyürek, Dale Schuurmans, Jacob Andreas, Tengyu Ma, Denny Zhou.* arXiv preprint arXiv:2211.15661, 2022. [[Paper]](https://arxiv.org/abs/2211.15661)
- **Transformers learn in-context by gradient descent.** *Johannes Von Oswald, Eyvind Niklasson, Ettore Randazzo, et al.* International Conference on Machine Learning, 2023.
- **CausalLM is not optimal for in-context learning.** *Nan Ding, Tomer Levinboim, Jialin Wu, Sebastian Goodman, Radu Soricut.* arXiv preprint arXiv:2308.06912, 2023. [[Paper]](https://arxiv.org/abs/2308.06912)
- **Uncovering mesa-optimization algorithms in transformers.** *Johannes Von Oswald, Eyvind Niklasson, Maximilian Schlegel, et al.* arXiv preprint arXiv:2309.05858, 2023. [[Paper]](https://arxiv.org/abs/2309.05858)
- **One step of gradient descent is provably the optimal in-context learner with one layer of linear self-attention.** *Arvind Mahankali, Tatsunori B Hashimoto, Tengyu Ma.* arXiv preprint arXiv:2307.03576, 2023. [[Paper]](https://arxiv.org/abs/2307.03576)
- **Exploring the limits of transfer learning with a unified text-to-text transformer.** *Colin Raffel, Noam Shazeer, Adam Roberts, et al.* Journal of machine learning research, 2020.
- **Benefits of Transformer: In-Context Learning in Linear Regression Tasks with Unstructured Data.** *Yue Xing, Xiaofeng Lin, Namjoon Suh, Qifan Song, Guang Cheng.* arXiv preprint arXiv:2402.00743, 2024. [[Paper]](https://arxiv.org/abs/2402.00743)
- **Transformers implement functional gradient descent to learn non-linear functions in context.** *Xiang Cheng, Yuxin Chen, Suvrit Sra.* arXiv preprint arXiv:2312.06528, 2023. [[Paper]](https://arxiv.org/abs/2312.06528)
- **In-Context Learning with Transformers: Softmax Attention Adapts to Function Lipschitzness.** *Liam Collins, Advait Parulekar, Aryan Mokhtari, Sujay Sanghavi, Sanjay Shakkottai.* arXiv preprint arXiv:2402.11639, 2024. [[Paper]](https://arxiv.org/abs/2402.11639)
- **An Explanation of In-context Learning as Implicit Bayesian Inference.** *Sang Michael Xie, Aditi Raghunathan, Percy Liang, Tengyu Ma.* arXiv preprint arXiv:2111.02080, 2021. [[Paper]](https://arxiv.org/abs/2111.02080)
- **Large language models are latent variable models: Explaining and finding good demonstrations for in-context learning.** *Xinyi Wang, Wanrong Zhu, Michael Saxon, Mark Steyvers, William Yang Wang.* Advances in Neural Information Processing Systems, 2024.
- **Rethinking the role of demonstrations: What makes in-context learning work?.** *Sewon Min, Xinxi Lyu, Ari Holtzman, et al.* arXiv preprint arXiv:2202.12837, 2022. [[Paper]](https://arxiv.org/abs/2202.12837)
- **A Data Generation Perspective to the Mechanism of In-Context Learning.** *Haitao Mao, Guangliang Liu, Yao Ma, Rongrong Wang, Jiliang Tang.* arXiv preprint arXiv:2402.02212, 2024. [[Paper]](https://arxiv.org/abs/2402.02212)
- **What can transformers learn in-context? a case study of simple function classes.** *Shivam Garg, Dimitris Tsipras, Percy S Liang, Gregory Valiant.* Advances in Neural Information Processing Systems, 2022.
- **Larger language models do in-context learning differently.** *Jerry Wei, Jason Wei, Yi Tay, et al.* arXiv preprint arXiv:2303.03846, 2023. [[Paper]](https://arxiv.org/abs/2303.03846)
- **Label words are anchors: An information flow perspective for understanding in-context learning.** *Lean Wang, Lei Li, Damai Dai, et al.* arXiv preprint arXiv:2305.14160, 2023. [[Paper]](https://arxiv.org/abs/2305.14160)
- **Revisiting chain-of-thought prompting: Zero-shot can be stronger than few-shot.** *Xiang Cheng, Chengyan Pan, Minjun Zhao, et al.* arXiv preprint arXiv:2506.14641, 2025. [[Paper]](https://arxiv.org/abs/2506.14641)

#### Inference-Time Scaling

- **Towards reasoning era: A survey of long chain-of-thought for reasoning large language models.** *Qiguang Chen, Libo Qin, Jinhao Liu, et al.* arXiv preprint arXiv:2503.09567, 2025. [[Paper]](https://arxiv.org/abs/2503.09567)
- **Scaling llm test-time compute optimally can be more effective than scaling model parameters.** *Charlie Snell, Jaehoon Lee, Kelvin Xu, Aviral Kumar.* arXiv preprint arXiv:2408.03314, 2024. [[Paper]](https://arxiv.org/abs/2408.03314)
- **Chain-of-thought prompting elicits reasoning in large language models.** *Jason Wei, Xuezhi Wang, Dale Schuurmans, et al.* Advances in neural information processing systems, 2022.
- **Tree of thoughts: Deliberate problem solving with large language models.** *Shunyu Yao, Dian Yu, Jeffrey Zhao, et al.* Advances in Neural Information Processing Systems, 2024.
- **Mindstar: Enhancing math reasoning in pre-trained llms at inference time.** *Jikun Kang, Xin Zhe Li, Xi Chen, et al.* arXiv preprint arXiv:2405.16265, 2024. [[Paper]](https://arxiv.org/abs/2405.16265)
- **Rest-mcts*: Llm self-training via process reward guided tree search.** *Dan Zhang, Sining Zhoubian, Ziniu Hu, et al.* arXiv preprint arXiv:2406.03816, 2024. [[Paper]](https://arxiv.org/abs/2406.03816)
- **Alphazero-like tree-search can guide large language model decoding and training.** *Xidong Feng, Ziyu Wan, Muning Wen, et al.* arXiv preprint arXiv:2309.17179, 2023. [[Paper]](https://arxiv.org/abs/2309.17179)
- **Towards revealing the mystery behind chain of thought: a theoretical perspective.** *Guhao Feng, Bohang Zhang, Yuntian Gu, et al.* Advances in Neural Information Processing Systems, 2023.
- **Chain of thought empowers transformers to solve inherently serial problems.** *Zhiyuan Li, Hong Liu, Denny Zhou, Tengyu Ma.* arXiv preprint arXiv:2402.12875, 2024. [[Paper]](https://arxiv.org/abs/2402.12875)
- **Unlocking the capabilities of thought: A reasoning boundary framework to quantify and optimize chain-of-thought.** *Qiguang Chen, Libo Qin, Jiaqi Wang, Jingxuan Zhou, Wanxiang Che.* Advances in Neural Information Processing Systems, 2024.
- **To CoT or not to CoT? Chain-of-thought helps mainly on math and symbolic reasoning.** *Zayne Rea Sprague, Fangcong Yin, Juan Diego Rodriguez, et al.* The Thirteenth International Conference on Learning Representations, 2025. [[Paper]](https://openreview.net/forum?id=w6nlcS8Kkn)
- **How to think step-by-step: A mechanistic understanding of chain-of-thought reasoning.** *Subhabrata Dutta, Joykirat Singh, Soumen Chakrabarti, Tanmoy Chakraborty.* Transactions on Machine Learning Research, 2024. [[Paper]](https://openreview.net/forum?id=uHLDkQVtyC)
- **Grokking of implicit reasoning in transformers: a mechanistic journey to the edge of generalization.** *Boshi Wang, Xiang Yue, Yu Su, Huan Sun.* Proceedings of the 38th International Conference on Neural Information Processing Systems, 2024.
- **Training Nonlinear Transformers for Chain-of-Thought Inference: A Theoretical Generalization Analysis.** *Hongkang Li, Songtao Lu, Pin-Yu Chen, Xiaodong Cui, Meng Wang.* The Thirteenth International Conference on Learning Representations, 2025. [[Paper]](https://openreview.net/forum?id=n7n8McETXw)
- **Chain-of-thought reasoning without prompting.** *Xuezhi Wang, Denny Zhou.* Advances in Neural Information Processing Systems, 2024.
- **Is Chain-of-Thought Reasoning of LLMs a Mirage? A Data Distribution Lens.** *Chengshuai Zhao, Zhen Tan, Pingchuan Ma, et al.* arXiv:2508.01191, 2025. [[Paper]](https://arxiv.org/abs/2508.01191)
- **Chain of thoughtlessness? an analysis of cot in planning.** *Kaya Stechly, Karthik Valmeekam, Subbarao Kambhampati.* Advances in Neural Information Processing Systems, 2024.
- **Rethinking External Slow-Thinking: From Snowball Errors to Probability of Correct Reasoning.** *Zeyu Gan, Yun Liao, Yong Liu.* Proceedings of the 42nd International Conference on Machine Learning, 2025. [[Paper]](https://proceedings.mlr.press/v267/gan25a.html)
- **Understanding Chain-of-Thought in LLMs through Information Theory.** *Jean-Francois Ton, Muhammad Faaiz Taufiq, Yang Liu.* Proceedings of the 42nd International Conference on Machine Learning, 2025. [[Paper]](https://proceedings.mlr.press/v267/ton25a.html)
- **When More is Less: Understanding Chain-of-Thought Length in LLMs.** *Yuyang Wu, Yifei Wang, Ziyu Ye, et al.* arXiv:2502.07266, 2025. [[Paper]](https://arxiv.org/abs/2502.07266)

### Advanced Topics & Open Questions

#### The Overthinking Phenomenon

- **Learning to Reason with LLMs.** *OpenAI.* 2024. [[Paper]](https://openai.com/index/learning-to-reason-with-llms/)
- **Deepseek-r1: Incentivizing reasoning capability in llms via reinforcement learning.** *Daya Guo, Dejian Yang, Haowei Zhang, et al.* arXiv preprint arXiv:2501.12948, 2025. [[Paper]](https://arxiv.org/abs/2501.12948)
- **When More is Less: Understanding Chain-of-Thought Length in LLMs.** *Yuyang Wu, Yifei Wang, Ziyu Ye, et al.* arXiv:2502.07266, 2025. [[Paper]](https://arxiv.org/abs/2502.07266)
- **CoT-Space: A Theoretical Framework for Internal Slow-Thinking via Reinforcement Learning.** *Zeyu Gan, Hao Yi, Yong Liu.* arXiv:2509.04027, 2025. [[Paper]](https://arxiv.org/abs/2509.04027)
- **Do NOT Think That Much for 2+3=? On the Overthinking of Long Reasoning Models.** *Xingyu Chen, Jiahao Xu, Tian Liang, et al.* Proceedings of the 42nd International Conference on Machine Learning, 2025. [[Paper]](https://proceedings.mlr.press/v267/chen25bx.html)
- **The Danger of Overthinking: Examining the Reasoning-Action Dilemma in Agentic Tasks.** *Alejandro Cuadron, Dacheng Li, Wenjie Ma, et al.* arXiv:2502.08235, 2025. [[Paper]](https://arxiv.org/abs/2502.08235)
- **Missing Premise exacerbates Overthinking: Are Reasoning Models losing Critical Thinking Skill?.** *Chenrui Fan, Ming Li, Lichao Sun, Tianyi Zhou.* Second Conference on Language Modeling, 2025. [[Paper]](https://openreview.net/forum?id=ufozo2Wc9e)
- **Compressing Chain-of-Thought in LLMs via Step Entropy.** *Zeju Li, Jianyuan Zhong, Ziyang Zheng, et al.* arXiv:2508.03346, 2025. [[Paper]](https://arxiv.org/abs/2508.03346)

#### Latent Reasoning

- **Training Large Language Models to Reason in a Continuous Latent Space.** *Shibo Hao, Sainbayar Sukhbaatar, DiJia Su, et al.* arXiv:2412.06769, 2025. [[Paper]](https://arxiv.org/abs/2412.06769)
- **Reasoning with Latent Thoughts: On the Power of Looped Transformers.** *Nikunj Saunshi, Nishanth Dikkala, Zhiyuan Li, Sanjiv Kumar, Sashank J. Reddi.* arXiv:2502.17416, 2025. [[Paper]](https://arxiv.org/abs/2502.17416)
- **Reasoning by Superposition: A Theoretical Perspective on Chain of Continuous Thought.** *Hanlin Zhu, Shibo Hao, Zhiting Hu, et al.* arXiv:2505.12514, 2025. [[Paper]](https://arxiv.org/abs/2505.12514)
- **Emergence of Superposition: Unveiling the Training Dynamics of Chain of Continuous Thought.** *Hanlin Zhu, Shibo Hao, Zhiting Hu, et al.* arXiv:2509.23365, 2025. [[Paper]](https://arxiv.org/abs/2509.23365)
- **A Formal Comparison Between Chain-of-Thought and Latent Thought.** *Kevin Xu, Issei Sato.* arXiv:2509.25239, 2025. [[Paper]](https://arxiv.org/abs/2509.25239)
- **Capabilities and Fundamental Limits of Latent Chain-of-Thought.** *Jiaxuan Zou, Yaozhong Xiong, Yong Liu.* arXiv preprint arXiv:2602.01148, 2026. [[Paper]](https://arxiv.org/abs/2602.01148)

---

## Stage 6: Evaluation Stage

<p align="center"><img src="assets/evaluation-stage.png" width="92%" alt="Evaluation Stage"></p>

> **Structured Evidence Summary:** See [Table 9: Evaluation](tables/evidence-tables.md#table-9-evaluation-stage) for assumption-by-assumption comparisons and `[T1]`–`[T4]` classifications.

### Fundamental Problems

- **A survey on evaluation of large language models.** *Yupeng Chang, Xu Wang, Jindong Wang, et al.* ACM transactions on intelligent systems and technology, 2024.
- **Foundational challenges in assuring alignment and safety of large language models.** *Usman Anwar, Abulhair Saparov, Javier Rando, et al.* arXiv preprint arXiv:2404.09932, 2024. [[Paper]](https://arxiv.org/abs/2404.09932)
- **Training on the Test Task Confounds Evaluation and Emergence.** *Ricardo Dominguez-Olmedo, Florian E. Dorner, Moritz Hardt.* The Thirteenth International Conference on Learning Representations, 2025. [[Paper]](https://openreview.net/forum?id=jOmk0uS1hl)
- **Performative prediction: Past and future.** *Moritz Hardt, Celestine Mendler-Dünner.* Statistical Science, 2025.

### Core Theories & Methods

#### Benchmark Theory

- **How Benchmark Prediction from Fewer Data Misses the Mark.** *Guanhua Zhang, Florian E Dorner, Moritz Hardt.* arXiv preprint arXiv:2506.07673, 2025. [[Paper]](https://arxiv.org/abs/2506.07673)
- **Shortcut learning of large language models in natural language understanding.** *Mengnan Du, Fengxiang He, Na Zou, Dacheng Tao, Xia Hu.* Communications of the ACM, 2023.
- **Eliminating Discriminative Shortcuts in Multiple Choice Evaluations with Answer Matching.** *Nikhil Chandak, Shashwat Goel, Ameya Prabhu, Moritz Hardt, Jonas Geiping.* ICML 2025 Workshop on Assessing World Models.
- **On Robustness and Reliability of Benchmark-Based Evaluation of LLMs.** *Riccardo Lunardi, Vincenzo Della Mea, Stefano Mizzaro, Kevin Roitero.* arXiv preprint arXiv:2509.04013, 2025. [[Paper]](https://arxiv.org/abs/2509.04013)
- **Lost in Benchmarks? Rethinking Large Language Model Benchmarking with Item Response Theory.** *Hongli Zhou, Hui Huang, Ziqing Zhao, et al.* arXiv preprint arXiv:2505.15055, 2025. [[Paper]](https://arxiv.org/abs/2505.15055)
- **Inherent Trade-Offs between Diversity and Stability in Multi-Task Benchmarks.** *Guanhua Zhang, Moritz Hardt.* International Conference on Machine Learning, 2024.
- **Benchmark Profiling: Mechanistic Diagnosis of LLM Benchmarks.** *Dongjun Kim, Gyuho Shim, Yongchan Chun, et al.* Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing.
- **A Survey on LLM-as-a-Judge.** *Jiawei Gu, Xuhui Jiang, Zhichao Shi, et al.* arXiv:2411.15594, 2025. [[Paper]](https://arxiv.org/abs/2411.15594)
- **Limits to scalable evaluation at the frontier: LLM as judge won't beat twice the data.** *Florian E. Dorner, Vivian Yvonne Nastl, Moritz Hardt.* The Thirteenth International Conference on Learning Representations, 2025. [[Paper]](https://openreview.net/forum?id=NO6Tv6QcDs)
- **Neither valid nor reliable? investigating the use of llms as judges.** *Khaoula Chehbouni, Mohammed Haddou, Jackie Chi Kit Cheung, Golnoosh Farnadi.* arXiv preprint arXiv:2508.18076, 2025. [[Paper]](https://arxiv.org/abs/2508.18076)
- **Can you trust llm judgments? reliability of llm-as-a-judge.** *Kayla Schroeder, Zach Wood-Doughty.* arXiv preprint arXiv:2412.12509, 2024. [[Paper]](https://arxiv.org/abs/2412.12509)
- **When Judgment Becomes Noise: How Design Failures in LLM Judge Benchmarks Silently Undermine Validity.** *Benjamin Feuer, Chiung-Yi Tseng, Astitwa Sarthak Lathe, Oussama Elachqar, John P Dickerson.* arXiv preprint arXiv:2509.20293, 2025. [[Paper]](https://arxiv.org/abs/2509.20293)
- **Justice or Prejudice? Quantifying Biases in LLM-as-a-Judge.** *Jiayi Ye, Yanbo Wang, Yue Huang, et al.* Neurips Safe Generative AI Workshop 2024.
- **Humans or LLMs as the Judge? A Study on Judgement Bias.** *Guiming Hardy Chen, Shunian Chen, Ziche Liu, Feng Jiang, Benyou Wang.* Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing. [[Paper]](https://aclanthology.org/2024.emnlp-main.474/)
- **Evaluating and Mitigating LLM-as-a-judge Bias in Communication Systems.** *Jiaxin Gao, Chen Chen, Yanwen Jia, et al.* arXiv preprint arXiv:2510.12462, 2025. [[Paper]](https://arxiv.org/abs/2510.12462)

#### Safety and Trustworthiness

- **Explainable ai: A review of machine learning interpretability methods.** *Pantelis Linardatos, Vasilis Papastefanopoulos, Sotiris Kotsiantis.* Entropy, 2020.
- **Explainability for large language models: A survey.** *Haiyan Zhao, Hanjie Chen, Fan Yang, et al.* ACM Transactions on Intelligent Systems and Technology, 2024.
- **From understanding to utilization: A survey on explainability for large language models.** *Haoyan Luo, Lucia Specia.* arXiv preprint arXiv:2401.12874, 2024. [[Paper]](https://arxiv.org/abs/2401.12874)
- **Explainable and interpretable multimodal large language models: A comprehensive survey.** *Yunkai Dang, Kaichen Huang, Jiahao Huo, et al.* arXiv preprint arXiv:2412.02104, 2024. [[Paper]](https://arxiv.org/abs/2412.02104)
- **A structural probe for finding syntax in word representations.** *John Hewitt, Christopher D Manning.* Proceedings of the 2019 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies, Volume 1 (Long and Short Papers).
- **What do you learn from context? probing for sentence structure in contextualized word representations.** *Ian Tenney, Patrick Xia, Berlin Chen, et al.* arXiv preprint arXiv:1905.06316, 2019. [[Paper]](https://arxiv.org/abs/1905.06316)
- **Attention is not explanation.** *Sarthak Jain, Byron C Wallace.* arXiv preprint arXiv:1902.10186, 2019. [[Paper]](https://arxiv.org/abs/1902.10186)
- **Attention is not not explanation.** *Sarah Wiegreffe, Yuval Pinter.* arXiv preprint arXiv:1908.04626, 2019. [[Paper]](https://arxiv.org/abs/1908.04626)
- **Axiomatic attribution for deep networks.** *Mukund Sundararajan, Ankur Taly, Qiqi Yan.* International conference on machine learning, 2017.
- **A mathematical framework for transformer circuits.** *Nelson Elhage, Neel Nanda, Catherine Olsson, et al.* Transformer Circuits Thread, 2021.
- **In-context learning and induction heads.** *Catherine Olsson, Nelson Elhage, Neel Nanda, et al.* arXiv preprint arXiv:2209.11895, 2022. [[Paper]](https://arxiv.org/abs/2209.11895)
- **Sparse autoencoders find highly interpretable features in language models.** *Hoagy Cunningham, Aidan Ewart, Logan Riggs, Robert Huben, Lee Sharkey.* arXiv preprint arXiv:2309.08600, 2023. [[Paper]](https://arxiv.org/abs/2309.08600)
- **Demystifying reasoning dynamics with mutual information: Thinking tokens are information peaks in llm reasoning.** *Chen Qian, Dongrui Liu, Haochen Wen, et al.* arXiv preprint arXiv:2506.02867, 2025. [[Paper]](https://arxiv.org/abs/2506.02867)
- **Hallucination is inevitable: An innate limitation of large language models.** *Ziwei Xu, Sanjay Jain, Mohan Kankanhalli.* arXiv preprint arXiv:2401.11817, 2024. [[Paper]](https://arxiv.org/abs/2401.11817)
- **No free lunch: Fundamental limits of learning non-hallucinating generative models.** *Changlong Wu, Ananth Grama, Wojciech Szpankowski.* arXiv preprint arXiv:2410.19217, 2024. [[Paper]](https://arxiv.org/abs/2410.19217)
- **On the Limits of Language Generation: Trade-Offs between Hallucination and Mode-Collapse.** *Alkis Kalavasis, Anay Mehrotra, Grigoris Velegkas.* Proceedings of the 57th Annual ACM Symposium on Theory of Computing, 2025.
- **Are Hallucinations Bad Estimations?.** *Hude Liu, Jerry Yao-Chieh Hu, Jennifer Yuntong Zhang, Zhao Song, Han Liu.* arXiv preprint arXiv:2509.21473, 2025. [[Paper]](https://arxiv.org/abs/2509.21473)
- **Calibrated language models must hallucinate.** *Adam Tauman Kalai, Santosh S Vempala.* Proceedings of the 56th Annual ACM Symposium on Theory of Computing, 2024.
- **Why language models hallucinate.** *Adam Tauman Kalai, Ofir Nachum, Santosh S Vempala, Edwin Zhang.* arXiv preprint arXiv:2509.04664, 2025. [[Paper]](https://arxiv.org/abs/2509.04664)
- **The law of knowledge overshadowing: Towards understanding, predicting, and preventing llm hallucination.** *Yuji Zhang, Sha Li, Cheng Qian, et al.* arXiv preprint arXiv:2502.16143, 2025. [[Paper]](https://arxiv.org/abs/2502.16143)
- **On limitations of the transformer architecture.** *Binghui Peng, Srini Narayanan, Christos Papadimitriou.* Collegium Beatus Rhenanus, 2024.
- **Why and how llms hallucinate: Connecting the dots with subsequence associations.** *Yiyou Sun, Yu Gai, Lijie Chen, et al.* arXiv preprint arXiv:2504.12691, 2025. [[Paper]](https://arxiv.org/abs/2504.12691)
- **Do not abstain! identify and solve the uncertainty.** *Jingyu Liu, JingquanPeng JingquanPeng, Xiaopeng Wu, et al.* Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), 2025.
- **Large language model safety: A holistic survey.** *Dan Shi, Tianhao Shen, Yufei Huang, et al.* arXiv preprint arXiv:2412.17686, 2024. [[Paper]](https://arxiv.org/abs/2412.17686)
- **A survey of safety and trustworthiness of large language models through the lens of verification and validation.** *Xiaowei Huang, Wenjie Ruan, Wei Huang, et al.* Artificial Intelligence Review, 2024.
- **Trustllm: Trustworthiness in large language models.** *Yue Huang, Lichao Sun, Haoran Wang, et al.* arXiv preprint arXiv:2401.05561, 2024. [[Paper]](https://arxiv.org/abs/2401.05561)
- **Trustworthy llms: a survey and guideline for evaluating large language models' alignment.** *Yang Liu, Yuanshun Yao, Jean-Francois Ton, et al.* arXiv preprint arXiv:2308.05374, 2023. [[Paper]](https://arxiv.org/abs/2308.05374)
- **A survey on fairness in large language models.** *Yingji Li, Mengnan Du, Rui Song, Xin Wang, Ying Wang.* arXiv preprint arXiv:2308.10149, 2023. [[Paper]](https://arxiv.org/abs/2308.10149)
- **Bias and fairness in large language models: A survey.** *Isabel O Gallegos, Ryan A Rossi, Joe Barrow, et al.* Computational Linguistics, 2024.
- **Fairness in large language models: A taxonomic survey.** *Zhibo Chu, Zichong Wang, Wenbin Zhang.* ACM SIGKDD explorations newsletter, 2024.
- **A survey on large language model (llm) security and privacy: The good, the bad, and the ugly.** *Yifan Yao, Jinhao Duan, Kaidi Xu, et al.* High-Confidence Computing, 2024.
- **On protecting the data privacy of large language models (llms): A survey.** *Biwei Yan, Kun Li, Minghui Xu, et al.* arXiv preprint arXiv:2403.05156, 2024. [[Paper]](https://arxiv.org/abs/2403.05156)
- **Security and privacy challenges of large language models: A survey.** *Badhan Chandra Das, M Hadi Amini, Yanzhao Wu.* ACM Computing Surveys, 2025.
- **Certified robustness via randomized smoothing over multiplicative parameters of input transformations.** *Nikita Muravev, Aleksandr Petiushko.* arXiv preprint arXiv:2106.14432, 2021. [[Paper]](https://arxiv.org/abs/2106.14432)
- **Adversarial robustness of deep learning: Theory, algorithms, and applications.** *Wenjie Ruan, Xinping Yi, Xiaowei Huang.* Proceedings of the 30th ACM international conference on information & knowledge management, 2021.
- **Inherent trade-offs in the fair determination of risk scores.** *Jon Kleinberg, Sendhil Mullainathan, Manish Raghavan.* arXiv preprint arXiv:1609.05807, 2016. [[Paper]](https://arxiv.org/abs/1609.05807)
- **The implicit fairness criterion of unconstrained learning.** *Lydia T Liu, Max Simchowitz, Moritz Hardt.* International Conference on Machine Learning, 2019.
- **Differential privacy: From theory to practice.** *Ninghui Li, Min Lyu, Dong Su, Weining Yang.* Springer, 2017.
- **The composition theorem for differential privacy.** *Peter Kairouz, Sewoong Oh, Pramod Viswanath.* International conference on machine learning, 2015.
- **Evaluating large language models: A comprehensive survey.** *Zishan Guo, Renren Jin, Chuang Liu, et al.* arXiv preprint arXiv:2310.19736, 2023. [[Paper]](https://arxiv.org/abs/2310.19736)
- **Llms-as-judges: a comprehensive survey on llm-based evaluation methods.** *Haitao Li, Qian Dong, Junjie Chen, et al.* arXiv preprint arXiv:2412.05579, 2024. [[Paper]](https://arxiv.org/abs/2412.05579)
- **A Survey on LLM-as-a-Judge.** *Jiawei Gu, Xuhui Jiang, Zhichao Shi, et al.* arXiv:2411.15594, 2025. [[Paper]](https://arxiv.org/abs/2411.15594)
- **Fundamental limitations of alignment in large language models.** *Yotam Wolf, Noam Wies, Oshri Avnery, Yoav Levine, Amnon Shashua.* Proceedings of the 41st International Conference on Machine Learning, 2024.
- **Jailbreak attacks and defenses against large language models: A survey.** *Sibo Yi, Yule Liu, Zhen Sun, et al.* arXiv preprint arXiv:2407.04295, 2024. [[Paper]](https://arxiv.org/abs/2407.04295)
- **How close is chatgpt to human experts? comparison corpus, evaluation, and detection.** *Biyang Guo, Xin Zhang, Ziyuan Wang, et al.* arXiv preprint arXiv:2301.07597, 2023. [[Paper]](https://arxiv.org/abs/2301.07597)
- **A watermark for large language models.** *John Kirchenbauer, Jonas Geiping, Yuxin Wen, et al.* International Conference on Machine Learning, 2023.
- **Unbiased watermark for large language models.** *Zhengmian Hu, Lichang Chen, Xidong Wu, et al.* arXiv preprint arXiv:2310.10669, 2023. [[Paper]](https://arxiv.org/abs/2310.10669)
- **Theoretically Grounded Framework for LLM Watermarking: A Distribution-Adaptive Approach.** *Haiyun He, Yepeng Liu, Ziqiao Wang, Yongyi Mao, Yuheng Bu.* arXiv preprint arXiv:2410.02890, 2024. [[Paper]](https://arxiv.org/abs/2410.02890)
- **Robust detection of watermarks for large language models under human edits.** *Xiang Li, Feng Ruan, Huiyuan Wang, Qi Long, Weijie J Su.* Journal of the Royal Statistical Society Series B: Statistical Methodology, 2025.
- **A statistical framework of watermarks for large language models: Pivot, detection efficiency and optimal rules.** *Xiang Li, Feng Ruan, Huiyuan Wang, Qi Long, Weijie J Su.* The Annals of Statistics, 2025.
- **Inevitable trade-off between watermark strength and speculative sampling efficiency for language models.** *Zhengmian Hu, Heng Huang.* Advances in Neural Information Processing Systems, 2024.

### Advanced Topics & Open Questions

#### Linear Representation Hypothesis

- **Language models represent space and time.** *Wes Gurnee, Max Tegmark.* arXiv preprint arXiv:2310.02207, 2023. [[Paper]](https://arxiv.org/abs/2310.02207)
- **The geometry of truth: Emergent linear structure in large language model representations of true/false datasets.** *Samuel Marks, Max Tegmark.* arXiv preprint arXiv:2310.06824, 2023. [[Paper]](https://arxiv.org/abs/2310.06824)
- **Towards tracing trustworthiness dynamics: Revisiting pre-training period of large language models.** *Chen Qian, Jie Zhang, Wei Yao, et al.* arXiv preprint arXiv:2402.19465, 2024. [[Paper]](https://arxiv.org/abs/2402.19465)
- **On the origins of linear representations in large language models.** *Yibo Jiang, Goutham Rajendran, Pradeep Ravikumar, Bryon Aragam, Victor Veitch.* arXiv preprint arXiv:2403.03867, 2024. [[Paper]](https://arxiv.org/abs/2403.03867)
- **The linear representation hypothesis and the geometry of large language models.** *Kiho Park, Yo Joong Choe, Victor Veitch.* arXiv preprint arXiv:2311.03658, 2023. [[Paper]](https://arxiv.org/abs/2311.03658)
- **All or none: Identifiable linear properties of next-token predictors in language modeling.** *Emanuele Marconato, Sébastien Lachapelle, Sebastian Weichwald, Luigi Gresele.* arXiv preprint arXiv:2410.23501, 2024. [[Paper]](https://arxiv.org/abs/2410.23501)
- **When is task vector provably effective for model editing? a generalization analysis of nonlinear transformers.** *Hongkang Li, Yihua Zhang, Shuai Zhang, et al.* arXiv preprint arXiv:2504.10957, 2025. [[Paper]](https://arxiv.org/abs/2504.10957)

#### Failures in LLM Usage

- **The Reversal Curse: LLMs trained on" A is B" fail to learn" B is A".** *Lukas Berglund, Meg Tong, Max Kaufmann, et al.* arXiv preprint arXiv:2309.12288, 2023. [[Paper]](https://arxiv.org/abs/2309.12288)
- **Towards a Theoretical Understanding of the 'Reversal Curse' via Training Dynamics.** *Hanlin Zhu, Baihe Huang, Shaolun Zhang, et al.* The Thirty-eighth Annual Conference on Neural Information Processing Systems, 2024.
- **Lost in the middle: How language models use long contexts.** *Nelson F Liu, Kevin Lin, John Hewitt, et al.* arXiv preprint arXiv:2307.03172, 2023. [[Paper]](https://arxiv.org/abs/2307.03172)
- **On the Emergence of Position Bias in Transformers.** *Xinyi Wu, Yifei Wang, Stefanie Jegelka, Ali Jadbabaie.* Forty-second International Conference on Machine Learning, 2025.

---

## Cross-Stage Synthesis: An Information-Flow View

> **Cross-Stage Dependency Table:** See [Table 10: Cross-Stage Synthesis](tables/evidence-tables.md#table-10-cross-stage-synthesis-information-flow-view) for how premises established in one stage constrain conclusions in downstream stages across *Evidence*, *Representation*, *Computation*, and *Measurement*.

- **Language modeling is compression.** *Grégoire Delétang, Anian Ruoss, Paul-Ambroise Duquenne, et al.* arXiv preprint arXiv:2309.10668, 2023. [[Paper]](https://arxiv.org/abs/2309.10668)
- **BiMix: A Bivariate Data Mixing Law for Language Model Pretraining.** *Ce Ge, Zhijian Ma, Daoyuan Chen, Yaliang Li, Bolin Ding.* arXiv preprint arXiv:2405.14908, 2024. [[Paper]](https://arxiv.org/abs/2405.14908)
- **Entropy-Memorization Law: Evaluating Memorization Difficulty of Data in LLMs.** *Yizhan Huang, Zhe Yang, Meifang Chen, et al.* arXiv preprint arXiv:2507.06056, 2025. [[Paper]](https://arxiv.org/abs/2507.06056)
- **White-box transformers via sparse rate reduction.** *Yaodong Yu, Sam Buchanan, Druv Pai, et al.* Advances in Neural Information Processing Systems, 2023.
- **Understanding the robustness in vision transformers.** *Daquan Zhou, Zhiding Yu, Enze Xie, et al.* International conference on machine learning, 2022.
- **Towards a Theoretical Understanding of Synthetic Data in LLM Post-Training: A Reverse-Bottleneck Perspective.** *Zeyu Gan, Yong Liu.* Proceedings of the Thirteenth International Conference on Learning Representations, 2025.
- **Understanding Chain-of-Thought in LLMs through Information Theory.** *Jean-Francois Ton, Muhammad Faaiz Taufiq, Yang Liu.* Proceedings of the 42nd International Conference on Machine Learning, 2025. [[Paper]](https://proceedings.mlr.press/v267/ton25a.html)
- **Elements of information theory.** *Thomas M Cover.* John Wiley & Sons, 1999.
- **SoftDedup: an Efficient Data Reweighting Method for Speeding Up Language Model Pre-training.** *Nan He, Weichen Xiong, Hanwen Liu, et al.* Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), 2024. [[Paper]](https://aclanthology.org/2024.acl-long.220/)
- **Collapse or thrive? perils and promises of synthetic data in a self-generating world.** *Joshua Kazdan, Rylan Schaeffer, Apratim Dey, et al.* arXiv preprint arXiv:2410.16713, 2024. [[Paper]](https://arxiv.org/abs/2410.16713)
- **Repeat after me: Transformers are better than state space models at copying.** *Samy Jelassi, David Brandfonbrener, Sham M Kakade, Eran Malach.* arXiv preprint arXiv:2402.01032, 2024. [[Paper]](https://arxiv.org/abs/2402.01032)
- **Rnns are not transformers (yet): The key bottleneck on in-context retrieval.** *Kaiyue Wen, Xingyu Dang, Kaifeng Lyu.* arXiv preprint arXiv:2402.18510, 2024. [[Paper]](https://arxiv.org/abs/2402.18510)
- **Language models resist alignment: Evidence from data compression.** *Jiaming Ji, Kaile Wang, Tianyi Alex Qiu, et al.* Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), 2025.
- **Safety Alignment Should be Made More Than Just a Few Tokens Deep.** *Xiangyu Qi, Ashwinee Panda, Kaifeng Lyu, et al.* The Thirteenth International Conference on Learning Representations, 2025. [[Paper]](https://openreview.net/forum?id=6Mxhg9PtDE)
- **Towards revealing the mystery behind chain of thought: a theoretical perspective.** *Guhao Feng, Bohang Zhang, Yuntian Gu, et al.* Advances in Neural Information Processing Systems, 2023.
- **Chain of thought empowers transformers to solve inherently serial problems.** *Zhiyuan Li, Hong Liu, Denny Zhou, Tengyu Ma.* arXiv preprint arXiv:2402.12875, 2024. [[Paper]](https://arxiv.org/abs/2402.12875)
- **Overestimation in LLM Evaluation: A Controlled Large-Scale Study on Data Contamination’s Impact on Machine Translation.** *Muhammed Yusuf Kocyigit, Eleftheria Briakou, Daniel Deutsch, et al.* Proceedings of the 42nd International Conference on Machine Learning, 2025. [[Paper]](https://proceedings.mlr.press/v267/kocyigit25a.html)
- **Scaling laws for reward model overoptimization.** *Leo Gao, John Schulman, Jacob Hilton.* International Conference on Machine Learning, 2023.
- **Why language models hallucinate.** *Adam Tauman Kalai, Ofir Nachum, Santosh S Vempala, Edwin Zhang.* arXiv preprint arXiv:2509.04664, 2025. [[Paper]](https://arxiv.org/abs/2509.04664)
- **The curse of recursion: Training on generated data makes models forget.** *Ilia Shumailov, Zakhar Shumaylov, Yiren Zhao, et al.* arXiv preprint arXiv:2305.17493, 2023. [[Paper]](https://arxiv.org/abs/2305.17493)
- **Is Model Collapse Inevitable? Breaking the Curse of Recursion by Accumulating Real and Synthetic Data.** *Matthias Gerstgrasser, Rylan Schaeffer, Apratim Dey, et al.* First Conference on Language Modeling, 2024. [[Paper]](https://openreview.net/forum?id=5B2K4LRgmz)
- **Separations in the representational capabilities of transformers and recurrent architectures.** *Satwik Bhattamishra, Michael Hahn, Phil Blunsom, Varun Kanade.* Advances in Neural Information Processing Systems, 2024.
- **The illusion of state in state-space models.** *William Merrill, Jackson Petty, Ashish Sabharwal.* arXiv preprint arXiv:2404.08819, 2024. [[Paper]](https://arxiv.org/abs/2404.08819)
- **Competition-Level Problems are Effective LLM Evaluators.** *Yiming Huang, Zhenghao Lin, Xiao Liu, et al.* Findings of the Association for Computational Linguistics: ACL 2024.

---

## Repository Structure & Reproducibility

```text
Beyond-the-Black-Box-LLM-Theory/
├── README.md                     # Lifecycle-organized paper index (6 stages + cross-stage synthesis)
├── assets/                       # Lifecycle roadmap and stage overview figures (Figs. 1–7)
├── tables/
│   └── evidence-tables.md        # Unified notation, [T1]–[T4] criteria, and Tables 1–10
├── bibliography/
│   └── reference.bib             # Complete BibTeX records for all 509 cited works
└── scripts/
    └── corpus_stats.py           # Reproducible script computing corpus statistics (Section 2.1)
```

To reproduce the bibliographic statistics reported in Section 2.1 of the survey:

```bash
python3 scripts/corpus_stats.py
```

### Contributing

As theoretical and mechanistic research on LLMs continues to advance rapidly, community contributions are welcome! If you would like to suggest a newly published theoretical analysis or mechanistic study:
1. Identify its primary lifecycle stage (`Data Preparation`, `Model Preparation`, `Training`, `Alignment`, `Inference`, or `Evaluation`) and core research question.
2. State its main finding, key mathematical assumptions or experimental regime, and corresponding evidence category (`[T1]`–`[T4]`).
3. Open an issue or pull request with the paper entry and BibTeX record.
