# OD_Image_Continual_EWC

**Phase 2 item `ElasticWeightConsolidation` - S-verification (works + converges on simple data) on FashionLetters36**

Part of the Physical AI Spider Grid (PAI-SG) Phase 2 series of the Statera Working Group. This repository is at the **S level**: one setting, no tuning, seed 777 (other seeds where listed). It shows that the method runs and converges on the controlled data named above; it is not a benchmark, and differences smaller than the seed spread below are not evidence. The detailed verification (D) is added later.

## Status

| item | function (Taxonomy v0.8) | learning paradigm | evidence_level | S verdict (seed 777) | value |
|---|---|---|---|---|---|
| ElasticWeightConsolidation | M01 perception.detection | supervised (continual) | from_scratch | pass | 0.419 mean over 12 seeds (range 0.390 - 0.447) |

## Method

Class-incremental detection: stage A = 10 Fashion classes (20 ep), stage B = 26 letters (20 ep) with an EWC penalty (empirical Fisher on 256 stage-A images, normalised to mean 1, lambda 0.01, not tuned).

Paper: Kirkpatrick et al., Overcoming catastrophic forgetting in neural networks, PNAS 2017 (arXiv:1612.00796)

## Results (FL36 test, 1,024 images)

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| cl_b_ewc | 777 | pass | mAP50_FL36_36cls | 0.447 | 2.519 -> 1.087 | 0.63 | map50_old=0.000, map50_new=0.619, forgetting=0.435, sec_per_epoch=112.300, peak_vram_gb=0.950 |
| cl_b_ewc_s778 | 778 | pass | mAP50_FL36_36cls | 0.404 | 2.474 -> 1.094 | 0.62 | map50_old=0.000, map50_new=0.560, forgetting=0.392, sec_per_epoch=109.700, peak_vram_gb=0.950 |
| cl_b_ewc_s779 | 779 | pass | mAP50_FL36_36cls | 0.405 | 2.440 -> 1.129 | 0.63 | map50_old=0.000, map50_new=0.561, forgetting=0.366, sec_per_epoch=111.100, peak_vram_gb=0.950 |
| cl_b_ewc_s780 | 780 | pass | mAP50_FL36_36cls | 0.440 | 2.365 -> 1.097 | 0.66 | map50_old=0.000, map50_new=0.610, forgetting=0.434, sec_per_epoch=117.000, peak_vram_gb=0.960 |
| cl_b_ewc_s781 | 781 | pass | mAP50_FL36_36cls | 0.421 | 2.478 -> 1.112 | 0.65 | map50_old=0.000, map50_new=0.582, forgetting=0.434, sec_per_epoch=115.300, peak_vram_gb=0.960 |
| cl_b_ewc_s782 | 782 | pass | mAP50_FL36_36cls | 0.437 | 2.509 -> 1.054 | 0.65 | map50_old=0.000, map50_new=0.605, forgetting=0.483, sec_per_epoch=115.600, peak_vram_gb=0.960 |
| cl_b_ewc_s783 | 783 | pass | mAP50_FL36_36cls | 0.405 | 2.434 -> 1.082 | 0.65 | map50_old=0.000, map50_new=0.561, forgetting=0.358, sec_per_epoch=114.300, peak_vram_gb=0.960 |
| cl_b_ewc_s784 | 784 | pass | mAP50_FL36_36cls | 0.435 | 2.426 -> 1.060 | 0.65 | map50_old=0.000, map50_new=0.603, forgetting=0.413, sec_per_epoch=115.000, peak_vram_gb=0.960 |
| cl_b_ewc_s785 | 785 | pass | mAP50_FL36_36cls | 0.433 | 2.380 -> 1.055 | 0.66 | map50_old=0.000, map50_new=0.599, forgetting=0.387, sec_per_epoch=117.000, peak_vram_gb=0.960 |
| cl_b_ewc_s786 | 786 | pass | mAP50_FL36_36cls | 0.415 | 2.421 -> 1.063 | 0.66 | map50_old=0.000, map50_new=0.575, forgetting=0.440, sec_per_epoch=116.300, peak_vram_gb=0.960 |
| cl_b_ewc_s787 | 787 | pass | mAP50_FL36_36cls | 0.401 | 2.403 -> 1.104 | 0.65 | map50_old=0.000, map50_new=0.555, forgetting=0.355, sec_per_epoch=115.600, peak_vram_gb=0.960 |
| cl_b_ewc_s788 | 788 | pass | mAP50_FL36_36cls | 0.390 | 2.415 -> 1.105 | 0.65 | map50_old=0.000, map50_new=0.539, forgetting=0.437, sec_per_epoch=116.000, peak_vram_gb=0.960 |

Reference - stage A (Fashion 0-9):

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| cl_a_fashion | 777 | pass | mAP50_old10 | 0.435 | 36.068 -> 1.084 | 0.55 | map50_old=0.435, sec_per_epoch=97.400, peak_vram_gb=0.840 |
| cl_a_fashion_s778 | 778 | pass | mAP50_old10 | 0.392 | 37.831 -> 1.067 | 0.54 | map50_old=0.392, sec_per_epoch=97.000, peak_vram_gb=0.840 |
| cl_a_fashion_s779 | 779 | pass | mAP50_old10 | 0.366 | 35.419 -> 1.127 | 0.54 | map50_old=0.366, sec_per_epoch=95.900, peak_vram_gb=0.840 |
| cl_a_fashion_s780 | 780 | pass | mAP50_old10 | 0.434 | 35.049 -> 1.124 | 0.57 | map50_old=0.434, sec_per_epoch=102.000, peak_vram_gb=0.840 |
| cl_a_fashion_s781 | 781 | pass | mAP50_old10 | 0.434 | 36.920 -> 1.065 | 0.56 | map50_old=0.434, sec_per_epoch=100.800, peak_vram_gb=0.840 |
| cl_a_fashion_s782 | 782 | pass | mAP50_old10 | 0.483 | 35.902 -> 1.088 | 0.56 | map50_old=0.483, sec_per_epoch=100.700, peak_vram_gb=0.840 |
| cl_a_fashion_s783 | 783 | pass | mAP50_old10 | 0.358 | 35.815 -> 1.126 | 0.56 | map50_old=0.358, sec_per_epoch=100.700, peak_vram_gb=0.840 |
| cl_a_fashion_s784 | 784 | pass | mAP50_old10 | 0.413 | 43.076 -> 1.077 | 0.56 | map50_old=0.413, sec_per_epoch=100.200, peak_vram_gb=0.840 |
| cl_a_fashion_s785 | 785 | pass | mAP50_old10 | 0.387 | 37.894 -> 1.078 | 0.57 | map50_old=0.387, sec_per_epoch=102.100, peak_vram_gb=0.840 |
| cl_a_fashion_s786 | 786 | pass | mAP50_old10 | 0.440 | 38.362 -> 1.075 | 0.57 | map50_old=0.440, sec_per_epoch=101.800, peak_vram_gb=0.840 |
| cl_a_fashion_s787 | 787 | pass | mAP50_old10 | 0.355 | 35.035 -> 1.128 | 0.57 | map50_old=0.355, sec_per_epoch=101.900, peak_vram_gb=0.840 |
| cl_a_fashion_s788 | 788 | pass | mAP50_old10 | 0.437 | 37.342 -> 1.069 | 0.57 | map50_old=0.437, sec_per_epoch=101.400, peak_vram_gb=0.840 |

Reference - plain fine-tuning:

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| cl_b_ft | 777 | pass | mAP50_FL36_36cls | 0.444 | 2.451 -> 0.912 | 0.56 | map50_old=0.000, map50_new=0.615, forgetting=0.435, sec_per_epoch=99.100, peak_vram_gb=0.840 |
| cl_b_ft_s778 | 778 | pass | mAP50_FL36_36cls | 0.464 | 2.405 -> 0.888 | 0.55 | map50_old=0.000, map50_new=0.643, forgetting=0.392, sec_per_epoch=97.100, peak_vram_gb=0.840 |
| cl_b_ft_s779 | 779 | pass | mAP50_FL36_36cls | 0.444 | 2.369 -> 0.941 | 0.55 | map50_old=0.000, map50_new=0.615, forgetting=0.366, sec_per_epoch=97.100, peak_vram_gb=0.840 |
| cl_b_ft_s780 | 780 | pass | mAP50_FL36_36cls | 0.470 | 2.276 -> 0.918 | 0.58 | map50_old=0.000, map50_new=0.651, forgetting=0.434, sec_per_epoch=102.400, peak_vram_gb=0.840 |
| cl_b_ft_s781 | 781 | pass | mAP50_FL36_36cls | 0.438 | 2.378 -> 0.933 | 0.57 | map50_old=0.000, map50_new=0.607, forgetting=0.434, sec_per_epoch=101.000, peak_vram_gb=0.840 |
| cl_b_ft_s782 | 782 | pass | mAP50_FL36_36cls | 0.460 | 2.446 -> 0.866 | 0.57 | map50_old=0.000, map50_new=0.637, forgetting=0.483, sec_per_epoch=101.200, peak_vram_gb=0.840 |
| cl_b_ft_s783 | 783 | pass | mAP50_FL36_36cls | 0.445 | 2.374 -> 0.919 | 0.57 | map50_old=0.000, map50_new=0.616, forgetting=0.358, sec_per_epoch=100.700, peak_vram_gb=0.840 |
| cl_b_ft_s784 | 784 | pass | mAP50_FL36_36cls | 0.464 | 2.356 -> 0.897 | 0.57 | map50_old=0.000, map50_new=0.642, forgetting=0.413, sec_per_epoch=100.700, peak_vram_gb=0.840 |
| cl_b_ft_s785 | 785 | pass | mAP50_FL36_36cls | 0.446 | 2.300 -> 0.907 | 0.58 | map50_old=0.000, map50_new=0.617, forgetting=0.387, sec_per_epoch=102.400, peak_vram_gb=0.840 |
| cl_b_ft_s786 | 786 | pass | mAP50_FL36_36cls | 0.415 | 2.352 -> 0.904 | 0.57 | map50_old=0.000, map50_new=0.575, forgetting=0.440, sec_per_epoch=101.900, peak_vram_gb=0.840 |
| cl_b_ft_s787 | 787 | pass | mAP50_FL36_36cls | 0.447 | 2.328 -> 0.930 | 0.58 | map50_old=0.000, map50_new=0.619, forgetting=0.355, sec_per_epoch=102.500, peak_vram_gb=0.840 |
| cl_b_ft_s788 | 788 | pass | mAP50_FL36_36cls | 0.379 | 2.334 -> 1.005 | 0.57 | map50_old=0.000, map50_new=0.525, forgetting=0.437, sec_per_epoch=101.700, peak_vram_gb=0.840 |

S verdict rule: completed; training loss of the last 10 % of the steps <= 0.8 x the first 10 % (1.05 for a fine-tune that starts from a converged model, 0.95-1.0 for adaptation); value >= the job's minimum (stored in `results/<run>/result.json`). `loss.jsonl` holds every step.

## Weights (Release v1.0)

| file | run | SHA-256 |
|---|---|---|
| cl_b_ewc_model.pth | cl_b_ewc | `6165e64bbc120c27128268b50df8bd63e55aaf3c4ee0703022124419756fa3fb` |

## Reproduce

```bash
git clone https://github.com/Statera-Workshop/OD_Image_1-Stage_CenterNet od_repo && git -C od_repo checkout f323948   # FL36 generator + detector code
export P2_ROOT=$PWD/p2 P2_OD_REPO=$PWD/od_repo   # FL36: generate with od_repo/data_processing_fl36.py into $P2_ROOT/datasets
cd code && python data_prep.py fl36c && python data_prep.py semseg   # derived FL36-C / FL36_SemSeg
python det_train.py --method cl_ewc --name cl_b_ewc --epochs 20 --lr 0.0001 --init $P2_ROOT/results/cl_a_fashion/model.pth
```

Environment of the results: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4, torchvision 0.20.1. Detector, data, loss, post-processing and mAP50 come unchanged from Statera-Workshop/OD_Image_1-Stage_CenterNet (commit f323948); `code/` adds only the method and the per-step loss log.

## Limitations

- S level: one seed per row, no hyper-parameter search, short schedules (CenterNet 30 epochs; official 140).
- The data are small and controlled; nothing here is a robot, Jetson or driving-stack result.
- Laptop GPU numbers (time, memory) are for reference only.
