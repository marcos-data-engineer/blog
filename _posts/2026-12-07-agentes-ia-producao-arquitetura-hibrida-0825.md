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

Em um pipeline corporativo de contas a pagar com 15.000 faturas mensais em PDF, uma taxa de erro de 1,5% na leitura de valores líquidos representa 225 lançamentos incorretos por mês. Quando um único modelo de linguagem recebe autonomia para interpretar o documento, aplicar regras fiscais e disparar a API do ERP, falhas silenciosas de OCR, quebras de linha inesperadas e erros aritméticos acumulam-se sem barreira técnica. Em sistemas distribuídos e engenharia de dados, previsibilidade operacional depende de isolar a camada probabilística da camada de decisão determinística.

## Fronteira entre assistência e autonomia operacional

<figure>
  <img src="{{ '/assets/img/posts/agentes-ia-producao-arquitetura-hibrida/figura1.jpg' | relative_url }}" alt="Separação entre assistência com supervisão humana e autonomia operacional em sistemas de IA">
  <figcaption>Fonte: <a href="https://pollinations.ai" target="_blank" rel="noopener noreferrer">Pollinations.ai (imagem gerada por IA)</a></figcaption>
</figure>

Antes de escolher um modelo ou escrever o primeiro prompt, o time de engenharia precisa definir quanta autoridade cada etapa do fluxo pode exercer sem intervenção humana. Em análise publicada pela [MIT Technology Review sobre os dois modos complementares de trabalho com IA](https://www.technologyreview.com/2026/12/03/1148908/building-for-two-complementary-modes-of-ai-work/), o critério central é pragmático: avaliar objetivamente se manter um humano no circuito melhora o resultado final da tarefa. A distinção entre **assistência** (o modelo prepara insumos, classifica exceções e acelera a decisão) e **autonomia** (o sistema executa ações ponta a ponta dentro de limites estritos) define toda a topologia do serviço.

O problema surge quando fluxos heterogêneos são colapsados em um único agente generalista. Modelos de linguagem operam por distribuição de probabilidade sobre tokens; eles entregam alto ganho na extração de entidades em layouts não padronizados e na classificação semântica de intenções. Contudo, delegar ao mesmo modelo cálculos decimais exatos, checagem de duplicidade em banco relacional, aplicação de alçadas de aprovação e validação da própria resposta multiplica o risco de erro composto. Se um fluxo encadeia quatro etapas autônomas com 95% de acerto individual, a confiabilidade combinada cai para cerca de 81,4%.

A arquitetura híbrida resolve essa degradação dividindo o processamento em estágios com responsabilidades disjuntas. A inferência probabilística fica confinada à leitura de texto não estruturado e ao preenchimento de um contrato tipado. Todas as decisões com efeito colateral (aprovar pagamento, bloquear duplicidade ou abrir chamado de revisão) permanecem em código determinístico, versionado e coberto por testes unitários.

## Estudo de caso: extração e validação de faturas em PDF

<figure>
  <img src="{{ '/assets/img/posts/agentes-ia-producao-arquitetura-hibrida/figura2.jpg' | relative_url }}" alt="Pipeline híbrido de extração de faturas em PDF com contrato tipado e roteamento determinístico">
  <figcaption>Fonte: <a href="https://pollinations.ai" target="_blank" rel="noopener noreferrer">Pollinations.ai (imagem gerada por IA)</a></figcaption>
</figure>

Considere um serviço de ingestão que processa faturas e notas fiscais em PDF de centenas de fornecedores com layouts distintos. O modelo de linguagem nunca escreve no ERP nem calcula a aprovação final. Ele recebe o texto extraído do PDF e precisa devolver um objeto compatível com um schema Pydantic rigoroso, ancorando cada valor extraído em um trecho literal do documento (`source_span`).

Dois detalhes de engenharia são inegociáveis nesse contrato. Primeiro, o schema `BaseModel` preenchido pelo LLM **nunca** deve conter um campo de confiança autodeclarada; a confiança calibrada precisa ser calculada externamente a partir dos `logprobs` da inferência e passada como argumento separado para a função de roteamento. Segundo, o texto extraído de PDFs frequentemente contém quebras de linha, tabulações e múltiplos espaços irregulares, portanto a verificação de `source_span` exige normalização prévia de whitespace (`re.sub(r"\s+", " ", text)`) antes da comparação literal.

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

O fluxo de controle garante três barreiras independentes antes de qualquer escrita em produção:

1. **Validação estrutural com retry limitado:** falhas de tipo (`Decimal`), formato de CNPJ (`pattern`) ou ausência de itens disparam no máximo 2 tentativas de autocorreção injetando o `ValidationError` serializado. Acima disso, o job falha de forma explícita e segue para fila de exceção.
2. **Ancoragem normalizada por evidência:** tanto `total_source_span` quanto o `source_span` de cada item precisam existir no texto normalizado do PDF, bloqueando números inventados pelo modelo.
3. **Roteamento determinístico com confiança externa:** duplicidade gera `BLOCK` imediato; divergência aritmética acima de R$ 0,01 ou `calibrated_confidence` abaixo de `0.92` desvia o documento para revisão humana (`HITL_REVIEW`).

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

Endurecer o contrato de saída introduz custos mensuráveis de latência, computação e operação humana que precisam constar no orçamento do projeto desde o desenho inicial. Em [análise da MIT Technology Review sobre governança de IA em escala](https://www.technologyreview.com/2026/12/03/1148873/rethinking-governance-for-ai-at-scale/), destaca-se que sistemas de IA só atingem confiabilidade sustentável quando os controles operacionais nascem integrados ao *blueprint* da arquitetura, e não como camadas corretivas adicionadas após incidentes em produção.

| Mecanismo | Benefício Principal | Custo Operacional | Mitigação Recomendada |
| :--- | :--- | :--- | :--- |
| Constrained decoding | Garante JSON válido | Aumenta latência inicial | Cache de gramática |
| Retries automáticos | Recupera erros pontuais | Eleva consumo tokens | Limite de 2 tentativas |
| Confiança externa | Calibra risco real | Exige base rotulada | Regressão sobre logprobs |
| Revisão HITL | Bloqueia erro crítico | Custo hora analista | Roteamento por limiar |

Na prática, constrained decoding adiciona entre 30 ms e 180 ms de sobrecarga na primeira geração quando a gramática não está em cache, mas reduz drasticamente o volume de retries completos que custam de 1,5x a 3x mais tokens de entrada e saída. Já a calibração externa exige disciplina estatística: pedir ao modelo que escreva sua própria confiança no JSON gera scores concentrados artificialmente entre `0.90` e `0.99`. Em produção, a métrica confiável combina a probabilidade média dos tokens críticos (`logprobs`), a taxa histórica de aprovação nas regras determinísticas e uma recalibração periódica (ex.: Platt scaling ou regressão isotônica) sobre uma amostra auditada por analistas.

Para tornar a governança auditável sem travar a equipe de produto, cada execução do pipeline deve persistir um registro estruturado mínimo antes de liberar qualquer efeito colateral:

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

Esses seis campos (`trace_id`, `prompt_version`, `model_id`, `schema_version`, `deterministic_check` e `hitl_reason`) permitem detectar regressões imediatas ao atualizar um modelo ou prompt, calcular o custo exato de cada regra de escalonamento humano e provar a rastreabilidade completa de cada decisão automatizada perante auditorias internas.

## Checklist arquitetural para colocar agentes em produção

Antes de promover um fluxo baseado em LLM para tráfego real, valide objetivamente seis critérios:

1. **Autoridade delimitada:** o agente está classificado como assistência ou autonomia, com lista explícita de ações proibidas sem revisão humana.
2. **Contrato sem autoclassificação:** o schema `BaseModel` contém apenas dados extraídos e evidências (`source_span`), nunca scores de confiança gerados pelo próprio modelo.
3. **Evidência normalizada:** toda validação literal contra documentos passa por normalização de whitespace e checagem aritmética em `Decimal`.
4. **Orçamento de retries:** o loop de correção injeta `ValidationError`, limita-se a 2 tentativas e encaminha falhas persistentes para dead-letter queue ou fila HITL.
5. **Calibração externa ativa:** o limiar de aprovação automática usa `logprobs` calibrados contra um conjunto rotulado e revisado periodicamente.
6. **Trilha de auditoria persistida:** o log estruturado de 6 campos é gravado de forma síncrona antes de qualquer chamada transacional a ERPs ou APIs externas.

## 📚 Referências e Leituras Recomendadas

- [Building for two complementary modes of AI work — MIT Technology Review](https://www.technologyreview.com/2026/12/03/1148908/building-for-two-complementary-modes-of-ai-work/)
- [Rethinking governance for AI at scale — MIT Technology Review](https://www.technologyreview.com/2026/12/03/1148873/rethinking-governance-for-ai-at-scale/)
