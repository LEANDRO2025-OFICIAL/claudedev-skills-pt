---
name: desempenho-web
description: "Encontra e corrige lentidão em site ou aplicativo web medindo a jornada do usuário e protegendo o ganho. Use quando a página demora, a digitação trava, o layout pula ou o desempenho piora a cada versão."
---

# Desempenho web

## Meça
1. Escolha poucas jornadas: abrir, começar, carregar, enviar.
2. Cada medida começa na ação do usuário e termina no resultado visível. Separe navegador e servidor.
3. Use o percentil 75 de uso real, além do laboratório.

## Melhore
1. Ataque a maior causa medida.
2. Teste antes da otimização, para provar que o comportamento não mudou.
3. Prove o ganho no relógio. Descarte ganho pequeno que complica a manutenção.
4. Libere aos poucos, com chave para desligar.

## Onde procurar
- Tela inicial que só responde depois de o framework carregar: entregue HTML estático utilizável antes.
- Componentes que redesenham a cada tecla.
- Área montada de novo a cada navegação, que poderia ficar pronta.
- Dados que dá para buscar quando o ponteiro passa sobre o link.
- Conteúdo que chega tarde e empurra a página.
- Seletor `:root:has()`, caro a cada mudança na página.
- Recarga escondida (`location.reload()`) e trabalho repetido em aba parada.

## Proteja
Tempo em milissegundos varia demais para barrar o CI. Use contagem estável, como instruções ou redesenhos, depois de provar que ela acompanha o tempo real. O limite só desce.

## Armadilhas
- Laboratório não mostra recarga escondida nem salto de layout tardio.
- Entrega estática que difere um pixel da final estraga o efeito.

## Fontes
Adaptação independente, em português, de artigos do claude.dev. Artigos lidos em 23/12/2026.
- [How we made claude.ai 3x faster in two weeks](https://claude.dev/blog/how-we-made-claude-ai-faster/), 23/09/2026
- [Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/), 21/12/2026
