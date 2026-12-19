# ADR 0019: "Iteração" vira "Sprint", com duração fixa definida por projeto na Fase 0

Status: aceito (2026-12-18). Altera `METHODOLOGY.md` (glossário, Fase 0, Fase 2/3 — fatia vertical, Discovery
contínuo), `CONTEXT.md`, `specs/0-enquadramento.md`, `specs/1-discovery.md`, `specs/3-stories.md`,
`specs/transversal/roteamento.md`, `schemas/enquadramento.md`, `schemas/story.md`,
`templates/artefatos/enquadramento.md`, `templates/artefatos/lista-hipoteses.md`,
`templates/artefatos/mvp-canvas.md`, `.claude/skills/fase-0/SKILL.md`, `.claude/skills/fase-1/SKILL.md`,
`.claude/skills/fase-3/SKILL.md`, `.claude/skills/revisar-mapa/SKILL.md`, `.claude/agents/validador-de-fase.md`.

Contexto: pedido do usuário, ao confirmar o Enquadramento do Palco Pro, por uma definição mais clara entre o período
dos grandes entregáveis (épicos) e o período fixo em que os cards não-épico devem caber. O conceito já existia —
`METHODOLOGY.md` já definia **Iteração** ("período de 2 a 4 semanas... cada fatia vertical precisa caber em uma
iteração") e `schemas/story.md` já tinha o campo `cabe_na_iteracao` — mas como uma **faixa genérica**, não um valor
fixo escolhido por projeto.

Decisão:
- **Renomear** "iteração" para "**sprint**" em toda a metodologia (termo mais reconhecido para o papel que já existia:
  cadência fixa de revisão do mapa de hipóteses e limite de tamanho das fatias verticais). Campo do schema:
  `cabe_na_iteracao` vira `cabe_no_sprint`.
- A duração do sprint deixa de ser uma faixa (era "2 a 4 semanas") e passa a ser um **valor fixo, definido e
  confirmado por projeto na Fase 0** (Enquadramento), no mesmo padrão de confirmação humana do orçamento e dos
  limites do MVP: **nunca estimado pela automação**. Novo campo `sprint` no Enquadramento (duração, ex.: "1 semana").
  Referência da metodologia (sugestão, não padrão): 1 a 4 semanas.
- **Ciclo não muda de nome nem de definição**: continua sendo o período orçado que termina na Fase 5 (épico de PoC,
  épico de MVP com vários sprints, ou um conjunto de Features). A relação é: ciclo contém um número variável de
  sprints; sprint contém os cards não-épico (stories, experimentos, spikes, enablers, bugs), que devem caber nele.

Consequências:
- O Enquadramento do Palco Pro, já `Confirmado`, ganha o campo `sprint` nesta sessão (próxima alteração/reconfirmação).
- Projetos futuros respondem à duração do sprint no passo de orçamento/limites da Fase 0.
- `schemas/story.md`, specs de Fase 1/3 e o roteamento trocam toda referência a "iteração" por "sprint"; a cadência
  de revisão do mapa de hipóteses (skill `revisar-mapa`) passa a ser a cada sprint, no valor fixo do projeto.
