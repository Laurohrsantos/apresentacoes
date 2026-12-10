# Apresentações

Skill portátil para criar uma apresentação autoral em HTML. O agente conduz seis etapas, uma pergunta por vez: público, roteiro, mensagem, visual, composição e direção cinematográfica. A entrega é um `index.html` com briefing, roteiro e storyboard na pasta `projetos/<slug>/`.

A entrevista foi escrita em português.

## Instalar

Copie a pasta `apresentacoes` para o diretório de skills do harness e abra uma sessão nova. O arquivo que o agente lê é `SKILL.md`.

| Harness | Pasta pessoal | Pasta do projeto |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/apresentacoes` | `.claude/skills/apresentacoes` |
| Codex, Cursor, Gemini CLI, Copilot, VS Code | `~/.agents/skills/apresentacoes` | `.agents/skills/apresentacoes` |
| Grok | `~/.grok/skills/apresentacoes` | `.grok/skills/apresentacoes` |

Cursor também lê `.cursor/skills`. Claude na web aceita um zip desta pasta em Customize, Skills. O arquivo `apresentacoes.skill`, ao lado desta pasta, é esse zip.

Com a pasta no disco, o [skills CLI](https://github.com/vercel-labs/skills) instala nos harnesses que encontrar. Aponte para a pasta que contém `apresentacoes`:

```
npx skills add <caminho-da-pasta-pai> --skill apresentacoes -g
```

Num repositório, o nome tem de ser o do frontmatter:

```
npx skills add owner/repo --skill apresentacoes
```

## O que a skill faz no chat

Ela pergunta no chat e grava os arquivos na pasta do projeto. Não publica o HTML sozinha.
