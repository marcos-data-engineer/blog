---
layout: post
title: "Human-in-the-Loop in Practice: Structured Outputs and Rules"
slug: human-in-the-loop-structured-outputs-validacao-deterministica
date: 2026-12-05 10:25:00 -0300
categories: [Artificial Intelligence, Data Architecture]
tags: [artificial-intelligence, human-in-the-loop, structured-outputs, ai-agents, data-architecture, python]
description: "Technical guide to building reliable AI workflows by combining Structured Outputs, deterministic validation in Python, and human exception queues."
lang: pt-BR
author: marcos
image:
  path: /assets/img/posts/human-in-the-loop-structured-outputs-validacao-deterministica/cover.jpg
  alt: "Human-in-the-Loop in Practice: Structured Outputs and Rules"
published: true
hidden: true
sitemap: false
---

<p class="text-center text-muted mb-4"><small><em>Cover Image: Human-in-the-Loop in Practice: Structured Outputs and Rules. (Credit: <a href="{{ '/assets/img/posts/human-in-the-loop-structured-outputs-validacao-deterministica/cover.jpg' | relative_url }}" target="_blank" rel="noopener">Pollinations.ai (AI-generated image)</a>)</em></small></p>

> "To decide how much authority to grant an AI system, first ask if having a human in the loop truly improves the outcome." — *MIT Technology Review*

Gartner projects that artificial intelligence systems will resolve **80% of common customer service calls by 2029**, according to a recent analysis published by *MIT Technology Review*. The number is striking, but it hides the real engineering problem: the other 20%—precisely the ambiguous, financially high-risk, or out-of-standard cases—concentrate almost all the production error cost.

Allowing a Large Language Model (LLM) to decide alone in these scenarios generates silent failures. Conversely, requiring an analyst to review 100% of the outputs destroys the gain in scale. The architectural solution that works in production combines three complementary layers: **Structured Outputs** (data contract), **deterministic validation** (business rules in code), and **Human-in-the-Loop (HITL) by exception**.

## The Problem with Free Text in Data Pipelines

When an agent returns free text in Markdown or JSON without a rigid schema, the pipeline is exposed to three classes of failure:

1. **Format Drift:** missing fields, dates in inconsistent formats, or numbers returned as strings.
2. **Plausible Hallucination:** the model fills in a convincing value for a field that did not exist in the original document.
3. **Poorly Calibrated Human Review:** without objective confidence metrics or cut-off rules, the team over-reviews trivial items and misses critical ones.

As *MIT Technology Review* highlights in its article on AI governance at scale (*Rethinking governance for AI at scale*), effective operational controls are not added as a patch after deployment—they must be born into the architecture's blueprint.

## Minimum End-to-End Architecture

Instead of treating the LLM as an autonomous black box, design the flow as a hybrid pipeline where the model executes only the probabilistic step (extraction or classification) and deterministic code decides the record's destination:

```text
[Document / Event]
        │
        ▼
[1. Deterministic Parser / OCR]
        │  (clean text + metadata)
        ▼
[2. LLM with Structured Outputs (JSON Schema / Pydantic)]
        │  (typed payload + confidence_score + evidence)
        ▼
[3. Deterministic Rules Engine (Python / SQL)]
        ├── Passes rules + confidence >= threshold ──► [Automatic Execution]
        └── Fails rule or confidence < threshold  ──► [HITL Queue (Human Review)]
```

<figure class="my-4 text-center">
  <img src="/assets/img/posts/human-in-the-loop-structured-outputs-validacao-deterministica/figura1.jpg" alt="Hybrid flow with deterministic validation and human review by exception" class="img-fluid rounded shadow-sm">
  <figcaption class="mt-2 text-muted"><small><em>Hybrid architecture: the LLM structures the data, the code validates the rules, and the human acts only on exceptions. (Credits: <a href="https://unsplash.com/photos/photo-1558494949-ef010cbdcc31" target="_blank" rel="noopener">Photo by Taylor Vick on Unsplash</a>)</em></small></figcaption>
</figure>

### Responsibility Matrix by Layer

| Pipeline Stage | Ideal Engine | Human Role |
|---|---|---|
| Extract fields from PDF, email, or ticket | LLM with Structured Outputs | None in execution; defines the schema |
| CNPJ check, item summation, authority limits | Deterministic Code (Python / SQL) | None; maintains unit tests |
| Cases with low confidence or rule conflict | Exception Queue (HITL) | Approves, corrects, and feeds evaluation dataset |
| Drift auditing and threshold recalibration | Observability + sampling (5%–10%) | Reviews weekly sample and adjusts rules |

## Practical Implementation in Python (Pydantic + Routing)

Below is a lean pattern illustrating how to separate the LLM's structured contract from deterministic validation and the human exception queue:

```python
from typing import Literal
from pydantic import BaseModel, Field

class InvoiceExtraction(BaseModel):
    invoice_id: str = Field(..., min_length=4)
    supplier_tax_id: str
    total_amount: float = Field(..., gt=0)
    line_items_sum: float = Field(..., gt=0)
    confidence_score: float = Field(..., ge=0.0, le=1.0)
    evidence_snippet: str

Decision = Literal["AUTO_APPROVE", "HUMAN_REVIEW"]

def route_invoice(payload: InvoiceExtraction, max_auto_amount: float = 5000.0) -> tuple[Decision, list[str]]:
    reasons: list[str] = []

    # 1. Deterministic mathematical consistency rule
    if abs(payload.total_amount - payload.line_items_sum) > 0.01:
        reasons.append("Discrepancy between invoice total and sum of items")

    # 2. Financial threshold rule
    if payload.total_amount > max_auto_amount:
        reasons.append(f"Amount exceeds automatic threshold ({max_auto_amount})")

    # 3. Objective cutoff by model confidence
    if payload.confidence_score < 0.85:
        reasons.append(f"Confidence below threshold ({payload.confidence_score:.2f})")

    if reasons:
        return "HUMAN_REVIEW", reasons
    return "AUTO_APPROVE", []
```

Note three details that make a difference in production:

- **`evidence_snippet` field:** forces the model to cite the exact snippet from the document where it extracted the value. This drastically reduces verification time when the record lands in the human queue.
- **Mathematical validation outside the LLM:** language models are poor at reliable arithmetic; checking `total_amount` against `line_items_sum` in Python costs microseconds and eliminates an entire class of errors.
- **Explicit reasons (`reasons`):** the human reviewer doesn't just receive a generic alert, but exactly which rule triggered the exception.

## Real Trade-offs You Need to Measure

No hybrid architecture is free. Before putting a HITL flow into production, monitor four indicators:

1. **Human Escalation Rate:** If more than 25%–30% of records fall into the manual queue, the *threshold* is too conservative, or the prompt/parser needs adjustment. The practical goal is to keep human rework below 10% in mature workflows.
2. **End-to-End Latency:** Structured Outputs with highly nested schemas increase generation time and the chance of *retry* due to schema violations. Prefer flat and objective schemas.
3. **Human Queue Bottleneck:** A HITL without an SLA becomes an infinite queue. Define priorities (e.g., high financial risk first) and a clear *fallback* when no one reviews within the deadline.
4. **Confidence Calibration:** The `confidence_score` self-declared by an LLM tends to be overly optimistic. Always validate the threshold against a real labeled set (golden set) and combine it with deterministic checks.

## Conclusion

Building reliable AI systems does not require waiting for perfect models. It requires treating the LLM as a probabilistic component surrounded by typed contracts (`Structured Outputs`), business invariants in deterministic code, and human intervention concentrated only where the error has real cost.

When this division is clear from the architecture design, automation gains scale without losing governance—and every correction made by a human in the exception queue becomes structured data to harden the rules and improve the pipeline in the next cycle.

---

### References

- [Building for two complementary modes of AI work — MIT Technology Review](https://www.technologyreview.com/2026/12/03/1148908/building-for-two-complementary-modes-of-ai-work/)
- [Rethinking governance for AI at scale — MIT Technology Review](https://www.technologyreview.com/2026/12/03/1148873/rethinking-governance-for-ai-at-scale/)
