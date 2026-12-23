# Skills do claude.dev em português

16 skills para o Claude Code, criadas a partir dos 25 artigos publicados no [claude.dev](https://claude.dev/) até 23/12/2026.

**Projeto independente da LS AGI Brasil. Não é oficial, nem apoiado ou revisado pela Anthropic.** Claude e Claude Code são marcas da Anthropic. Os textos são adaptações próprias, com crédito e link para cada artigo.

## Instalar

```
/plugin marketplace add LEANDRO2025-OFICIAL/claudedev-skills-pt
/plugin install claudedev-pt@claudedev-skills-pt
```

Uma skill é acionada pelo assunto ou pelo nome, como `/claudedev-pt:verificar-mudanca`. Para usar só uma, copie a pasta dela para `.claude/skills/` do seu projeto.

## Skills

| Skill | O que faz |
|---|---|
| [`claude-md-enxuto`](plugins/claudedev-pt/skills/claude-md-enxuto/SKILL.md) | Escreve ou enxuga o CLAUDE.md e as instruções de um projeto |
| [`travas-do-agente`](plugins/claudedev-pt/skills/travas-do-agente/SKILL.md) | Configura limites que o Claude Code não consegue ignorar: regras deny, sandbox, hooks, CI e proteção de branch |
| [`verificar-mudanca`](plugins/claudedev-pt/skills/verificar-mudanca/SKILL.md) | Prova que uma mudança de código funciona antes de dizer que está pronta |
| [`revisar-pr`](plugins/claudedev-pt/skills/revisar-pr/SKILL.md) | Revisa um PR ou monta o processo de revisão com REVIEW.md, níveis de risco e aprovação humana |
| [`pedir-ao-claude`](plugins/claudedev-pt/skills/pedir-ao-claude/SKILL.md) | Transforma um pedido vago em um pedido que o Claude executa por inteiro: objetivo, critério de pronto, limites e forma de conferir |
| [`escolher-modelo-e-esforco`](plugins/claudedev-pt/skills/escolher-modelo-e-esforco/SKILL.md) | Escolhe modelo e nível de esforço e reduz o custo de uma tarefa no Claude Code ou na API |
| [`criar-skill`](plugins/claudedev-pt/skills/criar-skill/SKILL.md) | Cria ou melhora uma skill do Claude: gatilho, armadilhas, arquivos de apoio e teste |
| [`orquestrar-agentes`](plugins/claudedev-pt/skills/orquestrar-agentes/SKILL.md) | Decide se vale usar vários agentes e desenha a divisão do trabalho, a conferência e o isolamento |
| [`tarefa-na-nuvem`](plugins/claudedev-pt/skills/tarefa-na-nuvem/SKILL.md) | Prepara tarefa e ambiente para sessões do Claude Code na nuvem |
| [`rotina-automatica`](plugins/claudedev-pt/skills/rotina-automatica/SKILL.md) | Desenha automação recorrente com agente, como resumo diário, triagem ou monitoramento, sem repetir nem perder item |
| [`avaliar-ia`](plugins/claudedev-pt/skills/avaliar-ia/SKILL.md) | Cria avaliação para produto que usa IA e melhora prompt, modelo ou custo com medida |
| [`api-cache-e-ferramentas`](plugins/claudedev-pt/skills/api-cache-e-ferramentas/SKILL.md) | Projeta chamadas à API do Claude com cache de prompt, poucas ferramentas e compatibilidade com os modelos atuais |
| [`desempenho-web`](plugins/claudedev-pt/skills/desempenho-web/SKILL.md) | Encontra e corrige lentidão em site ou aplicativo web medindo a jornada do usuário e protegendo o ganho |
| [`teste-de-caos`](plugins/claudedev-pt/skills/teste-de-caos/SKILL.md) | Prepara um sistema para lançamento com carga alta e falhas provocadas em homologação, em ciclo de medir, corrigir e repetir |
| [`pagina-html-de-apoio`](plugins/claudedev-pt/skills/pagina-html-de-apoio/SKILL.md) | Gera página HTML única para comparar opções, explicar código, revisar diff, planejar ou editar dados |
| [`criar-mod`](plugins/claudedev-pt/skills/criar-mod/SKILL.md) | Cria, testa ou avalia um mod do Claude Code, módulo que reage a eventos, segura comandos ou desenha painel |

## De qual artigo veio cada uma

| Artigo | Data | Skills |
|---|---|---|
| [Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/) | 16/12/2026 | `claude-md-enxuto`, `travas-do-agente`, `verificar-mudanca`, `tarefa-na-nuvem` |
| [Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/) | 21/12/2026 | `claude-md-enxuto`, `pedir-ao-claude`, `escolher-modelo-e-esforco`, `api-cache-e-ferramentas`, `desempenho-web` |
| [Our PRs doubled every 45 days](https://claude.dev/blog/our-prs-doubled-every-45-days/) | 08/12/2026 | `revisar-pr` |
| [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) | 08/12/2026 | `orquestrar-agentes` |
| [A practical guide to shipping with Claude Code](https://claude.dev/blog/the-work-after-you-open-a-pr/) | 24/11/2026 | `revisar-pr` |
| [Using a "chaos loop" to harden the Claude Docs launch](https://claude.dev/blog/chaos-loop-claude-docs-launch/) | 17/11/2026 | `teste-de-caos` |
| [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) | 16/11/2026 | `verificar-mudanca`, `revisar-pr` |
| [Safely scaling multi-agent teams with Claude Fable 5.2](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/) | 09/11/2026 | `orquestrar-agentes` |
| [Which Claude model should you build with?](https://claude.dev/blog/which-claude-model-should-you-build-with/) | 09/11/2026 | `escolher-modelo-e-esforco`, `avaliar-ia`, `api-cache-e-ferramentas` |
| [How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/) | 15/10/2026 | `revisar-pr` |
| [Building effective agent automations](https://claude.dev/blog/building-effective-agent-automations/) | 08/10/2026 | `rotina-automatica` |
| [Claude Code in the cloud](https://claude.dev/blog/claude-code-in-the-cloud/) | 06/10/2026 | `tarefa-na-nuvem` |
| [Getting started with Claude Code mods](https://claude.dev/blog/getting-started-with-claude-code-mods/) | 01/10/2026 | `travas-do-agente`, `criar-mod` |
| [Automating eval design and hillclimbing with Claude](https://claude.dev/blog/automating-eval-design-and-hillclimbing/) | 28/09/2026 | `avaliar-ia` |
| [Building with Claude Sonnet 5.5](https://claude.dev/blog/building-with-claude-sonnet-5-5/) | 28/09/2026 | `verificar-mudanca`, `escolher-modelo-e-esforco`, `api-cache-e-ferramentas` |
| [Using Claude Code: Spending your effort](https://claude.dev/blog/spending-your-effort/) | 25/09/2026 | `pedir-ao-claude`, `escolher-modelo-e-esforco` |
| [What a task costs on Opus 5.5](https://claude.dev/blog/what-a-task-costs-on-opus-5-5/) | 25/09/2026 | `escolher-modelo-e-esforco` |
| [How we made claude.ai 3x faster in two weeks](https://claude.dev/blog/how-we-made-claude-ai-faster/) | 23/09/2026 | `desempenho-web` |
| [Getting the most out of Opus 5.5](https://claude.dev/blog/getting-the-most-out-of-opus-5-5/) | 22/09/2026 | `claude-md-enxuto`, `pedir-ao-claude` |
| [The new rules of context engineering](https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models/) | 24/07/2026 | `claude-md-enxuto`, `criar-skill` |
| [How we use skills](https://claude.dev/blog/lessons-from-building-claude-code-how-we-use-skills/) | 03/06/2026 | `criar-skill` |
| [A harness for every task: dynamic workflows](https://claude.dev/blog/a-harness-for-every-task-dynamic-workflows-in-claude-code/) | 02/06/2026 | `orquestrar-agentes` |
| [The unreasonable effectiveness of HTML](https://claude.dev/blog/using-claude-code-the-unreasonable-effectiveness-of-html/) | 20/05/2026 | `pedir-ao-claude`, `pagina-html-de-apoio` |
| [Prompt caching is everything](https://claude.dev/blog/lessons-from-building-claude-code-prompt-caching-is-everything/) | 30/04/2026 | `api-cache-e-ferramentas` |
| [Seeing like an agent](https://claude.dev/blog/seeing-like-an-agent/) | 10/04/2026 | `api-cache-e-ferramentas` |

## Limites

- Comandos, modelos e preços mudam. Confira a [documentação oficial](https://code.claude.com/docs).
- As skills orientam o modelo e não substituem revisão humana, teste ou auditoria de segurança.
- Achou erro ou artigo novo? Abra uma issue.

## Licença

[MIT](LICENSE) para os textos deste repositório. Os artigos originais pertencem aos seus autores.
