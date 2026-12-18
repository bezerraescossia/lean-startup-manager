# Spec transversal: Níveis de evidência

Fonte humana: METHODOLOGY.md (Glossário: Evidência; Fase 1: Regras). Schemas: `schemas/hipotese.md`, `schemas/evidencia.md`.
Usada por todas as fases que registram ou avaliam evidência.

## Princípio
O nível depende **do que é observado**, e não do método usado nem de quão convincente é o texto. Só o nível 2 transforma uma hipótese em fato (ou a refuta). Fatos continuam na Lista de hipóteses, com nível 2 (ADR 0008).

| Nível | O que é observado | Peso | Efeito na hipótese |
|---|---|---|---|
| 0 | Opinião (de stakeholder, do time, de documento) | nenhum | Continua hipótese. |
| 1 | O que as pessoas dizem de forma estruturada (entrevistas, pesquisas, workshops) | fraco | Continua hipótese. Só reclassifica importância ou confiança. |
| 2 | Comportamento observado (MVP, PoC, dados de uso, protótipo ou mock **com uso medido**) | forte | Transforma em fato (ou refuta), se conforme o critério definido de antemão. |

## Como a automação classifica
Perguntar sempre, nesta ordem:
1. **Alguém fez algo, e isso foi registrado?** (clicou, pagou, usou, instalou, abandonou, o experimento rodou). Se sim, candidato a nível 2.
2. **Foi coletado de forma estruturada** (mesma pergunta a vários, pesquisa, workshop conduzido)? Se sim, nível 1.
3. **Caso contrário**, nível 0.

Exemplos que costumam errar:
- Um protótipo mostrado para pedir opinião é nível 1. O mesmo protótipo com cliques, cadastros ou pré-pedidos medidos é nível 2.
- Documento ou reunião que **afirma** algo com convicção ("os clientes querem X") é nível 0, mesmo detalhado. Só vira candidato a nível 2 se **traz o dado observado** (ex.: "37 de 50 usuários concluíram o fluxo em 12/2026").
- Benchmark, documentação confiável ou experiência prévia equivalente: nível 1 para hipóteses de factibilidade (ver regra de roteamento da Fase 2).
- Fonte derivada de outra (ex.: roteiro preenchido a partir de uma transcrição) herda o nível da base original, nunca sobe.
- PoC que falha ou passa é nível 2 para a hipótese de factibilidade testada, desde que o critério fosse definido antes.

## Quando a hipótese vira fato (nível 2)
Todas as condições:
1. A evidência é de comportamento observado.
2. O critério de sucesso e o de falha estavam definidos **antes** do experimento (`schemas/hipotese.md`).
3. O resultado é comparado ao critério e o registro marca `conforme_criterio = verdadeiro`.
4. Há data e contexto (segmento, mercado, versão do produto).
5. Um humano confirma o veredito antes de a hipótese mudar para `Validada` ou `Refutada`.

Se o critério foi escrito ou alterado depois de ver o resultado, a evidência não conta como conforme: registrar como `inconclusivo` e reescrever o experimento.

## Regras de movimento
- **Nível 1 nunca transforma a hipótese em fato.** Pode: ajustar a importância, ajustar a confiança, sugerir novo experimento.
- **Premissa refutada:** hipóteses que dependem dela voltam a `Em revisão`; nunca são descartadas automaticamente.
- **Obsolescência:** evidência nível 2 perde o status se o contexto mudou (novo segmento, novo mercado, nova versão do produto). Marcar `obsoleta` com data e motivo; a hipótese volta para `Em revisão`.
- **Rebaixamento:** só por obsolescência ou por erro de classificação reconhecido (registrar o motivo). O nível registrado é o maior já alcançado, exceto nesses casos.
- **Item do Canvas com nível 2 válido** é fato: entra na Lista de hipóteses com nível 2 e status `Validada`, com a evidência no próprio item. Evidência nível 2 que já perdeu o contexto volta a ser hipótese.

## O que a automação nunca faz
- Elevar nível por conta própria sem apontar a observação que o sustenta.
- Marcar `Validada` ou `Refutada` sem confirmação humana.
- Usar a confiança do texto de uma fonte como critério de nível.
- Alterar critérios de sucesso ou de falha depois do experimento.

## Registro
Evidências de nível 1 e 2 são gravadas dentro do item da Lista, com método, data, contexto, o que foi observado e o nível (`schemas/evidencia.md`); o nível 0 fica justificado pela fonte citada. Na Lista de hipóteses, cada mudança de nível, importância ou status entra no histórico da hipótese com data e motivo.
