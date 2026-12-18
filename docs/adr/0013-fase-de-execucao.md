# ADR 0013: Fase 4 (Execução) entre as Stories e a Decisão

Status: aceito (2026-12-18). Altera a METHODOLOGY.md (fluxo, glossário, Fases 3 a 5): a Decisão passa a Fase 5.

Contexto: a Fase 3 da metodologia misturava criar os cards (planejar) com executar, medir e registrar resultados, o que era responsabilidade demais, e a execução é do time, não da automação.

Decisão:
- **Fase 3 (Stories)** só cria os cards, todos em `Backlog`, dos épicos em `Elaboration`. Roda em ondas no mesmo épico (etapa de PoC, depois as stories de construção).
- **Fase 4 (Execução)** trabalha os cards conforme o estado em que um humano os colocou (Elaboration como *specify*, Plan como *plan*, Implementation como *implement*), executa os PoCs, mede e registra os resultados na Lista.
- **Fase 5 (Decisão)** é a antiga Fase 4.
- Toda transição de estado, de épico ou de card, é humana; a automação nunca move um card.

Consequências:
- Renumeração: `specs/4-decisao.md` virou `5-decisao.md`; `.claude/skills/fase-4` (stub) virou `fase-5`, e há uma `fase-4` nova (Execução, stub). Referências à Decisão passaram de Fase 4 para Fase 5.
- Documentos já confirmados na Cenarium (Enquadramento) ainda dizem "Fase 4" para a Decisão; são atualizados na próxima alteração.
- METHODOLOGY.md: cópia anterior no scratchpad da sessão (`METHODOLOGY.md.bak7`).
