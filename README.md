# WM_LiDAR_LiDARGen

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `content_generation.image_generation` |
| Learning paradigm (method) | self_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI object LiDAR scans as 32 x 256 range images |
| Verdict | **pass** - converged, closer to real scans than independent pixels |
| Metric | Frechet distance to val scans, random-network features (lower is better) = **42.6931** (reference: chance / trivial baseline = 55.6778) |
| Training loss, first 10 % → last 10 % | 0.23772 → 0.05118 |
| Compute | 0.187 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

LiDARGen (Zyrianov et al. 2022): score network on range images, annealed Langevin sampling. Workshop: 100 noise levels, 3 steps each; other real scans 1.052; nearest train scan MSE 0.761 (real val scans 0.688, a much smaller value would mean copies); 16000 steps, 800 samples; peak VRAM 3.7 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/lidgen4.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/lidgen4.py --model lidargen
python - <<'EOF'
import json; print(json.load(open("runs/lgen4_lidargen/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
