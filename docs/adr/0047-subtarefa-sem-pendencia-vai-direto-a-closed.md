# ADR 0047: Subtarefa verificada e sem pendência vai direto a `Closed`

Status: aceito (2026-12-21). Altera `schemas/card.md` (regra 4a), `specs/3-stories.md`, `specs/4-execucao.md`, `METHODOLOGY.md`, `templates/cards/spike.md`, `templates/cards/enabler.md` e a skill `fase-4`. Invalida em parte os ADRs 0039, 0040 e 0041, só quanto a quando a subtarefa vai para `UAT` e à confirmação universal ao final do plano. Os três ficam intocados.

Contexto: no CEN-25, seis subtarefas com saída verificável por comando (versão instalada, arquivo gerado, arquivo reaberto sem erro) ficaram em `UAT` esperando uma confirmação humana que não acrescentava nada.

Decisão:
- `Backlog` → `Closed`: a automação executa a subtarefa, verifica a `saida` do plano (comando, arquivo ou observação), registra o "Resultado (data)" em comentário nela e a fecha, se não surgiu pendência e a task não tem `revisao_humana`.
- `Backlog` → `UAT`: só para a task com `revisao_humana` (campo opcional do plano, padrão não), cuja `saida` depende de julgamento humano. A automação abre a pendência de `confirmação` no card pai; a resposta leva a `Closed` ou devolve a `Backlog`.
- Pendência: continua mantendo a subtarefa afetada em `Backlog`.
- Dependência: a subtarefa seguinte depende do resultado entregue (`Closed` ou `UAT`).
- Refação: se o responsável pedir ajuste de subtarefa `Closed`, ela volta a `Backlog`, junto com as que usaram o resultado dela.
- A pendência única de confirmação ao final só existe se houver subtarefa em `UAT`; sem ela, a automação informa o resultado no card pai e na conversa, e mover o card (por exemplo, para `Testing`) segue humano.

Consequências:
- O humano deixa de confirmar passos mecânicos; confirma só o que exige julgamento, sinalizado no plano.
- O plano (Fase 4, `Plan`) passa a marcar `revisao_humana` quando for o caso; a automação não marca por conta própria sem base.
