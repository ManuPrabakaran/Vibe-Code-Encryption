# Vibe Code Encryption: Adversarial Semantic Misdirection of Codebases Against AI Agent Reconnaissance

This repository hosts the latest preprint of **Vibe Code Encryption (VCE)** — a framework for targeted semantic misdirection of LLM-based code-comprehension agents.

📄 **[Read the paper (PDF, 57 pages)](main.pdf)**

## Authors

- Shubhankar Tripathy, University of Massachusetts Amherst
- Manu Prabakaran, Rice University
- Luis Sanchez, University of California, Berkeley
- Viren Velacheri, Carnegie Mellon University

## Abstract

Vibe Code Encryption (VCE) is a framework for targeted semantic misdirection of LLM-based code-comprehension agents. Unlike classical obfuscation, VCE transforms source code so that unauthorized agents extract a plausible-but-incorrect interpretation of program functionality while preserving execution semantics for an admissible language subset. Authorized agents holding a cryptographic context key recover the true semantics in a deployment-realistic configuration.

The paper introduces three primary security notions on equal formal footing — Semantic Deception Security (label-level), Discrimination Separation (embedding-level), and Cascade Amplification (graph-level) — and establishes a bimodal capability gap: below a measurable capability ceiling C*, adversaries flip outputs toward a decoy domain (outright deception); above C*, adversaries retain label accuracy but suffer measurable discrimination-margin erosion.

Empirical evaluation on Claude Sonnet 4.6 and GPT-5.4 (n=55 paired sampling, Cohen's d in [-0.47, -0.76], Bonferroni-corrected) demonstrates the discrimination-erosion regime; pilot probes on smaller open-source models (Llama-3.3-70B, Llama-4 Scout, Kimi K2.6, phi-4-mini) suggest the deception regime.

## Citation

```bibtex
@misc{vce2026,
  title  = {Vibe Code Encryption: Adversarial Semantic Misdirection of Codebases Against AI Agent Reconnaissance},
  author = {Tripathy, Shubhankar and Prabakaran, Manu and Sanchez, Luis and Velacheri, Viren},
  year   = {2026}
}
```
