# CAPA Power Certification

Reproducibility files for “Fast Transmit-Power Certification for Data-Only Two-Target Sensing in 6G Continuous-Aperture ISAC”.

| Directory under experiments | Experiment | Archived result |
|---|---|---|
| ablation | Directional certificate ablation | 80 certificates across 96 configurations |
| direct_sdp | Matched Clarabel comparison | 75 vs 70 certificates on 82 candidates; 1.98 vs 8.62 ms median |
| geometry | Line-of-sight geometry sensitivity | 36 sequential certificates |
| workflow | End-to-end selection pilot | 20/24 certified; four fallback calls |
| sequential | Cutting-plane comparator | 62% reduction in summed verification time on the holdout |

These are finite-mode numerical simulations and radiated-power results. Timings are machine dependent. The 62% figure uses the cutting-plane comparator, not the direct SDP baseline.

## Reproduce the summaries from checked-in CSV data

Use Python 3.12. From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
for dir in experiments/*; do (cd "$dir" && python report.py); done
```

## Rerun numerical experiments

Run each controller in a disposable repo copy, since it overwrites its local rows.csv.

```bash
for dir in experiments/*; do
  (cd "$dir" && OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 python controller.py)
done
```

The original archived results can be checked on macOS with `shasum -a 256 -c SHA256SUMS.txt`.
