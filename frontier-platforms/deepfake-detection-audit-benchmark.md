---
track: frontier-platforms
status: published
---

# Deepfake Detection Audit Benchmark for Election Media

> Detectors that ace the lab benchmark fail on the compressed, re-uploaded, screen-recorded video voters actually see.

## The Problem

Synthetic and manipulated media now arrives at voters through the worst possible pipeline: messaging-app compression, screen recordings of screens, cropped reposts, and low-bandwidth re-encodes. The research detectors trained on pristine benchmark datasets degrade sharply under exactly these transformations — yet newsrooms, election observers, and platforms still cite benchmark accuracy as if it were field accuracy.

What is missing is an audit-grade evaluation layer: a benchmark harness that takes any detector (open model, commercial API, or human-review workflow) and measures it the way manipulated media actually travels — after compression, cropping, re-encoding, and adversarial laundering — with per-demographic error breakdowns, calibration curves, and cost/latency profiles. Election-integrity teams need *"this detector misses 40% of face-swap videos after two rounds of WhatsApp compression, and misflags dark-skinned faces at 3× the base rate"* — not a single leaderboard number.

## Why Existing Solutions Fail

| Solution | Gap |
|----------|-----|
| Academic benchmarks (FaceForensics++, DFDC) | Pristine conditions; detectors overfit to dataset artefacts |
| Commercial detection APIs | Black-box scores, no transformation robustness or demographic slicing published |
| Platform hash-matching | Catches known copies; blind to novel synthetic content |
| Journalist manual verification | Thorough but unscalable during breaking-news surges |

## What to Build

- **Transformation pipeline**: apply realistic laundering chains (messaging compression, re-encode generations, crops, captions burned in, screen-recording) to benchmark media sets
- **Detector adapters**: one interface for open models and commercial APIs — same media in, scores out, cost and latency logged
- **Slice reporting**: accuracy and false-flag rates by manipulation type, compression level, skin tone, gender, and language of on-screen text — the slicing newsrooms actually need
- **Calibration audit**: are the detector's "90% confident" calls right 90% of the time after laundering? Reliability diagrams per slice
- **Election-mode operations view**: throughput and queue-cutoff simulation — how many flagged items per hour survive a human-review budget during a debate-night surge

## Stakeholders

- **Newsroom verification desks and fact-checkers** choosing detection tooling under deadline
- **Election observation missions** monitoring synthetic media at scale
- **Platform trust & safety teams** auditing vendor detectors before procurement
- **Researchers** needing honest, transformation-robust detector comparisons

## Data Sources

| Source | Description |
|--------|-------------|
| [FaceForensics](https://github.com/ondyari/FaceForensics) | Benchmark manipulated-video dataset and download tooling |
| [Deepfake Detection Challenge (DFDC)](https://www.kaggle.com/c/deepfake-detection-challenge) | Large-scale manipulated-video competition dataset |

## Key Papers

- Rossler et al. (2019) — "FaceForensics++: Learning to Detect Manipulated Facial Images" — *IEEE/CVF International Conference on Computer Vision*. The benchmark dataset most detectors are still tuned on.
- Dolhansky et al. (2020) — "The DeepFake Detection Challenge (DFDC) Dataset" — *arXiv*. Million-video-scale manipulated media corpus with consenting actors.

## Open Source Adjacencies

- FaceForensics/DFDC baselines — detector reference implementations to wrap
- Commercial detection APIs — the black-box systems this harness audits

## Success Criteria

- [ ] At least 3 detectors (1 open, 1 API, 1 baseline) run end-to-end through the transformation pipeline
- [ ] Accuracy reported before vs after two laundering generations, per manipulation type
- [ ] Demographic slices published with sample sizes and confidence intervals
- [ ] A detector procurement memo generated from the audit: where it is safe to rely, where human review is mandatory

## Skills Needed

- Video forensics and manipulation-type taxonomy
- Benchmark design and calibration statistics
- ML model serving and API integration
- Demographic fairness auditing methodology

## Risks

- Benchmarks leak: public sets become training data — use held-out/private splits for headline scores
- Detectors overfit to laundering chains they were audited on — rotate transformation parameters per audit cycle
- Demographic slicing needs consented, labelled data; never infer sensitive attributes from faces casually
- An audit tool becomes a target: assume detectors will be tuned against published results
