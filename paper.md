---
title: 'ExplainGuard-SMB: An explainable, auditable fraud-screening benchmark and toolkit for small online businesses'
tags:
  - Python
  - fraud detection
  - explainable AI
  - benchmarking
  - auditability
  - graph features
authors:
  - name: Hasibur Rahman
    orcid: 0000-0000-0000-0000
    affiliation: 1
affiliations:
  - name: Independent Researcher, New York, NY, United States
    index: 1
date: 11 April 2027
bibliography: paper.bib
---

# Summary

Payment fraud is coordinated. Fraud rings share devices, rotate stolen cards and route activity through
colluding merchant accounts, so the evidence of fraud often lies in the connections between accounts rather
than in any single transaction. Research systems that exploit these connections report strong accuracy
[@zakaria2025], but small online merchants cannot run them: the published work optimises accuracy alone,
rarely reports whether an alert's stated reason stays the same when the model is refitted, and almost never
leaves a record that a bank or an auditor could check afterwards.

`ExplainGuard-SMB` is a Python package and benchmark that evaluates fraud screening on four properties at
once: detection quality under a fixed false-alarm budget, response time, the stability of each alert's
explanation, and auditability. It ships a synthetic small-merchant transaction generator, so the benchmark
runs end to end without access to private customer data; graph features built over shared cards, devices,
IP addresses and merchants; a supervised scorer combined with an unsupervised anomaly arm; plain-language
alert reasons that are emitted only when they pass a stability check; and a SHA-256 hash-chained decision
log whose fields are mapped to the functions of the NIST AI Risk Management Framework [@nist2023].

# Statement of need

A small online seller who wants to screen payments has two options. Commercial scores are opaque and priced
for larger firms, and open research code is written for researchers who already hold a labelled transaction
dataset and a GPU. Neither produces the artefact a small merchant actually needs when a customer disputes
a blocked payment: a short, defensible reason and a record showing what the system saw and decided.

Existing benchmarks do not close this gap, because they report one number. A detector that scores well on
ROC-AUC may still give a different reason for the same alert after a routine refit, and that instability is
invisible unless it is measured. `ExplainGuard-SMB` makes explanation stability and auditability first-class
measurements alongside accuracy and latency, and it does so on generated data, so a practitioner or a
reviewer can reproduce every number in the repository without a data-sharing agreement.

# State of the field

Graph-based fraud detection is an active area, and surveys cover the model families in depth [@arslan2026].
Post-hoc explanation methods such as SHAP [@lundberg2017] are widely applied to these models, and prior work
has reported that different explainers disagree under perturbation. Tooling, however, has not followed:
packages such as `shap` explain a model, and fraud-detection repositories evaluate detection, but we are not
aware of an open package that measures the agreement of explanations across refits under a fixed alert budget
and writes each decision to a tamper-evident log in the same run.

# Software design

The package is organised as a library with a thin command-line interface (`generate`, `benchmark`,
`verify-log`). A scenario file fixes the generator's parameters and the random seeds, so results are
reproducible; the reported results use three seeds across two fraud scenarios. Graph features, the scoring
arms, the explanation layer and the audit log are separate modules behind small interfaces, so an alternative
model or explainer can be substituted without touching the benchmark protocol. The audit log is append-only
and hash-chained: `verify-log` recomputes the chain and reports the first inconsistent record. Tests run
automatically on Python 3.10, 3.11 and 3.12.

# Research impact statement

The design question the package answers — whether an explanation that an operator is asked to act on is
stable enough to be acted on — comes from the author's published finding that SHAP and LIME explanations
behave differently under perturbation in automated financial decisions, and from the detection work in
[@zakaria2025]. The package turns that finding into a measurement others can run. Its intended users are
researchers comparing fraud detectors on more than accuracy, and practitioners at small merchants, small
payment processors and community financial institutions who must justify individual decisions.

Current limitations are stated in the repository and bear on how results should be read: all reported results
use synthetic data, the supervised arm is a linear model rather than a graph neural network, and the hash
chain detects tampering but does not prevent it. Public-dataset loaders and graph neural network baselines
are the next planned release.

# AI usage disclosure

[Replace this paragraph with your own accurate statement before submitting. Describe which AI assistants
you used and for what — for example drafting documentation, the continuous-integration configuration, or
parts of the test suite — and name the tools and versions. State which parts are your own work: the problem
framing, the benchmark protocol and the choice of measurements. Confirm that you reviewed and tested all
generated code, and that you take responsibility for it. If you used no AI assistance at any point, say so
plainly instead.]

# Acknowledgements

The author received no external funding for this work.

# References
