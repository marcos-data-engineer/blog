---
layout: post
title: "Human-in-the-Loop na Prática: Structured Outputs e Regras"
slug: human-in-the-loop-structured-outputs-validacao-deterministica
date: 2026-12-05 10:25:00 -0300
categories: [Inteligência Artificial, Arquitetura de Dados]
tags: [inteligencia-artificial, human-in-the-loop, structured-outputs, agentes-ia, arquitetura-de-dados, python]
description: "Guia técnico para construir fluxos de IA confiáveis combinando Structured Outputs, validação determinística em Python e filas de exceção humana."
lang: pt-BR
author: marcos
image:
  path: /assets/img/posts/human-in-the-loop-structured-outputs-validacao-deterministica/cover.jpg
  alt: "Human-in-the-Loop na Prática: Structured Outputs e Regras"
published: true
hidden: true
sitemap: false
---

<p class="text-center text-muted mb-4"><small><em>Imagem de capa: Human-in-the-Loop na Prática: Structured Outputs e Regras. (Créditos: <a href="{{ '/assets/img/posts/human-in-the-loop-structured-outputs-validacao-deterministica/cover.jpg' | relative_url }}" target="_blank" rel="noopener">Pollinations.ai (imagem gerada por IA)</a>)</em></small></p>

> "Para decidir quanta autoridade conceder a um sistema de IA, pergunte primeiro se ter um humano no circuito realmente melhora o resultado." — *MIT Technology Review*

A Gartner projeta que sistemas de inteligência artificial resolverão **80% dos chamados comuns de atendimento até 2029**, segundo análise recente publicada pela *MIT Technology Review*. O número chama atenção, mas esconde o verdadeiro problema de engenharia: os outros 20% — justamente os casos ambíguos, de alto risco financeiro ou fora do padrão — concentram quase todo o custo de erro em produção.

Colocar um modelo de linguagem (LLM) para decidir sozinho nesses cenários gera falhas silenciosas. Por outro lado, exigir que um analista revise 100% das saídas destrói o ganho de escala. A solução de arquitetura que funciona em produção combina três camadas complementares: **Structured Outputs** (contrato de dados), **validação determinística** (regras de negócio em código) e **Human-in-the-Loop (HITL) por exceção**.

## O Problema do Texto Livre em Pipelines de Dados

Quando um agente retorna texto livre em Markdown ou JSON sem esquema rígido, o pipeline fica exposto a três classes de falha:

1. **Deriva de formato:** campos ausentes, datas em formatos inconsistentes ou números devolvidos como string.
2. **Alucinação plausível:** o modelo preenche um valor convincente para um campo que não existia no documento original.
3. **Revisão humana mal calibrada:** sem métricas objetivas de confiança ou regras de corte, a equipe revisa demais o que é trivial e deixa passar o que é crítico.

Como destaca a *MIT Technology Review* em seu artigo sobre governança de IA em escala (*Rethinking governance for AI at scale*), controles operacionais eficazes não são adicionados depois do deploy como remendo — eles precisam nascer no *blueprint* da arquitetura.

## Arquitetura Mínima Ponta a Ponta

Em vez de tratar o LLM como caixa-preta autônoma, desenhe o fluxo como um pipeline híbrido onde o modelo executa apenas a etapa probabilística (extração ou classificação) e o código determinístico decide o destino do registro:

```text
[Documento / Evento]
        │
        ▼
[1. Parser / OCR Determinístico]
        │  (texto limpo + metadados)
        ▼
[2. LLM com Structured Outputs (JSON Schema / Pydantic)]
        │  (payload tipado + confidence_score + evidência)
        ▼
[3. Motor de Regras Determinísticas (Python / SQL)]
        ├── Passa nas regras + confiança >= threshold ──► [Execução Automática]
        └── Falha em regra ou confiança < threshold  ──► [Fila HITL (Revisão Humana)]
```

<figure class="my-4 text-center">
  <img src="/assets/img/posts/human-in-the-loop-structured-outputs-validacao-deterministica/figura1.jpg" alt="Fluxo híbrido com validação determinística e revisão humana por exceção" class="img-fluid rounded shadow-sm">
  <figcaption class="mt-2 text-muted"><small><em>Arquitetura híbrida: o LLM estrutura os dados, o código valida as regras e o humano atua apenas nas exceções. (Créditos: <a href="https://unsplash.com/photos/photo-1558494949-ef010cbdcc31" target="_blank" rel="noopener">Photo by Taylor Vick on Unsplash</a>)</em></small></figcaption>
</figure>

### Matriz de Responsabilidade por Camada

| Etapa do Pipeline | Motor Ideal | Papel do Humano |
|---|---|---|
| Extração de campos de PDF, e-mail ou ticket | LLM com Structured Outputs | Nenhum na execução; define o schema |
| Checagem de CNPJ, soma de itens, limites de alçada | Código determinístico (Python / SQL) | Nenhum; mantém testes unitários |
| Casos com baixa confiança ou conflito de regra | Fila de exceção (HITL) | Aprova, corrige e alimenta dataset de avaliação |
| Auditoria de deriva e recalibração de thresholds | Observabilidade + amostragem (5%–10%) | Revisa amostra semanal e ajusta regras |

## Implementação Prática em Python (Pydantic + Roteamento)

Abaixo está um padrão enxuto que ilustra como separar o contrato estruturado do LLM da validação determinística e da fila de exceção humana:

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

    # 1. Regra determinística de consistência matemática
    if abs(payload.total_amount - payload.line_items_sum) > 0.01:
        reasons.append("Divergência entre total da nota e soma dos itens")

    # 2. Regra de alçada financeira
    if payload.total_amount > max_auto_amount:
        reasons.append(f"Valor acima da alçada automática ({max_auto_amount})")

    # 3. Corte objetivo por confiança do modelo
    if payload.confidence_score < 0.85:
        reasons.append(f"Confiança abaixo do limiar ({payload.confidence_score:.2f})")

    if reasons:
        return "HUMAN_REVIEW", reasons
    return "AUTO_APPROVE", []
```

Repare em três detalhes que fazem diferença em produção:

- **Campo `evidence_snippet`:** obriga o modelo a citar o trecho exato do documento de onde extraiu o valor. Isso reduz drasticamente o tempo de conferência quando o registro cai na fila humana.
- **Validação matemática fora do LLM:** modelos de linguagem são ruins em aritmética confiável; conferir `total_amount` contra `line_items_sum` em Python custa microssegundos e elimina uma classe inteira de erro.
- **Motivos explícitos (`reasons`):** o revisor humano não recebe apenas um alerta genérico, mas exatamente qual regra disparou a exceção.

## Trade-offs Reais Que Você Precisa Medir

Nenhuma arquitetura híbrida é gratuita. Antes de colocar um fluxo HITL em produção, monitore quatro indicadores:

1. **Taxa de escalonamento para humano:** se mais de 25%–30% dos registros caem na fila manual, o *threshold* está conservador demais ou o prompt/parser precisa de ajuste. O objetivo prático é manter o retrabalho humano abaixo de 10% nos fluxos maduros.
2. **Latência ponta a ponta:** Structured Outputs com schemas muito aninhados aumentam o tempo de geração e a chance de *retry* por violação de esquema. Prefira schemas planos e objetivos.
3. **Gargalo de fila humana:** um HITL sem SLA vira fila infinita. Defina prioridades (ex.: risco financeiro alto primeiro) e *fallback* claro quando ninguém revisar dentro do prazo.
4. **Calibração de confiança:** o `confidence_score` autodeclarado por um LLM tende a ser superotimista. Sempre valide o limiar contra um conjunto rotulado real (golden set) e combine-o com verificações determinísticas.

## Conclusão

Construir sistemas de IA confiáveis não exige esperar por modelos perfeitos. Exige tratar o LLM como um componente probabilístico cercado por contratos tipados (`Structured Outputs`), invariantes de negócio em código determinístico e intervenção humana concentrada apenas onde o erro tem custo real.

Quando essa divisão está clara desde o desenho da arquitetura, a automação ganha escala sem perder governança — e cada correção feita pelo humano na fila de exceção vira dado estruturado para endurecer as regras e melhorar o pipeline no ciclo seguinte.

---

### Referências

- [Building for two complementary modes of AI work — MIT Technology Review](https://www.technologyreview.com/2026/12/03/1148908/building-for-two-complementary-modes-of-ai-work/)
- [Rethinking governance for AI at scale — MIT Technology Review](https://www.technologyreview.com/2026/12/03/1148873/rethinking-governance-for-ai-at-scale/)
