---
name: criar-skill
description: "Cria ou melhora uma skill do Claude: gatilho, armadilhas, arquivos de apoio e teste. Use ao escrever SKILL.md, quando a skill não dispara, dispara à toa ou duas competem."
---

# Criar skill

## Antes
Escreva em uma linha o que o Claude erra hoje sem ela. Sem resposta, não crie. Se já existe skill parecida, melhore a existente.

## Tipo
Encaixe em um só: referência de biblioteca, verificação de produto, dados, processo da equipe, modelo de código, qualidade e revisão, publicação, diagnóstico, operação de infraestrutura. Se cabe em vários, divida.

## Escreva
1. `description` é gatilho para o modelo: quando usar, frases que a pessoa diria, quando não usar.
2. O corpo traz objetivo, limites e o que é específico da casa. Não ensine o que o modelo sabe.
3. Armadilhas: falhas reais, com o sintoma e o certo. É a parte mais valiosa.
4. Detalhe longo em `references/`, modelo de saída em `assets/`, conta exata em script. Diga quando ler cada um.
5. Ação com efeito externo: `disable-model-invocation: true`.

## Teste
- Três pedidos reais que devem disparar e um parecido que não deve.
- Compare o resultado com e sem a skill.
- A cada falha nova, uma linha em armadilhas.

## Armadilhas
- Roteiro rígido demais impede o Claude de se adaptar.
- Toda skill instalada ocupa contexto pela descrição: desligue as que ninguém usa.
- Skill de verificação costuma dar o maior retorno. Comece por ela.

## Fontes
Adaptação independente, em português, de artigos do claude.dev. Artigos lidos em 23/12/2026.
- [How we use skills](https://claude.dev/blog/lessons-from-building-claude-code-how-we-use-skills/), 03/06/2026
- [The new rules of context engineering](https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models/), 24/07/2026
