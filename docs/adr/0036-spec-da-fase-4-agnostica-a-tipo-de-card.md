# ADR 0036: Spec da Fase 4 agnóstica a tipo de card; o template define cada estado

Status: aceito (2026-12-21). Altera `specs/4-execucao.md`, `schemas/card.md`, `templates/cards/spike.md` e a skill `fase-4`. Invalida em parte o ADR 0035, só quanto ao lugar onde o spike é definido (o conteúdo não muda). O ADR 0035 fica intocado.

Contexto: o ADR 0035 pôs o detalhamento do spike por estado dentro da spec da Fase 4, que deve valer para qualquer projeto e tipo de card. O princípio do repositório é que a spec manda e os templates derivam dela.

Decisão:
- `specs/4-execucao.md` guarda só o que vale para todos os tipos de card: o que a automação faz em cada estado e as regras comuns de preenchimento.
- Cada template de `templates/cards/` define, por estado (`Elaboration`, `Plan`, `Implementation`, `Testing`, `Closed`), o que aquele tipo preenche e onde o resultado é registrado.
- Regras comuns:
  - `Elaboration`: a automação preenche os campos que o template pede; o que não tem suporte vira "a definir" e pergunta; valor que só o humano dá (por exemplo, `timebox`) nunca é presumido.
  - `Plan`: cada task tem número, `acao`, `entrada`, `saida` verificável, `executor` (`automação` ou `humano`) e `depende_de`, sem ciclos; cada critério de fechamento do tipo é coberto por ao menos uma task e toda task aponta o que serve; a última task confere a saída e a registra onde o card a destina; a automação pede ao humano a duração das tasks `humano` e avisa se a soma passar do `timebox`, sem estimar; o plano só é gravado com a confirmação.
  - `Implementation`: a automação executa só as tasks `automação` e registra o que o humano informa; nunca inventa dado.
  - `Testing`: confere a saída contra os critérios do template.
  - `Closed`: confere que o resultado está registrado onde o template destina; a automação nunca marca `Validada` ou `Refutada`.
- A skill `fase-4` lê o template do tipo do card e age conforme a seção do estado atual; sem seção para o estado, para e avisa.

Consequências:
- Um tipo de card novo na Fase 4 se define só no template, sem mexer na spec.
- Hoje só o template do spike tem seções por estado; `experiment`, `story`, `enabler` e `bug` seguem a definir.
