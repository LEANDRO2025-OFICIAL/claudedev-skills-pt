---
name: avaliar-ia
description: "Cria avaliação para produto que usa IA e melhora prompt, modelo ou custo com medida. Use ao mudar prompt ou modelo, comparar versões, reduzir gasto de API ou quando a IA erra em produção."
---

# Avaliar IA

## Casos
1. Conversas reais de produção, depois de resolver retenção e dado pessoal.
2. Erros relatados e chamados.
3. De 5 a 10 casos escritos à mão.
4. Casos sintéticos, por último.

Duas pessoas que entendem do assunto devem dar o mesmo veredito. Tudo o que o avaliador cobra está no enunciado.

## Avaliador
- Resposta fechada (rótulo, JSON, teste): confira por código.
- Resposta aberta: modelo juiz com lista de afirmações verificáveis, não nota de 1 a 5. O juiz não é o modelo avaliado.
- Comparação em pares: ordem sorteada, sem dizer qual é a atual.
- Leia uma amostra antes de confiar. Rode o avaliador duas vezes na mesma resposta.

## Melhorar
1. Separe os casos ao acaso em treino e teste.
2. Meça a variação entre repetições. Ganho menor que ela não conta.
3. Uma mudança por rodada, na causa.
4. Fica só se treino e teste melhorarem. Subiu só no treino: desfaça.
5. Dois ou três ciclos sem avanço: agrupe as falhas por causa e reveja casos e avaliador.

Base já em cerca de 95%: o alvo passa a ser custo ou tempo.

No Claude Code: `/claude-api build-eval` e `/claude-api hillclimb`.

## Armadilhas
- Colar falhas no prompt decora o teste.
- Caso que falha sempre costuma ser enunciado ambíguo.
- Tempo esgotado e erro de API não são erro do modelo: separe.
- O gabarito não pode estar ao alcance do modelo.

## Fontes
Adaptação independente, em português, de artigos do claude.dev. Artigos lidos em 23/12/2026.
- [Automating eval design and hillclimbing with Claude](https://claude.dev/blog/automating-eval-design-and-hillclimbing/), 28/09/2026
- [Which Claude model should you build with?](https://claude.dev/blog/which-claude-model-should-you-build-with/), 09/11/2026
