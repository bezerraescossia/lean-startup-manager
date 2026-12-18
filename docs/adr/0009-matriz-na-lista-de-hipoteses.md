# ADR 0009: A matriz de evidência x importância é seção da Lista de hipóteses

Status: aceito (2026-12-18). Altera a METHODOLOGY.md (tabela de artefatos); substitui a parte "Matriz" do ADR 0007 quanto a ser artefato próprio (o formato só-tabela continua).

Contexto: a matriz é uma visão derivada da Lista. Mantê-la em artefato separado criava uma página ou arquivo a mais, com risco de ficar desatualizada em relação à Lista. Com o ADR 0008, os fatos (nível 2) também ficam na Lista, e a matriz precisa mostrá-los para rastreabilidade.

Decisão:
- Não existe artefato Matriz de evidência. Ela é uma seção gerada no topo da Lista de hipóteses.
- A matriz tem as colunas Nível 0, Nível 1 e Nível 2 (fatos e refutadas), e as linhas Importância alta e baixa. Segue só em tabela 2x2.
- A seção nunca é editada à mão e é regenerada sempre que a Lista mudar.

Consequências:
- Um artefato a menos nos dois backends; a Lista concentra tudo sobre as hipóteses.
- A página da Lista fica um pouco maior.
- METHODOLOGY.md: linha da Matriz removida da tabela de artefatos e incorporada à da Lista. Cópia anterior no scratchpad da sessão (`METHODOLOGY.md.bak2`).
