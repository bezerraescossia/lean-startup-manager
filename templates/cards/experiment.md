# Template de card: experiment

Campos comuns em `schemas/card.md`. Label `PoC` quando o experimento testa uma abordagem contra uma hipótese de factibilidade técnica (a testar inicialmente).

No card, os campos aparecem com o rótulo em português normal (`schemas/card.md`, "Rótulos no card", ADR 0046); os identificadores abaixo não mudam.

Campos específicos:
- `abordagem`: resumo de uma linha do mecanismo testado (o como).
- `poc_canvas` e `fatia`: referência ao PoC Canvas do épico (`templates/artefatos/poc-canvas.md`, `schemas/poc-canvas.md`) e o número da fatia (seção 8), **obrigatórios quando há label `PoC`**. O que é comum aos experimentos (abordagens, entradas de teste, critérios, resultados, decisão) vive **só no PoC Canvas**; o que é da fatia (pergunta de passa ou falha, critério e resultado esperado da fatia) é elaborado na Fase 4 e registrado no PoC Canvas e/ou no corpo do card, sem duplicar.
- `abordagem`: A<n> do PoC Canvas.
- `resultado` (ADR 0048): se o experimento escreve código, o commit; o resultado do teste em si continua no PoC Canvas (seção 10).

As regras comuns de cada estado estão em `specs/4-execucao.md` ("Como cada estado é preenchido").

## Criação (Fase 3, `Backlog`)
Título, tipo, `hipoteses[]` e, com label `PoC`, `abordagem`, `poc_canvas`, `fatia` e `pergunta` (passa ou falha).

## `Elaboration`
Definir **antes** de executar:
- `pergunta`: a da fatia, conferida com a seção 8 do PoC Canvas.
- **Entradas de teste**: casos fixos, iguais para abordagens concorrentes da mesma hipótese.
- **Critérios de comparação**: o que se mede e como.
- **Resultado esperado**: sucesso e falha, no formato de hipótese.
- `componente`, se escreve código, e `fontes[]`.

Entradas, critérios e resultado esperado ficam **só** na seção 9 do PoC Canvas, por fatia. O humano confirma a fatia na própria seção 9 (quem e quando). Sem essa confirmação, não se passa ao plano. O que não tem suporte fica "a definir" e vira pergunta.

Sem label `PoC` (por exemplo, teste com usuários): pergunta, método e critérios de sucesso e de falha ficam no corpo do card.

## `Plan`
Tasks como subtarefas do card, conforme a regra comum. Cobrem a construção, a execução sobre cada entrada de teste e a medição de cada critério; a última registra o resultado no destino do `Closed`. Task cujo critério depende de julgamento humano (por exemplo, "conforme a descrição") leva `revisao_humana`.

## `Implementation`
A automação constrói no `caminho` do componente, executa sobre as entradas de teste e registra em comentário de cada subtarefa ("Resultado (data)", ADR 0041) o que observou, os comandos, as versões e a saída. Entrada, critério ou resultado esperado não mudam depois de ver o resultado; se mudarem, o resultado é `inconclusivo`. Falha da abordagem é resultado válido: registra-se, sem ajustar o teste para passar.

## `Testing`
Rodar de novo sobre as mesmas entradas, comparar com o resultado esperado e listar o que não se reproduziu ou falta.

## `Closed`
- Seção 10 do PoC Canvas: observado, conforme, nível, data e contexto.
- Item da Lista de cada hipótese afetada: evidência (`schemas/evidencia.md`; nível 2 se a abordagem rodou).
- `conforme_criterio` (na Lista) só é `verdadeiro` quando o resultado pode ser comparado ao critério **da hipótese**: a última fatia, ou uma falha que já atinja o critério de falha. Nas demais, `falso`, e o contexto diz qual fatia passou.
- Campo `resultado`: o commit, se houve código (ADR 0048).
- Se a fatia permite escolher ou descartar a abordagem, propor o texto da seção 11 para o humano confirmar.
- Conforme que depende de julgamento fica "a confirmar" até o humano decidir.
- Sem label `PoC`: só a Lista e o card.

_a definir: issue type e workflow no Jira._
