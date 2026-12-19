# ADR 0026: ADR aceito nunca é alterado; quem o invalida cria um ADR novo

Status: aceito (2026-12-18). Altera `AGENTS.md`.

Contexto: nesta mesma sessão, ao simplificar a regra de aprovação de mudança de processo, a automação editou o
próprio arquivo do ADR 0022 (mudando seu `Status` para `revisado` e reescrevendo a Decisão), seguindo o padrão já
usado no ADR 0002. O usuário apontou que esse padrão não deve mais ser seguido: uma mudança de arquitetura nunca
altera um ADR já aprovado; se ela o invalida, cria-se um ADR novo que diz qual ADR anterior invalida.

Decisão:
- Uma vez `Status: aceito` e commitado, um ADR **nunca é editado** — nem para refletir uma mudança de
  arquitetura posterior, nem para corrigir algo na decisão original.
- Se uma mudança de arquitetura invalida (total ou parcialmente) um ADR anterior, a automação cria um **ADR
  novo**, com seu próprio número, que documenta a decisão nova e diz explicitamente **qual(is) ADR(s) anterior(es)
  invalida e por quê**.
- O ADR antigo permanece intocado, como registro histórico; a informação de que foi invalidado vive só no ADR
  novo, não como anotação de volta no antigo.
- O padrão anterior ("Status: revisado", editando o arquivo no lugar, usado no ADR 0002) deixa de ser seguido
  daqui em diante. Instâncias já existentes (o próprio ADR 0002) não são migradas.

Consequências:
- `AGENTS.md` ganha esta regra, na seção "Regras".
- Para saber se um ADR ainda vale, é preciso checar se algum ADR posterior declara invalidá-lo (não há busca
  automática por ora; checar manualmente ou por busca textual em `docs/adr/`).
