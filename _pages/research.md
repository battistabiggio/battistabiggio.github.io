---
layout: archive
title: "Research"
permalink: /research/
author_profile: true
---

My research is on the security of machine learning and AI: how learning systems fail under attack, how to test them properly, and how to make them more robust. This page summarizes it in three areas, with a few representative papers for each. The complete list is on the [Publications](/publications/) page.

## Attacks on machine learning and generative AI

We formalized attacks on machine-learning models as optimization problems, and demonstrated gradient-based attacks both at test time (evasion) and at training time (poisoning), before adversarial examples were discovered in deep networks. Since then, we have studied why attacks transfer from one model to another, designed fast minimum-norm attacks to find the smallest perturbation that fools a model, and extended poisoning to feature selection, regression, clustering, deep networks and backdoors.

The same view now applies to large language models and generative AI. Building on mechanistic interpretability, we study how refusal is encoded in the internal representations of safety-aligned language models, and show that suppressing it amounts to an evasion attack in the model's latent space. This leads to jailbreaks that bypass safety mechanisms, and to related work on tokenizers, vision-language and audio-language models, and detectors of AI-generated images.

**Evasion and adversarial examples:**
[ECML-PKDD 2013](https://arxiv.org/pdf/1708.06131) (evasion attacks at test time) ·
[TKDE 2014](https://doi.org/10.1109/tkde.2013.57) (security evaluation of pattern classifiers) ·
[Pattern Recognition 2018](https://arxiv.org/pdf/1712.03141) (Wild Patterns) ·
[USENIX Security 2019](https://www.usenix.org/conference/usenixsecurity19/presentation/demontis) (transferability) ·
[NeurIPS 2021](https://proceedings.neurips.cc/paper/2021/file/a709909b1ea5c2bee24248203b1728a5-Paper.pdf) (fast minimum-norm attacks) ·
[ICLR 2025](https://arxiv.org/abs/2402.01879) (σ-zero)

**Poisoning and backdoors:**
[ICML 2012](https://arxiv.org/abs/1206.6389) (poisoning SVMs, ICML 2022 Test of Time Award) ·
[ICML 2015](https://proceedings.mlr.press/v37/xiao15.html) (feature selection) ·
[IEEE S&P 2018](https://doi.org/10.1109/SP.2018.00057) (regression) ·
[ACM Computing Surveys 2023](https://doi.org/10.1145/3585385) (Wild Patterns Reloaded) ·
[IEEE Computer 2024](https://doi.org/10.1109/MC.2023.3299572) (are we there yet?)

**Large language models and generative AI:**
[AAAI 2026](https://doi.org/10.1609/aaai.v40i39.40551) (multi-directional refusal suppression) ·
[NeurIPS 2026](https://arxiv.org/abs/2605.21706) (latent-space attacks for refusal evasion) ·
[ICLR 2027](https://openreview.net/forum?id=ubGoqn6MUd) (differentially private BPE tokenizers) ·
[arXiv 2025](https://arxiv.org/abs/2510.08604) (LatentBreak) ·
[CVIU 2027](https://doi.org/10.1016/j.cviu.2026.105002) (RAID)

## Robustness evaluation and defenses

Many robustness claims do not hold because the attack used to test the model silently failed. We work on making evaluations reliable, with indicators that detect when an attack is failing, benchmarks that compare attacks fairly, and open-source libraries to run them. On the defense side, we study models that reject anomalous inputs, training procedures that keep robustness when a model is updated, and pruning methods that preserve it. This line extends to reliability beyond attacks: detecting out-of-distribution inputs, learning continually without forgetting, and quantifying uncertainty.

**Evaluation and benchmarks:**
[NeurIPS 2022](https://doi.org/10.52202/068431-1676) (Indicators of Attack Failure) ·
[AAAI 2025](https://doi.org/10.1609/aaai.v39i3.32263) (AttackBench) ·
[NeurIPS 2025](https://openreview.net/forum?id=uT0A1pjBqu) (TransferBench) ·
[Pattern Recognition 2023](https://doi.org/10.1016/j.patcog.2022.109064) (ImageNet-Patch)

**Defenses and robust learning:**
[TPAMI 2022](https://doi.org/10.1109/TPAMI.2021.3137564) (domain knowledge against adversarial attacks) ·
[TPAMI 2025](https://doi.org/10.1109/TPAMI.2025.3573237) (robustness-congruent adversarial training) ·
[Pattern Recognition 2025](https://doi.org/10.1016/j.patcog.2025.111788) (adversarial pruning)

**Out-of-distribution detection and continual learning:**
[IJCV 2026](https://doi.org/10.1007/s11263-026-03115-4) (out-of-distribution detection for continual learning) ·
[Pattern Recognition 2026](https://doi.org/10.1016/j.patcog.2025.112441) (buffer-free class-incremental learning) ·
[TMLR 2026](https://openreview.net/forum?id=KyzMlMtQX6) (PROACT, a defense against forgetting attacks)

## AI security in the real world

Security applications are where this research started and where it is tested, because the attacker there is real and adapts. We build and attack learning-based detectors for Android and Windows malware, malicious documents, phishing pages and web attacks, and study how to keep them working as data changes over time. Earlier work covered image spam filtering and spoofing attacks on biometric systems. With colleagues from industry and other disciplines, we also study how organizations perceive and handle these threats, and which incidents actually happen.

**Cybersecurity applications:**
[TDSC 2019](https://doi.org/10.1109/TDSC.2017.2700270) (secure Android malware detection) ·
[ACM TOPS 2021](https://doi.org/10.1145/3473039) (Adversarial EXEmples) ·
[TIFS 2024](https://doi.org/10.1109/TIFS.2024.3409083) (Nebula) ·
[Commun. ACM 2024](https://doi.org/10.1145/3655635) (ML in computer security is difficult to fix) ·
[TIFS 2025](https://doi.org/10.1109/TIFS.2025.3583234) (ModSec-AdvLearn) ·
[TIFS 2026](https://doi.org/10.1109/TIFS.2026.3734783) (EXE-Bench) ·
[TPAMI 2017](https://doi.org/10.1109/tpami.2016.2558154) (presentation attacks on multibiometric systems)

**Industry and practice:**
[SOUPS 2022](https://www.usenix.org/conference/soups2022/presentation/bieringer) (practitioners' mental models) ·
[TIFS 2023](https://doi.org/10.1109/TIFS.2023.3251842) (ML security in industry) ·
[Computers & Security 2023](https://doi.org/10.1016/j.cose.2022.103006) (offensive AI) ·
[AAAI/IAAI 2024](https://doi.org/10.1609/aaai.v38i21.30347) (AI security incidents and best practices)
