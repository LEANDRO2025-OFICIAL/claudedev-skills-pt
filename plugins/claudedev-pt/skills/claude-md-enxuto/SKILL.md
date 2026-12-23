---
name: claude-md-enxuto
description: "Escreve ou enxuga o CLAUDE.md e as instruções de um projeto. Use ao criar CLAUDE.md, quando o Claude ignora uma regra, quando há instruções em conflito ou ao trocar de modelo. Não use para criar skill (use criar-skill)."
---

# CLAUDE.md enxuto

Objetivo: deixar só o que o Claude não descobre lendo o repositório.

## Passos
1. Leia o CLAUDE.md, os arquivos que ele importa e as skills do projeto.
2. Classifique cada linha com a tabela abaixo.
3. Mostre o diff com o motivo de cada corte e espere aprovação. Regra de lei, dinheiro, segurança ou contrato só sai com autorização explícita.

| Linha | Destino |
|---|---|
| Árvore de pastas, descrição do código | Apagar: está no repositório |
| "Pense bem", "seja minucioso" | Apagar: use o nível de esforço |
| Correção de defeito de modelo antigo | Apagar e testar sem ela |
| Passo a passo longo | Mover para uma skill |
| O que um linter pega | Mover para o linter |
| Regra que nunca pode falhar | Mover para trava (skill travas-do-agente) |
| Duas regras que se contradizem | Manter uma |
| Comando de teste, armadilha, decisão tomada fora do código | Manter, com o porquê |

## Blocos úteis
Adapte, não cole tudo.

    Rode os testes do que mudou, uma vez. Rode a suíte completa uma vez, no fim.
    Faça o que foi pedido. Se notar outro trabalho, liste no fim e não mexa.
    Se um passo não depende de mim, siga. Pare só antes de algo destrutivo ou quando não der para continuar sem mim.

## Armadilhas
- Maiúsculas e "IMPORTANTE" não consertam regra ignorada. O arquivo está grande demais ou a regra devia ser trava.
- Regra que manda cortar gramática para economizar deixa a resposta difícil de ler.
- `/doctor prompt-audit` aponta instruções ultrapassadas. Rode a cada modelo novo e confira o tamanho com `/context`.

## Fontes
Adaptação independente, em português, de artigos do claude.dev. Artigos lidos em 23/12/2026.
- [Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/), 16/12/2026
- [The new rules of context engineering](https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models/), 24/07/2026
- [Getting the most out of Opus 5.5](https://claude.dev/blog/getting-the-most-out-of-opus-5-5/), 22/09/2026
- [Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/), 21/12/2026
