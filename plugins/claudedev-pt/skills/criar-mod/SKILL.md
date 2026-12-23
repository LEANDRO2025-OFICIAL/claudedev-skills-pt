---
name: criar-mod
description: "Cria, testa ou avalia um mod do Claude Code, módulo que reage a eventos, segura comandos ou desenha painel. Use ao pedir painel, aviso ou comportamento novo no Claude Code, ou antes de instalar mod de terceiro."
---

# Criar mod

Mod é um módulo JavaScript ou TypeScript dentro de um plugin. Precisa do Claude Code 2.1.287 ou mais novo.

## Precisa mesmo de um mod?
- Bloqueio que não pode falhar: regra de permissão.
- Um comando a cada evento: hook comum.
- Estado durante a sessão ou interface própria: mod.

## Estrutura
```
meu-mod/
├── .claude-plugin/plugin.json
└── hooks/
    ├── hooks.json        {"modules": ["./meu-mod.mjs"]}
    └── meu-mod.mjs
```

```js
export function register(on) {
  on("tool.call", { tool: "Bash" }, async ($, e, next) => {
    return next(e);
  });
}
```

`next(e)` passa o evento adiante. Para recusar, devolva `{ deny: "motivo" }` sem chamar `next`. A lista de eventos está na [documentação de mods](https://code.claude.com/docs/en/mods).

## Passos
1. `claude --plugin-dir ./meu-mod` para experimentar.
2. `claude plugin validate ./meu-mod` e `claude plugin test ./meu-mod`.
3. Publique num marketplace e instale com `claude plugin install`.

## Antes de instalar mod de terceiro
Leia o código inteiro: roda com o mesmo acesso do Claude Code. Procure rede, leitura de credencial e comando executado.

## Armadilhas
- Mod que lê o texto do comando é aviso, não barreira: `$(...)`, apelidos e scripts passam por ele.
- Se não aparecer depois de `/reload-plugins`, reinicie o Claude Code.

## Fontes
Adaptação independente, em português, de artigos do claude.dev. Artigos lidos em 23/12/2026.
- [Getting started with Claude Code mods](https://claude.dev/blog/getting-started-with-claude-code-mods/), 01/10/2026
