# Schema: Épico (card)

Card de épico, de PoC, de MVP ou de Feature (`templates/cards/epico-poc.md`, `epico-mvp.md`, `epico-feature.md`). Spec: `specs/2-epicos.md`. O épico não contém as hipóteses nem o trabalho: referencia os IDs da Lista; as stories vêm na Fase 3.

| Campo | Tipo | Obrigatório | Regra |
|---|---|---|---|
| `id` | texto | sim | `E-<nnn>` (`config/local.yml`); no Jira, a chave do issue. |
| `tipo` | enum | sim | `poc` \| `mvp` \| `feature`. Um só `mvp` por projeto, salvo exceção registrada no MVP Canvas. |
| `titulo` | texto | sim | PoC: "PoC do MVP", "PoC da Feature <nome>" ou, se o projeto só tem PoC no escopo, "PoC do projeto", com o nome do projeto. MVP: o nome do projeto + "MVP". Feature: a funcionalidade da Solução. |
| `hipoteses[]` | lista de IDs | sim, ao menos 1 | `H-<nnn>` da Lista. Cada hipótese elegível está em exatamente um épico. |
| `ciclo` | inteiro | sim | Ciclo do Enquadramento cujo `escopo` é igual ao `tipo` do épico (Feature: ciclo `feature` de mesmo nome do `grupo_feature`); o épico de PoC roda num ciclo `poc`. |
| `duracao_maxima` | duração | sim | Limite do épico: por padrão o `tempo` do ciclo (herdada, não presumida); o humano pode registrar no Canvas um valor menor, nunca maior (ADR 0033). |
| `valida_para` | ID de épico | só no PoC, se há MVP ou Feature no escopo | Épico que o PoC destrava: o MVP ("PoC do MVP") ou a Feature ("PoC da Feature X"). Deve existir e ser `mvp` ou `feature`. Vazio ("nenhum, projeto só de PoC") quando nenhum ciclo tem escopo `mvp` ou `feature`. |
| `poc_canvas` | referência | só no PoC | Ponteiro ao PoC Canvas (documento único, completado nas Fases 3 e 4). |
| `mvp_canvas` | referência | só no MVP | Ponteiro ao MVP Canvas (documento único, completado na Fase 3). |
| `feature_canvas` | referência | só na Feature | Ponteiro ao Feature Canvas (um por Feature, completado na Fase 3; ADR 0031). |
| `revisoes[]` | lista | se `status` ≠ `Backlog`: contém `backlog` | Etapas cuja revisão foi feita: `backlog`, `elaboration`, `implementation`. Marcar `backlog` é a revisão humana que libera a passagem a `Elaboration` (ADR 0034). No Jira, o campo "Revisões"; no local, frontmatter. |
| `responsavel` | texto | se `status` ≠ `Backlog` | Pessoa nomeada responsável pelo card, que é o autor das revisões. No Jira, o assignee. |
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

A passagem `Backlog` → `Elaboration` é **decisão humana**: a automação propõe, e só um humano move, marcando a revisão do backlog (`revisoes`) com o card sob um `responsavel` (a data fica no histórico do backend). Esses estados valem para o **card de épico**; cards que não são épicos (stories, experiments etc.) têm um fluxo próprio, mais longo, a definir na Fase 3 (`specs/3-stories.md`).

### Pausa e descarte (decidido pelo usuário)
- **Pausa:** o épico recebe a label `blocked` e permanece no estado em que está.
- **Descarte:** o épico vai a `Closed`, e a **evidência da falha é registrada** como evidência no item da Lista de hipóteses afetado (`schemas/evidencia.md`), com a decisão e o motivo. Um épico de PoC vai a `Closed` ao concluir (abordagem decidida, ou nenhuma passou, com a evidência registrada). Um épico descartado sem evidência registrada é inválido.
- A falha de uma Feature, ou do PoC de uma Feature, é local; a do épico de PoC do MVP, ou do MVP, leva à Fase 5 (METHODOLOGY.md).

## Regras de validade
0. A Fase 2 só cria épicos com `status = Backlog`.
1. `hipoteses` vazio: inválido (card sem hipótese fica fora do escopo).
2. Hipótese inexistente na Lista, `Validada` ou `Refutada`: inválido.
3. O `ciclo` do épico tem `escopo` igual ao `tipo` (Feature: `feature` igual ao `grupo_feature`); o PoC roda num ciclo `poc`. `duracao_maxima` ≤ `tempo` do ciclo: herdada dele por padrão, ou menor por decisão humana registrada no Canvas (ADR 0033).
4. Só existem épicos dos tipos que estão no escopo dos ciclos do Enquadramento (ADR 0030). Hipótese cujo destino natural não está no escopo é `fora_do_escopo` na Lista e não tem épico.
5. `tipo = poc` exige ao menos uma hipótese `factibilidade_tecnica` no épico e um ciclo de escopo `poc`; `valida_para` (épico existente, `mvp` ou `feature`) é obrigatório quando há ciclo de escopo `mvp` ou `feature`, e fica vazio quando não há. Épico `mvp` ou `feature` não tem `valida_para`.
6. **Ordem:** o épico de MVP ou de Feature que tem um épico de PoC (cujo `valida_para` aponta para ele) só pode sair de `Backlog` depois que esse PoC estiver `Closed` com a decisão da abordagem registrada (ou o PoC dispensado, por decisão humana registrada).
7. Os cards filhos apontam o épico (Fase 3). Cada hipótese está em exatamente um épico.

## Em aberto
- Workflow e transições no Jira, (o campo de revisão e o responsável já estão mapeados: ADR 0034).
- Campo ou link no Jira para `hipoteses[]` (`config/atlassian.yml`).
