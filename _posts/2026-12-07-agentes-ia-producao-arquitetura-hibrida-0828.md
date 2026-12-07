---
title: "Agentes de IA em Produção: Arquitetura Híbrida e Governança"
slug: agentes-ia-producao-arquitetura-hibrida
date: 2026-12-07 08:25:00 -0300
categories: [Arquitetura de Dados, Inteligência Artificial]
tags: [engenharia-de-dados, agentes-de-ia, arquitetura-hibrida, validacao-deterministica, governanca-de-ia, human-in-the-loop]
description: "Como projetar agentes de IA em produção separando extração probabilística, contratos Pydantic, confiança externa via logprobs e governança."
author: marcos
published: true
hidden: true
sitemap: false
mermaid: true
image:
  path: /assets/img/posts/agentes-ia-producao-arquitetura-hibrida/cover.jpg
  alt: "Diagrama conceitual em tema escuro ilustrando separação entre inferência probabilística e validação determinística"
---

Em um pipeline de contas a pagar com 15.000 faturas mensais em PDF, uma taxa de erro de 1,5% na leitura de valores líquidos gera 225 lançamentos incorretos por mês. Quando um único modelo de linguagem recebe autonomia para ler o documento, aplicar regras fiscais e acionar a API do ERP, falhas de OCR, quebras de linha e erros aritméticos acumulam-se sem barreira. Em engenharia de dados, previsibilidade depende de isolar a inferência probabilística da decisão determinística.

## Fronteira entre assistência e autonomia operacional

<figure>
  <img src="{{ '/assets/img/posts/agentes-ia-producao-arquitetura-hibrida/figura1.jpg' | relative_url }}" alt="Separação entre assistência com supervisão humana e autonomia operacional em sistemas de IA">
  <figcaption>Fonte: <a href="https://pollinations.ai" target="_blank" rel="noopener noreferrer">Pollinations.ai (imagem gerada por IA)</a></figcaption>
</figure>

Antes de escolher um modelo, o time precisa definir quanta autoridade cada etapa exerce sem intervenção humana. Em análise da [MIT Technology Review sobre os dois modos complementares de trabalho com IA](https://www.technologyreview.com/2026/12/03/1148908/building-for-two-complementary-modes-of-ai-work/), o critério é objetivo: avaliar se manter um humano no circuito melhora o resultado final. A separação entre **assistência** (o modelo prepara insumos e acelera decisões) e **autonomia** (o sistema executa ações ponta a ponta dentro de limites estritos) define a topologia do serviço.

O erro operacional ocorre ao colapsar tarefas heterogêneas em um único agente generalista. LLMs entregam ganho real na extração de entidades em layouts variáveis e na classificação semântica. Porém, delegar ao mesmo modelo cálculos decimais exatos, checagem de duplicidade em banco relacional e validação da própria resposta multiplica o erro composto: quatro etapas autônomas com 95% de acerto individual resultam em cerca de 81,4% de confiabilidade combinada.

A arquitetura híbrida divide o fluxo em estágios disjuntos. A camada probabilística lê texto não estruturado e preenche um contrato tipado; decisões com efeito colateral (aprovar, bloquear ou escalar) ficam em código determinístico, versionado e testável.

## Estudo de caso: extração e validação de faturas em PDF

<figure>
  <img src="{{ '/assets/img/posts/agentes-ia-producao-arquitetura-hibrida/figura2.jpg' | relative_url }}" alt="Pipeline híbrido de extração de faturas em PDF com contrato tipado e roteamento determinístico">
  <figcaption>Fonte: <a href="https://pollinations.ai" target="_blank" rel="noopener noreferrer">Pollinations.ai (imagem gerada por IA)</a></figcaption>
</figure>

Em um serviço de ingestão de faturas em PDF com layouts distintos, o modelo nunca escreve no ERP. Ele recebe o texto extraído e devolve um objeto Pydantic ancorando cada valor em um trecho literal (`source_span`).

Duas regras são obrigatórias: (1) o `BaseModel` preenchido pelo LLM **nunca** inclui confiança autodeclarada; a confiança calibrada vem externamente dos `logprobs` e entra como argumento separado no roteador; (2) como PDFs contêm quebras de linha e espaços irregulares, `source_span` é validado após normalização de whitespace (`re.sub(r"\s+", " ", text)`).

```python
import re
from decimal import Decimal
from typing import Callable, Literal
from pydantic import BaseModel, Field, ValidationError


class InvoiceItem(BaseModel):
    description: str
    amount: Decimal = Field(..., gt=0)
    source_span: str = Field(..., min_length=3, description="Trecho literal no PDF")


class ExtractedInvoice(BaseModel):
    invoice_id: str
    vendor_tax_id: str = Field(..., pattern=r"^\d{14}$")
    total_amount: Decimal = Field(..., gt=0)
    total_source_span: str = Field(..., min_length=3)
    items: list[InvoiceItem] = Field(..., min_length=1)


def normalize_ws(text: str) -> str:
    return re.sub(r"\s+", " ", text).strip()


def extract_with_retry(
    raw_pdf_text: str,
    call_llm: Callable[[str], tuple[str, float]],
    max_retries: int = 2,
) -> tuple[ExtractedInvoice, float]:
    prompt = f"Extraia os dados da fatura em JSON estrito:\n{raw_pdf_text}"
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
                f"Corrija o JSON anterior com base neste erro de schema:\n"
                f"{exc.json()}\nDocumento original:\n{raw_pdf_text}"
            )

    raise RuntimeError(f"Extração falhou após {max_retries} retries: {last_error}")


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
```

O controle opera em três barreiras antes de qualquer escrita em produção:

1. **Validação estrutural com retry limitado:** falhas de tipo (`Decimal`) ou CNPJ (`pattern`) disparam no máximo 2 tentativas injetando o `ValidationError` serializado; acima disso, o job vai para fila de exceção.
2. **Ancoragem normalizada:** `total_source_span` e o `source_span` de cada item precisam existir no texto normalizado do PDF, barrando valores inventados.
3. **Roteamento determinístico:** duplicidade gera `BLOCK`; divergência acima de R$ 0,01 ou `calibrated_confidence` abaixo de `0.92` desvia para `HITL_REVIEW`.

```mermaid
flowchart LR
    A[PDF da Fatura] --> B[Extrator LLM com Schema]
    B --> C{Validação Pydantic}
    C -- ValidationError até 2x --> D[Retry com Erro Injetado]
    D --> B
    C -- Válido + Logprobs --> E{Checagem Determinística}
    E -- Duplicado --> F[BLOCK]
    E -- Soma/Evidência/Confiança --> G[Fila HITL]
    E -- Consistente e Conf >= 0.92 --> H[Aprovação Automática]
```

## Trade-offs de produção, calibração e governança no blueprint

<figure>
  <img src="{{ '/assets/img/posts/agentes-ia-producao-arquitetura-hibrida/figura3.jpg' | relative_url }}" alt="Camada de governança, métricas de latência e trilha de auditoria em sistemas de IA em escala">
  <figcaption>Fonte: <a href="https://pollinations.ai" target="_blank" rel="noopener noreferrer">Pollinations.ai (imagem gerada por IA)</a></figcaption>
</figure>

Validação estrita traz custos de latência, computação e operação humana que entram na conta desde o desenho inicial. Em [análise da MIT Technology Review sobre governança de IA em escala](https://www.technologyreview.com/2026/12/03/1148873/rethinking-governance-for-ai-at-scale/), destaca-se que sistemas de IA tornam-se confiáveis quando os controles operacionais nascem no *blueprint* da arquitetura, e não como remendos após incidentes.

| Mecanismo | Benefício Principal | Custo Operacional | Mitigação Recomendada |
| :--- | :--- | :--- | :--- |
| Constrained decoding | Garante JSON válido | Aumenta latência inicial | Cache de gramática |
| Retries automáticos | Recupera erros pontuais | Eleva consumo tokens | Limite de 2 tentativas |
| Confiança externa | Calibra risco real | Exige base rotulada | Regressão sobre logprobs |
| Revisão HITL | Bloqueia erro crítico | Custo hora analista | Roteamento por limiar |

Constrained decoding adiciona entre 30 ms e 180 ms na primeira geração sem cache de gramática, mas evita retries completos que custam de 1,5x a 3x mais tokens. Já a calibração externa exige rigor: pedir ao modelo sua própria confiança no JSON concentra scores artificialmente entre `0.90` e `0.99`. Em produção, combine `logprobs` médios dos tokens críticos, taxa de aprovação determinística e recalibração periódica (Platt scaling ou regressão isotônica) sobre amostra auditada.

Para manter auditoria contínua sem travar o produto, toda execução persiste um registro mínimo antes de qualquer efeito colateral:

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

Esses seis campos permitem rastrear regressões ao trocar de modelo, medir qual regra mais gera escalonamento humano e comprovar rastreabilidade em auditorias.

## Checklist arquitetural para colocar agentes em produção

Antes de promover um fluxo com LLM para tráfego real, valide seis critérios:

1. **Autoridade delimitada:** classifique cada etapa como assistência ou autonomia, listando ações proibidas sem revisão humana.
2. **Contrato sem autoclassificação:** `BaseModel` contém apenas dados e `source_span`, nunca confiança gerada pelo LLM.
3. **Evidência normalizada:** valide `source_span` após normalizar whitespace e execute somas em `Decimal`.
4. **Orçamento de retries:** injete `ValidationError`, limite a 2 tentativas e envie falhas persistentes para fila de exceção.
5. **Calibração externa ativa:** roteie aprovação automática via `logprobs` calibrados contra base rotulada.
6. **Trilha de auditoria síncrona:** grave o registro de 6 campos antes de qualquer chamada transacional a ERPs ou APIs.

## 📚 Referências e Leituras Recomendadas

- [Building for two complementary modes of AI work — MIT Technology Review](https://www.technologyreview.com/2026/12/03/1148908/building-for-two-complementary-modes-of-ai-work/)
- [Rethinking governance for AI at scale — MIT Technology Review](https://www.technologyreview.com/2026/12/03/1148873/rethinking-governance-for-ai-at-scale/)
