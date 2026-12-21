# 0046: Rótulos em português normal nas descrições dos cards

Status: aceito (2026-12-21). Altera `schemas/card.md`, `templates/cards/enabler.md`, `spike.md`, `experiment.md` e `bug.md`, e as skills `fase-3` e `fase-4`. Não invalida nenhum ADR anterior.

Contexto: a descrição do CEN-25 foi gravada com os identificadores dos campos (`o_que_habilita`, `pronto_quando`), pouco legíveis para quem lê o card no Jira.

Decisão: os nomes de campo continuam como identificadores em `schemas/card.md` e nos templates. No card (Jira ou arquivo local), cada campo aparece com um rótulo em português normal, em negrito, seguido de dois-pontos (por exemplo, "O que habilita"). A tabela de correspondência está em `schemas/card.md`, seção "Rótulos no card". "PoC Canvas" e "Timebox" ficam como estão, por serem nomes próprios do método.

Consequências:
- Skills `fase-3` e `fase-4` gravam as descrições com os rótulos.
- Cards já criados: só o CEN-25 tinha identificadores na descrição e é ajustado; os CEN-26 a CEN-33 já usam rótulos legíveis.
