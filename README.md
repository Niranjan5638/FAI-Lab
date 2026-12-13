# Reproduction of *Deep Learning for Plant Disease Detection* (Khalid & Karan, 2024)

A faithful reproduction of a published MobileNetV2 plant-disease classifier, a reproducibility audit of
that paper, seven improvement experiments, and an improved implementation that closes most of the gap.

**Student:** Cheruku Niranjan Rao
**Programme:** M.Tech (Artificial Intelligence), Year 1, Semester 1
**Course code:** AI-F-1001
**Course name:** Fundamentals of Artificial Intelligence Lab
**Faculty:** Dr. Pallavi Athe
**Institute:** Indian Institute of Information Technology, Bhopal
**Submitted:** 13 December 2026

---

## The paper being reproduced

> Khalid, M. M., & Karan, O. (2024). **Deep Learning for Plant Disease Detection.**
> *International Journal of Mathematics, Statistics, and Computer Science*, **2**, 75–84.
> DOI: [10.59543/ijmscs.v2i.8343](https://doi.org/10.59543/ijmscs.v2i.8343)

The paper PDF is committed at the repository root as
[`Deep_Learning_for_Plant_Disease_Detection.pdf`](Deep_Learning_for_Plant_Disease_Detection.pdf).

**Dataset.** *New Plant Diseases Dataset* (Samir Bhattarai, Kaggle), derived from PlantVillage.
Official page: <https://www.kaggle.com/datasets/vipoooool/new-plant-diseases-dataset>
Public mirror used by the notebooks (Kaggle is not reachable from the execution environment):
<https://huggingface.co/datasets/Hemg/new-plant-diseases-dataset>

**Authors' code.** None exists. Neither the paper nor any associated page links a repository, and a
search found no authors' implementation. This reproduction was written from the paper's prose alone,
which is why several hyperparameters had to be chosen and declared.

---

## Results

All figures below were measured by this project on a 20-class subset of the dataset, except the column
attributed to the paper.

| Metric | Paper's claim | Stage 3 reproduction | Stage 6 improved | Gain vs Stage 3 | vs Paper |
|---|---|---|---|---|---|
| Accuracy | 0.96 | 0.8438 | **0.9271** | **+8.33 pts** (+9.9%) | −3.4% |
| Precision | 0.90 | 0.8652 | **0.9336** | +6.84 pts (+7.9%) | +3.7% |
| Recall | 0.89 | 0.8438 | **0.9271** | +8.33 pts (+9.9%) | +4.2% |
| F1-score | 0.89 | 0.8374 | **0.9259** | +8.85 pts (+10.6%) | +4.0% |

The paper's figures come from its abstract (p. 1) and conclusion (§5, p. 8). Note that §4.3 of the
paper reports a different set of aggregates (96/96/96) from the abstract (90/89/89); this project
validates against the abstract, since that is the paper's stated claim, and records the contradiction.

### The improvement

**E7 — training on three times as many images.** The per-class cap rises from 40 to 120, taking the
training set from 640 to **1,920 images** and the validation set from 160 to **480**. The architecture,
loss, optimiser, epoch count and preprocessing are unchanged, so the entire gain is attributable to the
data.

Measured gain: **accuracy 0.8438 → 0.9271, +8.33 percentage points** (+9.9% relative), and macro F1
0.8374 → 0.9259. Precision, recall and F1 now sit above the paper's reported figures; only accuracy
remains short, at 3.4% relative against the project's 2% pass threshold.

**Caveat, stated in the notebooks and not buried here:** the validation set grew along with the training
set, so the Stage 3 and Stage 6 figures are not perfectly like-for-like. A 480-image validation set is a
harder and more stable estimate than a 160-image one.

### The seven experiments

| # | Change | Gap targeted | Accuracy | Δ vs baseline | Outcome |
|---|---|---|---|---|---|
| E7 | 3× more data (120/class) | I7 scale | 0.9271 | +8.33 | improved |
| E2 | Offline augmentation | I2 overfitting | 0.8812 | +3.74 | improved |
| E4 | Label smoothing 0.1 | M4, M8 | 0.8500 | +0.62 | improved |
| E5 | Mixup on features | I2 overfitting | 0.8500 | +0.62 | improved |
| E1 | Fine-tune last backbone block | I4 frozen base | 0.8313 | −1.25 | **failed** |
| E6 | Test-time augmentation | M4, M8 | 0.8250 | −1.88 | **failed** |
| E3 | Cosine learning-rate decay | I3 learning rate | 0.7500 | −9.38 | **failed** |

Three experiments failed and are reported as failures. E3 is the most informative: decaying the
learning rate cost 9.4 points, which showed the baseline was *under*-trained rather than over-trained,
and that gap I3 in the limitations document was misdiagnosed.

---

## End-semester examination deliverables

The department's end-semester practical asks for three artefacts. This repository carries all three:

| Requirement | Where it is | How it meets the brief |
|---|---|---|
| Presentation, **maximum 8 slides excluding the title slide** | `AI_Research_Paper_Presentation.pptx` | 9 slides in total: one title plus 8 content slides, in the order the brief lists them (problem/motivation/objective, paper and contribution, method, implementation and setup, reproduction and validation, extension and design, results and comparison, analysis/limitations/conclusion). |
| Technical report, **maximum 2 pages**, IEEE two-column preferred | `Technical_Report.pdf` | Exactly 2 pages including both tables and the references; two-column IEEE-style layout with numbered Roman sections, abstract, index terms and a numbered reference list. |
| Implementation ready for live demonstration | `Original_Project_Implementation.ipynb`, `Improved_Project_Implementation.ipynb`, `Experiments/` | Every notebook runs end to end from the committed data, with saved outputs as evidence. |

The distinction the brief asks for — the original paper's contribution versus my own — is stated on
slide 3, in the report's introduction, and in the attribution section below.

---

## Repository contents

| File | What it is |
|---|---|
| [`README.md`](README.md) | This document. |
| [`Deep_Learning_for_Plant_Disease_Detection.pdf`](Deep_Learning_for_Plant_Disease_Detection.pdf) | The source paper, committed under its original filename. |
| [`Paper Summary.docx`](Paper%20Summary.docx) | 13-page structured summary of the paper: problem, background from first principles, the method with 17 numbered equations, dataset, metrics, reported results, stated limitations. |
| [`Original_Project_Implementation.ipynb`](Original_Project_Implementation.ipynb) | **Stage 3.** Faithful reproduction of the paper's MobileNetV2 pipeline, executed, with a closing validation section against the paper's figures. |
| [`Limitaions.docx`](Limitaions.docx) | **Stage 4.** 18 numbered limitations — 10 implementation gaps and 8 methodological ones — each with its evidence from the Stage 3 run and the metric it affects. |
| [`Experiments/`](Experiments/) | **Stage 5.** Seven self-contained experiment notebooks, each with a premise, methodology, measured result and conclusion. |
| [`Improved_Project_Implementation.ipynb`](Improved_Project_Implementation.ipynb) | **Stage 6.** The promoted improvement (E7), executed, validated against both the paper and the Stage 3 reproduction. |
| [`AI_Research_Paper_Presentation.pptx`](AI_Research_Paper_Presentation.pptx) | **Stage 7.** Presentation deck — title slide plus **8 content slides**, matching the end-semester limit. Native editable shapes and charts, word-for-word speaker notes on every slide, ~8:10 of speech. |
| [`Technical_Report.pdf`](Technical_Report.pdf) | **End-semester report.** Two-page IEEE-style two-column technical report: abstract, methodology, experimental investigation, results, conclusion, references. |
| [`Technical_Report.tex`](Technical_Report.tex) | LaTeX source for the report, so it can be edited and rebuilt. |
| [`VIVA_Questions.docx`](VIVA_Questions.docx) | **Stage 7.** Q1 technical abstract (98 words) and Q2 failure condition with a designed experiment. |
| [`data/plantvillage_20c_40.zip`](data/plantvillage_20c_40.zip) | 800-image subset (20 classes × 40), used by Stage 3, Stage 6 and experiments E2–E6. |
| [`data/imgs120.zip`](data/imgs120.zip) | 2,400-image subset (20 classes × 120), used by E7. |

---

## Environment

Measured on the machine that executed the notebooks:

```text
Python      3.12.16
PyTorch     2.15.0+cpu
torchvision 0.29.2+cpu
numpy       2.5.5
Pillow      13.0.0
pyarrow     26.0.1
matplotlib  (current)
OS          Debian 12 (bookworm), x86_64, CPU only, no GPU
```

PyTorch is used instead of the paper's Keras/TensorFlow because TensorFlow could not allocate memory for
MobileNetV2 at any batch size on the execution machine. The architecture, loss, optimiser, epoch count,
effective batch size and metrics are exactly as the paper specifies; only the framework differs.

## How to run

Each notebook is self-contained: it loads the data, builds the model, trains, evaluates and reports.

```bash
# 1. Install the dependencies
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
pip install numpy pillow matplotlib pyarrow jupyter

# 2. Clone the repository
git clone https://github.com/Niranjan5638/FAI-Niranjan.git FAI-Lab
cd FAI-Lab

# 3. Run a notebook, executing every cell and storing the outputs in place
jupyter nbconvert --to notebook --execute --inplace Original_Project_Implementation.ipynb
```

To run them in a browser instead, open any `.ipynb` in Jupyter Lab or Google Colab and use **Run all**.
The notebooks detect a GPU automatically and use it if present.

**Data.** `Original_Project_Implementation.ipynb` and the experiments in `Experiments/` look for
`data/plantvillage_20c_40.zip` and extract it on first run. `Experiments/E7_more_data.ipynb` uses
`data/imgs120.zip` the same way. If a zip is absent the notebook rebuilds the subset from the Hugging
Face mirror, which needs about 1.2 GB of free disk and a few minutes.

**Runtime.** On one CPU core: Stage 3 takes about 25 seconds (16 s feature extraction, 3 s head
training); Stage 6 takes about 66 seconds (57 s feature extraction, 9 s head training). The experiments
range from 5 seconds to 80 seconds each.

---

## Attribution and credits

**The method, the experimental design, the reported results and the dataset belong to the original
authors.** The architecture is Munaf Mudheher Khalid's and Oguz Karan's, published in *IJMSCS* 2 (2024)
75–84, DOI [10.59543/ijmscs.v2i.8343](https://doi.org/10.59543/ijmscs.v2i.8343). The dataset is the
*New Plant Diseases Dataset* published on Kaggle by Samir Bhattarai, itself derived from the PlantVillage
collection of Mohanty, Hughes and Salathé (2016), <https://doi.org/10.3389/fpls.2016.01419>.

**What is mine:** the reproduction itself, the reproducibility audit, the limitations analysis, the seven
improvement experiments, the improved implementation, and all documents and slides in this repository.
The paper's method and findings are never presented as my own.

**Reused code:** none. No authors' code was available, so every line in this repository was written for
this project. Consequently there is no third-party licence to declare.

**Not reproduced:** the paper describes a second architecture alongside the MobileNetV2 classifier. This
project scopes itself to the MobileNetV2 branch (§3.3.2) with the Grad-CAM interpretation of §3.4, and
the documents state that scope rather than claiming the paper uses one model.

**References cited in the documents and the deck:**

1. Khalid, M. M., & Karan, O. (2024). Deep Learning for Plant Disease Detection. *IJMSCS*, 2, 75–84.
2. Bhattarai, S. *New Plant Diseases Dataset*. Kaggle.
3. Mohanty, S. P., Hughes, D. P., & Salathé, M. (2016). Using Deep Learning for Image-Based Plant
   Disease Detection. *Frontiers in Plant Science*, 7, 1419.
4. Sandler, M., et al. (2018). MobileNetV2: Inverted Residuals and Linear Bottlenecks. *CVPR*.
5. Selvaraju, R. R., et al. (2017). Grad-CAM: Visual Explanations from Deep Networks. *ICCV*.

**No secrets.** This repository contains no API keys, tokens or credentials. Nothing in the notebooks
requires one: the dataset is downloaded from a public mirror and the pretrained weights from PyTorch's
public model zoo.
