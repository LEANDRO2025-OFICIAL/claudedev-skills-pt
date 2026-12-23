---
name: escolher-modelo-e-esforco
description: "Escolhe modelo e nível de esforço e reduz o custo de uma tarefa no Claude Code ou na API. Use quando perguntarem qual modelo usar, por que ficou caro ou lento, ou se vale subir o esforço."
---

# Escolher modelo e esforço

Nomes e preços mudam. Confira a página atual de modelos antes de citar valor.

## Modelo
| Trabalho | Comece por |
|---|---|
| Dúvida, código e análise do dia a dia | Opus |
| Escopo fechado, com especificação e teste | Sonnet |
| Classificar, extrair, ler log em volume | Haiku |
| Muito difícil, longo e sem supervisão | Fable |

## Esforço
| Nível | Quando |
|---|---|
| low | Esboço, mudança mecânica, conversa rápida |
| medium | Engenharia comum |
| high | Bug em código antigo, casos de borda, segurança |
| acima | Só com ganho medido |

## Resultado fraco, nesta ordem
1. Dê uma verificação que o modelo consiga rodar.
2. Suba um nível de esforço.
3. Troque de modelo, começando em esforço menor.

Esforço conserta caso esquecido, não abordagem errada. Para abordagem errada, reescreva o pedido.

## Gastar menos
- `/clear` entre assuntos e `/compact` antes de uma pausa longa, não depois.
- Escolha modelo e conectores no início. Trocar no meio refaz o cache.
- Leitura pesada em subagente com `model: haiku` ou `model: sonnet`; edição e decisão no principal.
- Com checagem automática, rode em low e repita só as falhas em high.
- `/usage` ao fim da tarefa: muita saída para mudança pequena indica esforço demais ou retrabalho.

## Armadilhas
- O nível de esforço não equivale entre modelos: teste de novo ao trocar.
- Compare custo por tarefa concluída, não por token. Repetir custa mais que a economia.

## Fontes
Adaptação independente, em português, de artigos do claude.dev. Artigos lidos em 23/12/2026.
- [Which Claude model should you build with?](https://claude.dev/blog/which-claude-model-should-you-build-with/), 09/11/2026
- [Using Claude Code: Spending your effort](https://claude.dev/blog/spending-your-effort/), 25/09/2026
- [What a task costs on Opus 5.5](https://claude.dev/blog/what-a-task-costs-on-opus-5-5/), 25/09/2026
- [Building with Claude Sonnet 5.5](https://claude.dev/blog/building-with-claude-sonnet-5-5/), 28/09/2026
- [Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/), 21/12/2026
