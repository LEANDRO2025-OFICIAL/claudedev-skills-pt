---
name: tarefa-na-nuvem
description: "Prepara tarefa e ambiente para sessões do Claude Code na nuvem. Use ao mandar trabalho para a nuvem, rodar tarefas em paralelo, configurar rede e dependências ou quando a sessão não encontra o repositório."
---

# Tarefa na nuvem

## Antes
1. Envie os commits: a máquina clona do GitHub e não vê o que ficou só no seu computador.
2. Repositório privado precisa do aplicativo do Claude no GitHub ou de acesso enviado por `/web-setup`. Correção automática de PR exige o aplicativo.
3. Proteja a branch principal.

## Escreva como um chamado
O que está errado, como é o certo e o comando que prova.

    npm test falha às vezes. Ache o teste instável, corrija a causa no código, não no teste,
    e prove rodando a suíte 30 vezes seguidas.

`claude --cloud "<tarefa>"` abre a sessão e `claude --teleport` traz para o terminal.

## Ambiente
- Rede: o nível mais fechado que atende.
- Script de preparação: precisa terminar com código 0. Mire em cinco minutos ou menos para ficar em cache.
- O que a sessão precisa saber fica no repositório. A pasta pessoal `~/.claude` não vai.
- Variável de ambiente é visível a quem usa o ambiente: nunca segredo de produção.

## Em paralelo
- Divida por arquivo. As sessões não se enxergam.
- Depois de um merge, peça às outras para atualizar a branch.
- Cinco sessões consomem o limite do plano cerca de cinco vezes mais rápido.

## Armadilhas
- Máquina parada é recolhida, e arquivo sem commit pode se perder. Peça commits ao longo da tarefa.
- Comando demorado passa para segundo plano: conte com isso ao pedir a prova.
- Rotina agendada roda sem pedir aprovação. Limite o que ela alcança.

## Fontes
Adaptação independente, em português, de artigos do claude.dev. Artigos lidos em 23/12/2026.
- [Claude Code in the cloud](https://claude.dev/blog/claude-code-in-the-cloud/), 06/10/2026
- [Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/), 16/12/2026
