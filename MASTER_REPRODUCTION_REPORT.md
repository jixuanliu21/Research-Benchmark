# Paper vs local

| Project | Metric | Paper | Local | Difference (pp) | Status | Protocol and limits |
|---|---|---:|---:|---:|---|---|
| CytoSAE | Weighted F1 (%) | 83.20 | 78.740000 | -4.460000 | PARTIAL_REPRODUCTION | Local folds and unfiltered author barcodes, 181 rows |
| Cellpose3 | AP@0.5 (%) | 77.10 | 74.279362 | -2.820000 | PARTIAL_REPRODUCTION | 68 PNG pairs, equivalence to paper TIFF/flow unconfirmed |
| AttriDet | mAP@0.5:0.95 (%) | 28.20 | 23.090000 | -5.110000 | PARTIAL_REPRODUCTION | 692 images, exact paper checkpoints and protocol unconfirmed |
| BloodMNIST | Accuracy (%) | 95.80 | 95.927117 | +0.127117 | LOCAL_TRAINING_EVALUATED | SD 0.261996 pp, 3421 images per seed, core protocol matches, seeds and device differ |
| BloodMNIST | AUC (%) | 99.80 | 99.732342 | -0.067658 | LOCAL_TRAINING_EVALUATED | SD 0.016548 pp, official checkpoint NOT_RUN, overlaps CytoSAE Acevedo |

BloodMNIST shares near-image candidates with the CytoSAE Acevedo evaluation, so these results do not establish independent external generalization.

[CSV](MASTER_METRICS.csv)
