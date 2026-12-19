# ADR 0023: Lean Canvas reordenado para leitura por revisor externo, e Problema em formato de problem statement

Status: aceito (2026-12-18). Altera `templates/artefatos/lean-canvas.md`.

Contexto: ao preparar o Lean Canvas do Palco Pro para revisão externa, o usuário observou que a ordem clássica
dos nove blocos (Problema, Segmento, Proposta de valor, Solução, Canais, Receita, Custos, Métricas, Vantagem) não
ajuda quem está lendo pela primeira vez a entender o produto rapidamente, e que o bloco Problema, escrito como
lista solta de afirmações, não deixa claro quem sente o quê e por quê importa. Pedido: começar pela proposta de
valor, escrever o Problema de forma mais descritiva (modelo de problem statement), e colocar a Solução logo
depois do Problema.

Pesquisa (ver fontes): a prática corrente de *problem statement* (Indeed, Miro, PMI, Grammarly, entre outros)
recomenda a forma "[quem é afetado] enfrenta [problema específico] quando/em [contexto]; como resultado,
[impacto]; se não resolvido, [consequência]" — sem propor solução dentro do próprio enunciado do problema. O
Lean Canvas de Ash Maurya não prescreve uma ordem obrigatória de preenchimento, então reordenar a
**apresentação** não contraria a técnica original.

Decisão:
- O Lean Canvas passa a apresentar os nove blocos nesta ordem: **1. Proposta de valor única, 2. Problema,
  3. Solução, 4. Segmento de clientes, 5. Canais, 6. Fontes de receita, 7. Estrutura de custos, 8. Métricas-chave,
  9. Vantagem competitiva.** Os nove blocos continuam os mesmos da metodologia; muda só a ordem de leitura do
  documento, não o conteúdo nem o roteamento de hipóteses (`bloco_canvas` continua referenciando pelo nome do
  bloco, nunca por número de seção — nenhuma spec ou schema usa número de bloco, só nome).
- O bloco Problema ganha uma orientação de formato: "[quem] quer/precisa [objetivo], porém [problema
  específico], [quando/contexto]. Isso resulta em [impacto]. Sem resolver, [consequência]." — sem descrever a
  solução ali.
- Vale só para o **Lean Canvas** (artefato consolidado). O Formulário Canvas (entrada por stakeholder) continua
  na ordem atual: é um questionário, preenchido bloco a bloco por quem responde, não um documento de leitura
  corrida para revisor externo.
- `METHODOLOGY.md` (glossário dos nove blocos) não muda: lista os blocos na ordem didática clássica, que é
  conceitual, não um layout de documento.

Consequências:
- `templates/artefatos/lean-canvas.md`: renumeração das seções e novo texto de orientação no bloco Problema.
- Lean Canvas já existentes (como o do Palco Pro) são reordenados na próxima edição, não migrados em massa
  (mesmo padrão do ADR 0021).

Fontes consultadas (pesquisa web, 2026-12-18): orientações de problem statement de Indeed, Miro, PMI e
Grammarly; página do LeanStack (Ash Maurya) sobre o Lean Canvas não ter ordem obrigatória de preenchimento.
