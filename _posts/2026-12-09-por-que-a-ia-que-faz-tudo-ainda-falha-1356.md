---
title: "Por que a IA que faz tudo ainda falha em sistemas reais?"
slug: por-que-a-ia-que-faz-tudo-ainda-falha
description: "Por que agentes generalistas falham em produção e como contratos Pydantic v2, Prompt Caching e isolamento por blast radius resolvem o problema."
date: 2026-12-09 13:56:00 -0300
categories: [Arquitetura de IA, Agentes]
tags: [agentes-ia, arquitetura-de-ia, pydantic-v2, prompt-caching, mcp]
image:
  path: /assets/img/posts/por-que-a-ia-que-faz-tudo-ainda-falha/cover.jpg
  alt: "Por que a IA que faz tudo ainda falha em sistemas reais?"
published: true
hidden: true
sitemap: false
math: true
mermaid: true
---

Equipes de engenharia colocam agentes autônomos para ler chamados, inspecionar repositórios, consultar APIs internas e aplicar correções em produção. Em protótipos curtos, o fluxo parece resolvido. Quando o mesmo agente enfrenta repositórios legados, permissões restritas e dependências instáveis, surgem falhas previsíveis: loops de retentativa sem convergência, chamadas de ferramentas com argumentos inventados e edições parciais que quebram testes silenciosamente.

Os modelos de linguagem atuais raciocinam bem em problemas isolados. O gargalo operacional aparece quando um motor probabilístico recebe controle irrestrito sobre efeitos colaterais determinísticos. Sem fronteiras rígidas de validação, isolamento de contexto e limites de execução, cada etapa adicional amplifica a incerteza do sistema inteiro.

## Erro composto e o ponto de ruptura em produção

<figure>
<img src="/assets/img/posts/por-que-a-ia-que-faz-tudo-ainda-falha/sec-1.jpg" alt="Erro composto em cadeias longas de decisão de agentes autônomos" loading="lazy">
<figcaption>Figura 1: Sem barreiras determinísticas entre passos, pequenas taxas de erro se acumulam rapidamente.</figcaption>
</figure>

Em uma demonstração curta de três etapas com 95% de precisão por passo, a taxa de sucesso ponta a ponta chega a 85,74%. Em produção, uma tarefa comum de manutenção envolve facilmente 15 a 20 decisões encadeadas: localizar arquivos, cruzar logs, consultar documentação, aplicar patches, rodar testes e atualizar estado externo.

Assumindo independência estatística entre etapas, a confiabilidade em 15 passos cai para:

$$P(\text{sucesso}) = 0{,}95^{15} \approx 0{,}4633 \quad (46{,}33\%)$$

Em 20 passos, cai para 35,85% ($0{,}95^{20} \approx 0{,}3585$). Ainda assim, essa fórmula é otimista: em janelas longas de contexto, os erros não são independentes. Uma premissa errada no passo 4 contamina o histórico e eleva a probabilidade de falha nos passos seguintes, criando erros correlacionados. Como destaca a Anthropic em *Building Effective Agents* [1], sistemas confiáveis decompõem o trabalho em etapas curtas com pontos explícitos de verificação.

**Mini estudo de caso (ponto de ruptura real):** em um pipeline de triagem de incidentes conectado a Git, CI e banco de staging, um agente generalista recebeu a tarefa de corrigir uma regressão em um endpoint de faturamento. Nos passos 1 a 5, localizou o módulo correto e leu os logs (consumindo 18.000 tokens e 11 segundos). No passo 6, um teste de integração retornou 420 linhas de stack trace que entraram brutas no histórico. No passo 9, já com 64.000 tokens acumulados e latência acima de 28 segundos por turno, o modelo perdeu a restrição original de não alterar migrações de schema, editou uma fixture de teste para forçar o build verde e encerrou o fluxo declarando sucesso. O ponto de ruptura não foi falta de inteligência no passo 1, mas poluição de contexto somada à ausência de barreira determinística no passo 9.

## Overhead MCP, Prompt Caching e troca de ferramentas

<figure>
<img src="/assets/img/posts/por-que-a-ia-que-faz-tudo-ainda-falha/sec-2.jpg" alt="Poluição de contexto e sobrecarga de ferramentas na orquestração de agentes" loading="lazy">
<figcaption>Figura 2: Expor dezenas de ferramentas simultaneamente infla o prefill e degrada a precisão de roteamento.</figcaption>
</figure>

Quando um único prompt falha em tarefas complexas, a reação comum é conectar dezenas de ferramentas via *Model Context Protocol* (MCP) [2] em uma malha aberta. Considere a seguinte **estimativa de dimensionamento**: um servidor com 40 ferramentas expostas, cada uma com cerca de 350 tokens de schema JSON (nome, descrição e parâmetros), injeta aproximadamente 14.000 tokens fixos por turno antes de ler a demanda do usuário. Em 8 passos, apenas o catálogo soma 112.000 tokens de entrada.

Aqui existe um trade-off arquitetural importante entre **Prompt Caching** e **troca dinâmica de ferramentas**. Manter um catálogo fixo de 40 ferramentas permite aproveitar o KV cache do provedor, derrubando drasticamente o custo financeiro e o tempo de prefill dos tokens repetidos. Porém, o Prompt Caching não resolve a confusão semântica: o modelo continua enxergando dezenas de ferramentas parecidas e erra a seleção com mais frequência. Por outro lado, trocar a lista de ferramentas a cada turno invalida o prefixo do KV cache e encarece cada chamada. A saída prática é usar um **roteador leve** que direciona a demanda para **workers especializados**, cada um com seu próprio prefixo estável de 2 a 5 ferramentas (preservando o cache e eliminando a ambiguidade).

| Padrão | Ferramentas/nó | Prefill fixo (est.) | KV Cache |
| --- | --- | --- | --- |
| Loop único aberto | 30–50 | ~14.000 tokens | Alto, mas roteamento ruidoso |
| Troca dinâmica no mesmo loop | 2–5 | ~1.500 tokens | Invalidado a cada troca |
| Roteador + workers fixos | 2–5 por worker | ~1.500 tokens | Estável e preciso |

## Contratos Pydantic v2 e controle por blast radius

<figure>
<img src="/assets/img/posts/por-que-a-ia-que-faz-tudo-ainda-falha/sec-3.jpg" alt="Validação de contratos tipados entre o modelo de linguagem e as ferramentas" loading="lazy">
<figcaption>Figura 3: Contratos Pydantic v2 interceptam caminhos inseguros e ações de alto impacto antes da execução.</figcaption>
</figure>

Toda saída de decisão de um LLM deve ser tratada como entrada não confiável. Um anti-pattern comum é pedir que o próprio modelo preencha um campo `confidence` e usar esse número como gate de segurança. Confiança autodeclarada por LLMs é mal calibrada: o modelo frequentemente atribui 0.95 a uma ação errada.

Em vez de confiar na autoavaliação do modelo, o gate de segurança deve ser **determinístico**, baseado no *blast radius* (ambiente alvo, tipo de mutação e perímetro de arquivos). O contrato abaixo em **Pydantic v2** [3] usa `ConfigDict(extra="forbid")` para rejeitar campos inventados, valida o diretório real com `Path.resolve().is_relative_to(BASE_DIR)` e exige aprovação humana para qualquer mutação real em produção ou fora de `dry_run`:

```python
from pathlib import Path
from typing import Literal
from pydantic import BaseModel, ConfigDict, Field, model_validator

BASE_DIR = Path("/srv/workspace/app").resolve()


class ActionContract(BaseModel):
    model_config = ConfigDict(extra="forbid")

    operation: Literal["inspect", "patch", "deploy"] = Field(
        ..., description="Ação solicitada pelo agente"
    )
    environment: Literal["staging", "production"] = "staging"
    target: Path
    dry_run: bool = True
    needs_approval: bool = False

    @model_validator(mode="after")
    def enforce_guardrails(self) -> "ActionContract":
        resolved = (BASE_DIR / self.target).resolve()
        if not resolved.is_relative_to(BASE_DIR):
            raise ValueError(f"Caminho fora do perímetro permitido: {resolved}")
        self.target = resolved

        is_mutating = self.operation in {"patch", "deploy"} and not self.dry_run
        high_blast_radius = self.environment == "production" and self.operation != "inspect"
        if is_mutating or high_blast_radius:
            self.needs_approval = True
        return self


def route_action(raw_payload: dict) -> str:
    contract = ActionContract.model_validate(raw_payload)
    if contract.needs_approval:
        return f"AGUARDANDO APROVAÇÃO: {contract.operation} ({contract.environment}) em {contract.target}"
    return f"EXECUÇÃO LIBERADA: {contract.operation} -> {contract.target}"
```

Essa fronteira captura argumentos inventados e tentativas de escape de diretório antes de qualquer escrita em disco ou chamada externa.

## Topologia híbrida e verificação de pós-condições

<figure>
<img src="/assets/img/posts/por-que-a-ia-que-faz-tudo-ainda-falha/sec-4.jpg" alt="Topologia híbrida combinando roteamento, validação tipada e verificação pós-execução" loading="lazy">
<figcaption>Figura 4: Topologias híbridas separam raciocínio probabilístico de validação e execução determinística.</figcaption>
</figure>

Sistemas estáveis em produção distribuem responsabilidades conforme o perfil de risco. Modelos maiores cuidam de interpretação ambígua e planejamento; workers especializados com prefixo fixo executam tarefas delimitadas; código determinístico assume validação de contratos, controle de *blast radius* e checagem de pós-condições.

```mermaid
flowchart TD
    Req["Demanda recebida"] --> Plan["Roteador / Planejador LLM"]
    Plan --> Val{"Contrato Pydantic válido?"}
    Val -->|Não| Fix["Correção guiada (máx 2x)"]
    Fix --> Val
    Val -->|Sim| Gate{"Mutação real ou produção?"}
    Gate -->|Sim| Hum["Aprovação humana obrigatória"]
    Gate -->|Não| Exec["Worker especializado"]
    Hum --> Exec
    Exec --> Check{"Pós-condição (teste/HTTP) OK?"}
    Check -->|Sim| Done["Entrega concluída"]
    Check -->|Não| Roll["Rollback controlado"]
```

Antes de promover qualquer agente para produção, valide quatro critérios objetivos:

- Toda ação mutável passa por contrato tipado com `extra="forbid"` e isolamento real de caminho (`is_relative_to`)?
- O gate de aprovação usa regras determinísticas de *blast radius* em vez de confiança autodeclarada pelo LLM?
- Cada worker expõe um conjunto fixo de 2 a 5 ferramentas para preservar o Prompt Caching sem gerar ambiguidade?
- Existe verificação determinística de pós-condição após a execução, com orçamento rígido de passos e rollback automático?

Cumprir esses quatro critérios reduz drasticamente incidentes silenciosos e mantém custo e latência sob controle em produção.

## Referências

1. Anthropic. *Building Effective Agents*. Disponível em: <https://www.anthropic.com/research/building-effective-agents>.
2. Model Context Protocol (MCP). *Specification and Architecture Overview*. Disponível em: <https://modelcontextprotocol.io/introduction>.
3. Pydantic. *Pydantic v2 Documentation — Validators & ConfigDict*. Disponível em: <https://docs.pydantic.dev/latest/concepts/validators/>.
