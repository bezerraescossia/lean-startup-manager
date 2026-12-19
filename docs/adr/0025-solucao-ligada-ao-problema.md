# ADR 0025: Solução ligada ao problema que resolve e ao resultado, sem feature dump

Status: aceito (2026-12-18). Altera `templates/artefatos/lean-canvas.md`. Complementa os ADRs 0023 e 0024.

Contexto: o usuário pediu para elaborar melhor o bloco Solução do Lean Canvas do Palco Pro e pesquisar um bom
formato de escrita.

Pesquisa (Hotmart, Tability, Six Sigma DSI, Business Plans, Monday.com — ver fontes): a Solução deve ter poucas
capacidades (as principais), cada uma ligada ao problema do bloco 2 que resolve, nunca uma lista de tudo que o
produto poderia fazer ("feature dump"); o benefício fica na Proposta de valor, não aqui. Uma boa "solution
statement" é uma ponte entre a dor e o resultado: liga a dor específica à capacidade que a resolve e ao
resultado que ela entrega, não só nomeia a ferramenta.

Decisão:
- O bloco Solução passa a ligar, para cada problema relevante do bloco 2, a capacidade (o quê) que o resolve e o
  resultado que ela entrega — em prosa (ADR 0024), nunca listando mecanismo ou abordagem (que já têm endereço
  certo: Formulário Canvas e PoC, Fases 2 e 3).
- `templates/artefatos/lean-canvas.md`, bloco 3, ganha esse formato na orientação "Como escrever" e um exemplo.

Consequências:
- Lean Canvas já existentes (como o do Palco Pro) são reescritos nesse formato na próxima edição, não migrados em
  massa (mesmo padrão dos ADRs 0021, 0023 e 0024).

Fontes consultadas (pesquisa web, 2026-12-18): Hotmart (hotmart.com/en/blog/lean-canvas), Tability
(tability.io/odt/articles/lean-canvas), Six Sigma DSI (sixsigmadsi.com/glossary/solution-statement),
Business Plans (articles.bplans.com/dont-just-describe-problem-make-people-care), Monday.com
(monday.com/blog/project-management/problem-statement-template).
