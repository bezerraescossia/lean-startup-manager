# ADR 0037: `timebox` opcional, preenchido pelo humano no card

Status: aceito (2026-12-21). Altera `specs/4-execucao.md`, `schemas/card.md`, `templates/cards/spike.md` e a skill `fase-4`. Invalida em parte os ADRs 0035 e 0036, só quanto à obrigatoriedade do `timebox` e da duração das tasks. Os dois ficam intocados.

Contexto: a elaboração do spike exigia o `timebox` e o `Plan` exigia a duração das tasks `humano`, o que a automação tinha de perguntar. O humano já pode informar o `timebox` no próprio card, no Jira, e isso é opcional.

Decisão:
- O `timebox` deixa de ser campo de elaboração. A automação não o pergunta nem o preenche.
- Se o humano o preencher no card, a automação o respeita: não o altera e, no `Plan`, avisa se a soma das durações informadas passar dele.
- A duração das tasks `humano` também é opcional: a automação não a pergunta e usa a que constar no card, se houver.
- O limite do épico (duração máxima, ADR 0033) continua valendo.

Consequências:
- A elaboração e o plano não esperam uma resposta sobre prazo.
- A conferência contra o `timebox` só acontece quando o humano o informou.
