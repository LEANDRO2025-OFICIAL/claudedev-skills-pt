---
name: travas-do-agente
description: "Configura limites que o Claude Code não consegue ignorar: regras deny, sandbox, hooks, CI e proteção de branch. Use ao proteger repositório, credenciais ou produção, ou quando uma regra em texto foi desrespeitada."
---

# Travas do agente

Texto orienta, trava impede. Para cada risco, pergunte: se der errado uma vez, dá para desfazer? Se não dá, precisa de trava.

## Qual camada usar
| Camada | Segura | Não segura |
|---|---|---|
| Regra `deny` | Comando ou leitura com aquele texto | Script que faz o mesmo por outro caminho |
| Sandbox | Escrita e rede dos comandos e seus filhos | Leitura da maioria dos arquivos, por padrão |
| Hook | Conferência ao terminar ou antes de uma ação | Nada, se sair com código 1 |
| CI e proteção de branch | O que entra na branch principal | O que acontece antes do push |

## Ponto de partida
`.claude/settings.json` na raiz do repositório. Abra o Claude Code na raiz, senão o arquivo é ignorado.

```json
{
  "permissions": {
    "deny": [
      "Read(.env)",
      "Read(.env.local)",
      "Bash(git * --hard*)",
      "Bash(git clean *)",
      "Bash(git restore *)",
      "Bash(gh pr merge *)"
    ]
  }
}
```

Chaves da pasta pessoal vão no arquivo do usuário: `Read(~/.ssh/**)`, `Read(~/.aws/**)`.

## Passos
1. Rode `/permissions` e apague permissões antigas ou largas.
2. Liste o que não tem volta no projeto e escreva as regras `deny`.
3. Ligue o `/sandbox` e teste: peça para criar um arquivo fora da pasta. Tem de falhar.
4. Hook de parada roda a checagem do projeto. Código 0 passa, 2 devolve o erro ao Claude, qualquer outro deixa passar.
5. Repita a checagem no CI, como exigência da branch principal.
6. Prove: quebre um teste de propósito e veja a trava agir.

## Armadilhas
- Conversas de projeto na nuvem não leem o `.claude/settings.json` do repositório. Ali só CI e proteção de branch seguram.
- Windows nativo não tem sandbox. Linux e WSL2 precisam de `bubblewrap` e `socat`.
- Um repositório clonado traz a própria configuração e pode afrouxar a sua: leia antes de abrir.
- Proteja contra edição pelo agente os hooks, o script de checagem e os testes de aceitação.
- O modo automático reduz o risco, não elimina. Mudança em produção continua com revisão humana.

## Fontes
Adaptação independente, em português, de artigos do claude.dev. Artigos lidos em 23/12/2026.
- [Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/), 16/12/2026
- [Getting started with Claude Code mods](https://claude.dev/blog/getting-started-with-claude-code-mods/), 01/10/2026
