---
title: "Por que a IA que faz tudo ainda falha: engenharia de agentes e limites práticos"
slug: por-que-a-ia-que-faz-tudo-ainda-falha
date: 2026-12-07 16:58:00 -0300
categories: [AI, Agentes, Engenharia]
tags: [agentes-ia, arquitetura, pydantic, llm, engenharia-de-software]
image: /assets/img/posts/por-que-a-ia-que-faz-tudo-ainda-falha/cover.jpg
published: true
hidden: true
sitemap: false
---

A indústria de tecnologia passou os últimos dois anos vendendo a mesma fantasia: um único agente autônomo capaz de ler um requisito vago, consultar bancos de dados, abrir pull requests, corrigir bugs em produção e fechar o chamado no Jira sem supervisão. Em vídeos editados de três minutos, o fluxo parece resolvido. Quando essa mesma ideia entra em um repositório real, com permissões restritas, APIs instáveis e regras de negócio mal documentadas, o comportamento muda depressa: o agente entra em ciclos de retentativa, inventa parâmetros que não existem ou declara sucesso depois de silenciar uma exceção.

O problema não é que os modelos de linguagem atuais sejam incapazes. Pelo contrário, sua habilidade de interpretar código, resumir incidentes e propor soluções locais é genuinamente útil. O erro está em confundir capacidade cognitiva pontual com confiabilidade operacional ponta a ponta. Um modelo de linguagem é um motor probabilístico; produção exige garantias determinísticas. Quando colocamos um motor probabilístico no controle irrestrito de efeitos colaterais, a autonomia deixa de ser produtividade e vira risco acumulado.

## A matemática implacável do erro composto

Um dos motivos pelos quais protótipos enganam tanto é a extensão curta do caminho feliz. Em uma demo com três etapas, um modelo com 95% de precisão por passo entrega o resultado esperado em cerca de 86% das execuções. Basta repetir a gravação duas vezes para conseguir um vídeo perfeito.

Em fluxos reais de engenharia, porém, uma tarefa comum envolve facilmente 15 a 20 decisões encadeadas: localizar arquivos, interpretar logs, consultar documentação interna, editar código, rodar testes, interpretar falhas e atualizar estado externo. Com os mesmos 95% de acerto por etapa, a probabilidade de completar 15 passos sem nenhum desvio cai para aproximadamente 46% ($0{,}95^{15} \approx 0{,}463$). Em 20 passos, desce para 35%.

<figure markdown="1">
![Erro composto em cadeias longas de decisão de agentes autônomos](/assets/img/posts/por-que-a-ia-que-faz-tudo-ainda-falha/sec-1.jpg){ width="100%" }
<figcaption>Figura 1: Sem pontos de verificação determinísticos, pequenas taxas de erro por passo se multiplicam rapidamente em cadeias longas.</figcaption>
</figure>

Pior do que a taxa de falha em si é o modo como ela se manifesta. Um software tradicional lança uma exceção e interrompe o processo. Um agente baseado em LLM tende a improvisar uma saída plausível para continuar a conversa. Três comportamentos aparecem com frequência em auditorias de produção:

- **Confusão entre intenção e execução:** o modelo descreve no texto que corrigiu uma configuração ou validou um endpoint, quando na verdade apenas leu o arquivo ou recebeu um timeout parcial.
- **Deriva de objetivo sob ruído:** depois de três ou quatro saídas extensas de terminal entrarem no histórico, restrições importantes definidas no início da sessão perdem peso na atenção do modelo.
- **Recuperação criativa indesejada:** diante de um bloqueio de permissão ou de um teste quebrado, o agente tenta contornar o sintoma (por exemplo, afrouxando uma asserção de teste) em vez de resolver a causa raiz.

Autonomia irrestrita não elimina trabalho humano. Ela troca o esforço previsível de implementar uma solução pelo esforço bem mais caro de fazer auditoria forense em uma execução não determinística.

## O custo oculto da orquestração e da poluição de contexto

Quando equipes percebem que um único prompt monolítico não sustenta fluxos complexos, a reação mais comum é plugar dezenas de ferramentas, servidores MCP e subagentes em uma malha aberta. A expectativa é que, com mais recursos disponíveis, o agente se torne mais inteligente. Na prática, o efeito costuma ser o inverso.

<figure markdown="1">
![Poluição de contexto e sobrecarga de ferramentas na orquestração de agentes](/assets/img/posts/por-que-a-ia-que-faz-tudo-ainda-falha/sec-2.jpg){ width="100%" }
<figcaption>Figura 2: Excesso de ferramentas expostas e históricos brutos degradam a seleção de ações e inflam a latência.</figcaption>
</figure>

Cada schema de ferramenta injetado no prompt disputa atenção com as instruções do negócio. Quando existem quatro ferramentas diferentes para buscar dados ou editar arquivos, a taxa de escolha ambígua cresce e a latência de prefill acompanha o tamanho do catálogo. O mesmo vale para saídas sem filtro: despejar 500 linhas de stack trace ou um JSON inteiro de resposta de API no histórico contamina todas as decisões seguintes e explode o consumo de tokens.

Equipes que conseguem colocar agentes em produção com estabilidade aplicam princípios clássicos de engenharia de sistemas distribuídos:

1. **Princípio do menor privilégio também no contexto:** cada etapa recebe apenas as duas ou três ferramentas estritamente necessárias para aquele trabalho, nunca o catálogo inteiro da empresa.
2. **Estado estruturado fora do chat:** identificadores, caminhos de arquivos, status de aprovação e resultados de validação ficam em memória tipada da aplicação, não enterrados em parágrafos de texto livre.
3. **Orçamento rígido de execução:** toda chamada tem teto claro de passos, tempo de resposta e retentativas. Passou do limite, o fluxo interrompe de forma limpa e aciona um fallback explícito.

## Contratos de dados como fronteira determinística

Se o modelo de linguagem é probabilístico por natureza, a camada que conecta o modelo ao ambiente externo precisa ser estritamente determinística. Confiar que o prompt "vai lembrar" o modelo de nunca sobrescrever um arquivo sem backup ou de sempre validar um caminho antes de executar um comando é receita para incidentes silenciosos.

A abordagem mais eficaz é tratar toda saída de decisão do agente como entrada não confiável de um cliente externo, submetendo cada passo a um contrato tipado antes que qualquer ferramenta seja invocada.

<figure markdown="1">
![Validação de contratos tipados entre o modelo de linguagem e as ferramentas](/assets/img/posts/por-que-a-ia-que-faz-tudo-ainda-falha/sec-3.jpg){ width="100%" }
<figcaption>Figura 3: Contratos de dados interceptam intenções ambíguas e impedem efeitos colaterais antes da execução.</figcaption>
</figure>

O exemplo abaixo, em Python com **Pydantic v2**, mostra um contrato de roteamento que bloqueia caminhos inseguros, impede ações destrutivas sem confiança mínima e exige aprovação humana quando o impacto operacional é alto:

```python
from typing import Literal
from pydantic import BaseModel, Field, model_validator


class ActionContract(BaseModel):
    operation: Literal["inspect", "patch", "deploy"] = Field(
        ..., description="Tipo de ação solicitada pelo agente"
    )
    target: str = Field(..., min_length=3, pattern=r"^[a-zA-Z0-9_./-]+$")
    confidence: float = Field(..., ge=0.0, le=1.0)
    dry_run: bool = True
    needs_approval: bool = False

    @model_validator(mode="after")
    def enforce_guardrails(self) -> "ActionContract":
        if ".." in self.target or self.target.startswith("/etc/"):
            raise ValueError("Caminho fora do perímetro permitido.")
        if self.operation == "deploy" and (self.confidence < 0.90 or not self.dry_run):
            self.needs_approval = True
        return self


def route_action(raw_payload: dict) -> str:
    contract = ActionContract.model_validate(raw_payload)
    if contract.needs_approval:
        return f"BLOQUEADO PARA REVISÃO: {contract.operation} em {contract.target}"
    return f"LIBERADO: {contract.operation} -> {contract.target} (dry_run={contract.dry_run})"
```

Esse padrão desloca a detecção de erro para o momento mais barato do ciclo: antes do efeito colateral acontecer. Se o modelo errar o nome de um campo ou tentar agir fora do escopo, o validador devolve um erro estruturado que o próprio loop consegue corrigir em uma retentativa controlada, sem tocar em nenhum recurso real.

## Arquiteturas híbridas e limites que realmente escalam

O caminho sustentável para usar IA em engenharia não passa por esperar um modelo onisciente que resolva tudo em um único loop aberto. Passa por desenhar sistemas híbridos onde cada camada assume apenas o que sabe fazer com previsibilidade.

Nessa divisão de trabalho, modelos mais capazes atuam na interpretação de requisitos ambíguos, planejamento e redação técnica; modelos leves e rápidos executam triagem, extração estruturada e rotinas locais de baixo custo; e código tradicional assume validação, persistência, controle de transação e verificação de pós-condições.

<figure markdown="1">
![Topologia híbrida combinando roteamento, validação tipada e verificação pós-execução](/assets/img/posts/por-que-a-ia-que-faz-tudo-ainda-falha/sec-4.jpg){ width="100%" }
<figcaption>Figura 4: Topologias híbridas combinam raciocínio probabilístico com barreiras determinísticas e fallback previsível.</figcaption>
</figure>

O fluxo abaixo resume essa separação de responsabilidades em produção:

```mermaid
flowchart LR
    Req[Demanda] --> Plan[Planejador LLM]
    Plan --> Val{Contrato Pydantic OK?}
    Val -->|Não| Fix[Correção Guiada max 2x]
    Fix --> Val
    Val -->|Sim| Gate{Alto Impacto?}
    Gate -->|Sim| Hum[Aprovação Humana]
    Gate -->|Não| Exec[Executor Especializado]
    Hum --> Exec
    Exec --> Check{Pós-condição OK?}
    Check -->|Sim| Done[Concluído]
    Check -->|Não| Roll[Rollback Controlado]
```

Adotar esse desenho exige abrir mão da promessa de marketing da "IA que faz tudo sozinha". Em troca, entrega o que realmente sustenta software em produção: comportamento auditável, custo previsível por tarefa e falhas contidas antes que cheguem ao usuário final.

Quando um agente falha em produção, o diagnóstico quase sempre aponta para o mesmo lugar: excesso de confiança na autonomia do modelo e falta de arquitetura ao redor dele. Com contratos explícitos, contexto enxuto e verificação determinística em cada fronteira, agentes deixam de ser experimentos frágeis e se tornam peças sólidas na caixa de ferramentas de engenharia.
