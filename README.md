# Awesome Data Selection for LLM Finetuning [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated paper list on **data selection for large language model (LLM) finetuning**

Choosing the most valuable subset from a large, noisy, quality-heterogeneous candidate pool often improves downstream performance **more than simply scaling up data**, while substantially reducing compute cost. But existing methods differ widely in *what* they score, *against what*, *with which model*, *how* they select, and *when*. This list organizes representative works along a **five-dimensional taxonomy** so they can be compared on a common footing.


## Contents

- [Classification Principle: A Five-Dimensional Taxonomy](#classification-principle-a-five-dimensional-taxonomy)
  - [① Scoring Metric](#-scoring-metric)
  - [② Comparison Target](#-comparison-target)
  - [③ Scoring Model](#-scoring-model)
  - [④ Selection Policy](#-selection-policy)
  - [⑤ Selection Timing](#-selection-timing)
- [Table 1: The Surveyed Methods](#table-1-the-surveyed-methods)

---

## Classification Principle: A Five-Dimensional Taxonomy

We decompose every data selection method into five orthogonal design choices. Together they answer: *what signal defines good data, what it is measured against, which model produces the signal, how the signal becomes a subset, and when this all happens.*

### ① Scoring Metric

*What signal defines data value?* The metric instantiates a scoring function that maps each candidate to a scalar.

| School | A sample is valuable when… |
| --- | --- |
| **Loss-Based** | the model can *currently* learn from it — read as a conditional loss, a loss *gap*, or an uncertainty estimate. |
| **Gradient-Based** | its *marginal contribution* to target/validation performance is high — via gradient inner products, influence functions, optimal transport, or Shapley values. The most theoretically grounded, but the most expensive. |
| **Representation-Based** | it *fits* the model's distribution, is *similar* to a target representation, or adds *coverage* to the selected set. |
| **Judge-Based** | a strong *external* judge (LLM-as-judge or purpose-trained scorer) rates it highly — quality that is hard to express as a loss or gradient. |
| **Preference Margin** | *(alignment-specific)* a preference pair has a large reward / DPO *margin* — confidently ordered pairs are the most informative and least noisy. |

### ② Comparison Target

*Against what baseline is the score computed?* This decides whether extra reference data is needed, whether selection can be steered to a task, and whether diversity is expressible at all.

| Target | Reference is… | Selection style |
| --- | --- | --- |
| **Self-Comparison** | constructed *within* the sample/model (e.g., loss w/ vs. w/o instruction) | Generic, no external data, broadly applicable |
| **Anchor Comparison** | an *external task anchor* (validation set, high-quality seed, target distribution) | Targeted, task-specialized — but needs annotated reference data |
| **Absolute Standard** | a *fixed quality scale* (LLM judge or human standard) | Generic, human-aligned quality; task-agnostic |
| **Subset-Relative** | the *already-selected subset* | Marginal value / anti-redundancy — makes diversity a first-class criterion |

### ③ Scoring Model

*Which model produces the score?* Governs consistency with the training objective, cost, reusability, and inherited bias.

| Regime | Property |
| --- | --- |
| **Proxy Model** | A separate, often smaller and sometimes deliberately *weak* model. Offline & reusable, but exposed to a **proxy–target gap**. |
| **Self Model** | The model being trained. Perfectly aligned with the objective and naturally online, at a per-step compute cost. |
| **Judge Model** | A strong external model or purpose-trained scorer. Human-aligned & reusable, but API-dependent and imports the judge's bias. |
| **Human Curation** | No scoring model — experts hand-pick. Highest-fidelity signal, but no scalability. |

### ④ Selection Policy

*How does the score become a subset?* Ordered by increasing ability to capture inter-sample interactions (redundancy, complementarity, coverage).

| Policy | Mechanism | Captures interactions? |
| --- | --- | --- |
| **Hard Filtering** | Sort by score, take top-*k* or threshold | No (per-sample, diversity-blind) |
| **Soft Reweighting** | Continuous per-sample weight / learning rate; discard nothing | Partially (via gradients) |
| **Optimization** | Sequential or combinatorial optimization over batch/budget | Yes (within batch/round) |
| **Submodular Subset** | Greedily assemble a low-redundancy set (k-center, submodular, info-gain) | Yes (subset-relative) — diversity is the explicit goal |

### ⑤ Selection Timing

*When does selection happen?* The primary offline/online split (rightmost column of Table 1).

| Regime | Property |
| --- | --- |
| **Offline** | Completes *once*, before training. Simple, reusable, decoupled — but fixed against a single model snapshot. |
| **Online** | Embedded *in* the training loop (incl. iterative self-evolution). Adapts to the model state $\theta_t$, at the cost of per-step scoring overhead. |

---

## Table 1: The Surveyed Methods

A five-dimensional characterization of representative data selection methods. Each cell leads with the subcategory; parentheses give the method-specific detail.

| Method | ① Metric | ② Comparison | ③ Model | ④ Policy | ⑤ Timing |
| --- | --- | --- | --- | --- | --- |
| [IFD / Cherry-LLM](https://arxiv.org/abs/2308.12032) <sub>NAACL'24</sub> | Loss-Based (instruction-following difficulty; loss ratio w/ vs. w/o instruction) | Self-Comparison (w/ vs. w/o instruction) | Self Model (warmed-up) | Hard Filtering (mid-IFD samples) | Offline |
| [GRAPE](https://arxiv.org/abs/2502.04194) <sub>2025</sub> | Representation-Based (response likelihood under base model; distribution fit) | Self-Comparison (candidate responses) | Self Model (base model) | Hard Filtering (top-prob. response) | Offline |
| [MIWV](https://arxiv.org/abs/2511.07074) <sub>2025</sub> | Loss-Based (response gap w/ vs. w/o ICL; model "weakness") | Self-Comparison (w/ vs. w/o ICL) | Self Model | Hard Filtering (high-MIWV samples) | Offline |
| [Priority-on-High-Quality](https://aclanthology.org/2025.emnlp-main.1048/) <sub>EMNLP'25</sub> | Representation-Based (noise-injection consistency + diversity) | Self-Comparison (pre-/post-noise) | Self Model | Hard Filtering (high-consistency + diverse) | Offline |
| [Selective DPO](https://arxiv.org/abs/2502.09650) <sub>2025</sub> | Loss-Based (pair difficulty; ref. validation loss) | Anchor Comparison (reference-model capacity threshold) | Self Model (+ reference) | Hard Filtering (drop too-hard pairs) | Offline |
| [Less-is-More](https://arxiv.org/abs/2502.14560) <sub>2025</sub> | Preference Margin (ext. + implicit DPO reward margin) | Anchor Comparison (external reward estimator) | Judge Model (external RM + self) | Hard Filtering (max-margin) | Offline |
| [LESS](https://arxiv.org/abs/2402.04333) <sub>ICML'24</sub> | Gradient-Based (influence; low-rank, Adam-aware grad. sim.) | Anchor Comparison (target val. gradients) | Proxy Model (small LoRA) | Hard Filtering (top-*k* by influence) | Offline |
| [Instruction Mining](https://arxiv.org/abs/2307.06290) <sub>2023</sub> | Loss-Based (predicted loss; linear quality rule) | Anchor Comparison (predicted quality scale) | Proxy Model (+ reward model) | Optimization (BlendSearch) | Offline |
| [GOT-D](https://arxiv.org/abs/2405.02774) <sub>2024</sub> | Gradient-Based (optimal-transport gradient) | Anchor Comparison (target vs. pretrain dist.) | Proxy Model | Hard Filtering (most dist.-shifting) | Offline |
| [CLUES](https://arxiv.org/abs/2507.03004) <sub>NeurIPS'24</sub> | Gradient-Based (grad. inner-product w/ anchor; accumulated) | Anchor Comparison (high-quality anchor) | Proxy Model (federated local models + anchor) | Hard Filtering (match anchor dynamics) | Offline |
| [Compute-Constrained](https://arxiv.org/abs/2410.16208) <sub>2024</sub> | Utility-per-compute (meta-analysis; no single metric) | Utility vs. cost (budget trade-off) | Meta-analysis (no single scoring model) | Optimization (optimal under budget) | Offline |
| [CADS](https://arxiv.org/abs/2510.16806) <sub>NeurIPS'25</sub> | Gradient-Based (importance from within-budget eval) | Anchor Comparison (budget-trained inner-model eval) | Proxy Model (budget inner) | Optimization (bilevel) | Offline |
| [GREATS](https://openreview.net/forum?id=232VcN8tSx) <sub>NeurIPS'24</sub> | Gradient-Based (Taylor-approx. val.-loss drop; ghost dot-product) | Anchor Comparison (held-out val. set) | Self Model | Optimization (greedy batch selection) | **Online** |
| [LEAD](https://arxiv.org/abs/2505.07437) <sub>VLDB'25</sub> | Loss-Based (dynamic uncertainty; loss + grad change + EMA) | Self-Comparison (own loss dynamics) | Self Model (in-loop) | Optimization (bandit cluster + IDU) | **Online** |
| [UDS](https://arxiv.org/abs/2510.16882) <sub>2025</sub> | Representation-Based (logits nuclear norm + embedding diversity) | Subset-Relative (memory buffer) | Self Model | Submodular Subset (utility–diversity batch) | **Online** |
| [ADAPT](https://arxiv.org/abs/2605.05227) <sub>2026</sub> | Representation-Based (similarity-based quality) | Anchor Comparison (quality/anchor similarity) | Proxy Model (online) | Soft Reweighting (adaptive LR) | **Online** |
| [Diversity-as-a-Reward](https://arxiv.org/abs/2502.04380) <sub>2025</sub> | Representation-Based (diversity reward; semantic entropy) | Subset-Relative (selected subset) | Self Model (probe) | Soft Reweighting (RL-like subset reward) | **Online** |
| [AlpaGasus](https://arxiv.org/abs/2307.08701) <sub>ICLR'24</sub> | Judge-Based (ChatGPT quality score) | Absolute Standard (quality threshold) | Judge Model (ChatGPT) | Hard Filtering (threshold filter, 52k→9k) | Offline |
| [DEITA](https://arxiv.org/abs/2312.15685) <sub>ICLR'24</sub> | Judge-Based (Evol Complexity × Evol Quality + diversity) | Absolute Standard + Subset-Relative (abs. quality; dist. to selected) | Judge Model (ChatGPT-distilled scorers) | Submodular Subset (rank + Repr Filter) | Offline |
| [MoDS](https://arxiv.org/abs/2311.15653) <sub>2023</sub> | Judge-Based (quality + coverage + necessity) | Subset-Relative (coverage + necessity) | Judge Model (reward model + SFT model) | Submodular Subset (quality→k-center→necessity) | Offline |
| [CaR](https://arxiv.org/abs/2402.18191) <sub>EMNLP'24</sub> | Judge-Based (expert-aligned quality; 550M scorer) | Absolute Standard (quality + clustering) | Judge Model (550M scorer) | Submodular Subset (top-*n* + per-cluster) | Offline |
| [SCAR](https://arxiv.org/abs/2406.10882) <sub>ACL'25</sub> | Judge-Based (style consistency; form + surprisal) | Absolute Standard (within same-quality data) | Judge Model (style ranker) | Hard Filtering (most style-consistent) | Offline |
| [#InsTag](https://arxiv.org/abs/2308.07074) <sub>ICLR'24</sub> | Judge-Based (tag diversity + complexity; tag count) | Absolute Standard (tag distribution + count) | Judge Model (auto-tagging) | Submodular Subset (complexity-focused sampling) | Offline |
| [Nuggets](https://arxiv.org/abs/2312.10302) <sub>ACL'24</sub> | Loss-Based (golden score; one-shot − zero-shot gain) | Self-Comparison (one- vs. zero-shot) | Self Model (ICL) | Hard Filtering (high golden-score) | Offline |
| [SelectIT](https://arxiv.org/abs/2402.16705) <sub>2024</sub> | Loss-Based (multi-granularity self-uncertainty) | Self-Comparison (self-rated confidence) | Self Model (multi-LLM) | Hard Filtering (low-uncertainty) | Offline |
| [Superfiltering](https://arxiv.org/abs/2402.00530) <sub>ACL'24</sub> | Loss-Based (IFD on a weak model) | Self-Comparison (w/ vs. w/o instruction, weak) | Proxy Model (weak, GPT-2) | Hard Filtering (top-*k* IFD) | Offline |
| [S2L (SmallToLarge)](https://arxiv.org/abs/2403.07384) <sub>NeurIPS'24</sub> | Loss-Based (loss trajectory on a small model) | Subset-Relative (trajectory-similarity clusters) | Proxy Model (small) | Submodular Subset (cluster + even sampling) | Offline |
| [LIMA](https://arxiv.org/abs/2305.11206) <sub>NeurIPS'23</sub> | Human judgment (quality + diversity; no automated metric) | Absolute Standard (human/expert standard) | Human Curation (human experts) | Manual (~1000 hand-picked) | Offline (human) |
| [DiverseEvol](https://arxiv.org/abs/2311.08182) <sub>2023</sub> | Representation-Based (embedding distance to selected; diversity) | Subset-Relative (current subset, k-center) | Self Model (evolving embeddings) | Submodular Subset (k-center-greedy, multi-round) | **Online** |
| [TAGCOS](https://arxiv.org/abs/2407.15235) <sub>2024</sub> | Gradient-Based (per-sample gradients as features) | Subset-Relative (full-set gradient coverage) | Self Model (gradients) | Submodular Subset (cluster + submodular coreset) | Offline |
| [G-DIG](https://arxiv.org/abs/2405.12915) <sub>ACL'24</sub> | Gradient-Based (influence function + gradient diversity) | Anchor Comparison (high-quality seed) | Self Model (gradients + seed) | Submodular Subset (pos.-influence + cluster-resample) | Offline |
| [SHED](https://arxiv.org/abs/2405.00705) <sub>NeurIPS'24</sub> | Gradient-Based (Shapley value; marginal contribution) | Anchor Comparison (eval/task contribution) | Proxy Model (clusters + eval) | Hard Filtering (filter by Shapley) | Offline |
| [DELIFT](https://arxiv.org/abs/2411.04425) <sub>ICLR'25</sub> | Gradient-Based (ICL-inspired pairwise utility) | Subset-Relative (sample-to-sample) | Self Model (no gradient) | Submodular Subset (staged) | Offline |
| [RDS+](https://arxiv.org/abs/2503.01807) <sub>2025</sub> | Representation-Based (repr. similarity; pos.-weighted hidden states) | Anchor Comparison (target/task samples) | Proxy Model (frozen LM hidden states) | Hard Filtering (by repr. sim., scalable) | Offline |
| [MIG](https://arxiv.org/abs/2504.13835) <sub>ACL'25</sub> | Representation-Based (information gain; label-graph space) | Subset-Relative (selected vs. full set) | Judge Model (external tags + embeddings) | Submodular Subset (greedy max info-gain) | Offline |
| [QDIT](https://arxiv.org/abs/2311.14736) <sub>2023</sub> | Representation-Based (quality + facility-location diversity) | Subset-Relative (subset representativeness) | Judge Model (ext. quality + embeddings) | Submodular Subset (greedy quality–diversity) | Offline |
| [ZIP / Entropy Law](https://arxiv.org/abs/2407.06645) <sub>EMNLP'24</sub> | Representation-Based (compression ratio; lower = more diverse) | Subset-Relative (subset redundancy) | Model-agnostic (no scoring model) | Submodular Subset (greedy, lowest compression) | Offline |


---

## Contributing

Contributions are welcome! To add a paper, please include its placement along all five dimensions (Metric / Comparison / Model / Policy / Timing) following the format of the Table.
