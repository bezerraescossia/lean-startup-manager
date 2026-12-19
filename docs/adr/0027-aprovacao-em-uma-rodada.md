# ADR 0027: Aprovação de mudança de processo em uma rodada, sobre o conteúdo mostrado na conversa

Status: aceito (2026-12-18). Altera `AGENTS.md`. **Invalida o ADR 0022** na exigência de duas rodadas de
aprovação (redigir o ADR como `proposto`, mostrar o arquivo, e só então pedir aprovação sobre ele); o ADR 0022
permanece intocado (ADR 0026) e vale no resto do que diz (nunca commitar mudança de processo só por concordância
com a ideia em geral).

Contexto: o ADR 0022 resolvia o problema de mudança de processo commitada sem aprovação real com duas rodadas:
redigir o ADR com `Status: proposto`, mostrar o arquivo ao usuário, e só depois de uma segunda aprovação
específica sobre esse arquivo, commitar como `aceito`. Aplicado em sequência nos ADRs 0023, 0024 e 0025, esse
fluxo se mostrou redundante: a automação já mostrava o conteúdo concreto (a redação proposta, o exemplo, o que
muda em cascata) na própria mensagem da conversa, antes de escrever qualquer arquivo, e o usuário já aprovava
ali. O usuário então apontou: "o fluxo correto é criar ADR quando aprovado, aplicar as alterações. Não precisa
retornar os passos dados, pq eu aprovaria a ADR, mas é importante que o fluxo seja respeitado."

Decisão:
- Mudança de processo (ADR novo, e a propagação para `METHODOLOGY.md`, `specs/`, `templates/`, `schemas/`)
  continua exigindo aprovação explícita do usuário sobre o **conteúdo concreto** (a redação proposta, o que
  muda em cascata) — nunca commitada só por concordância com a ideia em geral, sem ver esse conteúdo.
- Essa aprovação é dada sobre o que a automação mostra **na conversa**. Não é preciso redigir o ADR com
  `Status: proposto` antes, mostrar esse arquivo à parte e esperar uma segunda aprovação sobre ele.
- Aprovado o conteúdo na conversa, a automação redige o ADR já como `Status: aceito` e aplica as mudanças em
  cascata, na mesma leva.
- Concordar só com a ideia em geral (por exemplo, escolher uma opção de `AskUserQuestion` sem ver a redação
  final) continua não sendo aprovação suficiente — é preciso ver o conteúdo concreto antes de perguntar.

Consequências:
- `AGENTS.md` passa a citar este ADR (0027) em vez do 0022 na regra de aprovação de mudança de processo.
- Um ADR já aceito nunca é editado para registrar isto (ADR 0026); por isso esta correção vem como ADR novo, não
  como edição do 0022.
