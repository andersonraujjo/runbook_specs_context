# Segundo cérebro

Repositório pessoal de documentação operacional em Markdown (pt-BR): guias de processo, prompts genéricos, runbooks, templates de auditoria e padrões de escrita de épico/história. Também inclui o gerador **[meu-pdf](meu-pdf/README.md)** — Markdown → PDF A4 com presets visuais, CLI e interface gráfica.

> **Nenhuma informação de empresa ou cliente.** Tudo é genérico e reutilizável. Use sempre placeholders: `[ÉPICO]`, `[CHAVES JIRA]`, `[DEV A]`, `[DEV B]`, `[NOME DO DOCUMENTO]`, `[PROJETO]`.

---

## O que é isto

Um “segundo cérebro” de trabalho técnico: textos curtos, acionáveis e versionados, pensados para colar num chat com agente, abrir um épico, fechar uma entrega ou registrar uma decisão — sem depender da memória da conversa.

| Pasta | Para quê |
| --- | --- |
| [`arch/`](arch/) | Ponto 0 de montagem de projeto; épico/história (opcional); template de ADR |
| [`genericos/`](genericos/) | Prompts e templates coláveis (briefing, PR, testes, debug, retrospectiva) |
| [`processo/`](processo/) | Ritual de épico e como interagir com agentes |
| [`runbooks/`](runbooks/) | Setup de ambiente e cheatsheet de comandos |
| [`templates/`](templates/) | Auditoria de entrega e modus operandi |
| [`meu-pdf/`](meu-pdf/) | Ferramenta: gera PDF A4 a partir de Markdown |

Cabeçalho padrão dos docs (exceto README): `titulo`, `objetivo`, `quando_usar`, `ultima_revisao`, `tags`, seguido de Contexto, Passos/Conteúdo, Armadilhas comuns e Checklist final.

---

## Começar em 2 minutos

1. **Ideia nova (ponto 0)** — [`arch/como-montar-um-projeto.md`](arch/como-montar-um-projeto.md): o agente entrevista e entrega contrato técnico + proposta de pastas (sem criar arquivos).
2. **Antes de um chat com agente** — copie [`genericos/briefing-inicio-de-chat.md`](genericos/briefing-inicio-de-chat.md), preencha e cole no início da conversa. Hábito: [`processo/como-interagir-com-agente.md`](processo/como-interagir-com-agente.md).
3. **Épico / história (opcional)** — [`arch/como-escrever-um-epico.md`](arch/como-escrever-um-epico.md) e [`arch/como-escrever-uma-task.md`](arch/como-escrever-uma-task.md); em projetos pessoais costumam não ser necessários.
4. **Antes de fechar uma entrega** — rode [`templates/prompt-auditoria-entrega.md`](templates/prompt-auditoria-entrega.md). Ritual de épico, se usar: [`processo/checklist-abertura-e-fechamento-de-epico.md`](processo/checklist-abertura-e-fechamento-de-epico.md).
5. **PDF a partir de Markdown** — veja [`meu-pdf/README.md`](meu-pdf/README.md) (`npm install` → `node build.mjs …` ou `python ui/app.py`).

Fluxos extras: esqueletos em [`runbooks/`](runbooks/); decisão duradoura a partir de [`arch/adr.md`](arch/adr.md).

---

## Índice

### Arch (montagem, épico, história, ADR)

- [Como montar um projeto (ponto 0)](arch/como-montar-um-projeto.md)
- [Como escrever um épico (feature)](arch/como-escrever-um-epico.md) — opcional
- [Como escrever uma task (história)](arch/como-escrever-uma-task.md) — opcional
- [Template de ADR](arch/adr.md)

### Genéricos (prompts / templates coláveis)

- [Briefing de início de chat](genericos/briefing-inicio-de-chat.md)
- [Revisão de PR](genericos/revisao-de-pr.md)
- [Descrição de PR](genericos/descricao-de-pr.md)
- [Geração de testes](genericos/geracao-de-testes.md)
- [Debug guiado](genericos/debug-guiado.md)
- [Retrospectiva de causa raiz](genericos/retrospectiva-causa-raiz.md)

### Processo

- [Como interagir com um agente](processo/como-interagir-com-agente.md)
- [Checklist de abertura e fechamento de épico](processo/checklist-abertura-e-fechamento-de-epico.md)

### Runbooks

- [Setup de ambiente](runbooks/setup-de-ambiente.md)
- [Cheatsheet de comandos](runbooks/cheatsheet-comandos.md)

### Templates (auditoria / operação)

- [Modus operandi](templates/modus-operandi.md)
- [Prompt auditoria de entrega](templates/prompt-auditoria-entrega.md)

### Ferramentas

- [**meu-pdf**](meu-pdf/README.md) — Markdown → PDF A4 (CLI + GUI), presets `terminal` · `editorial` · `suico` · `blueprint`

---

## Como contribuir com um novo doc

1. Escolha a pasta certa (`arch`, `genericos`, `processo`, `runbooks`, `templates`).
2. Copie um template ou um arquivo vizinho como base.
3. Preencha o cabeçalho YAML (se não for README).
4. Escreva Contexto, Passos/Conteúdo, Armadilhas comuns, Checklist final.
5. Use só placeholders genéricos — zero dados de empresa/cliente.
6. Adicione o link deste arquivo no **Índice** acima.
7. Atualize `ultima_revisao` quando editar de propósito.
