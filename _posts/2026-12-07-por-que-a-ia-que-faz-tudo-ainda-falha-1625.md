---
title: "Por que a IA que faz tudo ainda falha: engenharia de agentes e limites práticos"
slug: por-que-a-ia-que-faz-tudo-ainda-falha
date: 2026-12-07 16:25:00 -0300
categories: [AI, Agentes, Engenharia]
tags: [agentes-ia, arquitetura, pydantic, llm, engenharia-de-software]
image: /assets/img/posts/por-que-a-ia-que-faz-tudo-ainda-falha/cover.jpg
published: true
hidden: true
sitemap: false
---

A promessa de um agente autônomo generalista — um único modelo capaz de planejar, consultar APIs, escrever código, corrigir os próprios erros e entregar um sistema em produção — domina lançamentos e apresentações executivas. Quando essa promessa encontra um ambiente real de engenharia, porém, o cenário muda rapidamente: loops infinitos de retentativa, chamadas de ferramentas com argumentos inventados, estouro silencioso de contexto e custos imprevisíveis.

O ponto central não é que os modelos de linguagem atuais sejam fracos. Pelo contrário: sua capacidade de raciocínio local e síntese evoluiu de forma impressionante. O gargalo está em tratar um componente probabilístico como se fosse um runtime determinístico. Sem engenharia de sistemas ao redor do modelo — contratos de dados, isolamento de estado, limites de execução e roteamento explícito —, a autonomia vira fragilidade composta.

## A ilusão da autonomia total em sistemas probabilísticos

Em demonstrações controladas, um agente generalista parece impecável porque o caminho feliz é curto e o ambiente é estático. Em produção, cada passo adicional multiplica a probabilidade de desvio. Se um agente tem 95% de acerto por etapa, uma cadeia de 15 passos sem validação intermediária cai para menos de 47% de confiabilidade ponta a ponta ($0{,}95^{15} \approx 0{,}46$).

<figure markdown="1">
![A ilusão da autonomia total em agentes generalistas](/assets/img/posts/por-que-a-ia-que-faz-tudo-ainda-falha/sec-1.jpg){ width="100%" }
<figcaption>Figura 1: Sem barreiras determinísticas entre etapas, pequenos erros probabilísticos se acumulam em falhas sistêmicas.</figcaption>
</figure>

Esse efeito composto se agrava por três características estruturais dos LLMs:

- **Deriva de objetivo em janelas longas:** quanto mais logs, traces e saídas intermediárias entram no histórico, menor é a atenção efetiva nas restrições originais do sistema.
- **Ambiguidade de estado:** o modelo frequentemente confunde o que *planejou fazer* com o que *realmente foi executado* no ambiente externo.
- **Alucinação de recuperação:** diante de um erro de permissão, timeout ou schema inválido, agentes sem guardrails tendem a inventar workarounds perigosos ou mascarar a falha para entregar uma resposta "bonita".

Na prática, autonomia sem fronteiras não reduz trabalho humano; ela apenas desloca o esforço da implementação para a auditoria forense de execuções imprevisíveis.

## O custo oculto da orquestração e do contexto

Quando times percebem que um único prompt gigante não escala, o próximo impulso costuma ser conectar dezenas de ferramentas MCP, APIs internas e subagentes em uma malha aberta. O resultado quase sempre é o oposto do esperado: latência alta, degradação na escolha de ferramentas e faturas de tokens difíceis de justificar.

<figure markdown="1">
![Custo oculto da orquestração e degradação de contexto](/assets/img/posts/por-que-a-ia-que-faz-tudo-ainda-falha/sec-2.jpg){ width="100%" }
<figcaption>Figura 2: Excesso de ferramentas e contexto não estruturado elevam latência, custo e taxa de erro de roteamento.</figcaption>
</figure>

Cada definição de ferramenta adicionada ao prompt consome espaço nobre de atenção e aumenta a confusão semântica entre ações parecidas. Além disso, repassar históricos brutos entre etapas cria um acoplamento invisível: um comando que despeja 400 linhas de log no contexto polui todas as decisões subsequentes.

Sistemas confiáveis invertem essa lógica:

1. **Escopo mínimo por nó:** cada etapa ou subagente enxerga apenas as ferramentas e os campos estritamente necessários para sua função.
2. **Estado externo explícito:** variáveis críticas (IDs, caminhos de arquivos, status de validação) vivem em estruturas tipadas fora do texto livre do chat.
3. **Orçamento de execução:** toda delegação tem limite rígido de passos, tempo e retentativas antes de acionar fallback ou escalar para revisão humana.

## Contratos de dados como barreira de roteamento

Se o modelo é probabilístico, a fronteira entre o modelo e o mundo real precisa ser estritamente determinística. Em vez de confiar que o LLM "vai lembrar" de devolver um formato consistente ou checar pré-condições antes de alterar um recurso, a engenharia de agentes eficaz impõe contratos de dados validados em tempo de execução.

<figure markdown="1">
![Contratos de dados e validação estrita no roteamento de agentes](/assets/img/posts/por-que-a-ia-que-faz-tudo-ainda-falha/sec-3.jpg){ width="100%" }
<figcaption>Figura 3: Contratos tipados interceptam intenções ambíguas e impedem que saídas malformadas cheguem às ferramentas críticas.</figcaption>
</figure>

O exemplo abaixo em Python com **Pydantic v2** ilustra um contrato de roteamento que bloqueia ações destrutivas ou de execução direta quando a confiança está abaixo do limiar seguro ou quando falta evidência mínima de contexto:

```python
from typing import Literal
from pydantic import BaseModel, Field, model_validator


class AgentRouteContract(BaseModel):
    intent: Literal["read", "transform", "execute"] = Field(
        ..., description="Tipo de operação solicitada ao subsistema"
    )
    target_path: str = Field(..., min_length=3, pattern=r"^[a-zA-Z0-9_./-]+$")
    confidence: float = Field(..., ge=0.0, le=1.0)
    requires_human_approval: bool = False

    @model_validator(mode="after")
    def enforce_safety_gate(self) -> "AgentRouteContract":
        if self.intent == "execute" and self.confidence < 0.85:
            self.requires_human_approval = True
        if ".." in self.target_path:
            raise ValueError("Path traversal bloqueado pelo contrato.")
        return self


def dispatch_step(payload: dict) -> str:
    contract = AgentRouteContract.model_validate(payload)
    if contract.requires_human_approval:
        return f"HOLD: aprovação humana exigida para {contract.target_path}"
    return f"OK: roteado [{contract.intent}] -> {contract.target_path}"
```

Esse padrão muda completamente o perfil de falha do sistema. Quando o modelo erra um campo ou propõe um caminho inválido, o erro acontece *antes* da execução, de forma estruturada e barata de corrigir — e não depois que um arquivo foi sobrescrito ou um deploy foi disparado.

## Limites práticos e arquiteturas híbridas que escalam

O caminho que realmente funciona em produção não é esperar por um modelo mágico que nunca erra, mas desenhar **arquiteturas híbridas** onde cada camada faz o que faz melhor. Modelos maiores ficam responsáveis por planejamento, síntese editorial e decisões ambíguas; modelos menores e rápidos cuidam de extração, classificação e rotinas locais; e código determinístico assume validação, persistência e efeitos colaterais.

<figure markdown="1">
![Arquitetura híbrida combinando orquestração determinística e modelos especializados](/assets/img/posts/por-que-a-ia-que-faz-tudo-ainda-falha/sec-4.jpg){ width="100%" }
<figcaption>Figura 4: Sistemas confiáveis combinam modelos especializados, validação tipada e rotas claras de fallback.</figcaption>
</figure>

O fluxo abaixo resume uma topologia prática de execução com validação e fallback explícito:

```mermaid
flowchart LR
    U[Requisição] --> P[Planejador / Roteador]
    P --> V{Contrato Pydantic Válido?}
    V -->|Não| R[Correção Estruturada / Retry <= 2]
    R --> V
    V -->|Sim| G{Confiança >= 0.85?}
    G -->|Não| H[Revisão Humana / Aprovação]
    G -->|Sim| E[Executor Especializado]
    E --> T[Pós-condição / Verify]
    T -->|Passou| O[Entrega Final]
    T -->|Falhou| F[Rollback Seguro]
```

Adotar esse desenho exige abrir mão da narrativa sedutora da "IA que faz tudo sozinha", mas entrega o que times de engenharia realmente precisam: previsibilidade, custo controlado, observabilidade de ponta a ponta e facilidade de manutenção.

Na prática, a falha da IA generalista em produção raramente é uma limitação pura do modelo — é quase sempre ausência de arquitetura. Quando colocamos contratos rígidos, limites claros e verificação determinística no centro do fluxo, agentes deixam de ser demos frágeis e passam a operar como componentes confiáveis de software.
