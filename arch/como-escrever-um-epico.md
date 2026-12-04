---
titulo: Como escrever um épico (feature)
objetivo: Escrever épicos com valor mensurável, fatia de entrega do ciclo, aceite em Gherkin e regras separadas do roadmap, prontos para virar histórias.
quando_usar: Ao abrir uma feature/épico, antes de quebrar em histórias. Para histórias, use `arch/como-escrever-uma-task.md`.
ultima_revisao: 2026-12-04
tags: [processo, epico, feature, jira, aceite, gherkin, dor]
---

# Contexto

O épico define **o que** o ciclo entrega e **por quê**; as histórias definem **como** cada parte se comporta. Épico sem fatia de entrega vira backlog infinito; épico sem regras do ciclo separadas do futuro vira escopo que cresce no meio do caminho.

Cada épico deve terminar com um **checklist de DoR**: só depois de passar nele é que o épico é quebrado em histórias.

Placeholders: `[PROJETO]`, `[ÉPICO]`, `[CHAVES JIRA]`, `[FEAT-NNN]`, `[ID DA DEMANDA]`, `[PERSONA]`, `[RESPONSÁVEL DE PRODUTO]`.

Exemplos neste guia usam um domínio fictício de **biblioteca municipal**. Troque pelo domínio do seu projeto.

Para abrir e fechar o épico como ritual (donos, riscos, gaps, retrospectiva), use também `processo/checklist-abertura-e-fechamento-de-epico.md`.

# Passos

## 1. Título

Formato: `[FEAT-NNN] substantivo da capacidade + resultado ou restrição`.

- **Bom:** `FEAT-003 Catálogo público com rascunho, publicação e histórico`
- **Bom:** `FEAT-001 Empréstimo no balcão com limite de atrasos`
- **Ruim:** `Catálogo`, `Melhorias de empréstimo`

O título é **orientado a valor**: quem lê sabe o que passa a existir.

## 2. Origem

Uma linha: `Origem: demanda [ID DA DEMANDA], [FEAT-NNN]`. Liga o épico à demanda de negócio e ao documento de ideação/arquitetura.

## 3. Resumo

Um parágrafo com três partes:

1. **Hoje:** qual é a limitação ("os títulos novos só entram na vitrine depois que alguém edita uma planilha e pede publish manual").
2. **Entrega:** o que esta feature cria.
3. **Quem ganha:** o benefício concreto ("a bibliotecária publica um título em minutos, sem chamar desenvolvimento").

Diga também o que **ainda não** entra ("ainda sem app do leitor nem multas"), para delimitar desde a primeira leitura.

## 4. Persona & objetivo

```
Como [persona específica]
Quero [capacidade]
Para que [resultado de negócio]
```

Para épicos de fundação, a persona pode ser o próprio time de engenharia, desde que o "para que" diga o ganho ("os próximos blocos usam uma base estável e isolada").

## 5. Valor de negócio

```markdown
**Métrica impactada:** [o que muda]
**Valor esperado:** [número ou estado alvo, com [estimativa] se não medido]
**Prazo:** [quando medir]
```

- **Bom:** "Tempo para publicar um título novo no catálogo: de dias para minutos; medir na primeira publicação real após o deploy."
- **Ruim:** "Mais agilidade."

## 6. Escopo deste ciclo (MVP)

- **Fatia de entrega:** a menor fatia vertical que entrega valor ou destrava o próximo bloco.
- **Por quê:** por que **essa** fatia agora (dependência que destrava, risco que reduz, achado de revisão).
- **Histórias planejadas:** lista numerada, uma linha cada, com a restrição principal. Marque `[premissa: árvore proposta, a validar]` se a quebra ainda não foi refinada.

Uma história da lista que depende de algo ainda não fechado já indica a pendência (`[P-NN]`).

## 7. Critérios de aceite em Gherkin (obrigatório)

Um bloco `Feature:` com a persona, um `Background` comum e cenários de **ponta a ponta do épico** — não os detalhes de cada história.

Mínimo: caminho feliz + uma exceção. Cubra normalmente:

- Caminho feliz do fluxo principal.
- Entrada inválida que **não** altera estado ("a versão publicada do catálogo continua a mesma").
- Limite recusado com mensagem.
- Falha de autorização ou de credencial.
- Falha de dependência que não perde dados.
- Estado em rascunho/inativo que **não** afeta a vitrine pública.
- Cenários do próximo ciclo marcados `@futuro @ciclo-2`, para registrar a intenção sem cobrá-la agora.

```gherkin
Feature: Catálogo com rascunho e publicação

  Como bibliotecária
  Quero editar um rascunho e publicar uma versão do título
  Para que a vitrine mostre a ficha nova sem pedir deploy

  Background:
    Dado que estou autenticada no balcão digital
    E o título "livro_exemplo" tem uma versão publicada

  Cenário: Publicar rascunho válido
    Quando edito o rascunho e publico
    Então a vitrine passa a mostrar a ficha nova
    E a versão anterior fica no histórico

  Cenário: Rascunho inválido não altera a vitrine
    Dado que o rascunho está sem ISBN
    Quando tento publicar
    Então vejo o erro de validação
    E a versão publicada continua a mesma

  @futuro @ciclo-2
  Cenário: Comparar rascunho com a versão publicada antes de publicar
    …
```

## 8. Regras de negócio (ciclo atual)

Numeradas, curtas, **só do ciclo atual**. Cada regra pode ser rastreada para uma ou mais histórias.

Registre aqui:

- Quem pode fazer o quê (perfis).
- Imutabilidade, versionamento, auditoria ("cada publicação cria versão imutável e registra o usuário").
- Limites com `[estimativa]` quando não medidos.
- Isolamento e falha fechada ("sem ficha válida, o título não aparece na vitrine, e o motivo é registrado").
- Segredos e dados pessoais ("nenhum segredo em log").
- Referências às decisões que fundamentam a regra (`decisão NN`, ADR).

## 9. Roadmap futuro

O que **não** é deste ciclo, em blocos `Ciclo 2`, `Ciclo 3`, cada um com uma linha de intenção. Separar o futuro do ciclo atual é o que evita escopo crescendo durante a implementação.

## 10. Dependências & bloqueadores

- Outras features que precisam existir antes (ou que este épico destrava).
- Aprovações (arquitetura, jurídico, segurança).
- Infraestrutura e permissões necessárias.
- "Nenhuma dependência de outras features" também é informação.

## 11. Notas de implementação

Restrições de desenho que o time precisa respeitar (onde o dado mora, quem chama quem, tipo de credencial). Termine com:

> Detalhes de como implementar ficam com o time de desenvolvimento.

O épico diz **o que** e **com quais restrições**; não prescreve o código.

## 12. Premissas assumidas

Tudo o que foi assumido para o épico passar no INVEST e ainda precisa de confirmação. Cada premissa vira pergunta para o responsável de produto.

## 13. DoR, status e próximo passo

```markdown
## DoR Checklist
- [ ] Título orientado a valor
- [ ] Persona específica
- [ ] Objetivo de negócio claro e mensurável
- [ ] INVEST: critérios passam (com as premissas acima)
- [ ] Fatia de entrega do ciclo definida
- [ ] Gherkin: caminho feliz + ao menos uma exceção
- [ ] Regras do ciclo separadas do roadmap futuro
- [ ] Pronto para refinamento em histórias

**Status:** DoR completo (pendente confirmação das premissas por [RESPONSÁVEL DE PRODUTO])
**Próximo passo:** refinamento em histórias
**Última atualização:** AAAA-MM-DD
```

# Esqueleto copiável

````markdown
Origem: demanda [ID DA DEMANDA], [FEAT-NNN]

## Resumo

[Hoje …] [Esta feature entrega …] [Beneficia …, que …] [Ainda sem …]

## Persona & Objetivo

Como **[persona]**
Quero **[capacidade]**
Para que **[resultado]**

## Valor de Negócio

**Métrica impactada:** …
**Valor esperado:** … [estimativa]
**Prazo:** …

---

## Escopo Deste Ciclo (MVP)

**Fatia de entrega:** …
**Por quê:** …

Histórias planejadas: N [premissa: árvore proposta, a validar]

1. …
2. …

---

## Critérios de Aceite

```gherkin
Feature: …

  Como …
  Quero …
  Para que …

  Background:
    Dado …

  Cenário: [caminho feliz]
    Quando …
    Então …

  Cenário: [exceção]
    Dado …
    Quando …
    Então …
    E nada é alterado

  @futuro @ciclo-2
  Cenário: …
```

### Regras de Negócio (Ciclo 1)

* Regra 1: …
* Regra 2: …

---

## Roadmap Futuro

### Ciclo 2: …
…

---

## Dependências & Bloqueadores

* …

## Notas de Implementação

* …
* Detalhes de como implementar ficam com o time de desenvolvimento.

## Premissas Assumidas

* …

---

## DoR Checklist

- [ ] Título orientado a valor
- [ ] Persona específica
- [ ] Objetivo de negócio claro e mensurável
- [ ] INVEST: critérios passam (com as premissas acima)
- [ ] Fatia de entrega do ciclo definida
- [ ] Gherkin: caminho feliz + ao menos uma exceção
- [ ] Regras do ciclo separadas do roadmap futuro
- [ ] Pronto para refinamento em histórias

**Status:** …
**Próximo passo:** refinamento em histórias
**Última atualização:** AAAA-MM-DD
````

# Armadilhas comuns

- Resumo que descreve a solução técnica e não o problema de hoje.
- Valor de negócio sem métrica nem prazo ("mais agilidade").
- Fatia de entrega que é o épico inteiro.
- Regras do ciclo misturadas com desejos do futuro.
- Gherkin detalhando cada história, em vez do comportamento de ponta a ponta do épico.
- Premissas escondidas no texto em vez de listadas para confirmação.
- Notas de implementação que viram especificação de código.
- Quebrar em histórias antes de passar no DoR.

# Checklist final

- [ ] Título orientado a valor e origem registrada
- [ ] Resumo com hoje / entrega / quem ganha / o que ainda não entra
- [ ] Persona específica e valor de negócio mensurável
- [ ] Fatia do ciclo com justificativa e lista de histórias
- [ ] Gherkin de ponta a ponta com exceção e cenários `@futuro`
- [ ] Regras do ciclo separadas do roadmap
- [ ] Dependências, notas de implementação e premissas listadas
- [ ] DoR completo antes de quebrar em histórias
- [ ] Nenhum dado de empresa/cliente se o texto for espelhado neste repo
