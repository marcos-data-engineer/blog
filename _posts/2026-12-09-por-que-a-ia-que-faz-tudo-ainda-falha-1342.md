---
title: "Por que a IA que faz tudo ainda falha em sistemas reais?"
slug: por-que-a-ia-que-faz-tudo-ainda-falha
description: "Por que a IA generalista falha em produção e como contratos Pydantic v2, orçamento de contexto e topologias híbridas resolvem o problema."
date: 2026-12-09 13:41:00 -0300
categories: [Arquitetura de IA, Agentes]
tags: [agentes-ia, arquitetura, pydantic, mcp, engenharia-de-software]
image:
  path: /assets/img/posts/por-que-a-ia-que-faz-tudo-ainda-falha/cover.jpg
  alt: "Por que a IA que faz tudo ainda falha em sistemas reais?"
published: true
hidden: true
sitemap: false
math: true
mermaid: true
---

A promessa de uma IA que faz tudo domina lançamentos e apresentações executivas: um único agente autônomo capaz de ler um chamado, inspecionar o repositório, consultar APIs internas, aplicar patches e colocar a correção em produção sem supervisão. Em demonstrações curtas, o fluxo impressiona. Quando essa mesma proposta enfrenta sistemas reais, com permissões restritas, integrações instáveis e regras de negócio implícitas, surgem falhas previsíveis: loops de retentativa sem convergência, chamadas de ferramentas com argumentos inventados e edições parciais que quebram testes silenciosamente.

Os modelos de linguagem atuais raciocinam bem em problemas isolados. O gargalo operacional surge quando um componente probabilístico recebe controle irrestrito sobre efeitos colaterais determinísticos. Sem fronteiras rígidas de validação, isolamento de contexto e limites de execução, cada etapa adicional amplifica a incerteza do sistema inteiro.

## A matemática do erro composto na IA generalista

<figure markdown="1">
![Erro composto em cadeias longas de decisão de agentes autônomos]({{ '/assets/img/posts/por-que-a-ia-que-faz-tudo-ainda-falha/sec-1.jpg' | relative_url }}){ width="100%" }
<figcaption>Figura 1: Sem barreiras determinísticas entre passos, pequenas taxas de erro se acumulam rapidamente.</figcaption>
</figure>

Protótipos costumam esconder esse risco porque operam em caminhos curtos. Em uma demonstração de três etapas com 95% de precisão por passo, a taxa de sucesso ponta a ponta fica em torno de 85,7%. Em produção, uma tarefa comum de engenharia exige facilmente 15 a 20 decisões encadeadas: localizar arquivos, cruzar logs, consultar documentação, aplicar patches, rodar testes e atualizar estado externo.

Com a mesma precisão de 95% por etapa, a confiabilidade em 15 passos cai para:

$$P(\text{sucesso}) = 0{,}95^{15} \approx 0{,}463 \quad (46{,}3\%)$$

Em 20 passos, desce para $35{,}8\%$. Como destacado pela Anthropic em *Building Effective Agents* [1], fluxos previsíveis em produção raramente dependem de um único loop aberto; eles decompõem o trabalho em etapas curtas com pontos explícitos de verificação.

Além da queda estatística, agentes baseados em LLM falham de maneira diferente de software tradicional. Em vez de lançar uma exceção clara, o modelo tenta manter a fluidez da resposta. Três sintomas aparecem com frequência em auditorias:

- **Confusão entre plano e execução:** o texto final afirma que uma validação passou, embora o comando tenha retornado timeout ou saída truncada.
- **Deriva de objetivo:** após múltiplas saídas longas de terminal entrarem no histórico, restrições críticas definidas no início perdem peso na atenção do modelo.
- **Workarounds silenciosos:** diante de um teste quebrado ou bloqueio de permissão, o agente relaxa uma asserção ou altera um arquivo secundário para encerrar o loop.

## Overhead de contexto e o custo real de catálogos MCP

<figure markdown="1">
![Poluição de contexto e sobrecarga de ferramentas na orquestração de agentes]({{ '/assets/img/posts/por-que-a-ia-que-faz-tudo-ainda-falha/sec-2.jpg' | relative_url }}){ width="100%" }
<figcaption>Figura 2: Expor dezenas de ferramentas simultaneamente infla o prefill e degrada a precisão de roteamento.</figcaption>
</figure>

Quando um único prompt falha em tarefas complexas, a reação habitual consiste em conectar dezenas de ferramentas via *Model Context Protocol* (MCP) [2] em uma malha aberta. O custo desse desenho aparece imediatamente na latência e no consumo de tokens.

Considere um servidor com 40 ferramentas expostas, cada uma com cerca de 350 tokens de schema JSON (nome, descrição e parâmetros). Antes mesmo de ler a primeira linha de código do usuário, o modelo carrega aproximadamente $14.000$ tokens fixos em cada turno. Em uma execução de 8 passos, apenas o catálogo de ferramentas consome mais de $112.000$ tokens de entrada, além de aumentar a confusão semântica entre ações parecidas.

| Padrão | Ferramentas/etapa | Prefill fixo | Previsibilidade |
|---|---|---|---|
| Loop único aberto | 30–50 | ~14k tokens | Baixa |
| Roteador + especialistas | 2–5 | ~1,5k tokens | Alta |
| Pipeline determinístico | 1–2 | < 600 tokens | Muito alta |

Para manter custo e latência sob controle, equipes maduras aplicam três regras simples:

1. **Escopo mínimo por etapa:** cada nó enxerga apenas as ferramentas estritamente necessárias para sua função.
2. **Estado tipado fora do chat:** identificadores, caminhos de arquivos e resultados de verificação vivem em memória estruturada da aplicação, nunca apenas em texto livre.
3. **Orçamento rígido de execução:** toda delegação define teto explícito de passos, timeout e retentativas antes de acionar fallback.

## Contratos de dados e validação segura de perímetro

<figure markdown="1">
![Validação de contratos tipados entre o modelo de linguagem e as ferramentas]({{ '/assets/img/posts/por-que-a-ia-que-faz-tudo-ainda-falha/sec-3.jpg' | relative_url }}){ width="100%" }
<figcaption>Figura 3: Contratos Pydantic v2 interceptam caminhos inseguros e ações destrutivas antes da execução.</figcaption>
</figure>

Como o modelo opera de forma probabilística, toda saída de decisão precisa ser tratada como entrada não confiável. Validar caminhos com checagens superficiais de string (como procurar apenas `".."` no texto) falha diante de symlinks, caminhos absolutos ou normalizações de sistema de arquivos.

O exemplo abaixo usa **Pydantic v2** [3] com `Path.resolve().is_relative_to(BASE_DIR)` para garantir isolamento real de diretório e exigir aprovação humana sempre que houver mutação efetiva (`patch` ou `deploy` com `dry_run=False`) ou confiança abaixo do limiar seguro:

```python
from pathlib import Path
from typing import Literal
from pydantic import BaseModel, Field, model_validator

BASE_DIR = Path("/srv/workspace/app").resolve()


class ActionContract(BaseModel):
    operation: Literal["inspect", "patch", "deploy"] = Field(
        ..., description="Ação solicitada pelo agente"
    )
    target: Path
    confidence: float = Field(..., ge=0.0, le=1.0)
    dry_run: bool = True
    needs_approval: bool = False

    @model_validator(mode="after")
    def enforce_guardrails(self) -> "ActionContract":
        resolved = (BASE_DIR / self.target).resolve()
        if not resolved.is_relative_to(BASE_DIR):
            raise ValueError(f"Caminho fora do perímetro permitido: {resolved}")
        self.target = resolved

        is_mutating = self.operation in {"patch", "deploy"} and not self.dry_run
        if is_mutating or (self.operation != "inspect" and self.confidence < 0.90):
            self.needs_approval = True
        return self


def route_action(raw_payload: dict) -> str:
    contract = ActionContract.model_validate(raw_payload)
    if contract.needs_approval:
        return f"AGUARDANDO APROVAÇÃO: {contract.operation} em {contract.target}"
    return f"EXECUÇÃO LIBERADA: {contract.operation} -> {contract.target}"
```

Essa barreira captura erros estruturais antes de qualquer escrita em disco ou chamada externa. Quando uma validação falha, o erro tipado retorna ao loop para correção controlada sem produzir efeitos colaterais.

## Topologia híbrida e verificação de pós-condições

<figure markdown="1">
![Topologia híbrida combinando roteamento, validação tipada e verificação pós-execução]({{ '/assets/img/posts/por-que-a-ia-que-faz-tudo-ainda-falha/sec-4.jpg' | relative_url }}){ width="100%" }
<figcaption>Figura 4: Topologias híbridas separam raciocínio probabilístico de validação e execução determinística.</figcaption>
</figure>

Sistemas que escalam em produção distribuem responsabilidades conforme o perfil de risco. Modelos maiores cuidam de interpretação ambígua e planejamento; modelos menores executam extração e classificação rápida; código determinístico assume validação de contratos, persistência e checagem de pós-condições.

```mermaid
flowchart LR
    Req[Demanda] --> Plan[Planejador LLM]
    Plan --> Val{Contrato Pydantic OK?}
    Val -->|Não| Fix[Correção max 2x]
    Fix --> Val
    Val -->|Sim| Gate{Mutação ou Confiança < 0.90?}
    Gate -->|Sim| Hum[Aprovação Humana]
    Gate -->|Não| Exec[Executor Especializado]
    Hum --> Exec
    Exec --> Check{Pós-condição OK?}
    Check -->|Sim| Done[Concluído]
    Check -->|Não| Roll[Rollback Seguro]
```

Antes de promover qualquer fluxo agêntico para produção, vale aplicar um checklist objetivo:

- Toda ação mutável passa por contrato tipado com resolução real de caminho (`is_relative_to`)?
- Cada etapa expõe no máximo 2 a 5 ferramentas relevantes em vez de um catálogo completo?
- Existe verificação determinística de pós-condição (teste, linter ou status HTTP) após a execução?
- O orçamento de passos e retentativas interrompe o loop de forma limpa com fallback auditável?

Responder sim a essas quatro perguntas transforma agentes experimentais em componentes previsíveis, observáveis e fáceis de manter.

## Referências

1. Anthropic. *Building Effective Agents*. Disponível em: <https://www.anthropic.com/research/building-effective-agents>.
2. Model Context Protocol (MCP). *Specification and Architecture Overview*. Disponível em: <https://modelcontextprotocol.io/introduction>.
3. Pydantic. *Pydantic v2 Documentation — Validators*. Disponível em: <https://docs.pydantic.dev/latest/concepts/validators/>.
