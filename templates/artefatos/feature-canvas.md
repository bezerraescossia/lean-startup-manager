# Template de artefato: Feature Canvas

**Tipo:** documento por fases (`specs/transversal/ciclo-de-vida.md`, ADR 0043): sem `status`, com a checklist "Fases" no topo; metadados comuns no topo (`artefato: feature-canvas`, `projeto`, `feature`, `ciclo`, `atualizado_em`; quem confirmou e quando ficam na linha da fase e no Histórico).
**Título da página:** `Feature Canvas — <nome da Feature>` (o nome único declarado no Enquadramento, ADR 0030; não depende do ID do card).
**Natureza:** um por **épico de Feature**, no mesmo padrão do MVP Canvas (ADR 0031). Um só documento: criado na **Fase 2** (seções 1 a 5) e completado na **Fase 3** (6 a 11), depois que o épico de PoC da Feature, se há, fechou e a abordagem foi decidida. O Histórico registra cada versão; completar a Fase 3 não mexe na linha da Fase 2, e alterar uma seção já confirmada desmarca só a linha da fase dela (`ciclo-de-vida.md`).

## Fases
- [ ] Fase 2: seções 1 a 5
- [ ] Fase 3: seções 6 a 11
(Marcar `[x]` e acrescentar ", confirmadas por <nome> em <data>" só quando um humano confirma.)

## 1. Roteamento das hipóteses
Não é mantido aqui (ADR 0029): o destino de cada hipótese está na **Lista de hipóteses** (`destino = feature` e `grupo_feature` igual ao nome desta Feature). Este documento traz só as hipóteses da Feature (seção 2).

## 2. Hipóteses que a Feature valida
| ID | Enunciado (resumo) | Classe | Importância | Métrica | Critério de sucesso | Critério de falha |
|---|---|---|---|---|---|---|
(Instantâneo da Lista na data deste documento; se a Lista mudar depois, o Feature Canvas é revisto.)

## 3. Escopo
A funcionalidade da Solução (Lean Canvas) que a Feature cobre.
- **Entra:**
- **Fica de fora:**

## 4. Duração e orçamento
Do Enquadramento: o ciclo de escopo `feature` desta Feature, seu `tempo` (duração e pessoas) e o dinheiro. **Duração máxima do épico de Feature:** herdada do ciclo (`tempo` no Enquadramento), com ajuste só para menos, decidido e registrado pelo humano no Canvas (ADR 0033). Escrever "herdada do ciclo N (Enquadramento): <duração>" ou o valor menor, com quem decidiu e por quê.

## 5. Riscos e dependências abertas
Premissas fora do épico, se depende de o MVP ter sido validado antes, riscos técnicos e de prazo, pendências ("sem resposta").

## 6. PoC da Feature *(Fase 3)*
Resumo e link para o **PoC Canvas** do épico de PoC que destrava esta Feature: épico, estado, e o resultado por hipótese de factibilidade (sustenta, refuta ou inconclusivo, com o nível), copiado do PoC Canvas e da Lista, sem reinterpretar. "Não aplicável" se não há épico de PoC (com motivo).

## 7. Abordagem técnica *(Fase 3)*
Em branco enquanto o épico de PoC da Feature não fechou. Copiada da **decisão do PoC Canvas**; não se decide aqui.
- **Abordagem escolhida:** (o como: mecanismo, ferramentas, etapas)
- **Alternativas testadas:** (resumo, com link ao PoC Canvas)
- **Motivo da escolha:**
- **Se o PoC foi dispensado:** a evidência de nível 1 sólida e quem decidiu (decisão humana).
- **Quem confirmou a escolha** e quando.

## 8. Ponto de chegada *(Fase 3)*
O que, concretamente observável, faz o critério de sucesso das hipóteses da Feature passar. **Condição para fatiar**: sem o ponto de chegada confirmado, as stories não são criadas; se ainda não é conhecido, a Fase 3 o define com o humano no prompt (ADR 0042), e só cria spike se o humano pedir investigação. Nada inventado: cada item tem fonte (F-nnn, a Lista ou decisão humana).
- **Spike que o produz (só se houve):** `SP-<nnn>` · **Confirmado por e em:**
| # | Cenário final | Elementos e dimensões de complexidade | Hipótese que cobre | Fonte |
|---|---|---|---|---|

## 9. Primeira fatia vertical *(Fase 3)*
A menor fatia que atravessa **todas** as camadas, usando o que o MVP já construiu.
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
