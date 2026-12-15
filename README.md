# PRE-ACT+: Anticipating Accidents with Continuous Risk Supervision

<p align="center">
  <a href="https://arxiv.org/abs/2612.22654"><img src="https://img.shields.io/badge/arXiv-Paper-b31b1b.svg" alt="Paper"></a>
  <a href="https://huggingface.co/samethi/PRE-ACT-plus"><img src="https://img.shields.io/badge/🤗%20Hugging%20Face-Models-yellow" alt="Hugging Face Models"></a>
  <a href="https://huggingface.co/spaces/samethi/PRE-ACT-plus">
  <img src="https://img.shields.io/badge/🤗%20Hugging%20Face-Space-yellow" alt="Hugging Face Space"></a>
  <a href="#citation"><img src="https://img.shields.io/badge/Citation-BibTeX-blue" alt="Citation"></a>
</p>

<p align="center">
  <b>Official implementation of PRE-ACT+ for video-based accident anticipation.</b>
</p>

<!-- Optional teaser / method figure -->
<p align="center">
  <img src="docs/teaser.png" width="95%" alt="PRE-ACT overview">
</p>

## Abstract

Accident anticipation aims to recognize early signs of an impending crash while avoiding false alarms during normal driving. Most existing approaches use binary supervision, which does not explicitly capture how risk evolves as an accident approaches. Building on our prior model PRE-ACT, we propose \ours, which directly predicts continuous accident risk without auxiliary classification or preference-ranking objectives. We supervise the model with a continuous target that increases with temporal proximity to the collision. Experiments on the CAP and DADA subsets of MM-AU, Nexar, and DAD demonstrate improved anticipation performance over PRE-ACT and other baselines. We further show that pretraining on the large-scale CAP dataset improves downstream performance after fine-tuning on target datasets. To assess behavior throughout each sequence, we complement our previously introduced Separation Score with measures of pre-anomaly score variability and Temporal Ordering Accuracy (TOA), which quantifies how consistently predictions remain non-decreasing after anomaly onset. Together, these measures assess premature risk activation, score variability, and temporal ordering beyond conventional anticipation metrics. 


## Results


### CAP

**Results on the CAP split of MM-AU.** 

| Method   | AUC<sub>0.0s</sub><sup>0.1</sup> | AUC<sub>0.5s</sub><sup>0.1</sup> | AUC<sub>1.0s</sub><sup>0.1</sup> | AUC<sub>1.5s</sub><sup>0.1</sup> | mAUC<sup>0.1</sup> | mTTA<sup>0.1</sup> |
| :------- | -------------------------------: | -------------------------------: | -------------------------------: | -------------------------------: | -----------------: | -----------------: |
| CAP      |                            0.042 |                            0.040 |                            0.030 |                            0.037 |              0.036 |              0.637 |
| DRIVE    |                            0.129 |                            0.117 |                            0.108 |                            0.123 |              0.116 |              0.395 |
| DSTA     |                            0.559 |                            0.386 |                            0.282 |                            0.191 |              0.286 |              0.804 |
| GSC      |                            0.609 |                            0.418 |                            0.297 |                            0.199 |              0.305 |              0.817 |
| TOP      |                            0.838 |                            0.675 |                            0.398 |                        **0.214** |              0.429 |              0.864 |
| RiskProp |                                – |                                – |                                – |                                – |              0.483 |          **1.207** |
| **Ours** |                        **0.899** |                        **0.803** |                        **0.500** |                            0.198 |          **0.501** |              1.164 |

---

### DADA

**Results on the DADA split of MM-AU.** † denotes results computed by us using the official code.

| Method     | AUC<sub>0.0s</sub><sup>0.1</sup> | AUC<sub>0.5s</sub><sup>0.1</sup> | AUC<sub>1.0s</sub><sup>0.1</sup> | AUC<sub>1.5s</sub><sup>0.1</sup> | mAUC<sup>0.1</sup> | mTTA<sup>0.1</sup> |
| :--------- | -------------------------------: | -------------------------------: | -------------------------------: | -------------------------------: | -----------------: | -----------------: |
| CAP        |                            0.032 |                            0.037 |                            0.067 |                            0.064 |              0.056 |              0.496 |
| DRIVE      |                            0.101 |                            0.063 |                            0.077 |                            0.088 |              0.076 |              0.226 |
| DSTA       |                            0.473 |                            0.328 |                            0.221 |                            0.135 |              0.228 |              0.695 |
| GSC        |                            0.514 |                            0.350 |                            0.238 |                            0.139 |              0.242 |              0.703 |
| TOP        |                            0.790 |                            0.567 |                            0.288 |                            0.140 |              0.332 |              0.885 |
| RiskProp † |                            0.779 |                            0.551 |                            0.293 |                        0.163 |              0.336 |              0.712 |
| **Ours**   |                        **0.902** |                        **0.786** |                        **0.444** |                            **0.224** |          **0.485** |          **1.125** |

---

### Nexar

**Results on the Nexar dataset.** Baseline numbers are directly taken from RiskProp.

| Method   | AP<sub>0.5s</sub> | AP<sub>1.0s</sub> | AP<sub>1.5s</sub> |       mAP |      mAUC | mAUC<sup>0.1</sup> | mTTA<sup>0.1</sup> |         s |
| :------- | ----------------: | ----------------: | ----------------: | --------: | --------: | -----------------: | -----------------: | --------: |
| AdaLEA   |                 – |                 – |                 – |     0.832 |     0.828 |              0.378 |              0.858 |         – |
| GSC      |                 – |                 – |                 – |     0.811 |     0.802 |              0.322 |              0.839 |         – |
| CAP      |                 – |                 – |                 – |     0.793 |     0.817 |              0.315 |              0.801 |         – |
| CRASH    |                 – |                 – |                 – |     0.846 |     0.832 |              0.393 |              0.857 |         – |
| RiskProp |                 – |                 – |                 – |     0.870 |     0.869 |              0.472 |              0.958 |         – |
| PRE-ACT |              0.919 |             0.911 |             0.854 |     0.895 |     0.895 |              0.510 |              1.285 |       **0.665** |
| **Ours** |         **0.948** |         **0.932** |         **0.874** | **0.918** | **0.908** |          **0.620** |          **1.325** | 0.656 |

---

### DAD

**Results on the DAD dataset.** Baseline results are taken from the corresponding published papers.

| Method   |       mAP |  mTTA |      mAUC | mAUC<sup>0.1</sup> | mTTA<sup>0.1</sup> |
| :------- | --------: | ----: | --------: | -----------------: | -----------------: |
| AdaLEA   |     0.532 | 3.430 |         – |                  – |                  – |
| CCAF-Net |     0.718 | **4.150** |     – |                  – |                  – |
| MASTTA   |     0.702 | 3.960 |         – |                  – |                  – |
| TAP      |     0.727 | 3.980 |         – |                  – |                  – |
| PRE-ACT  |     0.741 | 4.120 |     0.812 |              0.423 |               -    |
| **Ours** | **0.773** | 4.100 | **0.819** |          **0.481** |          **1.809** |



## Ablations


### CAP Pretraining



**Table: Effect of CAP pretraining.** We compare initialization of the model weights using VideoMAE (❌) and CAP pretrained (✅) before training the model on each target dataset. CAP pretraining significantly boosts the performance on every dataset.

| Dataset | Pre. |  AUC<sub>0.0s</sub><sup>0.1</sup> | AUC<sub>0.5s</sub><sup>0.1</sup> | AUC<sub>1.0s</sub><sup>0.1</sup> | AUC<sub>1.5s</sub><sup>0.1</sup> | mAUC<sup>0.1</sup> | mTTA<sup>0.1</sup> |         s |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| DADA  | ❌ | 0.902 | 0.786 | 0.444 | **0.224** | 0.485 | 1.125 | 0.763 |
| DADA  | ✅ | **0.912** | **0.819** | **0.505** | 0.206 | **0.510** | **1.162** | **0.823** |
| Nexar | ❌ | N/A | 0.711 | 0.551 | 0.438 | 0.567 | 1.247 | 0.631 |
| Nexar | ✅ | N/A | **0.727** | **0.650** | **0.484** | **0.620** | **1.325** | **0.656** |
| DAD   | ❌ | 0.705 | 0.697 | 0.444 | **0.302** | 0.481 | 1.809 | N/A |
| DAD   | ✅ | **0.740** | **0.724** | **0.522** | 0.301 | **0.516** | **1.818** | N/A |



### Continuous Risk Supervision vs. Binary Targets



**Table: Comparison of continuous risk supervision and binary targets.** Continuous risk supervision consistently outperforms binary supervision across all four datasets

| Dataset | Prog. | BCE | AUC<sub>0.0s</sub><sup>0.1</sup> | AUC<sub>0.5s</sub><sup>0.1</sup> | AUC<sub>1.0s</sub><sup>0.1</sup> | AUC<sub>1.5s</sub><sup>0.1</sup> | mAUC<sup>0.1</sup> | mTTA<sup>0.1</sup> |         s |
| :------ | :---: | :-: | -------------------------------: | -------------------------------: | -------------------------------: | -------------------------------: | -----------------: | -----------------: | --------: |
| CAP     |   ✓   |  ✗  |                        **0.899** |                        **0.803** |                        **0.500** |                        **0.198** |          **0.501** |          **1.164** | **0.733** |
| CAP     |   ✗   |  ✓  |                            0.848 |                            0.737 |                            0.439 |                            0.194 |              0.456 |              1.115 |     0.709 |
| DADA    |   ✓   |  ✗  |                        **0.902** |                        **0.786** |                        **0.444** |                            **0.224** |          **0.485** |          **1.125** |    **0.763** |
| DADA    |   ✗   |  ✓  |                            0.850 |                            0.720 |                            0.369 |                        0.176 |              0.417 |              0.945 | **0.717** |
| Nexar   |   ✓   |  ✗  |                              N/A |                        **0.711** |                            0.551 |                        **0.438** |          **0.567** |          **1.247** | **0.631** |
| Nexar   |   ✗   |  ✓  |                              N/A |                            0.683 |                        **0.576** |                            0.399 |              0.553 |              1.234 |     0.621 |
| DAD     |   ✓   |  ✗  |                        **0.705** |                        **0.697** |                        **0.444** |                        **0.302** |          **0.481** |              1.809 |       N/A |
| DAD     |   ✗   |  ✓  |                            0.667 |                            0.629 |                            0.405 |                            0.275 |              0.436 |          **1.832** |       N/A |




## Pretrained Models

Pretrained checkpoints are available on [Hugging Face](https://huggingface.co/samethi/PRE-ACT-plus).

| Training dataset | Backbone | Checkpoint |
|:--|:--|:--|
| CAP | VideoMAE-L | [Download](https://huggingface.co/samethi/PRE-ACT-plus/resolve/main/CAP/model.pt?download=true) |
| DADA-2000 | VideoMAE-L | [Download](https://huggingface.co/samethi/PRE-ACT-plus/resolve/main/DADA/model.pt?download=true) |
| Nexar | VideoMAE-L | [Download](https://huggingface.co/samethi/PRE-ACT-plus/resolve/main/Nexar/model.pt?download=true) |
| DAD | VideoMAE-L | [Download](https://huggingface.co/samethi/PRE-ACT-plus/resolve/main/DAD/model.pt?download=true) |


## Installation

```bash
git clone https://github.com/giddyyupp/PRE-ACT-plus
cd pre_act

conda create -n preact python=3.11
conda activate preact

conda install pytorch==2.9.1 torchvision==0.24.1 pytorch-cuda=12.8 -c pytorch -c nvidia
pip install -r requirements.txt
```

## Datasets

All datasets used in the paper are publicly available.

### MM-AU / CAP / DADA-2000

Download MM-AU from Hugging Face:

https://huggingface.co/datasets/JeffreyChou/MM-AU

Expected structure:

```text
MM_AU/
├── CAP-DATA_chunks/
│   ├── 1-10/
│   │   └── CAP-DATA/
│   │       └── 1-10/
│   │           ├── 1/
│   │           │   ├── 001537/
│   │           │   │   └── images/
│   │           │   │       ├── 000001.jpg
│   │           │   │       ├── 000002.jpg
│   │           │   │       └── ...
│   │           │   ├── 002004/
│   │           │   │   └── images/
│   │           │   ├── 002469/
│   │           │   │   └── images/
│   │           │   └── ...
│   │           ├── 2/
│   │           ├── 3/
│   │           ├── 4/
│   │           ├── 5/
│   │           ├── 6/
│   │           ├── 7/
│   │           ├── 8/
│   │           ├── 9/
│   │           └── 10/
│   ├── 11/
│   ├── 12-42/
│   ├── 43/
│   └── 44-62/
│
├── DADA-2000_chunks/
│   └── Origin/
│       └── DADA2000/
│           └── DADA2000/
│               ├── 1/
│               ├── 2/
│               ├── ...
│               └── 61/
│
├── cap_text_annotations.xls
├── dada_text_annotations.xlsx
├── video_metadata.json
│
├── MMAU/
├── MMAU_Detv1/
├── MMAU_Det_paper/
├── LOTVS-CAP_checkpoints/
├── README.md
└── .gitattributes
```

### Nexar

Download Nexar Collision Prediction from:

https://huggingface.co/datasets/nexar-ai/nexar_collision_prediction

An example frame-extraction utility is provided in `prepare_data.py`:

```python
extract_nexar_frames(...)
```

### DAD

Download the DAD dataset using following link:

https://aliensunmin.github.io/project/dashcam/

## Training

The repository contains scripts for training PRE-ACT as well as other backbones.

Example: training PRE-ACT on CAP with VideoMAE-L using 4 GPUs in a Slurm environment:

```bash
export PYTHONPATH="$(pwd):${PYTHONPATH:-}"

set -x

srun torchrun \
    --standalone \
    --nproc_per_node=4 \
    train_autoencoder_anticipation_ddp.py \
    --num-workers 8 \
        --batch-size 32 \
        --root ../../data/MM_AU \
        --subset CAP \
        --backbone-type videomae \
        --backbone-name MCG-NJU/videomae-large \
        --freeze-backbone \
        --unfreeze-last-n-blocks 4 \
        --backbone-lr 2e-5 \
        --head-lr 2e-4 \
        --lambda-bce 0.0 \
        --lambda-prog 10.0 \
        --lambda-pref 0.0 \
        --custom_risk_mode "exp_above" \
        --progress-alpha 5.0 \
        --anticipation-horizon-sec 2.0 \
        --snippet-len 5 \
        --train-stride 5 \
        --image-size 224 \
        --epochs 30 \
        --eval-every-n-epochs 1 \
        --eval-mode sliding_window \
        --eval-score-key risk_score \
        --eval-anno-json ./annotations/mm_au_cap_anno.json \
        --eval-batch-size 128 \
        --save-eval-predictions \
        --pref-loss-type "margin_ranking" \
        --seed 42 \
        --use_augmentations \
        --output-dir ./outputs_CAP/videomae_large_unfreeze_4blocks_bce0_prog10_pref0_risk_exp_above5_head_v4_margin_ranking_use_augs_seed42
```


## Inference

Run sliding-window inference with a trained checkpoint, for instance above model:

```bash

model_id="videomae_large_unfreeze_4blocks_bce0_prog10_pref0_risk_exp_above5_head_v4_margin_ranking_use_augs_seed42"

srun torchrun \
  --standalone \
  --nproc_per_node=4 \
  test_encoder_anticipation_ddp.py \
  --batch-size 200 \
  --num-workers 1 \
  --checkpoint ./outputs_CAP/$model_id/best_mauc_0_1.pt \
  --root /path/to/data/MM_AU \
  --metadata-json /path/to/data/MM_AU/video_metadata.json \
  --subset CAP \
  --split-name test \
  --run-sliding-window \
  --eval-score-key risk_score \
  --eval-anno-json ./annotations/mm_au_cap_anno.json \
  --save-dir ./results_CAP/${model_id}

```

Inference automatically prints all the metrics reported in the paper.


## Supported Backbones

The codebase includes support for several visual/video encoders:

| Backbone | Type |
|:--|:--|
| VideoMAE | Video Transformer |
| X3D | Efficient 3D CNN |

## Repository Structure

```text
accident_anticipation/
├── annotations/          # Dataset annotations
├── dataloaders/          # Dataloaders
├── engine/               # Optimizer
├── evaluation/           # Evaluation scripts
├── losses/               # Loss functions
├── models/               # PRE-ACT and backbone definitions
├── slurm_scripts/        # Optional training / inference scripts
├── visualization/        # Some vis helpers
├── test_autoencoder_anticipation_ddp.py
├── train_autoencoder_anticipation_ddp.py
├── prepare_data.py
├── requirements.txt
└── README.md
```


## Reproducing the Results

For exact reproduction, we recommend using the hyperparameters reported in the paper and the released configuration / training scripts. 

Pretrained checkpoints are provided to make evaluation possible without retraining the models from scratch.

## Citation

If you find this work useful, please cite:

```bibtex
@article{preactplus2026hicsonmez,
  title   = {PRE-ACT+: Anticipating Accidents with Continuous Risk Supervision},
  author  = {Samet Hicsonmez, Eray Çakar, Nermin Samet, Fatma Güney},
  journal = {arXiv preprint arXiv:2612.22654},
  year    = {2026}
}
```

## Acknowledgements

This repository builds on publicly available models and datasets. Please also cite the corresponding dataset and backbone papers when using them.

