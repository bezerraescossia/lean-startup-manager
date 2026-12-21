# ADR 0039: Estados das subtarefas e quem as move

Status: aceito (2026-12-21). Altera `schemas/card.md`, `specs/3-stories.md`, `specs/4-execucao.md`, `templates/cards/spike.md`, `config/atlassian.yml`, `config/local.yml`, a skill `fase-4` e `METHODOLOGY.md`. Invalida em parte o ADR 0013 e o ADR 0038, só quanto às subtarefas (`task`) com label `automacao`. Os dois ficam intocados. Para os demais cards e os épicos, toda transição continua humana.

Contexto: o ADR 0013 manda que toda transição de estado seja humana, e o ADR 0038 deixou o estado das subtarefas a definir. As subtarefas executadas pela automação precisam de um estado que a própria automação mantenha, para o plano mostrar o andamento.

Decisão:
- Estados da subtarefa (`task`): `Backlog`, `UAT` e `Closed`. Os demais estados de card não se aplicam a subtarefa.
- Subtarefa com label `automacao` (`executor: automação`): a automação gerencia o estado.
  - `Backlog` → `UAT`: quando executa a subtarefa e registra o resultado nela. `UAT` significa "resultado entregue, esperando a conferência humana".
  - `UAT` → `Closed`: só depois que o humano confirma o resultado na conversa; a confirmação (quem e quando) fica registrada na subtarefa.
  - `UAT` → `Backlog`: se o humano pedir ajuste ou refação.
  - A automação nunca move uma subtarefa que não executou, nem uma que não tem a label `automacao`.
- Subtarefa `humano`: o humano a move entre os mesmos três estados.
- Registro: o histórico do backend guarda quem moveu e quando; a automação anota na subtarefa o estado novo e o motivo.
- Autorização: esta decisão autoriza a automação a mover as subtarefas `automacao` do projeto, dentro desse fluxo. Não vale para nenhum outro card.

Consequências:
- O plano da Fase 4 mostra o andamento sem depender de o humano mover cada subtarefa da automação.
- A confirmação humana continua sendo o que fecha o trabalho (`UAT` → `Closed`).
