# Schema: PoC Canvas

Documento do **épico de PoC** (`schemas/epico.md`, `tipo = poc`): resume o que o PoC precisa provar e acompanha a abordagem, as fatias, os resultados e a decisão. Conteúdo em `templates/artefatos/poc-canvas.md`; um por épico de PoC, no padrão do MVP Canvas (um só documento, criado na Fase 2 e completado nas Fases 3 e 4). Documento por fases (ADR 0043): sem `status`, com a checklist "Fases" (Fase 2: seções 1 a 5; Fase 3: 6 a 8; Fase 4: 9 a 11) marcada só por um humano. Substitui o antigo artefato PoC por experimento (ADR 0015); os experimentos são cards `experiment` com label `PoC` que apontam para o épico, e cada fatia tem sua linha na seção 8.

## Campos

| Campo | Tipo | Obrigatório | Regra |
|---|---|---|---|
| `epico` | ID de épico | sim | O épico de PoC (`E-<nnn>`, `tipo = poc`). |
| `valida_para` | ID de épico | só se há ciclo `mvp` ou `feature` | O MVP ou a Feature que o PoC destrava; igual ao do card do épico. Vazio ("nenhum, projeto só de PoC") quando nenhum ciclo tem escopo `mvp` ou `feature` (ADR 0030). |
| `hipoteses[]` | lista de IDs | sim, ao menos 1 | Hipóteses `factibilidade_tecnica` do épico (e as de outras classes medidas pela própria execução, por desvio confirmado). |
| `ponto_de_chegada` | objeto | Fase 3, antes das fatias | `spike` (card que o produz, só se houve; ADR 0042), `cenarios[]` (cada um com `elementos`, `hipotese` e `fonte`), `dimensoes_de_complexidade[]` ordenadas, `confirmado_por`, `confirmado_em`. Condição para criar fatias. |
| `abordagens[]` | lista | Fase 3 | `id` `A<n>` único; `descricao` (mecanismo, ferramentas, etapas, entradas e saídas, sem completar o que as fontes não definem); `origem` (`fonte` com `F-<nnn>` e trecho \| `proposta_agente` com `base` \| `decisao_humana` com quem decidiu); `decisao` (`testar` \| `nao_seguida`). Proposta do agente é nível 0. |
| `fatias[]` | lista | Fase 3 | Experimentos progressivos, **derivados do ponto de chegada**: `n`, `fatia`, `pergunta` (passa ou falha), `abordagem` (A<n>), `cobre` (elemento do ponto de chegada), `hipoteses[]`, `card` (X-<nnn>), `depende_de`. |
| `entradas_de_teste[]` | lista | antes de executar | Casos fixos, iguais para qualquer abordagem concorrente da mesma hipótese. |
| `criterios_comparacao[]` | lista | antes de executar | Desempenho, custo, qualidade, esforço (ou outros), definidos **antes** de executar. |
| `resultado_esperado` | objeto | antes de executar | `sucesso` e `falha`, por critério ou fatia, no formato de hipótese, escritos **antes** de executar. |
| `confirmacoes_de_fatia[]` | lista | antes de executar a fatia | `fatia`, `confirmado_por`, `confirmado_em`: o humano confirma entradas, critérios e resultado esperado da fatia na seção 9 (ADR 0049). |
| `resultados[]` | lista | Fase 4 | `observado`, `conforme_criterio`, `nivel_evidencia`, `data`, `contexto`, onde a evidência foi registrada. |
| `decisao` | objeto | Fase 4 | `abordagem_escolhida` (`A<n>`), `motivo`, `confirmada_por`, `confirmada_em`. Obrigatória ao fechar o épico; se nenhuma passou, o registro disso. |

## Regras de validade
1. Sem `resultado_esperado` e critérios de sucesso e de falha escritos antes da execução: inválido (a elaboração do card, Fase 4, os fecha antes de executar, com a confirmação humana da fatia na seção 9; a linha "Fase 4" só é marcada com as seções 9 a 11 completas).
2. Alternativas para a mesma hipótese compartilham `entradas_de_teste` e `criterios_comparacao`; sem isso não há comparação.
3. Resultado que mede comportamento (a abordagem rodou sobre as entradas de teste) é evidência de **nível 2** para a hipótese de factibilidade (`specs/transversal/niveis-de-evidencia.md`). Benchmark ou documentação, sem execução, é nível 1. Proposta de abordagem (nível 0) nunca é evidência.
4. Resultado exige registro como evidência no item da Lista afetado. A mudança de status da hipótese precisa de confirmação humana.
5. Critério alterado depois de ver o resultado: o resultado é `inconclusivo`.
6. Toda abordagem tem `origem` rastreável e consta no artefato Propostas de abordagens quando é proposta do agente.
7. Nenhuma abordagem passou: no PoC do MVP ou, em projeto só de PoC, do projeto, vai à Fase 5; no PoC de uma Feature, a falha é local (`blocked` ou `Closed`, por decisão humana).
8. As fatias são verticais e progressivas: a primeira é a menor que atravessa todas as camadas; as seguintes aumentam em complexidade ou em cenários.
9. **Fatias só existem com o ponto de chegada confirmado** (`ponto_de_chegada`, confirmado por um humano). Cada fatia aponta para o elemento que cobre, e a última coincide com o ponto de chegada. Fatia criada sem ponto de chegada confirmado é inválida; enquanto ele não existe, só os enablers (e o spike que o produz, se o humano pediu investigação; ADR 0042) podem existir.

## Definição de pronto
Os resultados, o nível de evidência e a hipótese afetada estão registrados; havendo abordagens alternativas, a decisão e o motivo estão documentados, e um humano a confirmou.

## Em aberto
- Se as entradas de teste ficam no próprio documento ou em anexos.
