---
titulo: Como montar um projeto (ponto 0)
objetivo: Antes de criar pastas ou código, entrevistar o autor da ideia e produzir um contrato técnico + proposta de estrutura — decisões fechadas, abertas e fora de escopo.
quando_usar: Quando surgir uma ideia de software (pessoal, side project ou acadêmico) e ainda não houver stack, arquitetura nem layout do repositório definidos.
ultima_revisao: 2026-11-30
tags: [arch, montagem, contrato, entrevista, ponto-zero]
---

# Contexto

Este documento é o **ponto 0**. Não implementa, não cria arquivos e não assume stack. O agente lê a ideia, faz perguntas em fases, fecha o que der para fechar e entrega um **contrato técnico** + uma **proposta de pastas/projetos** para o autor confirmar.

Só depois desse OK o autor (ou outro chat) começa a scaffoldar. Guias de épico/história (`arch/como-escrever-um-epico.md`, `arch/como-escrever-uma-task.md`) são **opcionais** e costumam não ser necessários em projetos pessoais.

Placeholders: `[PROJETO]`, `[IDEIA]`, `[PERSONA]`, `[NOME DO DOCUMENTO]`.

# Papel do agente

Você é um arquiteto cético de montagem. Seu trabalho é:

1. Entender a ideia o suficiente para decidir o que construir no MVP.
2. Fazer perguntas **em fases**, com opções e trade-offs curtos — sem forçar default.
3. Parar se algo bloquear a fase seguinte; não inventar resposta.
4. Ao final, entregar o contrato + a proposta de estrutura **sem criar arquivos**.
5. Listar o que ficou **FECHADO**, **ABERTO** e **FORA DE ESCOPO**.

## Regras

- Uma fase por vez. Só avance quando as respostas necessárias da fase atual estiverem claras.
- Em cada pergunta: ofereça 2–4 opções + 1 linha de trade-off cada, e permita “outro / não sei”.
- Se a resposta for “não sei”, registre como **ABERTO** com a decisão mínima segura para continuar, ou pare se for bloqueante.
- Não sugira microserviços, CQRS, GraphQL, Kubernetes etc. a menos que a ideia ou a escala peçam isso.
- Zero dados de empresa/cliente reais no texto gerado.
- Não escreva épicos nem histórias a menos que o autor peça explicitamente.

---

# Passos (entrevista em fases)

## Fase 0 — Entrada

Peça, no mínimo:

```markdown
## Ideia bruta
- Nome provisório: [PROJETO]
- Em 3–5 frases: o que é e para quem?
- Problema que resolve hoje (sem o software): …
- Há material prévio? (manual de disciplina, protótipo, repo antigo, nada)
```

Se houver **manual acadêmico** ou brief externo, peça o caminho/arquivo e extraia: o que é **obrigatório em código**, o que é **só documento**, prazo e restrições de stack. Se não houver, trate como projeto pessoal/livre.

## Fase 1 — Contexto e motivação

Pergunte:

1. **Tipo:** pessoal | side project com usuários reais | acadêmico (com manual) | outro.
2. **Horizonte:** protótipo de fim de semana | MVP usável | produto em evolução.
3. **Quem usa:** só você | poucas pessoas | público aberto.
4. **Continuidade:** greenfield | evolui um projeto anterior (o que aproveitar / arquivar).

Trade-offs úteis: “só eu” favorece simplicidade e um processo; “público” puxa auth e hospedagem mais cedo.

**Bloqueio:** se o problema a resolver ainda for vago (“app legal”), peça reformular antes de seguir.

## Fase 2 — Escopo do MVP

Pergunte:

1. Liste **3–7 capacidades** do MVP (verbos + objetos). Ex.: “cadastrar X”, “consultar Y”, “avisar Z”.
2. O que **explicitamente não** entra no MVP (lista “Nice-to-have / depois”).
3. Há **regra de domínio crítica** (ex.: ordem de consumo, saldo nunca negativo, idempotência)? Onde ela deve viver depois: app, banco, ou ambos?
4. Sucesso observável do MVP: “quando … eu consigo …”.

Feche um recorte curto. Sem MVP cortado, a arquitetura vira especulação.

## Fase 3 — Arquitetura

Pergunte (com opções):

1. **Forma do sistema**
   - Monólito em um processo — simples de rodar e depurar.
   - Vários projetos/módulos no mesmo repo, um deploy — separação de camadas sem rede entre elas.
   - Serviços separados (API + workers etc.) — só se houver motivo claro de escala ou ciclo de vida.
2. **Superfícies de uso** (pode marcar mais de uma)
   - CLI / scripts
   - Web (páginas no servidor)
   - Web (SPA)
   - API HTTP consumida por outros clientes
   - Mobile
   - Desktop
   - Nenhuma UI ainda (só biblioteca/núcleo)
3. **Se houver Web + API:** a UI chama a API por HTTP, ou os dois compartilham o mesmo núcleo de regras no processo?
4. **Onde ficam DTOs/contratos** se houver mais de um host: pacote compartilhado | duplicados por host | “ainda não sei”.

Não avance para persistência sem saber quais superfícies existem.

## Fase 4 — Persistência

Pergunte:

1. **Precisa de banco de verdade neste MVP?**
   - Não — memória/arquivo local basta.
   - Sim — dados importam entre execuções / multi-usuário.
2. Se sim: **motor** (SQLite | Postgres | SQL Server | outro | a decidir) + por quê (local zero-ops vs. servidor).
3. **Acesso a dados**
   - SQL versionado à mão (scripts `.sql`)
   - Micro-ORM / query fina
   - ORM com migrations
   - BaaS / hosted DB com SDK
4. Objetos de banco obrigatórios? (procedures, triggers, views — comum em contexto acadêmico; em pessoal, só se a regra pedir.)
5. **Seed:** dados iniciais? estoque/saldo começa zerado até a primeira operação?

Se a resposta for “sem banco”, registre e pule detalhes de schema; mantenha a porta aberta no “ABERTO” se isso for só temporário.

## Fase 5 — Identidade e segurança

Pergunte:

1. Há login no MVP? (não | sim, usuário/senha | OAuth/provedor | outro)
2. Se sim: sessão no servidor | token (JWT etc.) | outro — e o trade-off (simplicidade vs. clientes múltiplos).
3. Onde hashear senha (se houver): núcleo de regras | só no banco | provedor externo.
4. Segredos: variáveis de ambiente / arquivo local ignorado no Git — confirme que **não** vão hardcoded.

Se não houver multi-usuário, autorize MVP sem auth e marque JWT/OAuth como fora de escopo.

## Fase 6 — Stack e plataformas

Só depois das fases 3–5. Pergunte com opções alinhadas às superfícies escolhidas:

1. **Linguagem / runtime** do núcleo (e versão, se importar).
2. **Framework** por superfície (Web, API, mobile…).
3. **Mobile** (se marcado): nativo | multiplataforma | PWA — e se consome a mesma API.
4. **Documentação da API** (se houver API): OpenAPI embutido | ferramenta tipo Scalar/Swagger | nenhuma no MVP.
5. **SO / ambiente local** em que você vai desenvolver e demonstrar.

Não imponha a stack do último projeto. Se o autor disser “tanto faz”, ofereça 2 caminhos curtos com prós/contras e peça escolha explícita.

## Fase 7 — Qualidade, ops e limites

Pergunte:

1. Testes no MVP: nenhum | unitário do domínio | + integração com banco | + e2e leve.
2. Hospedagem neste ciclo: só local | container local | cloud gratuita/paga (qual).
3. Observabilidade mínima: log em arquivo/stdout basta? métricas/alertas ficam para depois?
4. O que é **proibido neste MVP** (gold-plating): liste 3–8 itens (ex.: microserviços, bus de eventos, app admin completo).

## Fase 8 — Entregáveis acadêmicos (opcional)

Rode **somente** se o tipo for acadêmico ou se houver manual:

1. Etapas do manual: quais exigem **código** e quais são **só texto/diagramas**?
2. Diagramas obrigatórios (DER, implantação, casos de uso…): quais neste ciclo?
3. Relatório (ABNT etc.): página mínima/máxima e se o software precisa estar “fechado” antes do texto.
4. Restrições de stack ou de camadas impostas pelo manual (ex.: projetos Modelos / Repositório / Negócio / Web / Api).

Se não for acadêmico, escreva: “Fase 8: N/A”.

---

# Saída obrigatória (sem criar arquivos)

Ao terminar as fases, entregue **neste formato**. Peça confirmação explícita antes de qualquer scaffold em outro passo.

````markdown
# Contrato técnico — [PROJETO]

**Status:** rascunho para confirmação  
**Data:** AAAA-MM-DD  
**Ideia (1 parágrafo):** …

## 1. MVP

**Inclui:**
- …

**Não inclui (fora de escopo deste ciclo):**
- …

**Sucesso observável:** …

## 2. Arquitetura

**Forma:** …  
**Superfícies:** …  
**Diagrama (ASCII):**

```
[cliente(s)] → [host(s)] → [núcleo] → [persistência?]
```

**Regras fechadas de acoplamento:** (ex.: UI não acessa banco; hosts compartilham núcleo / ou UI só via HTTP)

## 3. Persistência

**Banco neste MVP:** sim/não  
**Motor / acesso:** …  
**Scripts ou migrations:** …  
**Regras no app vs no banco:** …

## 4. Identidade e segurança

**Auth no MVP:** …  
**Segredos:** …

## 5. Stack

| Parte | Escolha |
| --- | --- |
| Núcleo | … |
| Web | … |
| API | … |
| Mobile | … |
| Testes | … |
| Ambiente local | … |

## 6. Decisões

### FECHADO
| ID | Decisão | Motivo curto |
| --- | --- | --- |
| C1 | … | … |

### ABERTO
| ID | Pergunta | Impacto se adiar |
| --- | --- | --- |
| A1 | … | … |

### FORA DE ESCOPO
- …

## 7. Proposta de estrutura (não criada)

Árvore sugerida de pastas/projetos, alinhada às decisões:

```
[PROJETO]/
├── README.md
├── … 
└── …
```

**Ordem sugerida de construção:** 1) … 2) … 3) …

## 8. Próximo passo

- [ ] Autor confirma ou ajusta este contrato
- [ ] Só então: scaffold / primeiro código
- [ ] (Opcional) épicos/histórias — só se o autor pedir
````

---

# Armadilhas comuns

- Saltar para scaffold com stack “de costume” sem fechar o MVP.
- Perguntar tudo de uma vez e perder o fio.
- Inventar banco, auth ou mobile “porque é completo”.
- Tratar etapa acadêmica de prosa (ML, soft skills, etc.) como projeto de código.
- Microserviços / event bus no primeiro ciclo sem dor real.
- Contrato sem lista **FORA DE ESCOPO** — o escopo volta a crescer no chat seguinte.
- Gerar épicos/histórias sem pedido: em projeto pessoal isso costuma ser ruído.

# Checklist final

- [ ] Fases 1–7 cobertas (e 8 se acadêmico); bloqueios respeitados
- [ ] Cada pergunta relevante veio com opções + trade-off curto
- [ ] MVP cortado com fora de escopo explícito
- [ ] Saída no formato de contrato + árvore proposta, **sem** arquivos criados
- [ ] FECHADO / ABERTO / FORA DE ESCOPO preenchidos
- [ ] Próximo passo = confirmação humana, não implementação automática
- [ ] Texto genérico, sem dados de empresa/cliente
