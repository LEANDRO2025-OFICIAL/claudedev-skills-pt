---
name: pedir-ao-claude
description: "Transforma um pedido vago em um pedido que o Claude executa por inteiro: objetivo, critério de pronto, limites e forma de conferir. Use ao preparar tarefa longa, briefing ou quando o resultado sai raso ou fora do esperado."
---

# Pedir ao Claude

## Monte o pedido
1. Objetivo e porquê, numa mensagem só. Deixe o caminho em aberto.
2. "Pronto significa": condições que dá para conferir.
3. O que não pode mudar.
4. Quando parar e perguntar.
5. Quanto testar.
6. O material original: rascunho, foto ou tela, em vez da descrição dele.

Pedido ainda vago: peça para ser entrevistado sobre o que falta, grave a especificação e construa em sessão nova.

## Modelos
Migração:

    Migre [área] do cliente antigo para o novo.
    Pronto significa: tudo usa o novo, o antigo foi apagado e a suíte passa.
    Pare só se um teste falhar por motivo que você não consiga explicar.

Desempenho:

    [Operação] está lenta. Meça primeiro e corrija a maior causa.
    Mantenha a mudança só se ficar claramente mais rápida e os testes passarem.
    Mostre os tempos de antes e depois.

Pesquisa: acrescente "Marque o que não conseguiu confirmar e diga onde procurou".

## Depois do primeiro resultado
- Retorno específico ("a foto do topo corta o rosto no celular"), não "melhore".
- O que o público vai ver ganha crítica de um subagente novo e outra passada, com no máximo duas rodadas.
- Fim de tarefa longa em três blocos: o que depende de mim, o que mudou, o que foi achado.

## Armadilhas
- Em design, diga pelo nome os padrões a excluir. "Evite cara genérica" não basta.
- "Pense passo a passo" não ajuda modelos que já pensam sempre.
- Animação não tem teste que diga se ficou boa: uma pessoa olha.

## Fontes
Adaptação independente, em português, de artigos do claude.dev. Artigos lidos em 23/12/2026.
- [Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/), 21/12/2026
- [Getting the most out of Opus 5.5](https://claude.dev/blog/getting-the-most-out-of-opus-5-5/), 22/09/2026
- [Using Claude Code: Spending your effort](https://claude.dev/blog/spending-your-effort/), 25/09/2026
- [The unreasonable effectiveness of HTML](https://claude.dev/blog/using-claude-code-the-unreasonable-effectiveness-of-html/), 20/05/2026
