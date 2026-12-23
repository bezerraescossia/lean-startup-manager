# Template de artefato: PoC Canvas

**Tipo:** documento por fases (`specs/transversal/ciclo-de-vida.md`, ADR 0043): sem `status`, com a checklist "Fases" no topo; metadados comuns no topo (`artefato: poc-canvas`, `projeto`, `epico`, `valida_para`, `ciclo`, `atualizado_em`; quem confirmou e quando ficam na linha da fase e no Histórico). Campos em `schemas/poc-canvas.md`.
**Título da página:** `PoC Canvas — <E-nnn>`
**Natureza:** um por **épico de PoC**, no mesmo padrão do MVP Canvas. Um só documento: criado na **Fase 2** (seções 1 a 5), completado na **Fase 3** (6 a 8: ponto de chegada, abordagens e fatias) e na **Fase 4** (9 a 11). O Histórico registra as versões. Completar uma fase não mexe nas linhas das anteriores; alterar uma seção já confirmada desmarca só a linha da fase dela (`ciclo-de-vida.md`).

## Fases
- [ ] Fase 2: seções 1 a 5
- [ ] Fase 3: seções 6 a 8
- [ ] Fase 4: seções 9 a 11
(Marcar `[x]` e acrescentar ", confirmadas por <nome> em <data>" só quando um humano confirma.)

## 1. Épico que o PoC destrava
- **Épico de PoC:** `E-<nnn>`
- **Destrava (`valida_para`):** `E-<nnn>` (MVP) ou Feature `E-<nnn>`; "nenhum, projeto só de PoC" se o Enquadramento não tem ciclo `mvp` nem `feature` (ADR 0030)
- **Roteamento:** ver o destino de cada hipótese na Lista de hipóteses (campo `destino`, ADR 0029).

## 2. Hipóteses que o PoC valida
Instantâneo da Lista (data). Hipóteses de `factibilidade_tecnica` (e as de outras classes medidas pela própria execução do PoC, por desvio confirmado).
| ID | Enunciado (resumo) | Classe | Importância | Métrica | Critério de sucesso | Critério de falha |
|---|---|---|---|---|---|---|

## 3. Escopo
- **Entra:**
- **Fica de fora:**

## 4. Duração e orçamento
Do Enquadramento: o ciclo de escopo `poc`, seu `tempo` (duração e pessoas) e o dinheiro. **Duração máxima do épico de PoC:** herdada do ciclo (`tempo` no Enquadramento), com ajuste só para menos, decidido e registrado pelo humano no Canvas (ADR 0033). Escrever "herdada do ciclo N (Enquadramento): <duração>" ou o valor menor, com quem decidiu e por quê.

## 5. Riscos e dependências abertas

## 6. Ponto de chegada *(Fase 3)*
O que, concretamente observável, faz o critério de sucesso das hipóteses passar: os cenários finais do PoC e os elementos de cada um. **Condição para fatiar**: sem o ponto de chegada confirmado, as fatias (seção 8) não são criadas. Se ele ainda não é conhecido, a Fase 3 o define com o humano no prompt (ADR 0042); só se o humano pedir investigação cria o spike (card `spike` com `produz: ponto_de_chegada`). Não inventar: cada cenário e elemento tem fonte (F-nnn, a Lista ou decisão humana).
- **Spike que o produz (só se houve):** `SP-<nnn>`
- **Confirmado por e em:**
| # | Cenário final / caso | Elementos e dimensões de complexidade (o que ele exige) | Hipótese que cobre | Fonte |
|---|---|---|---|---|

**Dimensões de complexidade**, ordenadas por dependência e custo (base das fatias): (lista)

## 7. Abordagens *(Fase 3)*
Numeração única `A<n>` (A1, A2, …), a mesma do artefato Propostas de abordagens (`templates/artefatos/propostas-abordagens.md`).
| A<n> | Abordagem (nome e resumo) | Origem (`fonte` com F-nnn e trecho \| `proposta_agente` com a base \| `decisao_humana`) | Decisão (testar / não seguida) | Quem decidiu e quando |
|---|---|---|---|---|
Proposta do agente é nível 0: sugestão, não evidência.

## 8. Fatias do PoC *(Fase 3)*
Experimentos em **fatias verticais progressivas, de trás para a frente a partir do ponto de chegada** (seção 6): a última fatia coincide com ele (card `experiment`, label `PoC`): cada fatia atravessa todas as camadas da abordagem, responde a uma pergunta de passa ou falha e aumenta em complexidade e em cenários, até onde o PoC chegar. Novas fatias entram conforme o que se aprende.
| # | Fatia (o que amplia) | Pergunta (passa ou falha) | Abordagem | Elemento do ponto de chegada que cobre | Hipóteses a que contribui | Card | Depende de |
|---|---|---|---|---|---|---|---|
Hipóteses medidas pelo conjunto, sem card próprio (por exemplo, o prazo do PoC): registrar aqui com o motivo.

## 9. Entradas de teste e critérios de comparação *(elaboração, Fase 4)*
Definidos **antes** de executar. Entradas fixas e iguais para qualquer abordagem concorrente da mesma hipótese.
| # | Entrada de teste | Fatia | Observação |
|---|---|---|---|

| Critério (desempenho, custo, qualidade, esforço…) | Como é medido | Hipótese |
|---|---|---|

### Resultado esperado
Escrito antes de executar, no formato "Acreditamos que… Saberemos que estamos certos se…, medido por…, até…".
| Critério / fatia | Sucesso | Falha |
|---|---|---|

### Confirmação por fatia
Antes de executar, o humano confirma as entradas, os critérios e o resultado esperado de cada fatia (ADR 0049). A linha "Fase 4" só é marcada com as seções 9 a 11 completas.
| Fatia | Confirmado por e em |
|---|---|

## 10. Resultados *(Fase 4)*
| Fatia / critério | Observado | Conforme? | Nível de evidência | Data e contexto | Evidência registrada em (item da Lista) |
|---|---|---|---|---|---|
O veredito da hipótese (`Validada` ou `Refutada`) depende de evidência de nível 2 conforme o critério e de confirmação humana; a automação não decide. Critério alterado depois de ver o resultado: o resultado é `inconclusivo`.

## 11. Decisão da abordagem *(Fase 4)*
- **Abordagem escolhida (A<n>):**
- **Motivo:**
- **Se nenhuma passou:** registrar e ir à Fase 5 (PoC do MVP ou do projeto) ou tratar como falha local (PoC de Feature).
- **Confirmada por e em:**

## Histórico
| Data | Mudança | Motivo |
|---|---|---|
