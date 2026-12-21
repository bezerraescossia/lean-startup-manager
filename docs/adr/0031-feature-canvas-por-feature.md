# ADR 0031: Feature Canvas, um por épico de Feature

Status: aceito (2026-12-21). Altera `METHODOLOGY.md` (tabela de artefatos, glossário, Fases 2 e 3), `specs/2-epicos.md`, `specs/3-stories.md`, `schemas/epico.md`, `specs/transversal/ciclo-de-vida.md`, `config/atlassian.yml`, `templates/cards/epico-feature.md`, as skills `fase-2` e `fase-3` e o agente `validador-de-fase`; cria `templates/artefatos/feature-canvas.md`. Complementa o ADR 0014 (MVP Canvas documento único) e o ADR 0030 (escopo do ciclo e nome único da Feature); não invalida nenhum ADR.

Contexto: a Fase 3 mandava completar o **MVP Canvas** também para o épico de Feature (abordagem técnica, ponto de chegada, primeira fatia e fatias seguintes). O MVP Canvas é um documento único do projeto, então um projeto com várias Features não tinha onde registrar o que é próprio de cada uma, e o MVP Canvas misturaria o MVP com as Features.

Decisão:
- Cada épico de Feature tem o seu **Feature Canvas**, um documento (`Rascunho` | `Confirmado`) com a mesma estrutura do MVP Canvas: 1 Roteamento (só ponteiro para a Lista), 2 Hipóteses que a Feature valida (as de `destino = feature` com o `grupo_feature` dela, com métrica e critérios copiados da Lista), 3 Escopo (a funcionalidade da Solução que cobre, o que entra e o que fica de fora), 4 Duração e orçamento (o ciclo `feature` dela e o `tempo`; a duração máxima é definida pelo humano, no máximo o `tempo` do ciclo, nunca presumida), 5 Riscos e dependências abertas (inclusive se depende de o MVP ter sido validado antes), 6 PoC da Feature, 7 Abordagem técnica, 8 Ponto de chegada, 9 Primeira fatia vertical, 10 Fatias seguintes, 11 Ajustes depois do PoC (as seções 6 a 11 na Fase 3) e Histórico.
- **Identidade:** o título é `Feature Canvas — <nome da Feature>`, com o nome único da Feature declarado no Enquadramento (ADR 0030). O título não depende do ID do card.
- Só um humano confirma o documento; alterar um `Confirmado` o devolve a `Rascunho` (`ciclo-de-vida.md`).
- **Fase 2:** novo passo, "se há ciclo de escopo `feature`, escrever o Feature Canvas de cada Feature", depois do MVP Canvas e antes de criar os cards. Os passos de cards passam a 4 a 6. O card do épico de Feature ganha o campo `feature_canvas`, que aponta para o documento.
- **Fase 3:** o passo 6 completa o MVP Canvas no épico de MVP e o **Feature Canvas** no épico de Feature (seções 6 a 11). O MVP Canvas fica só para o épico de MVP.
- O validador cobra o Feature Canvas como cobra o MVP Canvas; épico de Feature sem Feature Canvas é Erro.

Consequências:
- Cada Feature tem o seu resumo, abordagem, ponto de chegada e fatias, e o MVP Canvas descreve só o MVP.
- Um projeto sem ciclo `feature` (como a Cenarium, só com um ciclo `poc`) não tem Feature Canvas.
- Em aberto, e não resolvido aqui: o título do PoC Canvas ("PoC Canvas — E-nnn") continua dependendo do ID do épico (`specs/2-epicos.md`, "Em aberto").
