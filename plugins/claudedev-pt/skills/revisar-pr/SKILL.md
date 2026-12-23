---
name: revisar-pr
description: "Revisa um PR ou monta o processo de revisão com REVIEW.md, níveis de risco e aprovação humana. Use ao revisar diff, reduzir ruído de revisor automático ou decidir quem precisa aprovar."
---

# Revisar PR

## Revisão
1. Leia o pedido original e o diff atual, não uma versão antiga.
2. Procure o que faria você barrar o merge: defeito, falha de segurança, perda de dado, pedido não atendido.
3. Cada achado traz arquivo, linha, por que está errado e como demonstrar.
4. Marque como Importante, Detalhe ou Já existia. No máximo cinco detalhes; estilo é trabalho do linter.
5. Problema repetido: aponte o padrão uma vez, com todos os lugares.
6. Comece pelo total de achados. Se não há nada, diga isso.

Nas rodadas seguintes, veja só o que mudou. Depois de três rodadas, repense a abordagem.

## Quem aprova
O risco da mudança decide, não o autor.

| Risco | Exemplos | Aprovação |
|---|---|---|
| Baixo | Texto, documentação, adição atrás de chave desligada | Checagens verdes |
| Médio | Mudança comum de produto | Uma pessoa |
| Alto | Login, cobrança, dado pessoal, credencial, CI, instalador | Duas pessoas; em equipe pequena, ao menos uma que não escreveu |

Comece rígido e afrouxe com evidência. Aprovação de agente não conta como humana.

## REVIEW.md
Escreva o que é falha grave neste repositório, a prova exigida, o que ignorar e o limite de detalhes. A revisão lê a versão da branch principal, para o PR não mudar o próprio juiz.

## Descrição do PR
Como foi testado, risco e como desfazer.

## Comandos
`/code-review` revisa a branch e `/security-review` olha segurança. O `/ship` faz commit de tudo o que está pendente: rode `git status` antes.

## Armadilhas
- Revisor automático não pega tudo. Mantenha testes e análise estática.
- Vários revisores somam ruído. Ajuste um.
- Padrão que apareceu em dois PRs vira regra, lint ou teste.
- Acompanhe reversões e incidentes: são a medida real da revisão.

## Fontes
Adaptação independente, em português, de artigos do claude.dev. Artigos lidos em 23/12/2026.
- [How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/), 15/10/2026
- [Our PRs doubled every 45 days](https://claude.dev/blog/our-prs-doubled-every-45-days/), 08/12/2026
- [A practical guide to shipping with Claude Code](https://claude.dev/blog/the-work-after-you-open-a-pr/), 24/11/2026
- [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/), 16/11/2026
