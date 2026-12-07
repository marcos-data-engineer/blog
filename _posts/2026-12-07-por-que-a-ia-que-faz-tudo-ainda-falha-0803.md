---
title: "Agentes de IA em Produção: Por Que o Modelo Genérico Falha"
slug: por-que-a-ia-que-faz-tudo-ainda-falha
date: 2026-12-05 11:55:00 -0300
categories: [Arquitetura de Dados, Inteligência Artificial]
tags: [engenharia-de-dados, agentes-de-ia, arquitetura-hibrida, validacao-deterministica, governanca-de-ia, human-in-the-loop]
description: "Por que agentes genéricos falham em produção e como combinar extração probabilística, contratos Pydantic, validação determinística e governança."
author: marcos
published: true
hidden: true
sitemap: false
mermaid: true
image:
  path: /assets/img/posts/por-que-a-ia-que-faz-tudo-ainda-falha/cover.jpg
  alt: "Diagrama conceitual em tema escuro ilustrando separação entre inferência probabilística e validação determinística"
---

Colocar um modelo de linguagem generalista para operar um fluxo corporativo inteiro sem fronteiras claras costuma gerar um padrão previsível de falhas: o protótipo responde bem a exemplos limpos, mas degrada silenciosamente diante de exceções reais, formatos ambíguos e regras de negócio rígidas. Em engenharia de dados e sistemas distribuídos, confiabilidade exige separar o que depende de interpretação semântica do que precisa de garantia determinística.

## O limite do modelo genérico em fluxos críticos

<figure>
  <img src="{{ '/assets/img/posts/por-que-a-ia-que-faz-tudo-ainda-falha/figura1.jpg' | relative_url }}" alt="Separação entre assistência com supervisão humana e autonomia operacional em sistemas de IA">
  <figcaption>Fonte: <a href="https://pollinations.ai" target="_blank" rel="noopener noreferrer">Pollinations.ai (imagem gerada por IA)</a></figcaption>
</figure>

Ao projetar agentes para produção, a primeira decisão arquitetural precede a escolha do modelo: definir quanta autoridade o sistema pode exercer sem revisão humana. Em análise publicada pela [MIT Technology Review sobre os dois modos complementares de trabalho com IA](https://www.technologyreview.com/2026/12/03/1148908/building-for-two-complementary-modes-of-ai-work/), o critério central é objetivo: perguntar se manter um humano no circuito melhora de fato o resultado final. A própria publicação cita a projeção do Gartner de que a IA resolverá 80% das demandas comuns de atendimento ao cliente até 2029, o que pressiona equipes a traçar uma linha clara entre **assistência** (onde o modelo prepara insumos e acelera decisões) e **autonomia** (onde o sistema executa ações ponta a ponta).

O erro recorrente ocorre quando equipes tratam um único agente generalista como executor autônomo para tarefas heterogêneas. Modelos de linguagem operam por probabilidade condicionada ao contexto; eles são eficazes para classificar intenções, resumir textos não estruturados e extrair entidades de layouts variáveis. Porém, quando encarregados simultaneamente de aplicar cálculos exatos, validar políticas contábeis, acionar APIs transacionais e auditar a própria saída, o risco de erro composto cresce a cada passo da cadeia.

Em vez de tentar forçar um modelo genérico a ser infalível por meio de prompts cada vez mais longos, arquiteturas resilientes quebram o fluxo em estágios especializados. A camada probabilística fica confinada à leitura e estruturação de dados ambíguos, enquanto a decisão de liberar, bloquear ou escalar uma transação permanece sob código determinístico e testável.

## Estudo de caso: extração e validação de faturas em PDF

<figure>
  <img src="{{ '/assets/img/posts/por-que-a-ia-que-faz-tudo-ainda-falha/figura2.jpg' | relative_url }}" alt="Pipeline híbrido de extração de faturas em PDF com contrato tipado e roteamento determinístico">
  <figcaption>Fonte: <a href="https://pollinations.ai" target="_blank" rel="noopener noreferrer">Pollinations.ai (imagem gerada por IA)</a></figcaption>
</figure>

Considere um pipeline real de contas a pagar que recebe faturas e notas fiscais em PDF de dezenas de fornecedores com layouts distintos. Se um agente genérico lê o documento e aprova o pagamento diretamente, uma única troca de casa decimal ou leitura equivocada do valor líquido resulta em prejuízo financeiro imediato. Na arquitetura híbrida, o modelo atua apenas como extrator estruturado vinculado a um contrato rigoroso, obrigado a devolver a evidência textual literal (`source_span`) de cada valor extraído.

```python
from decimal import Decimal
from typing import Literal
from pydantic import BaseModel, Field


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
    calibrated_confidence: float = Field(..., ge=0.0, le=1.0)


def route_invoice(
    inv: ExtractedInvoice,
    raw_pdf_text: str,
    duplicate_ids: set[str],
) -> Literal["APPROVE", "HITL_REVIEW", "BLOCK"]:
    if inv.invoice_id in duplicate_ids:
        return "BLOCK"
    items_sum = sum(item.amount for item in inv.items)
    if abs(items_sum - inv.total_amount) > Decimal("0.01"):
        return "HITL_REVIEW"
    if inv.total_source_span not in raw_pdf_text:
        return "HITL_REVIEW"
    if inv.calibrated_confidence < 0.92:
        return "HITL_REVIEW"
    return "APPROVE"
```

Observe como a responsabilidade fica distribuída de forma verificável:

1. **Contrato de dados tipado:** o modelo só consegue entregar a resposta se respeitar tipos numéricos (`Decimal`), formato de CNPJ (`pattern`) e lista mínima de itens.
2. **Ancoragem por evidência (`source_span`):** o validador checa se o trecho citado pelo modelo existe literalmente no texto extraído do PDF, barrando alucinações numéricas.
3. **Regra determinística de bloqueio e roteamento:** duplicidade gera `BLOCK` imediato; divergência entre a soma dos itens e o total declarado — ou confiança externa abaixo do limiar — desvia o documento para revisão humana (`HITL_REVIEW`).

```mermaid
flowchart LR
    A[PDF da Fatura] --> B[Extrator LLM com Schema]
    B --> C{Validação Pydantic}
    C -- Falha de Schema --> D[Retry Controlado]
    D --> C
    C -- Válido --> E{Checagem Determinística}
    E -- Duplicado --> F[BLOCK]
    E -- Soma/Evidência Divergente --> G[Fila HITL]
    E -- Consistente e Confiança >= 0.92 --> H[Aprovação Automática]
```

Esse desenho elimina a necessidade de confiar na aritmética interna do modelo. Mesmo que o LLM leia um layout complexo com ruído de OCR, qualquer inconsistência matemática ou ausência de evidência literal é capturada antes de tocar o ERP.

## Trade-offs de produção, calibração e governança no blueprint

<figure>
  <img src="{{ '/assets/img/posts/por-que-a-ia-que-faz-tudo-ainda-falha/figura3.jpg' | relative_url }}" alt="Camada de governança, métricas de latência e trilha de auditoria em sistemas de IA em escala">
  <figcaption>Fonte: <a href="https://pollinations.ai" target="_blank" rel="noopener noreferrer">Pollinations.ai (imagem gerada por IA)</a></figcaption>
</figure>

Adotar validação estrita traz custos operacionais que precisam entrar na conta de engenharia desde o início. Em [análise da MIT Technology Review sobre governança de IA em escala](https://www.technologyreview.com/2026/12/03/1148873/rethinking-governance-for-ai-at-scale/), o ponto central é que soluções sofisticadas tornam-se confiáveis quando os controles operacionais nascem no *blueprint* da arquitetura, e não como remendos adicionados depois de um incidente. Em pipelines reais, quatro trade-offs definem a sustentabilidade do sistema:

| Mecanismo | Benefício Principal | Custo Operacional | Mitigação Recomendada |
| :--- | :--- | :--- | :--- |
| Constrained decoding | Garante JSON válido | Aumenta latência inicial | Cache de gramática |
| Retries automáticos | Recupera falhas pontuais | Eleva consumo tokens | Limite de 2 tentativas |
| Confiança externa | Calibra risco real | Exige base rotulada | Regressão sobre logprobs |
| Revisão HITL | Bloqueia erro crítico | Custo hora analista | Roteamento por limiar |

Um detalhe frequentemente negligenciado é a diferença entre **score autodeclarado** e **calibração externa**. Pedir ao próprio modelo que responda `"confidence": 0.98` no JSON costuma produzir estimativas excessivamente otimistas e mal calibradas. Em produção, a confiança usada para roteamento deve vir de sinais externos: probabilidade média de tokens (*logprobs*), taxa de concordância entre validações determinísticas e calibração periódica contra um conjunto de documentos auditados por humanos.

Para que a governança funcione de forma invisível e auditável, toda execução do pipeline deve persistir um registro estruturado mínimo antes de qualquer efeito colateral:

```json
{
  "trace_id": "inv-20261205-9f4a21",
  "prompt_version": "invoice-extract-v2.4",
  "model_id": "qwen3.6-35b-a3b",
  "schema_version": "ExtractedInvoice-1.3",
  "deterministic_check": "PASS",
  "hitl_reason": null
}
```

Com esses seis campos (`trace_id`, `prompt_version`, `model_id`, `schema_version`, `deterministic_check` e `hitl_reason`), o time de dados consegue rastrear regressões após trocar de modelo, medir exatamente qual regra determinística mais dispara escalonamento humano e ajustar o equilíbrio entre assistência e autonomia com base em evidência operacional.

## Conclusão

Confiabilidade em sistemas baseados em LLM surge da combinação disciplinada entre extração probabilística confinada, contratos tipados com evidência literal e validações determinísticas que protegem as bordas críticas do negócio. Quando a governança entra no desenho inicial — com limites claros de autonomia, calibração externa de confiança e trilha completa de auditoria — o pipeline deixa de depender de sorte no prompt e passa a operar com previsibilidade de engenharia.

## 📚 Referências e Leituras Recomendadas

- [Building for two complementary modes of AI work — MIT Technology Review](https://www.technologyreview.com/2026/12/03/1148908/building-for-two-complementary-modes-of-ai-work/)
- [Rethinking governance for AI at scale — MIT Technology Review](https://www.technologyreview.com/2026/12/03/1148873/rethinking-governance-for-ai-at-scale/)
