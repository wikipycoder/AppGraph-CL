# AppGraph-CL

Code and results for the MS thesis:

**Multi-Layer OSI Feature Fusion with Dual-Attention Graph Neural Networks for Continual Learning in Encrypted Mobile Traffic Classification**

Abdul Waqar, MS Cyber Security, Department of Telecommunication Engineering, Mehran University of Engineering and Technology (MUET), Jamshoro, Pakistan.
Supervisor: Prof. Dr. Ali Asghar Manjotho. Co-supervisor: Dr. Asif Ali Wagan.

## What this repository contains

AppGraph-CL represents each encrypted biflow as a directed graph over its first 32 packets, encodes it with a dual-pathway encoder (GATv2 local attention and global self-attention combined by a learned per-channel gate), fuses flow-level and TLS handshake features at the classification head, and learns new applications class-incrementally with Elastic Weight Consolidation plus a bounded rehearsal buffer.

* `notebooks/` holds every notebook that produced a result reported in the thesis, exported from Kaggle with their outputs. They can be read on GitHub without running anything. Notebooks 26 and 27 are an exception: they were run for a follow-up paper and are not part of the thesis (see below).
* `results/` holds the CSV (and JSON) files written by each notebook, in one folder per notebook.

All experiments were run on Kaggle (NVIDIA T4 x2, PyTorch and PyTorch Geometric). The main MIRAGE-2019 experiments use seeds 42, 43 and 44; the notebooks ending in `seeds-45-46` add two further seeds.

## Notebooks

| Notebook | Purpose | Main thesis output |
|---|---|---|
| `00-profiling` | Class distribution of MIRAGE-2019 | Table 3.2 |
| `02-graph-builder` | Biflow filtering, split and session graph construction | Tables 3.3 and 3.5 |
| `03-baseline` | Flat baselines (LightGBM, MLP) and graph encoder arms A, B and C | Table 4.1 |
| `04-side-features` | Flow-level (24) and Application-layer (48) side features | Tables 3.8 and 3.9 |
| `05-fusion` | Fusion arms F1, F2 and F3 | Section 4.1.3 |
| `06-seeds`, `06-seeds-45-46-*` | Fusion arms over several seeds | Tables 4.2 and 4.3 |
| `21-ab-seeds`, `21-ab-seeds-45-46` | Encoder arms A and B over several seeds | Tables 4.2 and 4.3 |
| `22-ablation-aggregate` | Ablation summary and paired t-tests | Tables 4.2 and 4.3 |
| `07-aggregate` | Per-class F1, confusion structure and gate activations | Tables 4.5 to 4.7 |
| `19-shap` | SHAP attribution by feature group | Table 4.8 |
| `08-continual` | Class-incremental runs: naive, EWC, rehearsal, EWC plus rehearsal | Section 4.5 |
| `16-icarl` | iCaRL baseline | Tables 4.9 and 4.11 |
| `09-cl-aggregate`, `17-cl-aggregate` | Continual learning comparison and class orderings | Tables 4.9 and 4.10 |
| `23-cl-armc` | Arm C under continual learning | Table 4.12 |
| `24-bwt-aggregate` | Backward transfer and task T0 retention | Tables 4.11 and 4.12 |
| `10-iscx`, `11-iscx-bench` | ISCX-VPN2016 (non-VPN) graph cache and benchmark | Table 4.13 |
| `12-appact`, `13-appact-bench`, `14-appact-aggregate` | MIRAGE-AppAct-2024 cache, benchmark and aggregation | Table 4.13, Section 4.8 |
| `15-preddump` | Prediction dump for the error analysis | Section 4.9, Table 4.14 |
| `25-figures` | Figures of Chapters 3 and 4 | Figures |

## Additional notebooks for the follow-up paper

These two notebooks are not part of the thesis. They compare the graph encoder with sequence and flat models under the same data split and evaluation, for a paper in preparation.

| Notebook | Purpose | Results |
|---|---|---|
| `26-sequence-baselines` | 1D-CNN, BiLSTM, Transformer, MLP and LightGBM, with and without the 72 side features | `results/26-sequence-baselines/` |
| `27-sequence-cl` | 1D-CNN under the class-incremental protocol of `08-continual` (EWC plus rehearsal), with and without the side features | `results/27-sequence-cl/` |

In these experiments the 1D-CNN reaches a higher macro-F1 than the graph encoder, both in joint training and in class-incremental learning.

## Data

The raw datasets are not redistributed here. They are available from their owners:

* MIRAGE-2019: Aceto, G. et al. (2019), Traffic Lab, University of Napoli Federico II.
* MIRAGE-AppAct-2024: Traffic Lab, University of Napoli Federico II.
* ISCX-VPN2016: Canadian Institute for Cybersecurity, University of New Brunswick.

To re-run a notebook, attach the dataset on Kaggle and run the notebooks in numerical order; each notebook reads the cache written by the notebook before it.

## Citation

If you use this code, please cite the thesis:

Waqar, A. (2026) *Multi-Layer OSI Feature Fusion with Dual-Attention Graph Neural Networks for Continual Learning in Encrypted Mobile Traffic Classification*. MS Thesis. Mehran University of Engineering and Technology, Jamshoro.

## Licence

MIT. See `LICENSE`.
