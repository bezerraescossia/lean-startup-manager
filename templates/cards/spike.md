# Template de card: spike

Pesquisa necessária que já pode melhorar a evidência de uma hipótese. Campos comuns em `schemas/card.md`; regras comuns de cada estado em `specs/4-execucao.md` ("Como cada estado é preenchido").

No card, os campos aparecem com o rótulo em português normal (`schemas/card.md`, "Rótulos no card", ADR 0046); os identificadores abaixo não mudam.

## Criação (Fase 3, `Backlog`)
Título, tipo, `hipoteses[]` (as que a pesquisa pode ajudar a validar) e, opcionalmente, `produz`.
- `produz`: opcional; `ponto_de_chegada` (só por exceção, ADR 0042: o ponto de chegada se define no prompt, na Fase 3) marca o spike cuja saída é o **ponto de chegada** do PoC Canvas (seção 6) ou do MVP Canvas (seção 8). Sua saída esperada: os cenários finais e seus elementos, com fonte; dimensões de complexidade ordenadas. Confirmada por um humano.

## `Elaboration`
- `pergunta`: o que se quer descobrir.
- `saida_esperada`: o que o spike entrega, com fonte (no `produz: ponto_de_chegada`, a descrita acima).
- `criterio_de_fechamento`: como se sabe que a saída está completa.
- `fontes[]`: o que consultar (`F-nnn`, Lista, PoC Canvas).
- `resultado` (ADR 0048): a **resposta à `pergunta`**, preenchida na última task do plano; se o spike escreve código, também o commit.
- `timebox`: opcional e do humano, informado no card (ADR 0037); a automação não o pergunta nem o preenche.

## `Plan`
Tasks como subtarefas do card, conforme a regra comum. Os critérios a cobrir são os do `criterio_de_fechamento`; a última task confere a saída e a registra no destino do `Closed`.

## `Implementation`
A automação executa todas as subtarefas do plano, por exemplo: ler fontes, pesquisar na web com termos genéricos (nunca nome de projeto, de pessoas ou clientes, nem texto das fontes) e redigir rascunho. Registra em comentário da própria subtarefa ("Resultado (data)", ADR 0041) o que foi encontrado, com fonte e o nível de evidência alcançado (documentação ou benchmark sem execução é nível 1); o conjunto dos resultados forma os `achados` do spike. Lacuna ou inconsistência vira pendência no card pai (regra 4a, ADR 0040); nunca se inventa cenário, elemento, número ou fonte.

## `Testing`
Conferir a saída contra o `criterio_de_fechamento` e listar o que falta.

## `Closed`
A saída é registrada no destino do card:
- com `produz`, no artefato que a pediu (o `ponto_de_chegada`, na seção do Canvas), cuja linha de fase é desmarcada para nova confirmação humana (ADR 0043);
- em levantamento, como evidência no item da Lista da hipótese afetada (`schemas/evidencia.md`; nível 1 sem execução).

As subtarefas do plano seguem `schemas/card.md` (regra 4a): estados `Backlog`, `UAT` e `Closed`, com a automação movendo todas (ADR 0039; `Closed` direto sem pendência, `UAT` só na task com `revisao_humana`, ADR 0047) e abrindo pendências no card pai quando precisa do humano (ADR 0040).

_a definir: issue type e workflow no Jira._
