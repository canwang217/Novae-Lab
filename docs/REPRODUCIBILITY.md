# Reproducibility and experiment ownership

## Install

The recorded runs used Python 3.12 and a CPU environment. The exact experiment
dependency closure is `requirements-lock.txt`; `logs/environment_full_freeze.txt`
also records unrelated packages that were present in the execution environment.

Official inference, simulated controls and Mini training used that environment.
The independent pure-NumPy Sinkhorn diagnostic used a separate base environment
(NumPy 2.3.5, SciPy 1.17.0, pandas 2.2.3, matplotlib 3.10.8). Its minimal closure
is `requirements-audit-lock.txt`, with a JSON copy at
`logs/sinkhorn_audit_environment.json`. Install that file in a separate environment
if reproducing the numerical diagnostic's exact dependency versions. The source
parity review compares the independent solver with the official installed solver.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-lock.txt
python -m pip install --no-deps -e .
python -m pytest -q
```

The lock file targets Linux x86_64 and includes the CPU PyTorch wheel index. On
another platform, create a separate environment, install its compatible PyTorch
build, then `pip install -e '.[model,test]'`. Record the resulting versions before
comparing numerical outputs. Bitwise equality across BLAS, CPU and library
versions is not assumed.

## Run the experiments separately

```bash
python scripts/run_controls.py --config configs/synthetic.yaml --output results/controls_new
python scripts/run_official.py --config configs/official_panel.json --out results/official_new
python scripts/run_mini_grid.py --help
python scripts/audit_sinkhorn.py --help
```

`run_mini_grid.py` prevents accidental replacement of the recorded formal grid.
Consult `--help` to choose a fresh output directory. The raw official data and
pretrained checkpoint are downloaded by `run_official.py` and checked against
the committed SHA256 hashes. The distribution omits these large upstream files,
but includes the selected ROI, representations, panel definitions and observed
results. See the source and license notices in `docs/official_reproduction.md`.

## Provenance by experiment

| Experiment | Input and run provenance | Recorded evidence |
|---|---|---|
| Official encoder | `configs/official_panel.json`, `results/official/provenance.json` | input ROI, fixed reference heads, panel gene lists, embeddings, per-draw metrics |
| Simulated controls | `configs/synthetic.yaml`, `results/controls/manifest.json` | all 189 result rows and prespecified example |
| Mini training | `results/mini/formal/design_manifest.json` and each run's manifest | initial/final representations, checkpoints, epoch logs, per-run scores |
| Sinkhorn diagnostic | `results/sinkhorn_audit/summary.json` | score fixtures, per-seed metrics, convergence audit |

## Code attribution

The pretrained encoder is the official Novae package and original checkpoint.
The Mini implementation and simulator are project code, with Novae's released
formulas and queue behavior explicitly attributed. The Mini model has random
gene embeddings and a small architecture. It has not undergone scGPT or
foundation-model pretraining. Source-derived code is covered by the original
BSD notices where applicable. No downstream real-tissue accuracy claim follows
from a synthetic Mini result.

## Interpretation of variability

Error bars for the real-tissue experiment describe three gene-panel draws from
one fixed ROI. Error bars for controls and Mini describe three simulation/model
seeds. Neither estimates variation across biological donors. Ground-truth
matching in simulation is an oracle evaluation step; it is excluded from
feature construction and training. Numerical failure, collapse and null results
remain in the output and are discussed in the report.
