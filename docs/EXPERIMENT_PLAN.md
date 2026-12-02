# Experiment plan and claim boundaries

Recorded before looking at confirmatory run results (2026-12-01).

## 1. Official frozen encoder on real tissue

Use the paper-era `novae==1.0.1` and the original public mouse-brain checkpoint,
with an explicit checkpoint revision, dataset checksum, spatial ROI and halo.
Compare full-panel embeddings with random retained gene panels. Hold cells,
spatial graph, expression preprocessing, random inference settings and reference
clustering fixed. The panel draws are technical perturbations of one ROI, not
independent biological replicates. Quantify representation similarity and
assignment stability. These measures do not establish biological accuracy,
cross-platform performance, or generalization to unseen patients.

## 2. Controlled spatial baseline experiment

Independent negative-binomial simulator with three common spatial domains and
one compact domain unique to the last of three slides. Sweep the rare domain's
fraction *within its present slide* (2%, 5%, 10%) and multiplicative technical
effect strength (0, 0.6, 1.2). Use three independent simulator seeds (0, 1, 2).
All method comparisons within a condition use exactly the same counts and graph.

Compare PCA plus KMeans with global or per-slide feature standardization,
nonlearned mean aggregation for 1, 2, 4 and 8 graph steps, and a graph control
that permutes node identities within each slide. Use K=4 for every method,
known from the simulation design; this is not unsupervised estimation of K.

Primary question: does more spatial smoothness always preserve small domains?
Report ARI, rare-domain F1, boundary versus interior agreement, and edge label
agreement. The latter is NOT the paper's FIDE metric. Ground-truth label mapping
is used only for evaluation; both globally mapped F1 and optimistic best-cluster
F1 are recorded to disclose label-mapping effects. Conditional JSD is computed
within true common domains so that different biological compositions are not
penalized as unwanted batch effects. No inference of tissue biology is allowed.

## 3. Mini model / training mechanism

Independent small GATv2 + attention pooling + swapped-prediction implementation.
The synthetic gene embedding table is initialized randomly; it is not scGPT or
a pretrained foundation model. Benchmark the final cosine/prototype assignment
separately from the detached optimal-transport training targets. Source-derived
slide queue support selection is compared with full prototype support and a
no-balancing baseline. Both positive and null results will be reported.

The initial pilot is for runtime and numerical correctness only. Freeze the
finite training grid after that pilot, record it in `configs/mini*.json`, and
retain its output rather than choosing runs by score. `min_prototypes_ratio`
has an effect during training / fine-tuning only, not frozen zero-shot inference.

## 4. Numerical audit

Directly audit the published implementation's few-step Sinkhorn operation
against a converged reference on a known score fixture. This is a numerical
mechanism diagnostic, not evidence that Novae misclassifies a biological domain.

## Reporting rules

- Preserve per-run results, seeds, input provenance and runtime.
- Use mean ± sample standard deviation with the actual unit of replication.
- Do not pool cells as independent experimental replicates.
- Do not label training-set clustering as held-out prediction.
- Do not infer biological validation from a smooth map, UMAP, or stability score.
- Do not replace failed or negative experiments with invented positive curves.
- List incomplete runs separately; only completed runs support meeting claims.
