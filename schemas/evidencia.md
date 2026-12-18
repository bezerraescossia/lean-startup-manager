# Schema: Evidência

Uma evidência é uma **entrada dentro de um item da Lista de hipóteses** (campo `evidencias[]`, ver `schemas/hipotese.md` e ADR 0008). Não há artefato separado de registro de evidências.

| Campo | Tipo | Obrigatório | Regra |
|---|---|---|---|
| `data` | data | sim | |
| `metodo` | texto | sim | Entrevista, pesquisa, workshop, protótipo, mock, PoC, MVP, dados de uso, outro. |
| `contexto` | texto | sim | Segmento, mercado, versão do produto. Necessário para invalidar quando o contexto mudar. |
| `o_que_foi_observado` | enum | sim | `opiniao` (nível 0) \| `declarado_estruturado` (nível 1) \| `comportamento` (nível 2). |
| `nivel` | derivado | sim | Decorre de `o_que_foi_observado`, não do método. |
| `resultado` | enum | sim | `sustenta` \| `refuta` \| `inconclusivo`. |
| `conforme_criterio` | booleano | se nível 2 | O resultado respeita os critérios de sucesso e falha definidos de antemão. |
| `fonte` | texto | não | `F-<nnn>` + trecho, link, dado ou painel, quando existir. |

## Regras
1. O nível vem do que foi observado. O mesmo protótipo é nível 1 se mostrado para opinião e nível 2 se o uso for medido.
2. Evidência de nível 0 não precisa de entrada: o nível 0 do item fica justificado pela fonte citada. Só entram níveis 1 e 2.
3. Nível 2 só torna o item um fato (ou o refuta) se `conforme_criterio = verdadeiro` (`specs/transversal/niveis-de-evidencia.md`).
4. Nível 1 nunca transforma o item em fato; só reclassifica importância ou confiança.
5. Evidência nível 2 é marcada `obsoleta` se `contexto` deixar de valer (novo segmento, mercado ou versão), e o item volta a `Em revisão`.
6. Entradas nunca são apagadas; a obsolescência é marcada.
