# ADR 0015: Épico de PoC separado, com PoC Canvas

Status: aceito (2026-12-18). Altera a METHODOLOGY.md (Fases 0, 2, 3, 4 e 5, glossário, artefatos) e substitui, em parte, o ADR 0012 ("etapa de PoC").

Contexto: a etapa de PoC dentro do épico de MVP (ADR 0012) obrigava o MVP a ficar em `Elaboration` enquanto o PoC rodava, exigia a flag `etapa_poc` e deixava um único experimento carregando quatro hipóteses, seis cenários e três modelos, contra o fatiamento vertical progressivo.

Decisão:
- Há **três tipos de épico**: `poc`, `mvp` e `feature`. O épico de PoC **referencia o épico que ele destrava** (`valida_para`): o PoC do MVP aponta para o MVP, e o PoC de uma Feature para a Feature.
- O **MVP (ou a Feature) só sai de `Backlog`** depois que o épico de PoC dele fechou com a abordagem decidida (ou o PoC foi dispensado por decisão humana registrada).
- O **PoC Canvas** (`templates/artefatos/poc-canvas.md`, `schemas/poc-canvas.md`) é o documento do épico de PoC, no padrão do MVP Canvas (um só documento: criado na Fase 2, completado nas Fases 3 e 4). Substitui o antigo artefato PoC por experimento.
- Os cards do épico de PoC são **experimentos (`experiment`, label `PoC`) em fatias verticais progressivas**, em complexidade e cenários, até onde o PoC chegar. Stories (EARS) ficam para os épicos de MVP e de Feature.
- **Numeração única `A<n>`** para todas as abordagens (das fontes e do agente `proponente-de-abordagens`).
- O **detalhamento dos cards é a elaboração da Fase 4** (EARS para stories, templates próprios para spikes, enablers e bugs; nos experimentos, entradas de teste, critérios e resultado esperado, antes de executar). A Fase 3 só cria cards em `Backlog` e registra abordagens e fatias.
- O roteamento muda: a regra 1 manda para o épico de PoC; o escopo do ciclo `apenas_factibilidade` executa só o épico de PoC.

Consequências:
- Campo `etapa_poc` removido; novos `valida_para` e `poc_canvas`. O campo do Enquadramento `fracao_poc` (e o escopo `apenas_factibilidade`) mantêm o nome por ora, e `fracao_poc` passa a ser o limite de duração do épico de PoC.
- Em aberto: Feature que só tem hipóteses de factibilidade; nome do escopo `apenas_factibilidade`; documentos já confirmados na Cenarium (Enquadramento, Lean Canvas) ainda dizem "etapa de factibilidade/PoC".
- METHODOLOGY.md: cópia anterior em `METHODOLOGY.md.bak9` no scratchpad da sessão.
