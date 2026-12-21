# Template de card: spike

Pesquisa necessária que já pode melhorar a evidência de uma hipótese. Campos comuns em `schemas/card.md`. Elaboração, plano e fechamento em `specs/4-execucao.md` ("Spike", ADR 0035).

Campos na criação (Fase 3, `Backlog`): título, tipo, `hipoteses[]` (as que a pesquisa pode ajudar a validar) e, opcionalmente, `produz`.
- `produz`: opcional; `ponto_de_chegada` marca o spike cuja saída é o **ponto de chegada** do PoC Canvas (seção 6) ou do MVP Canvas (seção 8). Sua saída esperada: os cenários finais e seus elementos, com fonte; dimensões de complexidade ordenadas. Confirmada por um humano.

Campos da elaboração (Fase 4, `Elaboration`):
- `pergunta`: o que se quer descobrir.
- `saida_esperada`: o que o spike entrega (no `produz: ponto_de_chegada`, a descrita acima).
- `criterio_de_fechamento`: como se sabe que a saída está completa.
- `timebox`: duração e pessoas, informados pelo humano; nunca acima da duração restante do épico.
- `fontes[]`: o que consultar (`F-nnn`, Lista, PoC Canvas).

Plano (`Plan`): tasks numeradas, cada uma com ação, entrada, saída verificável e quem executa (`automação` ou `humano`), na Description do card.

Execução (`Implementation` em diante):
- `achados`: o que foi encontrado, com fonte, e o nível de evidência alcançado (documentação ou benchmark sem execução é nível 1).

_a definir: issue type e workflow no Jira._
