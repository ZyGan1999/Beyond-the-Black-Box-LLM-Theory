# Notation, Evidence Tiers, and Structured Comparison Tables

This document reproduces the unified notation, evidence-tier taxonomy (`[T1]`–`[T4]`), stage-wise representative evidence tables (Tables 3–9), and cross-stage synthesis links (Table 10) from the survey *["Beyond the Black Box: A Survey on the Theory and Mechanism of Large Language Models"](https://arxiv.org/abs/2601.02907)*.

> **Note on Evidence Tiers (Section 2.2):** The unit of labeling is an individual *claim* under its stated scope, not an entire paper or algorithm. `[T2]` takes precedence over `[T1]` whenever a formal proof relies on a deliberately reduced setting (e.g., one- or two-layer networks, linearized attention, Gaussian inputs, or infinite-width/precision idealizations).

## Contents
- [Table 1: Unified Notation](#table-1-unified-notation)
- [Table 2: Evidence Categories (`[T1]`–`[T4]`)](#table-2-evidence-categories-t1t4)
- [Table 3: Data Preparation Stage](#table-3-data-preparation-stage)
- [Table 4: Model Preparation Stage](#table-4-model-preparation-stage)
- [Table 5: Training Stage — Pre-Training](#table-5-training-stage--pre-training)
- [Table 6: Training Stage — Model Tuning](#table-6-training-stage--model-tuning)
- [Table 7: Alignment Stage](#table-7-alignment-stage)
- [Table 8: Inference Stage](#table-8-inference-stage)
- [Table 9: Evaluation Stage](#table-9-evaluation-stage)
- [Table 10: Cross-Stage Synthesis (Information-Flow View)](#table-10-cross-stage-synthesis-information-flow-view)

---

## Table 1: Unified Notation

| Category | Symbol | Meaning |
| :--- | :--- | :--- |
| Data and distributions | $\mathcal{D}$ | Data-generating distribution; $\mathcal{X},\mathcal{Y}$ input and output spaces |
| Data and distributions | $\mathcal{V}$, $T$ | Token vocabulary; sequence (context) length |
| Data and distributions | $r_j$, $M$ | Mixture proportion of training domain $j$; number of domains |
| Data and distributions | $n$, $m$ | Number of samples (or tasks); samples per task |
| Model and training | $p_\theta$, $\theta$ | Model distribution and its parameters |
| Model and training | $N$, $D$, $C$ | Parameter count; training tokens; compute budget |
| Model and training | $L$, $d$, $H$ | Depth (layers); model width; number of attention heads |
| Model and training | $\mathcal{R}$, $\hat{\mathcal{R}}$ | Population risk; empirical risk |
| Model and training | $\eta$, $\delta$ | Learning rate; confidence parameter (bounds hold w.p. $\ge 1-\delta$) |
| Alignment and inference | $\pi_\theta$, $\pi_{\mathrm{ref}}$ | Policy being optimized; reference (pre-alignment) policy |
| Alignment and inference | $r(x,y)$, $\beta$ | Reward model; KL-regularization coefficient |
| Alignment and inference | $S$, $z_{1:T}$ | In-context demonstrations; chain-of-thought tokens |
| Alignment and inference | $k$ | Inference-time sample budget (as in Best-of-$k$, pass@$k$) |
| Information-theoretic quantities | $H(\cdot)$, $I(\cdot;\cdot)$ | Shannon entropy; mutual information |
| Information-theoretic quantities | $\mathrm{KL}(\cdot\|\cdot)$, $\mathrm{TV}(\cdot,\cdot)$ | Kullback–Leibler divergence; total variation distance |
| Information-theoretic quantities | $AC^0 \subsetneq TC^0$ | Circuit complexity classes (constant depth, unbounded fan-in; the latter with threshold gates) |

---

## Table 2: Evidence Categories (`[T1]`–`[T4]`)

| Tier | Category | Criterion, and what it does not guarantee |
| :---: | :--- | :--- |
| `[T1]` | **Formal guarantee** | A proved result with explicit assumptions, outside the deliberately reduced settings classified as T2. General statistical or computational guarantees still apply only to their stated formal problem. |
| `[T2]` | **Simplified-model analysis** | An analysis relying on a deliberately reduced setting (e.g., one or two layers, linear attention, Gaussian inputs, infinite width or precision). This category takes precedence over T1; a proof in that setting does not establish transfer to a full LLM. |
| `[T3]` | **Empirical regularity** | A pattern or mechanistic observation supported by reported experiments rather than a proof. Its strength depends on the controls, coverage and reproducibility; extrapolation beyond the tested regime requires additional evidence. |
| `[T4]` | **Conjecture** | A hypothesis advanced without formal proof or systematic empirical validation, or a claim whose formalization is acknowledged to be provisional. Included when it frames an open question sharply. |

---

## Table 3: Data Preparation Stage

| Topic Group | Representative Result | Main Finding | Scope or Limit | Tier |
| :--- | :--- | :--- | :--- | :---: |
| Data mixture efficacy: foundations, prediction and optimization | Shared-description bound ([Zakerinia et al., 2025](https://arxiv.org/abs/2501.19067)) | Joint model-description length bounds the multi-task generalization gap. | Independent samples; bounded loss; prefix-free encodings. | `[T1]` |
| Data mixture efficacy: foundations, prediction and optimization | Multi-source estimation ([Wang et al., 2025](https://proceedings.mlr.press/v267/wang25eu.html)) | Shared parameter structure can tighten the conditional-density estimation bound. | Realizable conditional MLE; improvement depends on shared structure. | `[T1]` |
| Data mixture efficacy: foundations, prediction and optimization | Data Mixing Laws ([Ye et al., 2024](https://arxiv.org/abs/2403.16952)) | A fitted law predicts validation loss from mixture proportions. | Fixed-scale fit; scaling extrapolation needs additional validation. | `[T3]` |
| Data mixture efficacy: foundations, prediction and optimization | BiMix ([Ge et al., 2024](https://arxiv.org/abs/2405.14908)) | A separable fit relates domain loss to its proportion and training duration. | Cannot distinguish other-domain reallocations at fixed own-domain proportion. | `[T3]` |
| Data mixture efficacy: foundations, prediction and optimization | Proxy reweighting: DoReMi (Xie et al., 2023) | Proxy-derived domain weights improve large-model training in the reported experiments. | Reference-model choice and proxy-to-target transfer matter. | `[T3]` |
| Data deduplication and filtering: removal, selection and reweighting | Deduplication effects ([Lee et al., 2022](https://aclanthology.org/2022.acl-long.577/)) | Deduplication reduces verbatim memorization and improves training efficiency in the tested settings. | Depends on corpus, duplicate definition and evaluation protocol. | `[T3]` |
| Data deduplication and filtering: removal, selection and reweighting | Semantic selection: D4 (Tirumala et al., 2023) | Embedding-based deduplication and diversification improve pre-training data efficiency. | Empirical comparisons; selection depends on the embedding space. | `[T3]` |
| Data deduplication and filtering: removal, selection and reweighting | Soft reweighting: SoftDedup ([He et al., 2024](https://aclanthology.org/2024.acl-long.220/)) | Down-weighting common text improves measured convergence and downstream accuracy. | Sampling policy evaluated on particular corpora and training budgets. | `[T3]` |
| Memorization: mechanism, quantification, task dependence and control | Mosaic memory ([Shilov et al., 2024](https://arxiv.org/abs/2405.15523)) | Fuzzy duplicates jointly contribute to memorization of a shared sequence. | Controlled duplication experiments; not a universal semantic-memory model. | `[T3]` |
| Memorization: mechanism, quantification, task dependence and control | Memorization scaling (Carlini et al., 2022) | Extraction varies with model size, duplication and prompt-context length. | Verbatim extraction; relationships vary across model families. | `[T3]` |
| Memorization: mechanism, quantification, task dependence and control | Task-dependent memorization ([Wang et al., 2025](https://openreview.net/forum?id=IQxBDLmVpT)) | Association with pre-training frequencies differs across downstream tasks. | Task-gram correlations on Pythia/Pile; not causal attribution. | `[T3]` |
| Memorization: mechanism, quantification, task dependence and control | Memorization Sinks ([Ghosal et al., 2025](https://proceedings.mlr.press/v267/ghosal25a.html)) | Dedicated sink neurons isolate memorized sequences while preserving tested generalization. | Sequence identifiers and empirical removal/utility checks. | `[T3]` |

---

## Table 4: Model Preparation Stage

| Topic Group | Representative Result | Main Finding | Scope or Limit | Tier |
| :--- | :--- | :--- | :--- | :---: |
| Representability of Models | Universal approximation ([Yun et al., 2019](https://arxiv.org/abs/1912.10077)) | Approximates continuous sequence maps in $L^p$. | Compact domains; real arithmetic; sufficient depth; positional encodings for non-equivariant maps | `[T2]` |
| Representability of Models | Turing simulation (Pérez et al., 2021) | Simulates Turing machines with hard attention and positional encodings. | Arbitrary rational precision and unbounded autoregressive decoding | `[T2]` |
| Representability of Models | Automata simulation ([Liu et al., 2022](https://arxiv.org/abs/2210.10749)) | Simulates any fixed finite-state automaton using $O(\log T)$ layers. | $O(\log T)$ precision; width depends on automaton size | `[T1]` |
| Representability of Models | Circuit bounds (Merrill & Sabharwal, 2023; [Li et al., 2024](https://arxiv.org/abs/2402.12875)) | Bounds CoT-free computation by $TC^0$ or $AC^0$ under different precision models. | Constant depth, polynomial width; specified arithmetic, feed-forward and rounding rules | `[T1]` |
| Representability of Models | Hard-attention recognition (Hao et al., 2022) | UHAT/GUHAT recognition is contained in $AC^0$. | Fixed encoder architecture; averaging attention can exceed this bound | `[T2]` |
| Representability of Models | Sequential composition ([Chen et al., 2024](https://arxiv.org/abs/2412.02975)) | Establishes a depth-dependent resource lower bound for sequential function composition. | Decoder-only; bound concerns head count, dimension and precision jointly | `[T1]` |
| Optimization Characteristics of Models | Linear ICL dynamics ([Zhang et al., 2023](https://arxiv.org/abs/2306.09927)) | Gradient flow reaches a population-loss global minimum and learns in-context linear prediction. | Single linear-attention layer; Gaussian regression tasks; prescribed initialization | `[T2]` |
| Optimization Characteristics of Models | Softmax ICL dynamics (Chen et al., 2024) | Heads specialize through warm-up, emergence and convergence during multi-task in-context regression. | One attention layer; Gaussian linear tasks; decomposable initialization; gradient flow | `[T2]` |
| Optimization Characteristics of Models | Next-token dynamics (Tian et al., 2023) | Attention increasingly favors tokens informative about the next token. | One layer; no positions; long sequences; faster decoder learning | `[T2]` |
| Optimization Characteristics of Models | River-valley landscape (Wen et al., 2025) | Learning-rate decay reduces the noise-induced loss component in a river-valley model. | Specified landscape, noise and step-size assumptions; not arbitrary pre-training | `[T2]` |
| Theoretical Design of Models | Unrolling / CRATE (Yu et al., 2023) | Compression and sparsification updates generate attention-like and feed-forward blocks. | Gaussian-subspace model and approximation steps; CRATE construction, not arbitrary Transformers | `[T2]` |
| Theoretical Design of Models | Information bottleneck (Zhou et al., 2022) | An approximate information-bottleneck clustering update takes a self-attention form. | Gaussian approximations, shared cluster covariance and normalized centers | `[T2]` |
| Theoretical Design of Models | Energy Transformer (Hoover et al., 2023) | Specified continuous token dynamics monotonically decrease an engineered energy. | ET-specific weight constraints; discrete steps need separate control | `[T2]` |
| Theoretical Design of Models | Test-time regression ([Wang et al., 2025](https://arxiv.org/abs/2501.12352)) | Recovers memory layers through choices of regression weights, function class and solver. | Layer-specific equivalences; finite updates need not solve the regression exactly | `[T2]` |

---

## Table 5: Training Stage — Pre-Training

| Topic Group | Representative Result | Main Finding | Scope or Limit | Tier |
| :--- | :--- | :--- | :--- | :---: |
| Benefits of pre-training | Language-model transfer ([Saunshi et al., 2020](https://arxiv.org/abs/2010.03648)) | Near-optimal language-model loss controls a downstream linear-classification error term. | Requires the specified sentence-completion relationship between pre-training and classification. | `[T1]` |
| Benefits of pre-training | Contextures ([Zhai et al., 2025](https://proceedings.mlr.press/v267/zhai25c.html)) | Contextures minimize worst-case linear-probe error over compatible task classes. | Population squared-error criterion; specified compatibility and spectral conditions. | `[T1]` |
| Scaling laws | Compute-optimal scaling (Hoffmann et al., 2022) | Fitted model-size and token-count exponents are approximately $0.5$ each. | Empirical training grid; fitting method and extrapolation affect the exponents. | `[T3]` |
| Scaling laws | Manifold-based scaling (Bahri et al., 2024; Havrilla & Liao, 2024) | Data geometry explains distinct scaling regimes and dimension-dependent rates. | Smooth low-dimensional data and controlled models; no universal language-corpus exponent. | `[T2]` |
| Scaling laws | Superposition scaling ([Liu et al., 2025](https://openreview.net/forum?id=knPz7gtjPW)) | Strong superposition yields inverse-width loss across varied feature frequencies. | Toy feature model; weak-superposition scaling still depends on feature frequencies. | `[T2]` |
| Scaling laws | Synthetic-data scaling (Dohmatob et al., 2024) | Synthetic-data feedback can change scaling exponents or introduce loss floors. | Controlled sampling and generation workflows; outcomes depend on real-data retention. | `[T2]` |
| Compression and the origin of intelligence | Prediction and coding (Shannon, 1948; [Delétang et al., 2023](https://arxiv.org/abs/2309.10668)) | Entropy lower-bounds expected codelength; prediction probabilities determine coding costs. | Uniquely decodable coding; finite-length and model-storage overheads remain. | `[T1]` |
| Compression and the origin of intelligence | Compression–capability association ([Huang et al., 2024](https://arxiv.org/abs/2404.09937)) | Compression efficiency correlates approximately linearly with average benchmark scores. | Tested model families and corpora; association does not establish causation or general intelligence. | `[T3]` |

---

## Table 6: Training Stage — Model Tuning

| Topic Group | Representative Result | Main Finding | Scope or Limit | Tier |
| :--- | :--- | :--- | :--- | :---: |
| PEFT capacity and optimization guarantees | Context-based tuning ([Petrov et al., 2024](https://openreview.net/forum?id=JewzobRhay)) | Context tuning cannot change relative attention among content tokens within a frozen attention layer. | Layer-level restriction; not an impossibility theorem for every PEFT method. | `[T2]` |
| PEFT capacity and optimization guarantees | LoRA expressivity ([Zeng & Lee, 2024](https://openreview.net/forum?id=likXVjmh3E)) | Sufficient adapter ranks permit exact representation of target networks. | Separate network-class constructions; existence does not guarantee successful optimization. | `[T1]` |
| PEFT capacity and optimization guarantees | NTK LoRA landscape (Jang et al., 2024) | Sufficient adapter rank removes spurious local minima in the analyzed objective. | NTK regime; rank, regularization and generic-perturbation conditions. | `[T2]` |
| PEFT capacity and optimization guarantees | Beyond-NTK landscape ([Kim et al., 2025](https://proceedings.mlr.press/v267/kim25n.html)) | Second-order stationary points are global optima or high-rank spurious solutions. | Low-rank optimum plus restricted strong convexity and smoothness. | `[T1]` |
| PEFT capacity and optimization guarantees | LoRA-One ([Zhang et al., 2025](https://proceedings.mlr.press/v267/zhang25ax.html)) | Spectral initialization with the specified gradient updates gives linear convergence. | Linear/ReLU teacher models; data, rank, balance and small-shift conditions. | `[T2]` |
| Initialization comparisons | LoRA initialization (Hayou et al., 2024; [Li et al., 2025](https://proceedings.mlr.press/v267/li25bm.html)) | Preferred initializations depend on the comparison set and learning-rate criterion. | Large-width analyses compare zero-factor reversal and zero versus nonzero products. | `[T2]` |
| Understanding the tuning process | LoRA learning dynamics ([Xu et al., 2025](https://proceedings.mlr.press/v258/xu25h.html)) | Smaller initialization improves singular-space alignment and reduces final error. | Matrix factorization under gradient flow; not arbitrary LLM training. | `[T2]` |
| Understanding the tuning process | Prompt-attention mechanism (Oymak et al., 2023) | Analyzed gradient updates learn prompts that attend to sparse, context-relevant tokens. | One-layer attention and contextual mixture data; specified training regime. | `[T2]` |
| Understanding the tuning process | Adaptation location ([He et al., 2025](https://openreview.net/forum?id=GbgCRJedQ7)) | Selecting sparse weight blocks gives competitive adaptation in the reported experiments. | Tested LLaMA-family models and tasks; no universal ranking of attention versus MLPs. | `[T3]` |

---

## Table 7: Alignment Stage

| Topic Group | Representative Result | Main Finding | Scope or Limit | Tier |
| :--- | :--- | :--- | :--- | :---: |
| Foundations for AI alignment | BEB robustness bound (Wolf et al., 2024) | Adversarial prompts can expose a negatively behaving mixture component | Negative distinguishability; existence does not ensure a feasible attack | `[T1]` |
| Foundations for AI alignment | Alignment persistence (Ji et al., 2025; [Qi et al., 2025](https://openreview.net/forum?id=6Mxhg9PtDE)) | Further fine-tuning can undo alignment; safety changes may concentrate near initial generated tokens | Tested checkpoints and interventions; neither universal nor spontaneous reversion | `[T3]` |
| Foundations for AI alignment | Weak-to-strong projection (Mulgund & Pabbaraju, 2025) | Reverse-KL projection improves target loss by at least its misfit residual | Convex realizable class; exact population minimizer and finite divergences (Eq. (7)) | `[T2]` |
| The role of reinforcement learning | RLVR capability debate ([Yue et al., 2025](https://arxiv.org/abs/2504.13837); [Liu et al., 2025](https://openreview.net/forum?id=YPsJha5HXQ)) | Reported RLVR gains depend on sampling budget and training regime | Finite pass@$k$ does not establish expansion of mathematical support | `[T3]` |
| Comparison of RL paradigms | RLHF–DPO objectives (Azar et al., 2024) | RLHF and DPO share an ideal population optimizer under Bradley–Terry preferences | Matched reference and regularization; no guarantee for approximate PPO | `[T1]` |
| Comparison of RL paradigms | Online preference learning (Xiong et al., 2024) | Online exploration admits conditional sample-complexity guarantees for preference learning | Bradley–Terry preferences; realizable linear rewards; specified exploration | `[T2]` |
| Comparison of RL paradigms | Token-wise reward access ([Zhong et al., 2025](https://proceedings.mlr.press/v267/zhong25b.html)) | Token-level reward access admits a sample-complexity advantage in the constructed comparison | Special reward-access model; offline guarantee separately assumes linear rewards and coverage | `[T2]` |
| Comparison of RL paradigms | GRPO ([Shao et al., 2024](https://arxiv.org/abs/2402.03300)) | Group-relative advantages support tested reasoning gains without a learned value network | DeepSeekMath experiments; no general convergence or dominance guarantee | `[T3]` |
| Limits of reinforcement learning | Reward overoptimization (Gao et al., 2023) | Optimizing a proxy beyond a point can lower a separate gold reward | Synthetic reward-model setup; effects depend on model, optimizer and budget | `[T3]` |

---

## Table 8: Inference Stage

| Topic Group | Representative Result | Main Finding | Scope or Limit | Tier |
| :--- | :--- | :--- | :--- | :---: |
| Prompt engineering | Prompt calibration (Zhao et al., 2021) | Contextual calibration reduces prompt-induced accuracy variation in the tested few-shot tasks | GPT-2/GPT-3; measured tasks and templates | `[T3]` |
| Prompt engineering | Prompt-tuning capacity ([Hu et al., 2024](https://arxiv.org/abs/2411.16525)) | Soft prompts approximate Lipschitz sequence maps in a constructed Transformer | Bounded domain; one attention layer; growing FFNs; no optimization guarantee | `[T2]` |
| Prompt engineering | Circuit diagnostics (Conmy et al., 2023) | Activation patching recovers parts of known task circuits automatically | Chosen prompts, corruption distribution, graph granularity and metric | `[T3]` |
| Prompt engineering | Instruction reliability ([Wallace et al., 2024](https://arxiv.org/abs/2404.13208)) | Hierarchy training improves resistance to conflicting lower-priority instructions in evaluated attacks | Fine-tuned GPT-3.5; no certificate against arbitrary prompt injections | `[T3]` |
| In-context learning | Algorithmic account ([Dai et al., 2022](https://arxiv.org/abs/2212.10559)) | Linear attention can match a gradient step with appropriately defined error signals | Linear map and attention; not arbitrary learned softmax layers (Eq. (9)) | `[T2]` |
| In-context learning | Latent-concept account ([Xie et al., 2021](https://arxiv.org/abs/2111.02080)) | Latent-concept inference yields asymptotically optimal classification under distinguishability | Realizable HMM mixture; regularity and distribution-mismatch conditions (Eq. (10)) | `[T2]` |
| In-context learning | ICL label interventions ([Wei et al., 2023](https://arxiv.org/abs/2303.03846)) | Larger tested models can follow demonstration labels that conflict with semantic priors | Classification tasks; sensitivity depends on model, scale and label scheme | `[T3]` |
| Inference-time scaling | CoT expressivity ([Li et al., 2024](https://arxiv.org/abs/2402.12875)) | Polynomially many intermediate steps can express $P/\mathrm{poly}$ in the specified computational model | Non-uniform families; constant depth/precision; existence, not learnability (Eq. (11)) | `[T1]` |
| Inference-time scaling | CoT circuits ([Dutta et al., 2024](https://openreview.net/forum?id=uHLDkQVtyC)) | Interventions identify distinct attention-head roles in multi-step CoT generation | Llama-2 7B on fictional ontologies; not a universal circuit | `[T3]` |
| Inference-time scaling | Search and reliability ([Gan et al., 2025](https://proceedings.mlr.press/v267/gan25a.html)) | A trajectory-error model bounds reasoning success under search and imperfect selection | Assumed step-error decay and selector accuracy; not a general performance guarantee | `[T2]` |
| Inference-time scaling | Step diagnostics ([Ton et al., 2025](https://proceedings.mlr.press/v267/ton25a.html)) | Supervisor-based log-score changes help diagnose intermediate reasoning in tested tasks | Correct final answers required; representation and supervisor affect estimates (Eq. (13)) | `[T3]` |

---

## Table 9: Evaluation Stage

| Topic Group | Representative Result | Main Finding | Scope or Limit | Tier |
| :--- | :--- | :--- | :--- | :---: |
| Benchmark validity and LLM-as-a-judge | IRT diagnostics ([Zhou et al., 2025](https://arxiv.org/abs/2505.15055)) | Fitted item characteristics expose saturation and limited separability among evaluated models. | Depends on the response model, fitted population and empirical model fit. | `[T3]` |
| Benchmark validity and LLM-as-a-judge | Ranking aggregation (Zhang & Hardt, 2024) | Ordinal benchmarks cannot jointly satisfy the four stated Arrow-type conditions. | Unrestricted rankings; not an impossibility result for every restricted benchmark. | `[T1]` |
| Benchmark validity and LLM-as-a-judge | Judge sample efficiency ([Dorner et al., 2025](https://openreview.net/forum?id=NO6Tv6QcDs)) | Label savings are at most twofold when $0.5≤\mathrm{AG}≤\theta$. | Specified non-adaptive, unbiased estimators of binary scores from i.i.d. samples. | `[T1]` |
| Benchmark validity and LLM-as-a-judge | Judge reliability ([Schroeder & Wood-Doughty, 2024](https://arxiv.org/abs/2412.12509); [Feuer et al., 2025](https://arxiv.org/abs/2509.20293)) | Repeated evaluations reveal internal-consistency and scoring-structure problems. | Tested judges and protocols; fixed randomness gives reproducibility, not validity. | `[T3]` |
| Transparency: global, local and mechanistic interpretation | Structural probes (Hewitt & Manning, 2019) | Learned linear probes recover dependency-tree geometry from contextual representations. | ELMo/BERT experiments; recoverable syntax does not establish causal use. | `[T3]` |
| Transparency: global, local and mechanistic interpretation | Integrated Gradients (Sundararajan et al., 2017) | The attribution satisfies sensitivity and implementation invariance. | Differentiable model and chosen baseline; axioms do not establish an internal causal mechanism. | `[T1]` |
| Transparency: global, local and mechanistic interpretation | Transformer circuits (Elhage et al., 2021) | Attention-head composition explains induction mechanisms in analyzed small models. | One- and two-layer attention-only Transformers; general LLM coverage remains open. | `[T2]` |
| Hallucination | Computability limit ([Xu et al., 2024](https://arxiv.org/abs/2401.11817)) | Every total-computable learner has a target defeating all its training states. | Learner-dependent target; no error-rate claim for a fixed natural-language task. | `[T1]` |
| Hallucination | Arbitrary-fact bound ([Kalai et al., 2025](https://arxiv.org/abs/2509.04664)) | Singleton rate lower-bounds generation error after calibration and finite-sample corrections. | Independent random facts and shared prompt distribution; the bound can be vacuous. | `[T2]` |
| Robustness, fairness and privacy | Adversarial prompting (Wolf et al., 2024) | Suitable prompts can elicit undesirable behavior under mixture and distinguishability assumptions. | Does not exclude distribution-specific guarantees or certificates on restricted domains. | `[T1]` |
| Robustness, fairness and privacy | Fair risk scores ([Kleinberg et al., 2016](https://arxiv.org/abs/1609.05807)) | Calibration and both class-conditional balance criteria are generally incompatible. | Classical risk scores; exceptions include perfect prediction or equal base rates. | `[T1]` |
| Robustness, fairness and privacy | Privacy composition (Kairouz et al., 2015) | Tight composition bounds characterize cumulative privacy loss across private mechanisms. | Classical differential privacy; each mechanism needs its own guarantee and adjacency definition. | `[T1]` |
| Resistance to misuse: text provenance | Watermark detection ([He et al., 2024](https://arxiv.org/abs/2410.02890); Li et al., 2025) | Hypothesis-testing formulations characterize optimal detection and error–distortion trade-offs. | Specified generator, detector and null distribution; attack assumptions matter. | `[T1]` |
| Resistance to misuse: text provenance | Distribution preservation ([Hu et al., 2023](https://arxiv.org/abs/2310.10669)) | Key-averaged generation matches the original distribution while keyed detection remains possible. | Multi-query undetectability requires the stated key and context-history protocol. | `[T1]` |

---

## Table 10: Cross-Stage Synthesis (Information-Flow View)

| Perspective | Connected Stages | Core Relationship |
| :--- | :--- | :--- |
| **Evidence** | Data; Training | Data selection and retention shape the evidence available for learning ([He et al., 2024](https://aclanthology.org/2024.acl-long.220/); [Kazdan et al., 2024](https://arxiv.org/abs/2410.16713)). |
| **Representation** | Model; Inference | Memory constraints limit the context available for retrieval ([Jelassi et al., 2024](https://arxiv.org/abs/2402.01032); [Wen et al., 2024](https://arxiv.org/abs/2402.18510)). |
| **Representation** | Training; Alignment | Adaptation must be assessed alongside retention of pre-trained behavior (Ji et al., 2025; [Qi et al., 2025](https://openreview.net/forum?id=6Mxhg9PtDE)). |
| **Computation** | Model; Inference | Under stated resource assumptions, serial steps can extend realizable computation (Feng et al., 2023; [Li et al., 2024](https://arxiv.org/abs/2402.12875)). |
| **Measurement** | Data; Evaluation | Training exposure changes what benchmark scores can establish ([Kocyigit et al., 2025](https://proceedings.mlr.press/v267/kocyigit25a.html)). |
| **Measurement** | Alignment; Evaluation | Optimized scores must be checked against the intended evaluation target (Gao et al., 2023; [Kalai et al., 2025](https://arxiv.org/abs/2509.04664)). |
