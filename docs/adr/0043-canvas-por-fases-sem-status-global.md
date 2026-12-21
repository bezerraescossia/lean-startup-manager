# 0043: Canvas completado por várias fases não tem status global; tem checklist por fase

Status: aceito (2026-12-21). Altera `specs/transversal/ciclo-de-vida.md`, `AGENTS.md`, `specs/2-epicos.md`, `specs/3-stories.md`, `templates/artefatos/poc-canvas.md`, `mvp-canvas.md` e `feature-canvas.md`, `schemas/poc-canvas.md`, `templates/cards/spike.md`, as skills `fase-2`, `fase-3` e `fase-4`, `.claude/agents/validador-de-fase.md` e `TODO.md`. Invalida em parte o ADR 0021, só quanto a `status` ser o único campo de estado de **todos** os documentos: para PoC Canvas, MVP Canvas e Feature Canvas, o estado passa a ser a checklist por fase. Invalida em parte a regra 3 de `ciclo-de-vida.md` (alterar um `Confirmado` o devolve a `Rascunho`) para esses três documentos. Os ADRs 0014, 0021 e 0031 ficam intocados.

Contexto: no teste da Cenarium, o PoC Canvas voltou a `Rascunho` várias vezes no mesmo dia: a Fase 3 completou as seções 6 a 8 (nova confirmação), e depois ajustes pequenos (trocar uma referência legada, dividir uma fatia) o devolveram de novo, embora as seções 1 a 5 já estivessem confirmadas e não tivessem mudado de sentido. O `status` do documento misturava duas coisas: "o conteúdo foi acordado" e "a fase terminou". Em um documento que cada fase completa, isso obriga o humano a reconfirmar o que já confirmou, e o rótulo `Rascunho` deixa de dizer o que falta.

Decisão: **Canvas por fases** são o PoC Canvas, o MVP Canvas e o Feature Canvas (documentos completados por mais de uma fase).
- **Sem `status` global.** O cabeçalho deixa de ter `Rascunho` | `Confirmado`; mantém `atualizado_em`.
- **Checklist de fases** logo abaixo do cabeçalho, uma linha por fase que escreve seções:
  - PoC Canvas: Fase 2 (seções 1 a 5), Fase 3 (6 a 8), Fase 4 (9 a 11).
  - MVP Canvas e Feature Canvas: Fase 2 (1 a 5), Fase 3 (6 a 11).
  - Linha aberta: `- [ ] Fase 3: seções 6 a 8`. Linha confirmada: `- [x] Fase 3: seções 6 a 8, confirmadas por <nome> em <data>`.
- **Só um humano marca `[x]`** e a marcação entra também no Histórico (data, quem, o quê, seções). Uma fase só é marcada depois de a automação ter completado as seções dela e o humano as ter confirmado.
- **Completar as seções de uma fase não mexe nas linhas das fases anteriores.** Uma fase não "devolve a Rascunho" as anteriores por escrever as suas.
- **Alterar uma seção já confirmada desmarca só a linha da fase dessa seção**, com a mudança e o motivo no Histórico. Se a mudança também afeta seções de fases posteriores já marcadas, a skill avisa e o humano decide, no Histórico, quais linhas desmarcar. Mudança só de redação ou de referência, sem mudar o sentido, é registrada no Histórico e o humano diz se a linha precisa ser reconfirmada (nunca a automação sozinha). Acrescentar linha ao Histórico não desmarca nada.
- **Portões:** a Fase 3 exige a linha da Fase 2 marcada; a Fase 4 exige a da Fase 3. O validador confere a checklist e o Histórico, em vez do `status` do documento.
- **Confirmações de item** (ponto de chegada, decisão da abordagem) seguem com seus próprios `confirmado_por` e `confirmado_em` (regra 5 de `ciclo-de-vida.md`); a linha da fase os cobre, mas não os substitui.
- Enquadramento, Lean Canvas, Propostas de abordagens e Registro de decisão **continuam com `Rascunho` | `Confirmado`**: ou nenhuma fase os completa depois, ou o conteúdo é de um só ponto de acordo. A Lista de hipóteses continua registro vivo.

Consequências:
- `ciclo-de-vida.md` ganha o tipo "Documento por fases" e ajusta a regra 3; `AGENTS.md` cita os dois padrões.
- Os templates do PoC Canvas, do MVP Canvas e do Feature Canvas trocam `status` pela seção "Fases" e dizem que completar uma fase não devolve o documento a rascunho.
- As specs e as skills das Fases 2, 3 e 4 passam a criar o Canvas com a linha da Fase 2 aberta, a marcar a linha só com a confirmação humana e a desmarcar só a linha da fase alterada.
- O validador de fase confere a checklist e o Histórico para esses três documentos (linha marcada exige entrada de confirmação com quem e quando; seção preenchida de fase com linha marcada, depois da marcação, sem registro da alteração no Histórico é Erro).
- Páginas e arquivos já existentes com `status` não são migrados em massa: a migração é feita pela skill na próxima edição, e o `status` existente vale até lá. Na Cenarium, o PoC Canvas (`Rascunho`) deve ser migrado na próxima edição, com as linhas das Fases 2 e 3 abertas até a reconfirmação humana, porque as seções 2, 3, 5 e 8 foram alteradas depois da última confirmação.
