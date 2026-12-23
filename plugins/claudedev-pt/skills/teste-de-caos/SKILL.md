---
name: teste-de-caos
description: "Prepara um sistema para lançamento com carga alta e falhas provocadas em homologação, em ciclo de medir, corrigir e repetir. Use antes de lançamento, migração ou pico esperado. Nunca use em produção nem em sistema de terceiro."
---

# Teste de caos

Só em cópia de homologação do próprio sistema, com dados fictícios. Confirme o endereço antes de cada execução.

## Preparação
1. Escreva as regras que não podem quebrar. Exemplo: edição confirmada nunca se perde.
2. Cada operação informa nome, duração e volume, como linhas lidas e devolvidas no banco.
3. Defina o que o agente muda sozinho (fácil de desfazer) e o que exige aprovação (esquema, forma de guardar dados).
4. Combine o teto de gasto da infraestrutura e dos tokens.

## Ciclo
1. Escolha um cenário.
2. Rode a carga, perto de dez vezes a real, e provoque a falha.
3. Leia a telemetria e proponha a causa.
4. Corrija, publique em homologação e repita o mesmo cenário.
5. Se a medida não confirmar a hipótese, desfaça.

## Cenários
- Servidor derrubado no meio do uso.
- Banco parado por alguns segundos.
- Publicação durante o pico.
- Todos reconectando ao mesmo tempo.
- Um único registro com muita gente em cima.

## Entrega
Tabela com cenário, resultado, correção e o que continua frágil. Correção arriscada vai com chave para desligar.

## Armadilhas
- Palpite sobre memória costuma errar: meça antes de corrigir.
- Falta de telemetria se resolve antes de continuar.
- O caso original custou cerca de US$ 125 mil em uso de modelo. Sistema pequeno pede poucos cenários e um agente.

## Fontes
Adaptação independente, em português, de artigos do claude.dev. Artigos lidos em 23/12/2026.
- [Using a "chaos loop" to harden the Claude Docs launch](https://claude.dev/blog/chaos-loop-claude-docs-launch/), 17/11/2026
