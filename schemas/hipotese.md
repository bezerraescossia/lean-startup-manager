# Schema: Hipótese

Um item da Lista de hipóteses é uma **afirmação sobre o mundo** (`specs/1-discovery.md`, "Tipos de sentença"), isto é, uma hipótese (nível 0 ou 1) ou um **fato** (nível 2, `status = Validada`); ambos têm o mesmo formato (ver `templates/artefatos/lista-hipoteses.md`, ADR 0002 e ADR 0008). Não é um card.

| Campo | Tipo | Obrigatório | Regra |
|---|---|---|---|
| `id` | texto | sim | `H-<nnn>`, estável, sequencial no projeto. Usado por cards, evidências e dependências. |
| `enunciado` | texto | sim | "Acreditamos que X." Falsificável. Uma única afirmação (composta deve ser quebrada). |
| `criterio_sucesso` | texto | sim | "Saberemos que estamos certos se Y, medido por Z." Definido **antes** do experimento. |
| `criterio_falha` | texto | sim | Resultado que refuta. Definido antes do experimento. |
| `prazo` | data | sim | Data D do enunciado. |
| `classe` | enum | sim | `desejabilidade` \| `adocao` \| `viabilidade` \| `factibilidade_tecnica`. Uma só. |
| `importancia` | enum | sim | `alta` \| `baixa`. Alta se, sendo falsa, o projeto cai ou muda de direção. Herda `alta` se for premissa de hipótese alta. |
| `nivel_evidencia` | enum | sim | `0` \| `1` \| `2` (maior nível já alcançado). |
| `status` | enum | sim | Proposta: `Levantada` \| `Em validação` \| `Em revisão` \| `Validada` \| `Refutada`. A metodologia só nomeia "em revisão". |
| `bloco_canvas` | enum | sim | Um dos 9 blocos de origem. |
| `depende_de` | lista de IDs | não | Hipóteses-premissa. Sem ciclos. |
| `evidencias[]` | lista | não | Evidências de nível 1 e 2 que sustentam o nível (`schemas/evidencia.md`). Obrigatória para nível 2. |

Não há campo de épico ou story: a ligação com o trabalho é feita pelos cards, que listam os IDs que validam.

## Regras de validade
1. Sem `criterio_sucesso` ou `criterio_falha`: inválida.
2. `status = Validada` exige ao menos uma evidência de nível 2 no registro, com data e contexto, conforme o critério.
3. Evidência de nível 0 ou 1 não altera `status` para `Validada`.
4. Premissa em `Refutada`: dependentes vão para `Em revisão` (não são descartados).
5. `importancia = baixa` com dependente de importância alta: inválida (herança).
6. Item do Canvas com nível 2 válido é um **fato**: entra na lista com `nivel_evidencia = 2`, `status = Validada` e a evidência em `evidencias[]`, com data e contexto. Fato cujo contexto mudou volta a `Em revisão`.

## Retirada de item que não era hipótese
Se uma decisão humana concluir que o item **nunca foi uma hipótese** (erro de derivação, como um objetivo ou uma decisão de escopo), ele pode ser retirado da Lista, e não descartado: sai da tabela e das seções, e entra em "Itens retirados" com enunciado, motivo, data e quem decidiu. O ID não é reutilizado. Não vale para hipótese refutada ou sem evidência.

## Sem `Descartada` (decidido, ADR 0007)
Não existe descarte. Hipótese afetada por pivô, ajuste ou premissa refutada volta a `Em revisão`, com o motivo no histórico; nada some da lista sem evidência.
