# ADR 0034: Portão da Fase 3 pela revisão do backlog e pelo responsável do card

Status: aceito (2026-12-21). Altera `schemas/epico.md`, `specs/3-stories.md`, `specs/4-execucao.md`, as skills `fase-2` e `fase-3`, o agente `validador-de-fase`, `config/atlassian.yml` e `config/local.yml`. Não invalida nenhum ADR (nenhum deles define `revisado_por` ou `revisado_em`).

Contexto: o portão da Fase 3 exigia `revisado_por` e `revisado_em` no card de épico, mas o Jira não tinha campo para isso. O card de épico passou a ter o campo de caixas de seleção "Revisões", com uma opção por etapa (Backlog, Elaboration, Implementation), e o autor da revisão é o responsável pelo card.

Decisão:
- `revisado_por` e `revisado_em` saem do schema do épico. Entram:
  - `revisoes[]`: etapas cuja revisão foi feita (`backlog`, `elaboration`, `implementation`). Fora de `Backlog`, deve conter `backlog`.
  - `responsavel`: pessoa responsável pelo card, que é o autor das revisões.
- A passagem `Backlog` → `Elaboration` continua sendo decisão humana. A data fica no histórico do card (no Jira), não em campo.
- **Portão da Fase 3:** épico em `Elaboration` com `revisoes` contendo `backlog` e `responsavel` preenchido; senão, parar e avisar (Erro no validador).
- **Jira (`config/atlassian.yml`):** `revisoes` é o campo "Revisões" (opções Backlog, Elaboration, Implementation); `responsavel` é o assignee. Local: frontmatter.

Consequências:
- O portão deixa de depender de texto no `Description` e passa a usar um campo do próprio card.
- A data da revisão só existe no histórico do backend; o local a guarda no histórico do repositório.
