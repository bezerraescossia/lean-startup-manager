# 0049: Seções por estado do template de experiment; confirmação por fatia

Status: aceito (2026-12-22). Altera `templates/cards/experiment.md`, `templates/artefatos/poc-canvas.md`, `schemas/poc-canvas.md`, `schemas/card.md`, `specs/4-execucao.md`, a skill `fase-4` e `TODO.md`. Não invalida nenhum ADR anterior; segue o modelo do spike (ADR 0036) e do enabler (ADR 0045).

Contexto: ao rodar `/fase-4 cenarium CEN-28` (experimento da fatia F1), a skill parou porque o template do experiment não tinha seções por estado.

Decisão:
- O template do experiment ganha as seções `Criação`, `Elaboration`, `Plan`, `Implementation`, `Testing` e `Closed`.
- Entradas de teste, critérios e resultado esperado são definidos antes de executar, por fatia, só na seção 9 do PoC Canvas. O humano confirma cada fatia na própria seção 9, antes do `Plan`. A linha "Fase 4" da checklist (ADR 0043) só é marcada com as seções 9 a 11 completas.
- Task cujo critério depende de julgamento humano leva `revisao_humana`.
- No `Closed`, o resultado vai à seção 10 do PoC Canvas e à Lista; o campo `resultado` do card guarda o commit (ADR 0048).
- `conforme_criterio` na Lista só é `verdadeiro` quando o resultado pode ser comparado ao critério da hipótese (última fatia, ou falha que já atinja o critério de falha); nas demais, `falso`, com a fatia no contexto.

Consequências:
- A Fase 4 do experiment passa a existir. Os templates de `story` e `bug` continuam sem seções por estado.
- PoC Canvas já criado recebe a tabela "Confirmação por fatia" na seção 9 quando a primeira fatia for elaborada.
