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
| `destino` | enum | itens elegíveis | `poc` \| `mvp` \| `feature` \| `discovery_continuo` \| `fora_do_escopo` (`specs/transversal/roteamento.md`, ADR 0029 e 0030). Vazio em fato (nível 2) e `Refutada`. |
| `grupo_feature` | texto | só se `destino = feature` | Funcionalidade da Solução que agrupa a Feature; igual ao `feature` de um ciclo do Enquadramento. |
| `motivo_roteamento` | texto | itens com `destino` | Motivo do destino. Na dispensa de PoC (factibilidade alta com nível 1 sólido, `destino = mvp`), a base de nível 1 e quem decidiu; no `discovery_continuo`, por que a pesquisa basta. |

Não há campo de épico ou story: a ligação com o trabalho é feita pelos cards, que listam os IDs que validam. O destino diz para qual tipo de épico (ou trilha) a hipótese vai; o ID do épico vive no card (ADR 0002).

## Regras de validade
1. Sem `criterio_sucesso` ou `criterio_falha`: inválida.
2. `status = Validada` exige ao menos uma evidência de nível 2 no registro, com data e contexto, conforme o critério.
3. Evidência de nível 0 ou 1 não altera `status` para `Validada`.
4. Premissa em `Refutada`: dependentes vão para `Em revisão` (não são descartados).
5. `importancia = baixa` com dependente de importância alta: inválida (herança).
6. `destino` obrigatório em item elegível (nível 0 ou 1; `Levantada`, `Em validação` ou `Em revisão`) e proibido em fato e `Refutada`. `poc` exige classe `factibilidade_tecnica` e importância `alta`; `discovery_continuo` não pode ter classe `factibilidade_tecnica` com importância `alta`; `grupo_feature` só com `destino = feature`; `motivo_roteamento` sempre que há destino. O destino obedece à regra de `specs/transversal/roteamento.md`; desvio exige motivo e confirmação humana. `poc`, `mvp` e `feature` exigem ciclo de mesmo escopo no Enquadramento (`feature`: de mesmo nome do `grupo_feature`); sem ele o item é `fora_do_escopo`, com o destino natural no `motivo_roteamento` e sem `grupo_feature`. Mudança de classe, importância ou nível reabre o destino.
7. Item do Canvas com nível 2 válido é um **fato**: entra na lista com `nivel_evidencia = 2`, `status = Validada` e a evidência em `evidencias[]`, com data e contexto. Fato cujo contexto mudou volta a `Em revisão`.

## Retirada de item que não era hipótese
Se uma decisão humana concluir que o item **nunca foi uma hipótese** (erro de derivação, como um objetivo ou uma decisão de escopo), ele pode ser retirado da Lista, e não descartado: sai da tabela e das seções, e entra em "Itens retirados" com enunciado, motivo, data e quem decidiu. O ID não é reutilizado. Não vale para hipótese refutada ou sem evidência.

## Sem `Descartada` (decidido, ADR 0007)
Não existe descarte. Hipótese afetada por pivô, ajuste ou premissa refutada volta a `Em revisão`, com o motivo no histórico; nada some da lista sem evidência.
