# LUMIERE next-visit progression

Does a change in enhancing-tumor volume improve prediction of glioblastoma progression at the next MRI visit? The analysis compares two logistic regressions on the same five patient-disjoint folds. The target is expert-rated RANO progression at the next recorded MRI.

## Results

The main cohort included 339 visit windows from 76 patients. One model used the latest volume. The second added the signed change from the preceding scan.

| Held-out metric | Latest volume | Latest volume + change | Paired difference (95% interval) |
| --- | ---: | ---: | ---: |
| Average precision ↑ | 0.7643 | 0.7623 | −0.0020 [−0.0314, +0.0288] |
| ROC AUC ↑ | 0.6729 | 0.6745 | +0.0016 [−0.0119, +0.0146] |
| Brier score ↓ | 0.2091 | 0.2099 | +0.0008 [−0.0005, +0.0021] |

All three paired patient-bootstrap intervals included zero. The first-recorded-progression comparison used 75 windows from 37 patients and had wider intervals. The results apply to the analyzed cohort and its automated volume measurements.

![Paired differences between the two models](results/comparison.png)

[Metrics](results/metrics.csv) · [Test folds](results/folds.csv)

## Run in PyCharm

1. Open this folder as a project and select a Python 3.11 interpreter with the packages in `requirements.txt`.
2. Open [LUMIERE_Progression.ipynb](LUMIERE_Progression.ipynb), set the working directory to the project root, and choose **Run All**.
3. The first cell retrieves the three input CSVs from Figshare if they are missing from `data/`. The notebook includes its executed tables and plot, and writes aggregate results to `results/`.

Input data and expert RANO ratings are from the published LUMIERE collection. [Dataset paper](https://www.nature.com/articles/s41597-022-01881-7) · [Figshare data and terms](https://doi.org/10.6084/m9.figshare.c.5904905.v1)
