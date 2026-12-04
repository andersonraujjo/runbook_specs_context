# meu-pdf

Gera **PDFs A4** a partir de Markdown, com tipografia offline, presets visuais e interface gráfica opcional. Pensado para runbooks, specs, auditorias e docs de equipe — você edita o `.md`, o gerador cuida do layout de impressão.

**Stack:** Node 20+ · Playwright (Chromium) · markdown-it · Tkinter (GUI)

| | |
| --- | --- |
| Entrada | Markdown + frontmatter YAML |
| Saída | `out/*.pdf` (+ HTML intermediário) |
| Presets | `terminal` · `editorial` · `suico` · `blueprint` |
| Temas | `verde` · `azul` · `roxo` · `claro` (opcionais) |
| Interfaces | CLI (`build.mjs`) e GUI (`ui/app.py` / `.exe`) |

---

## Por que existe

Markdown é ótimo para escrever; PDF é o que as pessoas imprimem, anexam e compartilham. O **meu-pdf** liga os dois sem editor de layout: um pipeline local (HTML + CSS de impressão → Chromium) com componentes úteis (cards, badges, código com título, hero, rodapé) e presets que mudam a “cara” do documento sem reescrever o conteúdo.

---

## Instalação

```bash
cd meu-pdf
npm install
npx playwright install chromium
```

Requisitos: **Node.js 20+**. Para a GUI: **Python 3** (só biblioteca padrão).

---

## Uso rápido (CLI)

```bash
# padrão: preset terminal
node build.mjs docs/exemplo.md

# escolher visual / cabeçalho
node build.mjs docs/exemplo.md --preset editorial
node build.mjs docs/exemplo.md --preset terminal --theme verde
node build.mjs docs/exemplo.md --header "Anderson Araujo"

# utilitários
node build.mjs --list-presets
node build.mjs --list-themes
npm run build:all          # todos os .md em docs/
npm run watch              # regenera ao salvar o exemplo
```

Saída em `out/` (PDF + HTML). A pasta `out/` e `*.pdf` estão no `.gitignore`.

**Prioridade do cabeçalho** (canto superior direito): `--header` → frontmatter `header:` → padrão `Anderson Araujo` (na GUI o valor fica em `settings.json` local).

---

## Interface gráfica

```bash
python ui/app.py
```

No Windows, gere o executável e abra com duplo clique:

```bash
build_exe.bat
# → meu-pdf.exe na raiz (precisa ficar ao lado de build.mjs)
```

Na janela você escolhe o `.md`, o texto do **cabeçalho**, preset, tema (opcional) e se o PDF abre ao terminar. O log da conversão aparece em tempo real.

O `.exe` é só o lançador: **não distribua fora da pasta `meu-pdf`**. Se o antivírus acusar falso positivo (comum com PyInstaller onefile), edite `build_exe.bat` e troque `--onefile` por `--onedir`.

---

## Presets

Cada preset é um CSS completo (cores + tipografia + componentes). O tema só troca a paleta por cima.

| Preset | Característica |
| --- | --- |
| `terminal` | Dark, monoespaçado, hero com blocos de destaque nas pontas |
| `editorial` | Leitura longa, tipografia mais “revista” |
| `suico` | Limpo, grid e hierarquia forte |
| `blueprint` | Visual técnico / diagrama |

Temas disponíveis: `verde`, `azul`, `roxo`, `claro`.  
Guia para criar ou editar preset: [`docs/como-escrever-preset.md`](docs/como-escrever-preset.md).

Ordem do CSS: `theme.css` → `presets/NOME.css` → `themes/X.css` (se pedido) → `palette:` / `accent:` do frontmatter.

---

## Frontmatter

```yaml
---
title: Título com ==destaque==
subtitle: Apoio sob o título
eyebrow: Linha pequena acima
date: 24 out 2026
header: Anderson Araujo
footer_left: Confidencial
footer_right: Runbook Specs
preset: terminal
theme: verde              # opcional
doc_id: RB-001
dropcap: true
grid: false
badges:
  - texto: P0
    tipo: bloqueia
---
```

Campo ausente = aquele pedaço do hero não é renderizado.  
`--preset` / `--theme` / `--header` na CLI vencem o frontmatter correspondente.

**Título do hero:** vem de `title:` ou, se não houver, do primeiro `# H1` do corpo (fallback `"Documento"`). Quando esse H1 já alimentou o hero, ele é removido do corpo para não duplicar o título.

---

## Componentes no Markdown

| Componente | Sintaxe |
| --- | --- |
| Card semântico | `::: ok "mitigado"` … `:::` · também `erro`, `aviso`, `info`, `card` |
| Badge inline | `[BLOQUEIA]{.badge .bloqueia}` · `.importante` · `.menor` · `.ok` |
| Código + título | ` ```sql title="postgres · prod" ` |
| Destaque no título | `==texto==` no campo `title` do frontmatter |

Exemplo completo com todos os componentes: [`docs/exemplo.md`](docs/exemplo.md).

---

## Estrutura do projeto

```
meu-pdf/
├── build.mjs          # CLI: Markdown → HTML → PDF
├── theme.css          # base de layout / impressão (@page)
├── template.html      # casca HTML (hero, content, rodapé)
├── presets/           # visual completo por preset
├── themes/            # paletas opcionais
├── docs/              # exemplos .md + guia de preset
├── out/               # PDFs gerados (gitignored)
├── ui/app.py          # interface Tkinter
└── build_exe.bat      # empacota a GUI (Windows)
```

Pipeline em resumo: frontmatter + Markdown → HTML (markdown-it + plugins) → CSS do preset/tema → Playwright `page.pdf()`.

---

## Licença / nota

Projeto interno de geração de documentos. Fontes via `@fontsource` (offline após `npm install`). Sem dados de empresa/cliente nos exemplos.
