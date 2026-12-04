---
titulo: Como escrever uma task (história)
objetivo: Escrever histórias com regras testáveis, aceite em Gherkin, escopo fechado e rastreio suficiente para implementar e auditar sem adivinhar.
quando_usar: Ao abrir qualquer história/task antes de iniciar implementação ou pedir trabalho a um agente. Para épicos, use `arch/como-escrever-um-epico.md`.
ultima_revisao: 2026-12-04
tags: [processo, task, historia, jira, aceite, gherkin]
---

# Contexto

Task ruim gera gap. A história é o contrato entre quem pede, quem implementa e quem audita: se uma regra não puder ser checada com sim/não, ou se um cenário de falha não estiver escrito, ele vai ser decidido em silêncio no código.

Cada seção abaixo responde uma pergunta que, sem ela, volta como bug ou retrabalho:

| Seção | Pergunta que responde |
| --- | --- |
| Cabeçalho de rastreio | De onde veio, a que pertence, quanto custa, como liga/desliga? |
| User story | Quem ganha e por quê? |
| Regras de negócio | O que exatamente deve acontecer, inclusive nos limites? |
| Critérios de aceite (Gherkin) | Como provo que aconteceu, inclusive quando dá errado? |
| Fora de escopo | O que **não** é para fazer, e onde isso será feito? |
| Observabilidade | Como sei em produção que está funcionando? |
| Impacto técnico | O que mais é tocado (APIs, segurança, dados)? |
| Testes | Que tipo de teste prova cada cenário? |
| Dependências e decisões | O que precisa existir antes, e quem decidiu o quê? |
| DoR / DoD | Está pronta para começar? O que precisa ser verdade para fechar? |

Placeholders: `[PROJETO]`, `[ÉPICO]`, `[CHAVES JIRA]`, `[FEAT-NNN]`, `[US-NNN]`, `[DEV A]`, `[NOME DO DOCUMENTO]`.

Exemplos neste guia usam um domínio fictício de **biblioteca municipal** (empréstimos, catálogo, reservas). Troque pelo domínio do seu projeto.

# Passos

## 1. Título

Formato: `[FEAT-NNN] US-NNN: verbo + objeto + restrição/resultado relevante`.

O título descreve o **comportamento entregue**, não a atividade. Ele já carrega a restrição que importa:

- **Bom:** `US-012: Recusar novo empréstimo quando o leitor já tem 3 livros atrasados, com mensagem clara`
- **Bom:** `US-004: Limite de 5 reservas ativas por leitor com erro amigável`
- **Bom (mudança em algo já entregue):** `US-019: Alterar a busca do catálogo para ignorar acentos e devolver 400 se a query tiver menos de 2 caracteres`
- **Ruim:** `Ajustes no empréstimo`, `Melhorias no catálogo`, `Fix geral`

Use o verbo **Alterar** quando a história muda comportamento já entregue; isso sinaliza ao revisor que existe um "antes" a preservar ou migrar.

## 2. Cabeçalho de rastreio

Uma linha logo no início, antes de tudo:

```markdown
**Feature:** [FEAT-NNN] | **Demanda:** [ID DA DEMANDA] | **Épico:** [CHAVES JIRA] | **Estimativa:** N SP | **Flag:** `NOME_DA_FLAG` ou nenhuma | **Deploy:** passo N
```

- **Flag:** se a mudança é ligada por feature flag, nomeie a flag e o padrão. "Nenhuma (padrão igual ao de hoje)" também é informação útil.
- **Deploy:** se a entrega faz parte de uma sequência de deploy, diga em que passo ela entra.
- Histórias com **mais de ~5 SP** costumam esconder duas entregas; considere quebrar.

## 3. Contexto (opcional, curto)

Só quando a user story sozinha não basta: estado atual, por que agora e qual parte desta história é só "casca" para histórias seguintes. Duas a cinco frases.

## 4. User story

Em bloco, com persona **específica** (não "o usuário"):

```
Como [persona específica: perfil, serviço consumidor ou time]
Quero [comportamento observável]
Para que [resultado de negócio ou operacional]
```

A persona pode ser técnica (`time de desenvolvimento`, `serviço de notificações`) quando a história é de infraestrutura — desde que o "para que" diga o ganho real (ex.: "avisar o leitor sem esgotar a fila de e-mails em silêncio").

## 5. Regras de negócio numeradas

Cada regra é **uma afirmação testável**, numerada `RN-01`, `RN-02`… para ser citada em cenários, testes, PRs e auditorias.

Uma boa regra deixa explícito:

- **Padrão:** o que vale quando nada é configurado ("sem a variável, o prazo de empréstimo continua 14 dias").
- **Limites:** números concretos (teto, tempo-limite, tamanho máximo).
- **Valor inválido:** o que acontece ("ISBN com menos de 10 dígitos devolve 400 nomeando o campo").
- **Falha de dependência:** o que acontece se o serviço externo, a fila ou o banco não responder.
- **Segurança e privacidade:** o que **não** pode aparecer (dado pessoal em log, segredo, detalhe interno em erro).
- **Concorrência e idempotência:** quem vence quando dois processos agem ao mesmo tempo; reprocesso não duplica efeito.
- **Restrições do projeto:** o que está proibido por decisão (ex.: "nenhum componente novo de infraestrutura").

Marque incertezas no próprio texto, em vez de escondê-las:

- `[estimativa]` em números ainda não medidos.
- `(premissa: …)` quando você assumiu algo que precisa ser confirmado.
- `A CONFIRMAR` em pendências que bloqueiam parte da implementação.

**Bom:** "RN-03: quando o leitor já tem 3 empréstimos atrasados, `POST /emprestimos` responde 409 com corpo `{ \"codigo\": \"LIMITE_ATRASO\" }` e não cria registro; o log registra só o id do leitor, sem nome."
**Ruim:** "Tratar atrasos corretamente."

## 6. Critérios de aceite em Gherkin (obrigatório)

Todo critério é um cenário `Dado / Quando / Então`. **Mínimo:** um caminho feliz e uma exceção ou borda. Uma história típica tem de 4 a 9 cenários.

Cubra, quando se aplicar:

| Tipo de cenário | Exemplo de título |
| --- | --- |
| Feliz | `Cenário: Empréstimo criado dentro do limite` |
| Padrão / sem config | `Cenário: Prazo padrão de 14 dias sem variável` |
| Entrada inválida | `Cenário: ISBN inválido` |
| Falha de dependência | `Cenário: Catálogo externo indisponível` |
| Autorização / sessão | `Cenário: Reserva sem sessão` |
| Borda | `Cenário: Sessão expira na tela de renovação` |
| Concorrência | `Cenário: Dois balcões emprestam o último exemplar ao mesmo tempo` |
| Idempotência | `Cenário: Reenvio do mesmo pedido de reserva não cria segunda linha` |
| Flag ligada/desligada | `Cenário: Fila de aviso ligada` / `Cenário: Fila de aviso desligada` |
| Futuro (fora do ciclo) | marque com `@futuro` para não ser cobrado agora |

Regras para bons cenários:

- O **Então** é observável de fora: status HTTP, mensagem exata, linha no banco, métrica incrementada, nada enfileirado.
- Use **dados de exemplo** nomeados (`"livro_exemplo"`, `"Leitora Exemplo"`) em vez de valores reais.
- Mensagens de usuário entram **literais** entre aspas — o teste vai comparar o texto.
- Negativos contam: "E nada é alterado", "E nenhum conteúdo é exibido", "E o corpo não traz dado interno".

```gherkin
Cenário: Limite de atraso bloqueia novo empréstimo
  Dado que a leitora "Leitora Exemplo" tem 3 empréstimos atrasados
  Quando o balcão solicita um novo empréstimo do "livro_exemplo"
  Então a resposta é 409 com codigo "LIMITE_ATRASO"
  E nenhum empréstimo novo é gravado
```

## 7. Fora de escopo / não objetivos

Liste o que **não** entra e, sempre que possível, **onde** entra:

- "App do leitor no celular (outra história)"
- "Ligar a fila de avisos em produção (rollout, fora desta história)"
- "Multa automática por atraso"
- "Não altera o fluxo atual de devolução"

Isso impede que o implementador "aproveite e faça" e que o auditor cobre algo que nunca foi pedido.

## 8. Observabilidade

Como saber, em produção, que a história funciona e que nada quebrou:

- **Logs:** que evento, com quais campos, **sem dados pessoais nem segredos**.
- **Métricas:** nome e rótulos (`nome_metrica_total{servico, ambiente, resultado}`), e se gera alerta.
- **Traces:** spans e atributos relevantes.

Se a métrica é emitida em outra história, diga qual. "Sem alerta" também é uma decisão válida, desde que escrita.

## 9. Impacto técnico

- **APIs afetadas:** rotas criadas, alteradas ou consumidas.
- **Segurança:** autenticação, autorização, dados guardados no cliente, superfície nova.
- **Migração / dados:** mudanças de esquema, backfill, compatibilidade. "Nenhuma" é uma resposta.
- **Compatibilidade:** contrato entre serviços, ordem de deploy, deploy parcial.

## 10. Testes

Diga o **tipo** de teste para cada parte do comportamento:

- **Unitário:** leitura de config, validação, cálculo.
- **Integração:** com banco/fila reais, flag ligada e desligada.
- **Contrato:** formato compartilhado entre dois serviços.
- **Concorrência:** barreira com N repetições, verificando que só um vence.
- **Caracterização:** comportamento atual idêntico quando a feature está desligada.
- **Segurança:** varredura de dados sensíveis em log, corpo ou armazenamento do cliente.

Em histórias de interface ou com muitos cenários, detalhe **casos de teste** ligados a cada cenário:

```markdown
**CT-001: [nome]**
* Pré-condição: …
* Dados de entrada: …
* Passos: 1. …
* Resultado esperado: …
* Critério de aceite relacionado: Cenário N
* Tipo: Unitário | Integração | E2E
* Prioridade: Alta | Média | Baixa
```

## 11. Dependências e decisões

- **Depende de (internas):** outras histórias do mesmo épico.
- **Externas:** outras demandas, times ou infraestrutura.
- **Referências:** ADR, doc de arquitetura, feature pai.
- **Decisões:** quem decidiu, quando e o identificador (`D-NN`, `P-NN`, ADR). Ex.: "Prazo padrão decidido pelo responsável de produto em AAAA-MM-DD (D-12)".
- **Perguntas em aberto:** liste; se não houver, escreva "—".

Decisão registrada na história evita reabrir a discussão no review e dá ao auditor a fonte da verdade.

## 12. DoR e DoD

**Definition of Ready** — a história só entra em desenvolvimento quando:

- [ ] Persona e "para que" específicos
- [ ] Regras numeradas e testáveis, com padrão, limites e inválidos
- [ ] Gherkin com caminho feliz + ao menos uma exceção ou borda
- [ ] Fora de escopo explícito
- [ ] Dependências e decisões registradas; perguntas abertas não bloqueiam o início
- [ ] Atende INVEST (independente, negociável, valiosa, estimável, pequena, testável)

**Definition of Done** — escreva **uma frase observável** e específica desta história, não uma lista genérica:

- **Bom:** "Em integração, leitor com 3 atrasos recebe 409 e zero linha nova na tabela de empréstimos."
- **Bom:** "Com a flag desligada, a caracterização devolve o mesmo prazo de 14 dias de antes."
- **Ruim:** "Código mergeado e testado."

No fechamento da entrega/épico, a validação completa usa `templates/prompt-auditoria-entrega.md`.

# Esqueleto copiável

Copie o bloco abaixo para o Jira (ou similar).

````markdown
**Feature:** [FEAT-NNN] | **Demanda:** [ID] | **Épico:** [CHAVES JIRA] | **Estimativa:** N SP | **Flag:** nenhuma | **Deploy:** passo N

## Contexto
<!-- opcional: 2–5 frases -->

## User Story

```
Como [persona específica]
Quero [comportamento observável]
Para que [resultado]
```

## Regras de Negócio

* **RN-01:** …
* **RN-02:** padrão quando não configurado: …
* **RN-03:** valor inválido: …
* **RN-04:** falha de dependência: …

## Critérios de Aceite

```gherkin
Cenário: [caminho feliz]
  Dado …
  Quando …
  Então …

Cenário: [exceção ou borda]
  Dado …
  Quando …
  Então …
  E nada é alterado
```

## Fora de Escopo

* … (entra em [US-NNN])

## Observabilidade

* **Logs:** … (sem dados pessoais)
* **Métricas:** `nome_total{rotulos}`
* **Traces:** …

## Impacto Técnico

* **APIs:** …
* **Segurança:** …
* **Migração / dados:** nenhuma

## Testes

* Unitário: …
* Integração: …

## Dependências e Decisões

* **Depende de:** —
* **Decisões:** …
* **Perguntas em aberto:** —

## DoR / DoD

* [ ] Testável
* [ ] Pequena (N SP)
* [ ] DoD: [frase observável específica desta história]
````

# Armadilhas comuns

- Persona genérica ("o usuário") e "para que" que repete o "quero".
- Regras sem padrão, sem limite ou sem o comportamento para valor inválido.
- Gherkin só com caminho feliz.
- "Então funciona corretamente" — não é observável.
- Fora de escopo omitido, e o implementador entrega o vizinho junto.
- Número inventado sem `[estimativa]`; premissa assumida sem `(premissa: …)`.
- Decisão tomada no chat e não registrada na história.
- DoD genérico ("testado e mergeado") em vez de uma frase verificável.
- Misturar várias entregas independentes na mesma história.

# Checklist final

- [ ] Título com verbo + objeto + restrição
- [ ] Cabeçalho de rastreio preenchido (feature, épico, estimativa, flag)
- [ ] User story com persona específica
- [ ] Regras numeradas, com padrão, limites, inválidos e falhas
- [ ] Gherkin: feliz + ao menos uma exceção/borda, com "Então" observável
- [ ] Fora de escopo explícito, apontando onde cada item entra
- [ ] Observabilidade, impacto técnico e testes por tipo
- [ ] Dependências, decisões e perguntas abertas registradas
- [ ] DoD em uma frase observável
- [ ] Nenhum dado de empresa/cliente se o texto for espelhado neste repo
