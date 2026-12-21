# Template de card: experiment

Campos comuns em `schemas/card.md`. Label `PoC` quando o experimento testa uma abordagem contra uma hipótese de factibilidade técnica (a testar inicialmente).

No card, os campos aparecem com o rótulo em português normal (`schemas/card.md`, "Rótulos no card", ADR 0046); os identificadores abaixo não mudam.

Campos específicos:
- `abordagem`: resumo de uma linha do mecanismo testado (o como).
- `poc_canvas` e `fatia`: referência ao PoC Canvas do épico (`templates/artefatos/poc-canvas.md`, `schemas/poc-canvas.md`) e o número da fatia (seção 8), **obrigatórios quando há label `PoC`**. O que é comum aos experimentos (abordagens, entradas de teste, critérios, resultados, decisão) vive **só no PoC Canvas**; o que é da fatia (pergunta de passa ou falha, critério e resultado esperado da fatia) é elaborado na Fase 4 e registrado no PoC Canvas e/ou no corpo do card, sem duplicar.
- `abordagem`: A<n> do PoC Canvas.
- `resultado` (ADR 0048): se o experimento escreve código, o commit; o resultado do teste em si continua no PoC Canvas (seção 10).
- Experimento sem label `PoC` (por exemplo, teste com usuários): descrever no corpo do card a pergunta, o método e o critério de sucesso e de falha, definidos antes de executar.
_a definir: issue type e workflow no Jira._
