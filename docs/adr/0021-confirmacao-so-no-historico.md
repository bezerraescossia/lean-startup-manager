# ADR 0021: Confirmação de documento vive só no Histórico, sem `confirmado_por`/`confirmado_em` no cabeçalho

Status: aceito (2026-12-18). Altera `specs/transversal/ciclo-de-vida.md`, `specs/transversal/backends.md`,
`AGENTS.md`, `schemas/enquadramento.md`, `templates/artefatos/enquadramento.md`,
`templates/artefatos/formulario-canvas.md`, `templates/artefatos/lean-canvas.md`,
`templates/artefatos/poc-canvas.md`, `templates/artefatos/propostas-abordagens.md`,
`.claude/skills/fase-0/SKILL.md`, `.claude/skills/fase-2/SKILL.md`, `.claude/agents/validador-de-fase.md`.

Contexto: pedido do usuário, ao notar que o Formulário Canvas do Palco Pro ainda estava `Rascunho`, por que o
cabeçalho de cada documento guardava `confirmado_por` e `confirmado_em` além do `status`. A regra 2 de
`ciclo-de-vida.md` já mandava toda confirmação entrar no Histórico (data, quem, o quê); os dois campos do cabeçalho
só duplicavam, como cache, a última entrada desse Histórico.

Decisão: os campos `confirmado_por` e `confirmado_em` saem do cabeçalho comum dos documentos (todos: Enquadramento,
Formulário Canvas, Lean Canvas, PoC Canvas, MVP Canvas, Propostas de abordagens, Registro de decisão). Quem confirmou
e quando passa a viver só na entrada de confirmação do Histórico do artefato. `status` continua sendo o único campo
de estado do documento (`Rascunho` | `Confirmado`).

Isto **não** afeta confirmações de item, distintas do status do documento (regra 5 de `ciclo-de-vida.md`): o
`ponto_de_chegada` e a `decisao` do PoC Canvas continuam com seus próprios `confirmado_por`/`confirmado_em` (ou
`confirmada_por`/`confirmada_em`), porque são confirmações de um objeto dentro do documento, não do documento
inteiro.

Consequências:
- `ciclo-de-vida.md`: a tabela de metadados comuns perde as duas linhas; a regra 2 não fala mais em "atualizar
  confirmado_por e confirmado_em"; "o que a automação nunca faz" perde a proibição ligada a esses campos.
- Para saber quem confirmou e quando, ler a última entrada de confirmação no Histórico do artefato.
- Páginas e arquivos já existentes que têm os dois campos não são migrados em massa; eles só deixam de ser exigidos
  e de ser gravados nas próximas edições.
- O validador de fase passa a checar, para `Confirmado`, que existe uma entrada de confirmação no Histórico (quem e
  quando), em vez de checar os campos do cabeçalho.
