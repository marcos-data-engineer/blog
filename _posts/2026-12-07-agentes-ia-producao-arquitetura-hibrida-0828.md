---
title: "AI Agents in Production: Hybrid Architecture and Governance"
slug: agentes-ia-producao-arquitetura-hibrida
date: 2026-12-07 08:25:00 -0300
categories: [Data Architecture, Artificial Intelligence]
tags: [data-engineering, ai-agents, hybrid-architecture, deterministic-validation, ai-governance, human-in-the-loop]
description: "How to design AI agents in production by separating probabilistic extraction, Pydantic contracts, external confidence via logprobs, and governance."
author: marcos
published: true
hidden: true
sitemap: false
mermaid: true
image:
  path: /assets/img/posts/agentes-ia-producao-arquitetura-hibrida/cover.jpg
  alt: "Conceptual diagram in dark theme illustrating the separation between probabilistic inference and deterministic validation"
---

In an accounts payable pipeline with 15,000 monthly PDF invoices, a 1.5% error rate in reading net values generates 225 incorrect entries per month. When a single language model is given autonomy to read the document, apply tax rules, and trigger the ERP API, OCR failures, line breaks, and arithmetic errors accumulate without a barrier. In data engineering, predictability depends on isolating probabilistic inference from deterministic decision-making.

## The Boundary Between Assistance and Operational Autonomy

<figure>
  <img src="{{ '/assets/img/posts/agentes-ia-producao-arquitetura-hibrida/figura1.jpg' | relative_url }}" alt="Separation between assistance with human supervision and operational autonomy in AI systems">
  <figcaption>Source: <a href="https://pollinations.ai" target="_blank" rel="noopener noreferrer">Pollinations.ai (AI-generated image)</a></figcaption>
</figure>

Before choosing a model, the team needs to define how much authority each step has without human intervention. According to the [MIT Technology Review analysis on the two complementary modes of AI work](https://www.technologyreview.com/2026/12/03/1148908/building-for-two-complementary-modes-of-ai-work/), the criterion is objective: evaluate whether keeping a human in the loop improves the final result. The separation between **assistance** (the model prepares inputs and accelerates decisions) and **autonomy** (the system executes end-to-end actions within strict limits) defines the service topology.

Operational error occurs when heterogeneous tasks are collapsed into a single generalist agent. LLMs deliver real gains in entity extraction from variable layouts and semantic classification. However, delegating exact decimal calculations, duplicate checking in a relational database, and validation of the response itself to the same model multiplies the compound error: four autonomous steps with 95% individual accuracy result in about 81.4% combined reliability.

The hybrid architecture divides the flow into disjoint stages. The probabilistic layer reads unstructured text and fills a typed contract; decisions with side effects (approve, block, or escalate) remain in deterministic, versioned, and testable code.

## Case Study: PDF Invoice Extraction and Validation

<figure>
  <img src="{{ '/assets/img/posts/agentes-ia-producao-arquitetura-hibrida/figura2.jpg' | relative_url }}" alt="Hybrid pipeline for PDF invoice extraction with typed contract and deterministic routing">
  <figcaption>Source: <a href="https://pollinations.ai" target="_blank" rel="noopener noreferrer">Pollinations.ai (AI-generated image)</a></figcaption>
</figure>

In a PDF invoice ingestion service with distinct layouts, the model never writes to the ERP. It receives the extracted text and returns a Pydantic object anchoring each value to a literal snippet (`source_span`).

Two rules are mandatory: (1) the `BaseModel` filled by the LLM **never** includes self-declared confidence; calibrated confidence comes externally from the `logprobs` and enters as a separate argument in the router; (2) because PDFs contain irregular line breaks and spacing, `source_span` is validated after whitespace normalization (`re.sub(r"\s+", " ", text)`).

```python
import re
from decimal import Decimal
from typing import Callable, Literal
from pydantic import BaseModel, Field, ValidationError


class InvoiceItem(BaseModel):
    description: str
    amount: Decimal = Field(..., gt=0)
    source_span: str = Field(..., min_length=3, description="Literal snippet from PDF")


class ExtractedInvoice(BaseModel):
    invoice_id: str
    vendor_tax_id: str = Field(..., pattern=r"^\d{14}$")
    total_amount: Decimal = Field(..., gt=0)
    total_source_span: str = Field(..., min_length=3)
    items: list[InvoiceItem] = Field(..., min_length=1)


def normalize_ws(text: str) -> str:
    return re.sub(r"\s+", " ", text).strip()
```

def extract_with_retry(
    raw_pdf_text: str,
    call_llm: Callable[[str], tuple[str, float]],
    max_retries: int = 2,
) -> tuple[ExtractedInvoice, float]:
    prompt = f"Extract the invoice data in strict JSON:\n{raw_pdf_text}"
    last_error: ValidationError | None = None

    for attempt in range(max_retries + 1):
        raw_json, calibrated_confidence = call_llm(prompt)
        try:
            invoice = ExtractedInvoice.model_validate_json(raw_json)
            return invoice, calibrated_confidence
        except ValidationError as exc:
            last_error = exc
            if attempt == max_retries:
                break
            prompt = (
                f"Correct the previous JSON based on this schema error:\n"
                f"{exc.json()}\nOriginal document:\n{raw_pdf_text}"
            )

    raise RuntimeError(f"Extraction failed after {max_retries} retries: {last_error}")


def route_invoice(
    inv: ExtractedInvoice,
    raw_pdf_text: str,
    duplicate_ids: set[str],
    calibrated_confidence: float,
) -> Literal["APPROVE", "HITL_REVIEW", "BLOCK"]:
    if inv.invoice_id in duplicate_ids:
        return "BLOCK"

    items_sum = sum((item.amount for item in inv.items), Decimal("0"))
    if abs(items_sum - inv.total_amount) > Decimal("0.01"):
        return "HITL_REVIEW"

    norm_pdf = normalize_ws(raw_pdf_text)
    if normalize_ws(inv.total_source_span) not in norm_pdf:
        return "HITL_REVIEW"
    if any(normalize_ws(item.source_span) not in norm_pdf for item in inv.items):
        return "HITL_REVIEW"

    if calibrated_confidence < 0.92:
        return "HITL_REVIEW"
    return "APPROVE"

The control operates on three barriers before any production write:

1. **Structural validation with limited retry:** Type failures (`Decimal`) or CNPJ (`pattern`) trigger a maximum of 2 attempts by injecting the serialized `ValidationError`; beyond that, the job goes to the exception queue.
2. **Normalized anchoring:** `total_source_span` and the `source_span` of each item must exist in the normalized PDF text, blocking invented values.
3. **Deterministic routing:** Duplication generates `BLOCK`; divergence greater than R$ 0.01 or `calibrated_confidence` below `0.92` routes to `HITL_REVIEW`.

```mermaid
flowchart LR
    A[Invoice PDF] --> B[LLM Extractor with Schema]
    B --> C{Pydantic Validation}
    C -- ValidationError up to 2x --> D[Retry with Injected Error]
    D --> B
    C -- Valid + Logprobs --> E{Deterministic Check}
    E -- Duplicated --> F[BLOCK]
    E -- Sum/Evidence/Confidence --> G[HITL Queue]
    E -- Consistent and Conf >= 0.92 --> H[Automatic Approval]
```

## Production trade-offs, calibration, and governance in the blueprint

<figure>
  <img src="{{ '/assets/img/posts/agentes-ia-producao-arquitetura-hibrida/figura3.jpg' | relative_url }}" alt="Governance layer, latency metrics, and audit trail in scaled AI systems">
  <figcaption>Source: <a href="https://pollinations.ai" target="_blank" rel="noopener noreferrer">Pollinations.ai (AI-generated image)</a></figcaption>
</figure>

Strict validation brings costs in latency, computation, and human operation that must be accounted for from the initial design. In [MIT Technology Review's analysis on AI governance at scale](https://www.technologyreview.com/2026/12/03/1148873/rethinking-governance-for-ai-at-scale/), it is highlighted that AI systems become trustworthy when operational controls are born in the architecture's *blueprint*, not as patches after incidents.

| Mechanism | Primary Benefit | Operational Cost | Recommended Mitigation |
| :--- | :--- | :--- | :--- |
| Constrained decoding | Ensures valid JSON | Increases initial latency | Grammar caching |
| Automatic retries | Recovers from transient errors | Increases token consumption | Limit to 2 attempts |
| External confidence | Calibrates real risk | Requires labeled base | Regression on logprobs |
| HITL Review | Blocks critical errors | Analyst hourly cost | Threshold routing |

Constrained decoding adds between 30 ms and 180 ms to the first generation without grammar caching, but it avoids full retries that cost 1.5x to 3x more tokens. External calibration requires rigor: asking the model for its own confidence in the JSON artificially concentrates scores between `0.90` and `0.99`. In production, combine average `logprobs` of critical tokens, deterministic acceptance rate, and periodic recalibration (Platt scaling or isotonic regression) on an audited sample.

To maintain continuous auditing without blocking the product, every execution persists a minimum log before any side effects:

```json
{
  "trace_id": "inv-20261207-9f4a21",
  "prompt_version": "invoice-extract-v2.4",
  "model_id": "qwen2.5-coder-14b-instruct",
  "schema_version": "ExtractedInvoice-1.4",
  "deterministic_check": "PASS",
  "hitl_reason": null
}
```

These six fields allow tracking regressions when switching models, measuring which rule generates the most human escalation, and proving traceability during audits.

## Architectural Checklist for Productionizing Agents

Before promoting an LLM flow to real traffic, validate six criteria:

1. **Scoped Authority:** Classify each step as assistance or autonomy, listing prohibited actions without human review.
2. **Contract Without Self-Classification:** `BaseModel` contains only data and `source_span`, never confidence generated by the LLM.
3. **Normalized Evidence:** Validate `source_span` after normalizing whitespace and execute sums using `Decimal`.
4. **Retry Budget:** Inject `ValidationError`, limit to 2 attempts, and send persistent failures to the exception queue.
5. **Active External Calibration:** Route automatic approval via `logprobs` calibrated against a labeled base.
6. **Synchronous Audit Trail:** Log 6 fields before any transactional call to ERP systems or APIs.

## 📚 References and Recommended Reading

- [Building for two complementary modes of AI work — MIT Technology Review](https://www.technologyreview.com/2026/12/03/1148908/building-for-two-complementary-modes-of-ai-work/)
- [Rethinking governance for AI at scale — MIT Technology Review](https://www.technologyreview.com/2026/12/03/1148873/rethinking-governance-for-ai-at-scale/)
