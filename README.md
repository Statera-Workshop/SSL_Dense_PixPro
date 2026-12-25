# SSL_Dense_PixPro (S validation failed - help wanted)

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `representation.feature_embedding` |
| Learning paradigm (method) | self_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **fail**, seed repeats 0/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

> **Status: S validation failed.** In our short first-pass check this model did not converge, or did not beat
> the trivial reference below. The code and the result are published so that the attempt is visible; this is
> not yet a working reference implementation.

## What failed

- Verdict: **fail** - no loss decrease
- seg-probe val mIoU (19 classes): **0.1847** (reference: 0.1503)
- Training loss, first 10 % -> last 10 % of steps: -0.75486 -> -0.71239
- Re-check with 3x training steps: **fail** - seg-probe val mIoU (19 classes) = 0.209 (reference 0.1503)
- Re-check with 10x training steps: **fail** - seg-probe val mIoU (19 classes) = 0.2281 (reference 0.1503)
- Our setup is a small, simplified benchmark with a fixed budget and no tuning (see the docstring of the
  script in `code/`), so the cause may be our simplification rather than the method.

## Help wanted: making it converge

Have you trained this model successfully, or can you see what our setup is missing? We would be glad to hear
from you. Please open an **issue** or a **pull request** with:

- the settings (learning rate, schedule, batch size, number of steps) or code changes that made it converge,
- the data you used and the result you obtained,
- any known pitfalls of the method.

Contributions that reach a pass will be credited in this README.

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI-STEP frames 96 x 320 (pre-training unlabelled; linear segmentation probe, 19 classes) |
| Verdict | **fail** - no loss decrease |
| Metric | seg-probe val mIoU (19 classes) = **0.1847** (reference: chance / trivial baseline = 0.1503) |
| Training loss, first 10 % → last 10 % | -0.75486 → -0.71239 |
| Compute | 0.09 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 0/4 pass |

![training loss](results/curve.png)

## Notes

PixPro (Xie et al. 2021): pixel propagation module (sharpened cosine similarity, gamma 2, 1x1 transform) on the online map vs the momentum target; positive pixel pairs = source-image distance < 0.7 cell; momentum 0.99. Workshop: ResNet-18 layer3 map (paper: ResNet-50 C5 + FPN option); pre-training 4000 steps x 32; probe 1500 steps, 5027 train / 2981 val frames; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/ssl_dense.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/ssl_dense.py --model pixpro
python - <<'EOF'
import json; print(json.load(open("runs/ssl_pixpro/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
