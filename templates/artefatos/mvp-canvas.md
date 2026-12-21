# Template de artefato: MVP Canvas

**Tipo:** documento por fases (`specs/transversal/ciclo-de-vida.md`, ADR 0043): sem `status`, com a checklist "Fases" no topo; metadados comuns no topo (`artefato`, `projeto`, `ciclo`, `atualizado_em`).
**Título da página:** `MVP Canvas`
**Natureza:** uma página, escrita na Fase 2 **antes** de qualquer construção: o que o MVP precisa provar. É **um só documento**: a Fase 3 o completa com as seções 6 a 11, depois que o épico de PoC que o destrava fechou e a abordagem foi decidida (Fase 4). O Histórico registra cada versão; completar a Fase 3 não mexe na linha da Fase 2, e alterar uma seção já confirmada desmarca só a linha da fase dela (`ciclo-de-vida.md`).

## Fases
- [ ] Fase 2: seções 1 a 5
- [ ] Fase 3: seções 6 a 11
(Marcar `[x]` e acrescentar ", confirmadas por <nome> em <data>" só quando um humano confirma.)

## 1. Roteamento das hipóteses
Não é mantido aqui (ADR 0029): o destino de cada hipótese (`destino`, `grupo_feature`, `motivo_roteamento`) está na **Lista de hipóteses**, confirmado na Fase 1 (`specs/transversal/roteamento.md`). Este documento traz só as hipóteses com destino `mvp` (seção 2). A seção 1 fica como ponteiro, para a numeração das demais não mudar.

## 2. Hipóteses que o MVP valida
| ID | Enunciado (resumo) | Classe | Importância | Métrica | Critério de sucesso | Critério de falha |
|---|---|---|---|---|---|---|
(Instantâneo da Lista na data deste documento; se a Lista mudar depois, o MVP Canvas é revisto.)

## 3. Escopo
- **Entra:**
- **Fica de fora:**

## 4. Duração e orçamento
Do Enquadramento: o ciclo de escopo `mvp`, seu `tempo` (duração e pessoas) e o dinheiro. **Duração máxima do épico de MVP:** herdada do ciclo (`tempo` no Enquadramento), com ajuste só para menos, decidido e registrado pelo humano no Canvas (ADR 0033). Escrever "herdada do ciclo N (Enquadramento): <duração>" ou o valor menor, com quem decidiu e por quê.

## 5. Riscos e dependências abertas
Premissas fora do épico, riscos técnicos e de prazo, pendências ("sem resposta").

## 6. PoC do MVP *(Fase 3)*
Resumo e link para o **PoC Canvas** do épico de PoC que destrava este MVP (`templates/artefatos/poc-canvas.md`): épico, estado, e o resultado por hipótese de factibilidade (sustenta, refuta ou inconclusivo, com o nível), copiado do PoC Canvas e da Lista, sem reinterpretar. "Não aplicável" se não há épico de PoC (hipóteses dispensadas, com motivo).

## 7. Abordagem técnica *(Fase 3)*
Em branco enquanto o épico de PoC não fechou. Copiada da **decisão do PoC Canvas** (seção de decisão); não se decide aqui.
- **Abordagem escolhida:** (o como: mecanismo, ferramentas, etapas)
- **Alternativas testadas:** (resumo, com link ao PoC Canvas)
- **Motivo da escolha:**
- **Se o PoC foi dispensado:** a evidência de nível 1 sólida e quem decidiu (decisão humana).
- **Quem confirmou a escolha** e quando.

## 8. Ponto de chegada *(Fase 3)*
O que, concretamente observável, faz o critério de sucesso das hipóteses do MVP passar: os cenários finais e os elementos de cada um. **Condição para fatiar**: sem o ponto de chegada confirmado, as stories não são criadas; se ainda não é conhecido, a Fase 3 o define com o humano no prompt (ADR 0042), e só cria spike se o humano pedir investigação. Nada inventado: cada item tem fonte (F-nnn, a Lista ou decisão humana).
- **Spike que o produz (só se houve):** `SP-<nnn>` · **Confirmado por e em:**
| # | Cenário final | Elementos e dimensões de complexidade | Hipótese que cobre | Fonte |
|---|---|---|---|---|

## 9. Primeira fatia vertical *(Fase 3)*
A menor fatia que atravessa **todas** as camadas da solução, cada componente na forma mais simples.
- **Camadas atravessadas:**
- **Hipótese que permite medir:**
- **O que mede / como testar logo ao concluir:**
- **Cabe no sprint:** sim (se não, dividir)

## 10. Fatias seguintes (esboço) *(Fase 3)*
Da mais simples para a mais complexa, cada uma com a hipótese que mede. As stories em si são cards.
| # | Fatia (o que amplia) | Hipótese | Depende de |
|---|---|---|---|

## 11. Ajustes depois do PoC *(Fase 3)*
O que mudou: escopo, duração restante dentro do ciclo, riscos, dependências abertas, hipóteses reclassificadas. Mudança de hipótese ou de roteamento vai também à Lista e ao histórico dela.

## Histórico
| Data | Mudança | Motivo |
|---|---|---|
