# Schema: Épico (card)

Card de épico, de PoC, de MVP ou de Feature (`templates/cards/epico-poc.md`, `epico-mvp.md`, `epico-feature.md`). Spec: `specs/2-epicos.md`. O épico não contém as hipóteses nem o trabalho: referencia os IDs da Lista; as stories vêm na Fase 3.

| Campo | Tipo | Obrigatório | Regra |
|---|---|---|---|
| `id` | texto | sim | `E-<nnn>` (`config/local.yml`); no Jira, a chave do issue. |
| `tipo` | enum | sim | `poc` \| `mvp` \| `feature`. Um só `mvp` por projeto, salvo exceção registrada no MVP Canvas. |
| `titulo` | texto | sim | PoC: "PoC do MVP" ou "PoC da Feature <nome>", com o nome do projeto. MVP: o nome do projeto + "MVP". Feature: a funcionalidade da Solução. |
| `hipoteses[]` | lista de IDs | sim, ao menos 1 | `H-<nnn>` da Lista. Cada hipótese elegível está em exatamente um épico. |
| `ciclo` | inteiro | sim | Ciclo do orçamento (Enquadramento) em que o épico vive. |
| `duracao_maxima` | duração | sim | Limite do épico. Regras em `specs/2-epicos.md`. Nunca presumida. |
| `valida_para` | ID de épico | só no PoC | Épico que o PoC destrava: o MVP ("PoC do MVP") ou a Feature ("PoC da Feature X"). Deve existir e ser `mvp` ou `feature`. |
| `construcao_no_ciclo` | enum | só no MVP | `neste_ciclo` \| `fora_do_ciclo` (quando o ciclo é `apenas_factibilidade`). |
| `poc_canvas` | referência | só no PoC | Ponteiro ao PoC Canvas (documento único, completado nas Fases 3 e 4). |
| `mvp_canvas` | referência | só no MVP | Ponteiro ao MVP Canvas (documento único, completado na Fase 3). |
| `revisado_por` | texto | se `status` ≠ `Backlog` | Pessoa nomeada (nome completo) que decidiu mover o épico de `Backlog` para `Elaboration`. Decisão humana. Funciona igual no local (frontmatter) e no Jira (campo equivalente, a mapear em `config/atlassian.yml`). |
| `revisado_em` | data | se `status` ≠ `Backlog` | Data ISO da revisão (proposta, par de `revisado_por`). |
| `labels[]` | lista | não | Rótulos do card. `blocked` marca um épico (tipicamente de Feature) **pausado**; o `status` não muda. Remover o rótulo retoma o épico. |
| `status` | enum | sim | `Backlog` \| `Elaboration` \| `Implementation` \| `Closed` (definidos pelo usuário). Estado do trabalho do card; não é confirmação de documento. Inicial: `Backlog`. |

## Estados do épico (definidos pelo usuário)
| Estado | Significado |
|---|---|
| `Backlog` | Saída da Fase 2: o épico foi criado e roteado e aguarda. A Fase 2 só cria épicos em `Backlog`. |
| `Elaboration` | O épico está **preparado para a Fase 3**. A Fase 3 lê esse estado e, nele, cria os cards de trabalho do épico: experimentos (no PoC), stories (no MVP e na Feature), spikes, enablers ou o tipo que for necessário. |
| `Implementation` | Os cards do épico estão sendo trabalhados (experimentos, stories etc.). |
| `Closed` | Todos os cards do épico foram concluídos, **ou** o épico foi descartado (falha local de Feature), com a evidência de falha registrada. |

Fluxo: `Backlog` → `Elaboration` → `Implementation` → `Closed`. A Fase 3 só atua em épicos `Elaboration`.

A passagem `Backlog` → `Elaboration` é **decisão humana**: a automação propõe, e só um humano move, registrando `revisado_por` e `revisado_em`. Esses estados valem para o **card de épico**; cards que não são épicos (stories, experiments etc.) têm um fluxo próprio, mais longo, a definir na Fase 3 (`specs/3-stories.md`).

### Pausa e descarte (decidido pelo usuário)
- **Pausa:** o épico recebe a label `blocked` e permanece no estado em que está.
- **Descarte:** o épico vai a `Closed`, e a **evidência da falha é registrada** como evidência no item da Lista de hipóteses afetado (`schemas/evidencia.md`), com a decisão e o motivo. Um épico de PoC vai a `Closed` ao concluir (abordagem decidida, ou nenhuma passou, com a evidência registrada). Um épico descartado sem evidência registrada é inválido.
- A falha de uma Feature, ou do PoC de uma Feature, é local; a do épico de PoC do MVP, ou do MVP, leva à Fase 5 (METHODOLOGY.md).

## Regras de validade
0. A Fase 2 só cria épicos com `status = Backlog`.
1. `hipoteses` vazio: inválido (card sem hipótese fica fora do escopo).
2. Hipótese inexistente na Lista, `Validada` ou `Refutada`: inválido.
3. Ciclo `apenas_factibilidade`: `duracao_maxima` ≤ duração do ciclo; no épico de MVP, `construcao_no_ciclo = fora_do_ciclo` e `duracao_maxima` pode ser registrada como "fora do ciclo, a definir pelo decisor no ciclo que incluir construção" (nunca presumida).
4. Algum ciclo `mvp_completo`: MVP com `duracao_maxima` ≤ `limites_mvp.duracao_max`; PoC com `duracao_maxima` ≤ `limites_mvp.fracao_poc` (o limite do épico de PoC).
5. `tipo = poc` exige `valida_para` (épico existente, `mvp` ou `feature`) e ao menos uma hipótese `factibilidade_tecnica` no épico. Épico `mvp` ou `feature` não tem `valida_para`.
6. **Ordem:** o épico de MVP ou de Feature que tem um épico de PoC (cujo `valida_para` aponta para ele) só pode sair de `Backlog` depois que esse PoC estiver `Closed` com a decisão da abordagem registrada (ou o PoC dispensado, por decisão humana registrada).
7. Os cards filhos apontam o épico (Fase 3). Cada hipótese está em exatamente um épico.

## Em aberto
- Workflow e transições no Jira, e o campo equivalente a `revisado_por`/`revisado_em`.
- Campo ou link no Jira para `hipoteses[]` (`config/atlassian.yml`).
