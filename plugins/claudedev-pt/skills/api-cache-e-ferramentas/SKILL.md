---
name: api-cache-e-ferramentas
description: "Projeta chamadas à API do Claude com cache de prompt, poucas ferramentas e compatibilidade com os modelos atuais. Use ao criar agente próprio, quando o cache não acerta, o modelo usa mal uma ferramenta ou a API devolve erro 400 após migração."
---

# API: cache e ferramentas

## Ordem do pedido
Do fixo ao variável: instruções e ferramentas, contexto do projeto, contexto da sessão, mensagens. O cache vale para o começo idêntico; um caractere diferente invalida o que vem depois.

- Data, hora e estado vão na mensagem nova, nunca na instrução fixa.
- Ferramentas sempre na mesma ordem e completas. Muitas: use `defer_loading`.
- Outro modelo no meio da conversa refaz o cache. Use subagente com resumo.
- Resumo de conversa longa reaproveita a mesma instrução e as mesmas ferramentas.
- Monitore a taxa de acerto do cache como disponibilidade.

## Ferramentas
- Poucas, cada uma com uma função e descrição de uso nela mesma.
- Resposta estruturada pede ferramenta própria, não formato combinado em texto.
- Deixe o modelo buscar o contexto em vez de receber tudo pronto.
- Reveja a cada modelo novo: ajuda antiga pode virar freio.

## Ao migrar, confira na documentação atual
- `tool_choice` `any` ou `tool` devolve 400 no Sonnet 5.5, Opus 5.5 e Fable 5.2. Use `auto` com ferramentas `strict`.
- O histórico só cresce. Alterar mensagem, instrução ou ferramenta anterior a um bloco de pensamento pode dar 400.
- A resposta pode começar com bloco `thinking`: percorra os blocos pelo `type`.
- Pensamento conta em `max_tokens`. Código com agente: 128.000, com streaming.
- Leia `stop_reason` antes de usar a saída, inclusive `refusal` e `schema_enforcement_failed`.

## Fontes
Adaptação independente, em português, de artigos do claude.dev. Artigos lidos em 23/12/2026.
- [Prompt caching is everything](https://claude.dev/blog/lessons-from-building-claude-code-prompt-caching-is-everything/), 30/04/2026
- [Seeing like an agent](https://claude.dev/blog/seeing-like-an-agent/), 10/04/2026
- [Building with Claude Sonnet 5.5](https://claude.dev/blog/building-with-claude-sonnet-5-5/), 28/09/2026
- [Which Claude model should you build with?](https://claude.dev/blog/which-claude-model-should-you-build-with/), 09/11/2026
- [Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/), 21/12/2026
