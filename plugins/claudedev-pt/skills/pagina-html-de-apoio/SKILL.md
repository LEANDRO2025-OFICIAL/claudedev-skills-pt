---
name: pagina-html-de-apoio
description: "Gera página HTML única para comparar opções, explicar código, revisar diff, planejar ou editar dados. Use quando o plano em texto passou de cem linhas, há escolha visual ou alguém precisa entender rápido."
---

# Página HTML de apoio

## Escolha o formato
| Necessidade | Página |
|---|---|
| Decidir direção visual | Grade com opções bem diferentes, cada uma com sua troca |
| Aprovar plano | Telas simuladas, fluxo de dados e trechos críticos |
| Entender PR | Diff com notas na margem e cor por gravidade |
| Entender código | Diagrama, três ou quatro trechos comentados e armadilhas |
| Ajustar dados ou parâmetros | Editor com prévia e botão de copiar |

## Regras
- Um arquivo, sem dependência externa, legível no celular.
- Conteúdo real do projeto. Nada de número inventado.
- Texto vindo de fora entra como texto (`textContent`), nunca como HTML.
- Editor termina com "copiar" em Markdown, JSON ou diff, para o resultado voltar ao trabalho.
- Sem segredo nem dado pessoal: a página pode ser compartilhada.

Guarde a página aprovada e entregue à sessão que vai construir e à que vai conferir.

## Armadilhas
- Gasta mais tokens que Markdown. Resposta curta fica em texto.
- Opções que mudam só a cor não ajudam: varie estrutura, densidade e tom.

## Fontes
Adaptação independente, em português, de artigos do claude.dev. Artigos lidos em 23/12/2026.
- [The unreasonable effectiveness of HTML](https://claude.dev/blog/using-claude-code-the-unreasonable-effectiveness-of-html/), 20/05/2026
