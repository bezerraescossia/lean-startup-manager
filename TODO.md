# TODO

Lembretes do Rafael. Não são passos para a automação.

## Em andamento

- [ ] **Executar o teste do fluxo da Cenarium do início (Fases 0 a 3).** Em 2026-12-18 foram apagados os artefatos e os cards de `projects/cenarium/`; ficaram só `fontes/` e `project.yml`. O teste inclui a regra do ponto de chegada (ADR 0016), o PoC Canvas e o agente `proponente-de-abordagens`, ainda não testados de ponta a ponta.
  - Estado em 2026-12-21 (fim do dia): Fases 0, 1 e 2 concluídas e validadas (Confluence e Jira `CEN`). Fase 3 em **primeira rodada** (validador: NÃO CONCLUÍDA só porque faltam fatias e experimentos, esperado). Mudanças de processo do dia: ADR 0028 a 0034 (roteamento na Fase 1, escopo do ciclo como tipo de épico, Feature Canvas, cards antes dos Canvas, duração do épico herdada do ciclo, portão pelo campo "Revisões" e responsável).
  - Cenarium: ciclo 1 só de PoC. Épico CEN-5 em `Elaboration`; PoC Canvas (id 2064406, `Rascunho`: seções 1 a 5 confirmadas por Rafael e Lucas, seção 7 com a abordagem A1 a testar e A2 a A8 não seguidas, sem confirmação ainda); Propostas de abordagens (id 2195502); cards CEN-6 (spike do ponto de chegada), CEN-7 (H-005), CEN-8 (H-012), CEN-9 (formato da representação intermediária) e CEN-10 (enabler de ambiente), todos em `Backlog`.
  - Próximos passos: confirmar a seção 7 do PoC Canvas; Fase 4 (elaborar e executar os cards, `/fase-4`, a definir); depois da confirmação do ponto de chegada, segunda rodada da Fase 3 (`/fase-3 cenarium`: seção 6 do Canvas, fatias da seção 8 e experimentos). Decidir se o `habilita` do CEN-10 (vários cards) cabe no schema ou deve apontar só o CEN-6.
  - ADR 0042 (2026-12-21): o ponto de chegada passa a ser definido no prompt, na Fase 3, com o humano; o spike `produz: ponto_de_chegada` só por exceção. Na Cenarium o CEN-6 já fechou e as seções 6 e 8 do PoC Canvas estão preenchidas (CEN-19 a CEN-23 criados); falta a confirmação humana da seção 8 e dos critérios revistos da Lista.
  - Pendências de qualidade: objetivo do Enquadramento ainda cita "exportáveis para o Godot" (F-003: Blender agora, Godot opcional); responsável pela trilha de Discovery contínuo "a nomear"; H-002 e H-008 (alta) `fora_do_escopo`, aviso do validador; confirmações do Lucas registradas como informadas pelo responsável.

## Lembretes

- [ ] Cenarium: migrar o PoC Canvas (id 3407873, ainda com `status` `Rascunho`) para a checklist de fases (ADR 0043), com as linhas das Fases 2 e 3 abertas até a reconfirmação humana (seções 2, 3, 5 e 8 foram alteradas depois da última confirmação); confirmar também o artefato Propostas de abordagens (`Rascunho`) e a Lista v9

- [ ] Decidir quem pode confirmar cada documento (hoje: pessoa nomeada; no Registro de decisão, o decisor)
- [ ] Feature que só tem hipóteses de factibilidade (como tratá-la; `specs/2-epicos.md`, "Em aberto")
- [ ] Prefixos dos IDs de card (`config/local.yml`, "a confirmar")
- [ ] Fase 4: spec agnóstica a tipo e template do spike com seções por estado (ADR 0036, skill `fase-4`); o enabler já tem as seções por estado (ADR 0045); o experiment também (ADR 0049); falta as dos templates de story (formato de EARS) e bug
- [ ] Fase 5 (Decisão): spec, template `registro-decisao` e skill
- [ ] Specs `discovery-continuo` e `retrospectiva`; skill `revisar-mapa`
- [ ] Validador para as Fases 4 e 5
- [ ] Jira: issue types, status e campos (Description, Revisões, Responsável) já em `config/atlassian.yml` (ADR 0034); falta o workflow (transições) e o fluxo próprio dos cards que não são épicos; segundo teste com Confluence e Jira
- [ ] Agentes extrator de hipóteses e revisor do Canvas
- [ ] `evals/`: casos de teste com resultado esperado
- [ ] `.claude/` como pasta oficial de skills e agentes, ou pasta neutra
- [ ] `git init` e convenções de commit
- [ ] Criar um "front-end" para facilitar a interação com o assistente