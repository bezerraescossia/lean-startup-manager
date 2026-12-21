# ADR 0033: Duração máxima do épico herdada do ciclo

Status: aceito (2026-12-21). Altera `specs/2-epicos.md`, `schemas/epico.md`, `schemas/poc-canvas.md` (onde cita), os templates do PoC Canvas, do MVP Canvas e do Feature Canvas, `templates/cards/epico-poc.md`, `METHODOLOGY.md` (Fases 0 e 2), a skill `fase-2` e o agente `validador-de-fase`. Invalida em parte o ADR 0030 (a duração "definida pelo humano, nunca presumida") e em parte o ADR 0032 (duração vazia no `Backlog`); os dois ficam intactos.

Contexto: o Enquadramento já traz o `tempo` de cada ciclo, e o épico executa num ciclo de mesmo escopo. Perguntar ao humano uma duração que, sem decisão contrária, é a do ciclo repetia informação e deixava o card sem duração no `Backlog`.

Decisão:
- A `duracao_maxima` do épico é, **por padrão, a duração do `tempo` do ciclo** de mesmo escopo no Enquadramento: herdada, rastreável ao Enquadramento, não presumida.
- O humano pode definir no Canvas um valor **menor** que o do ciclo, nunca maior; o Canvas registra quem decidiu e por quê.
- A seção "Duração e orçamento" dos três Canvas passa a dizer "herdada do ciclo N (Enquadramento): <duração>" ou o valor menor com a decisão.
- O card do épico nasce com `duracao_maxima` já preenchida.
- Validador: duração que não coincide com o ciclo nem com um ajuste registrado é Aviso; maior que o `tempo` do ciclo é Erro.

Consequências:
- Fase 2 sem pergunta de duração, salvo ajuste para menos.
- A duração de um épico muda só por decisão humana registrada, e a mudança é feita no Canvas e no card.
