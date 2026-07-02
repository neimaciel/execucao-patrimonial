# 💰 Execução e Busca de Patrimônio

> Ganhar e não levar é perder com custas. Esta skill sequencia a constrição (Sisbajud com teimosinha → Renajud → Infojud → CNIB), investiga patrimônio por fontes lícitas, ataca a blindagem (fraude à execução, IDPJ) e presta contas ao cliente do esforço de recuperação.

**No dia a dia:** *Sentença transitada, R$ 480 mil a receber, e o Sisbajud voltou com R$ 122,00. Antes era o fim; agora é o passo 2 do roteiro: Renajud acha duas caminhonetes, o Infojud mostra que o devedor declarou quotas de uma holding aberta 3 meses depois da citação — alienação em fraude à execução na cara. Sai o pedido de penhora das quotas + averbação premonitória nas matrículas + IDPJ contra a holding. Três meses depois, o acordo que "nunca viria" aparece: ninguém negocia tão rápido quanto devedor com bem constrito.*

## Por que usar

- 🗺️ **Roteiro de constrição sequenciado** — a ordem ótima dos sistemas (Sisbajud/Renajud/Infojud/CNIB) com requisitos e minuta de cada pedido
- 🕵️ **Investigação patrimonial lícita** — matrículas, juntas, sócios em comum, doações suspeitas — com limites éticos explícitos
- 🛡️ **Antifraude** — fraude à execução (art. 792) × contra credores, Súmula 375, averbação premonitória (art. 828)
- 🏢 **IDPJ** — desconsideração contra sócios, grupo econômico e sucessão de empresas
- 📊 **Prestação de contas** — evidência de cada tentativa: o cliente vê o esforço, não o silêncio

## Instalação por modelo de IA

| Plataforma | Como instalar |
|---|---|
| **Claude Code** (recomendado) | `git clone https://github.com/neimaciel/execucao-patrimonial ~/.claude/skills/execucao-patrimonial` → invocar com `/execucao-patrimonial` |
| **Claude.ai / Claude Desktop** | Criar Projeto "Execução e Busca de Patrimônio" → colar `SKILL.md` nas instruções → subir `workflows/`, `templates/` e `lib/` como conhecimento |
| **ChatGPT (GPT personalizado)** | Criar GPT → `SKILL.md` em *Instructions* → `workflows/`, `templates/`, `lib/` em *Knowledge* → ativar *Code Interpreter* para cálculos |
| **Gemini (Gem)** | Criar Gem "Execução e Busca de Patrimônio" com `SKILL.md` nas instruções + arquivos anexados |
| **Gemini CLI** | Clonar o repo e referenciar o caminho no `GEMINI.md` do projeto |
| **Cursor / Windsurf / Codex CLI** | Clonar no repo do escritório e apontar `.cursor/rules` / `AGENTS.md` para `SKILL.md` |

> Regra de ouro: `SKILL.md` é sempre a **instrução de sistema**; `workflows/`, `templates/` e `lib/`
> são a **base de conhecimento**; `scripts/` (quando houver) só executa em plataformas com runtime.


## Comandos

```
/execucao-patrimonial iniciar           # cumprimento de sentença (art. 523/525)
/execucao-patrimonial constricao        # roteiro sequenciado de penhora
/execucao-patrimonial investigar        # mapa patrimonial lícito do devedor
/execucao-patrimonial fraude            # fraude à execução + averbação
/execucao-patrimonial idpj              # desconsideração da personalidade
```

## Aviso — ferramenta de apoio, não substituto

Esta skill instrumenta o advogado; **não** substitui julgamento profissional.
Estratégia processual, decisão de acordo e casos sensíveis são decisão humana —
artefatos que exigem essa decisão saem marcados `STATUS: AGUARDANDO DECISÃO DO ADVOGADO`.
Toda citação legal deve ser conferida na fonte antes do protocolo.

---
**Mantenedor:** [@neimaciel](https://github.com/neimaciel) · Suíte skills-advocacia · MIT
