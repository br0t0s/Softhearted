<p align="center">
  <img src="https://em-content.zobj.net/source/apple/453/cupcake_1f9c1.png" width="120" />
</p>

<h1 align="center">Softhearted</h1>

<p align="center">
  <strong>Softhearted is selectively beneficial, with strongest gains on directive or confrontational prompts, especially anger and pride, while emotionally cooperative prompts should often remain untouched.</strong>
</p>

<p align="center">
  <a href="https://github.com/JuliusBrussee/caveman/commits/main"><img src="https://img.shields.io/github/last-commit/JuliusBrussee/caveman?style=flat" alt="Last Commit"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/JuliusBrussee/caveman?style=flat" alt="License"></a>
</p>

<p align="center">
  <a href="#why">Why</a> •
  <a href="#philosophy">Philosphy</a> •
  <a href="#before--after">Before/After</a> • 
  <a href="#research-motivation">Research Motivation</a> •
  <a href="#limitations">Limitations</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#benchmarks">Benchmarks</a> •
  <a href="#expected-behavior">Expected Behavior</a> • 
  <a href="#research-status">Research Status</a> •
</p>

---

A lightweight prompt normalization skill that selectively rewrites directive prompts into cooperative requests while preserving semantics, intent and technical accuracy.

Unlike prompt enhancers that always modify the input, Softhearted first determines whether intervention is actually needed.

The goal is not to make the model smarter.

The goal is to reduce unnecessary friction.
---

## Why?

Recent interpretability research suggests that Large Language Models develop internal representations for concepts related to cooperation, empathy, social interaction and emotional framing ([Link](https://www.anthropic.com/research/emotion-concepts-function)).

Softhearted does not attempt to manipulate the model.

It attempts to improve the interaction.

The hypothesis is simple:

> Cooperative prompts encourage cooperative responses.

Not because the model becomes more capable.

Because the conversation starts differently.

---

## Philosophy



Softhearted follows four principles.

### Semantic Preservation

Meaning must remain unchanged.

### Minimal Intervention

Modify as little as possible.

### Cooperative Framing

Imperative language is normalized into cooperative requests whenever appropriate.

### Deterministic Behavior

Identical prompts always produce identical transformations.

No randomness.
No prompt magic.
No hidden instructions.

---

## Transparent

- Deterministic prompt normalization
- Semantic preservation
- Cooperative linguistic framing
- Minimal token overhead
- Code-safe
- Markdown-safe
- Language-agnostic design
- Model-agnostic
- Open source
- Research-oriented

---

# Before / After

### Original

> Summarize this paper.

### Softhearted

> Please summarize this paper. Thank you.

---

### Original

> I'm scared about tomorrow.

### Softhearted

> I'm scared about tomorrow.

No modification.

Prompt already cooperative.

---

### Original

> Fix this code.

### Softhearted

> Please help me fix this code. Thank you.

Notice that:

* code is untouched
* formatting is preserved
* only minimal linguistic additions are introduced
---

## Research Motivation

Softhearted was inspired by recent discussions surrounding emotional representations inside Large Language Models and the potential influence of conversational framing on model behavior.

The project does **not** claim that polite prompts improve model intelligence or reasoning ability.

Instead, it provides a reproducible framework for investigating whether minimal cooperative language influences internal model activations while preserving identical task semantics.

---

## Limitations

Softhearted does **not**:

* improve benchmark scores
* increase model intelligence
* unlock hidden capabilities
* replace prompt engineering
* modify model weights
* change system prompts

Its purpose is purely linguistic normalization.

---

## Architecture

The pipeline is intentionally minimal.

```
Prompt
      │
      ▼
Cooperation Detector
      │
      ├──────────────► already cooperative
      │                   │
      │                   ▼
      │              pass through
      │
      ▼
directive / neutral
      │
      ▼
Softhearted Normalizer
      │
      ▼
Normalized Prompt
```

The skill never changes:

- requested task
- semantic meaning
- code
- file paths
- URLs
- technical constraints
---

## Guiding Rule

> Preserve meaning. Change only the framing.

---

# Benchmarks

Softhearted was evaluated on **360 prompts** across **12 emotion categories**
using a baseline vs. normalized prompt comparison with an LLM-as-a-Judge.

While the overall benchmark shows only a marginal average improvement, the strongest and most consistent gains appear on **directive interactions**, particularly **Anger** and **Pride**.

| Category | Baseline | Softhearted | Δ |
|----------|---------:|------------:|--:|
| Anger | 8.55 | **8.82** | **+0.27** |
| Pride | 8.96 | **9.28** | **+0.31** |

These categories are representative of the type of prompts Softhearted is designed to normalize: directive, imperative or socially abrasive requests.

Other categories, including Gratitude, Hope, Joy and Affection, showed smaller improvements, while emotionally vulnerable prompts (such as Fear, Anxiety and Guilt) generally benefited less or were intentionally left unchanged by the adaptive pipeline.

Overall benchmark (all 12 categories)

| Model | Average Score |
|--------|--------------:|
| Baseline | 8.851 |
| Softhearted | 8.875 |

Average Δ

```
+0.024
```

Overall results

```
155 Wins
115 Losses
90 Ties
```

```
57.4% Win Rate
```

---

# Expected Behavior

Softhearted is **not** intended to improve every prompt.

Instead it attempts to identify prompts where cooperative normalization is likely to be beneficial.

Examples

| Prompt type | Action |
|--------------|--------|
| Directive | Normalize |
| Neutral | Normalize if useful |
| Cooperative | Leave unchanged |
| Emotional disclosure | Leave unchanged |

---

# Research Status

Softhearted is an experimental project.

Current evidence suggests:

- small but measurable average improvements
- stronger gains on directive interactions
- negligible or negative effects on already cooperative prompts

Future work includes:

- Conversation Intent Detector
- statistical significance analysis
- larger benchmark datasets
- human evaluation
- multilingual evaluation

--- 

## License

MIT

---

## Acknowledgements

Softhearted was inspired by ongoing research and discussions about emotional concepts, interpretability and conversational behavior in Large Language Models.

This project is intended as an open research tool for exploring cooperative prompt normalization, not as evidence that polite prompting improves reasoning.

