# ADR 0038: As tasks do `Plan` são subtarefas do card

Status: aceito (2026-12-21). Altera `schemas/card.md`, `specs/4-execucao.md`, `templates/cards/spike.md`, `config/atlassian.yml`, `config/local.yml` e a skill `fase-4`. Invalida em parte o ADR 0035, só quanto a gravar as tasks do plano na Description do card. O 0035 fica intocado.

Contexto: o plano do card era um texto na Description. As tasks têm executor, dependências e estado próprios, e o Jira já tem o tipo Subtarefa.

Decisão:
- Cada task do plano é um card filho do card (no Jira, uma Subtarefa; no local, um arquivo em `cards/`). O plano não vai para a Description. A elaboração continua na Description.
- Novo tipo `task` em `schemas/card.md`, sempre filho de um card que não é épico, criado só em card em `Plan`:
  - `titulo`: número da task e `acao` (por exemplo, "T1: levantar nas fontes os candidatos a cenário");
  - `entrada` e `saida` (verificável);
  - `executor`: `automação` ou `humano`; no Jira, `automação` vira a label `automacao` e `humano` fica sem label, com o responsável escolhido pelo humano;
  - `depende_de`: outras tasks do mesmo card, pelo número, sem ciclos, na Description da subtarefa;
  - `status`: segue o workflow de subtarefa do backend, não definido por esta spec; toda transição é humana;
  - não tem `hipoteses` (herda as do card pai).
- `Implementation`: a automação executa as subtarefas `automação` e registra o resultado na própria subtarefa; as `humano` só acompanha. Quem as conclui é o humano.

Consequências:
- O plano é visível e acompanhável no quadro do Jira, task a task.
- A criação das subtarefas é escrita externa e exige confirmação.
