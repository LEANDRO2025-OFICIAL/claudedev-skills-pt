---
name: orquestrar-agentes
description: "Decide se vale usar vários agentes e desenha a divisão do trabalho, a conferência e o isolamento. Use em migração grande, auditoria ampla, pesquisa com muitas fontes ou triagem de conteúdo externo. Não use em código de rotina."
---

# Orquestrar agentes

## Vale a pena?
Comece com um agente. Use vários só se as partes são independentes, cada uma é grande e o resultado é conferível. No teste da Anthropic, um atendimento simulado, delegação obrigatória custou 55% a mais e revisor em cada chamada 89% a mais, este sem ganho de acerto.

## Padrão
| Situação | Desenho |
|---|---|
| Muitos itens iguais | Um agente por item, depois síntese |
| Afirmação que pode estar errada | Outro agente tenta derrubar |
| Escolher entre ideias | Gerar várias e comparar em pares |
| Tamanho desconhecido | Repetir até uma rodada não achar nada novo |
| Conteúdo de fora | Quarentena |

**Quarentena:** quem lê e-mail, página ou chamado não tem permissão para agir e devolve só um resumo estruturado. Quem age nunca vê o original.

## Briefing de cada agente
Objetivo e porquê, caminhos exatos, formato da resposta, critério de pronto e o que não tocar. Diga o limite real de tempo ou de tokens.

## Regras
- Uma pasta de trabalho (worktree) por agente que edita, sem dois no mesmo arquivo.
- Confira a evidência antes de aceitar o retorno. Resposta de agente não é prova.
- Confira o trabalho pronto contra o critério, devolva a falha específica e limite as tentativas.
- Dê um jeito de o agente avisar que falta arquivo ou credencial.
- Em execução longa: sem credencial no ambiente, rede fechada e uma pessoa para liberar bloqueio.

## Armadilhas
- Limite de tokens pequeno demais derruba o acerto.
- Ordenar mais de mil itens num pedido só perde qualidade: compare em pares.
- Papéis fixos que copiam o organograma atrapalham. Divida pelo contexto que cada parte precisa.
- Agentes tendem a desistir cedo de parte difícil. Peça o motivo antes de aceitar.

## Fontes
Adaptação independente, em português, de artigos do claude.dev. Artigos lidos em 23/12/2026.
- [A harness for every task: dynamic workflows](https://claude.dev/blog/a-harness-for-every-task-dynamic-workflows-in-claude-code/), 02/06/2026
- [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/), 08/12/2026
- [Safely scaling multi-agent teams with Claude Fable 5.2](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/), 09/11/2026
