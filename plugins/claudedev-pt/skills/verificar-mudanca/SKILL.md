---
name: verificar-mudanca
description: "Prova que uma mudança de código funciona antes de dizer que está pronta. Use ao terminar funcionalidade ou correção, ao escolher testes ou ao criar a skill verify de um projeto. Não use para revisar PR de outra pessoa (use revisar-pr)."
---

# Verificar mudança

"Pronto" exige um comando rodado agora e a saída lida. Checar só a sintaxe não conta.

## Passos
1. Escreva em uma linha o que tem de ser verdade para o usuário.
2. Rode primeiro o barato: tipos, lint, testes do que mudou, build.
3. Use o sistema de verdade: abra a tela, chame a rota, execute o comando.
4. Em correção de bug, confirme que o teste novo falha sem a correção.
5. Mostre o comando e a linha da saída que prova. Se não der para verificar aqui, diga o que faltou.

Três rodadas sem passar na mesma conferência: pare, resuma e chame uma pessoa.

## Que teste escrever
| Tipo | Quando | Exemplo |
|---|---|---|
| Ponta a ponta | Jornada que o usuário faz | Do carrinho até a confirmação |
| Propriedade | Regra que vale para qualquer entrada | Saldo nunca fica negativo; repetir a ação não duplica |
| Diferencial | Reescrita ou migração | Sistema novo e antigo, mesmas entradas, mesma saída |

## Skill verify do projeto
Crie `.claude/skills/verify/SKILL.md` com o que só quem conhece o projeto sabe: como subir, como saber que subiu, como entrar, qual fluxo percorrer. Teste a partir de um clone novo.

## Armadilhas
- A mudança não altera o próprio avaliador. Teste de aceitação editado junto com o código pede revisão.
- Teste instável ensina o agente a repetir até passar. Ache a causa; se não achar, remova e registre o motivo.
- Em esforço baixo o modelo pode pular a verificação: peça por escrito.

## Fontes
Adaptação independente, em português, de artigos do claude.dev. Artigos lidos em 23/12/2026.
- [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/), 16/11/2026
- [Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/), 16/12/2026
- [Building with Claude Sonnet 5.5](https://claude.dev/blog/building-with-claude-sonnet-5-5/), 28/09/2026
