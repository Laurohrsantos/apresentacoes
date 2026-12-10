# Apresentações

Skill portátil para criar uma apresentação autoral em HTML. O agente conduz seis etapas, uma pergunta por vez: público, roteiro, mensagem, visual, composição e direção cinematográfica. A entrega é um `index.html` com briefing, roteiro e storyboard na pasta `projetos/<slug>/`.

A entrevista foi escrita em português.

## Instalar

Com Node.js 22.20 ou mais novo:

```powershell
npx skills add Laurohrsantos/apresentacoes -g --copy
```

`-g` instala para todos os projetos desta máquina. `--copy` grava os arquivos direto, o que evita falha de atalho simbólico no Windows. Abra uma sessão nova no harness depois.

Para copiar à mão, crie a pasta `apresentacoes` no diretório de skills e coloque nela o conteúdo deste repositório. O arquivo que o agente lê é `SKILL.md`.

| Harness | Pasta pessoal | Pasta do projeto |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/apresentacoes` | `.claude/skills/apresentacoes` |
| Codex, Cursor, Gemini CLI, Copilot, VS Code | `~/.agents/skills/apresentacoes` | `.agents/skills/apresentacoes` |
| Grok | `~/.grok/skills/apresentacoes` | `.grok/skills/apresentacoes` |

Cursor também lê `.cursor/skills`. Claude na web aceita um zip desta pasta em Customize, Skills.

## O que a skill faz no chat

Ela pergunta no chat e grava os arquivos na pasta do projeto. Não publica o HTML sozinha.
