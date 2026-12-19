# ADR 0022: Mudança de processo é proposta e aprovada antes de commitada

Status: aceito (2026-12-18). Altera `AGENTS.md`.

Contexto: a automação vinha, na mesma sessão em que uma mudança de processo era discutida, redigindo o ADR e já
propagando e commitando as mudanças em cascata (`METHODOLOGY.md`, `specs/`, `templates/`, `schemas/`), tomando a
concordância do usuário com a ideia em conversa como se fosse aprovação do texto final. Isso aconteceu com o ADR
0022 anterior ("stakeholder como revisor externo"): o usuário concordou com a ideia, mas não com o texto que saiu
dela, e teve que reverter. Decisões de processo (o método em si, válido para qualquer projeto) merecem um passo de
aprovação separado da conversa que as motivou.

Decisão:
- Mudança de processo (ADR novo ou revisão de um existente, e a propagação para `METHODOLOGY.md`, `specs/`,
  `templates/`, `schemas/`) é **proposta antes de commitada**.
- A automação redige o ADR com `Status: proposto` e mostra seu texto completo ao usuário, junto com a lista do que
  ele muda em cascata (quais arquivos, e o quê em cada um).
- Só depois de aprovação explícita do usuário **sobre esse texto** — não sobre a ideia em geral, discutida antes —
  a automação commita o ADR (`Status: aceito`) e as mudanças em cascata.
- Concordar com a ideia numa pergunta de esclarecimento (por exemplo, escolher uma opção de `AskUserQuestion`) não
  substitui essa aprovação: a ideia pode ser boa e o texto que a implementa, ainda assim, sair errado.

Consequências:
- `AGENTS.md` ganha esta regra, na seção "Regras".
- Decisão isolada de um projeto (como a confirmação de um Formulário Canvas, ou a classificação de uma hipótese)
  não é afetada: continua seguindo as regras de confirmação já existentes (`specs/transversal/ciclo-de-vida.md`),
  sem precisar de ADR nem deste passo extra.
