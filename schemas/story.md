# Schema: story

Story de construção (card `story`, fatia vertical). Campos comuns em `schemas/card.md`; específicos abaixo. Spec: `specs/3-stories.md`.

| Campo | Regra |
|---|---|
| `fatia` | Número da fatia (1 é a primeira, a menor que atravessa todas as camadas). |
| `camadas` | Camadas da solução que a fatia exercita, cada uma na forma mais simples. |
| `hipoteses[]` | ≥ 1, as que a fatia permite medir. |
| `o_que_mede` | A métrica ou observação que a fatia produz ao ficar pronta. |
| `como_testar` | Como a fatia é testada logo ao ser concluída. |
| `cabe_na_iteracao` | Booleano. Falso: dividir a fatia. |
| `depende_de_abordagem` | Se `true`, fica `blocked` até haver abordagem escolhida (PoC). |

## Regras de validade
1. Atravessa **todas** as camadas; camada técnica isolada não é fatia vertical, nem uma resposta pronta escrita à mão para uma entrada fixa (não exercita nenhuma camada real).
2. Sem `como_testar`, `o_que_mede` ou `hipoteses`: inválida (fora do escopo do épico).
3. `cabe_na_iteracao = false`: dividir antes de `Plan`.
4. Deixa a solução utilizável.
