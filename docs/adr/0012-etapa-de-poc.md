# ADR 0012: "Etapa de factibilidade" passa a "etapa de PoC"

Status: aceito (2026-12-18). Altera a METHODOLOGY.md (nome da etapa no glossário, Fases 0, 2 e 3, e no fluxo).

Decisão: a etapa inicial do épico, em que os PoCs testam as hipóteses de factibilidade técnica, chama-se **etapa de PoC**. O campo do card vira `etapa_poc`, e o campo de Fase 0 `fracao_factibilidade` vira `fracao_poc`.

Não mudam: a classe `factibilidade_tecnica` (tipo de pergunta, "conseguimos construir?", que nem sempre é validada por PoC) e o escopo de ciclo `apenas_factibilidade`, que consta do Enquadramento já confirmado. Textos antigos que ainda dizem "etapa de factibilidade" em documentos já confirmados (Enquadramento e Lean Canvas da Cenarium) só são atualizados na próxima alteração deles.

Consequências: METHODOLOGY.md com cópia anterior em `METHODOLOGY.md.bak6` no scratchpad da sessão.
