# ADR 0010: Discovery contínuo como destino do roteamento

Status: aceito (2026-12-18). Altera a METHODOLOGY.md (Fase 2, regra de roteamento e critério de conclusão).

Contexto: o roteamento só tinha épico de MVP e épico de Feature. Na Cenarium isso mandou hipóteses de desejabilidade e adoção (entrevistas) para "Features" que não são trabalho da equipe técnica. A metodologia já tem o Discovery contínuo como trilha paralela (entrevistas, workshops, protótipos, mocks), conduzida em geral pela equipe de design em paralelo ao MVP.

Decisão:
- Nova regra 0 do roteamento: hipótese que pode ser validada por pesquisa, com pessoas ou documental, sem construir o produto, vai ao **Discovery contínuo**, de qualquer classe e importância, exceto factibilidade técnica de importância alta.
- Hipótese no Discovery contínuo não tem épico nem card; fica na Lista, registrada na tabela de roteamento do MVP Canvas com o motivo. A decisão é humana.
- Critério de conclusão da Fase 2: toda hipótese de importância alta tem épico de destino **ou** foi enviada ao Discovery contínuo.
- As regras 3 e 4 (MVP construção; Feature) passam a valer só para o que precisa do produto construído ou medido.

- Adoção costuma exigir uso real do produto e tende ao MVP; só vai ao Discovery contínuo se um protótipo ou mock medir o uso.

Consequências:
- Menos épicos artificiais; a trilha de pesquisa fica separada do trabalho técnico.
- Falta definir como a trilha é conduzida e registrada (`specs/transversal/discovery-continuo.md` e skill `revisar-mapa`, ainda stubs) e quem é o responsável.
- METHODOLOGY.md: cópia anterior no scratchpad da sessão (`METHODOLOGY.md.bak3`; depois da emenda de pesquisa documental e adoção, `.bak4`).
