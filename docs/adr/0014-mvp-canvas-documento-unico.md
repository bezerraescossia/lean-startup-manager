# ADR 0014: MVP Canvas é um documento único

Status: aceito (2026-12-18). Altera a METHODOLOGY.md (artefatos, glossário, Fases 2 e 3): deixa de haver "versão 1" e "versão 2" do MVP Canvas.

Decisão: o MVP Canvas é **um só documento**, criado na Fase 2 (seções 1 a 5: roteamento, hipóteses, escopo, duração e orçamento, riscos) e completado na Fase 3, onda 2 (seções 6 a 10: resultado da etapa de PoC, abordagem técnica, primeira fatia vertical, fatias seguintes e ajustes). O Histórico do documento registra as versões. Completar um documento `Confirmado` o devolve a `Rascunho` até nova confirmação (`ciclo-de-vida.md`).

Consequências: o template é `mvp-canvas.md` (antes `mvp-canvas-v1.md` e `-v2.md`); `config/local.yml` e `config/atlassian.yml` têm uma entrada só; na Cenarium o arquivo virou `mvp-canvas.md` e voltou a `Rascunho` ao ser renomeado e completado com as seções em branco. METHODOLOGY.md: cópia anterior em `METHODOLOGY.md.bak8` no scratchpad da sessão.
