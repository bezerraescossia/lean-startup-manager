# Spec: Fase 2: Épicos

Fonte humana: METHODOLOGY.md, seção "Fase 2: Épicos". Regra de roteamento (aplicada na Fase 1, ADR 0029): `transversal/roteamento.md`.

**Objetivo:** a partir da Lista de hipóteses (Fase 1), que já traz o destino de cada hipótese, criar o épico de PoC (se houver hipóteses com destino `poc`, ou Feature com PoC próprio), o de MVP (único, salvo ocasião especial registrada) e os de Feature, e escrever o PoC Canvas, o MVP Canvas e um Feature Canvas por Feature. O trabalho (stories) só é definido na Fase 3. Só se criam os épicos dos tipos que estão no escopo dos ciclos do Enquadramento (ADR 0030).

## Entradas
- Lista de hipóteses (artefato), com a matriz e, em cada item elegível, `destino`, `grupo_feature` e `motivo_roteamento` confirmados na Fase 1.
- Enquadramento `Confirmado`: orçamento e escopo de cada ciclo (`escopo`, `feature`, `tempo`, `dinheiro`).
- Lean Canvas (bloco Solução, para os nomes das Features; pergunta-guia "a equipe sabe como implementar?").
- `projects/<slug>/project.yml` (backends).

## Portão
A Fase 2 só começa com: Enquadramento `Confirmado`, Fase 1 concluída (validador `CONCLUÍDA`, o que inclui o roteamento confirmado) e a Lista com ao menos uma hipótese de importância alta. Senão, parar e orientar.

## Passos da automação

| # | Passo | Produz | Artefato / Card de destino | Confirmação humana |
|---|---|---|---|---|
| 1 | Se há ciclo `mvp`: criar o épico de MVP em `Backlog`, com o `ciclo` desse escopo | Card do épico de MVP | Card epico-mvp | local: não; Jira: sim (escrita externa) |
| 2 | Criar um épico de Feature em `Backlog` por ciclo de escopo `feature` (o `grupo_feature` da Lista é igual ao nome da Feature do Enquadramento) | Cards de Feature | Card epico-feature | local: não; Jira: sim |
| 3 | Criar o épico de PoC em `Backlog` (`tipo = poc`, num ciclo de escopo `poc`; `valida_para` apontando para o MVP ou a Feature, se há; senão vazio, projeto só de PoC) | Card do épico de PoC | Card epico-poc | local: não; Jira: sim |
| 4 | Se há ciclo de escopo `poc`: escrever o PoC Canvas (seções 1 a 5: épico que destrava, hipóteses com métricas e critérios, escopo, duração e orçamento, riscos), um por épico de PoC, a partir dos destinos `poc` (e das Features com PoC próprio) da Lista | Documento | PoC Canvas | sim, antes de confirmar |
| 5 | Se há ciclo de escopo `mvp`: escrever o MVP Canvas (hipóteses com destino `mvp`, métricas e critérios, escopo e fora de escopo, duração e orçamento da Fase 0, riscos e dependências abertas; seções 6 a 11 em branco) | Documento de uma página | MVP Canvas | sim, antes de confirmar |
| 6 | Se há ciclo de escopo `feature`: escrever o Feature Canvas de cada Feature (seções 1 a 5: hipóteses com métricas e critérios, a funcionalidade que cobre, duração e orçamento do ciclo, riscos e dependências; seções 6 a 11 em branco) | Documento | Feature Canvas | sim, antes de confirmar |

Ordem (ADR 0032): primeiro os cards (1 a 3), depois os Canvas (4 a 6). O épico de PoC é o último card porque `valida_para` aponta para um card de MVP ou de Feature que já existe. O card nasce com `duracao_maxima` herdada do ciclo (ADR 0033); o card recebe o ponteiro ao Canvas (`poc_canvas`, `mvp_canvas`, `feature_canvas`) depois que ele é escrito, e o PoC Canvas usa o ID do card no título.

## Regras
- **Os destinos vêm da Lista** (`destino`, `grupo_feature`, `motivo_roteamento`), confirmados na Fase 1. A Fase 2 não roteia nem reagrupa: se o destino precisa mudar, volta-se à Lista (`transversal/roteamento.md`, "Revisão do destino"). Hipótese com `destino = discovery_continuo` não tem épico nem card.
- **Duração máxima do épico:** por padrão, o `tempo` do ciclo de mesmo escopo no Enquadramento (herdada, não presumida); o humano pode definir no Canvas dele (seção "Duração e orçamento") um valor menor, nunca maior, registrando quem decidiu e por quê (ADR 0033). O épico executa nesse ciclo (`ciclo` do card); o PoC (do MVP ou de Feature) roda num ciclo `poc`.
- **Épico de PoC referencia o épico que destrava** (`valida_para`): o MVP ou a Feature. O MVP (ou a Feature) só sai de `Backlog` depois que o PoC dele fechou (`schemas/epico.md`, regra 6).
- **Referência às hipóteses:** o card guarda só os IDs `H-<nnn>` (ADR 0002). O enunciado e os critérios vivem na Lista. A Lista não guarda o ID do épico.
- Itens de nível 2 (fatos), `Refutada` e `fora_do_escopo` não recebem épico. Épico de MVP, de Feature ou de PoC só existe se o Enquadramento tem ciclo de escopo correspondente.
- A automação nunca marca hipótese `Validada` ou `Refutada`.

## Artefatos
- PoC Canvas: `templates/artefatos/poc-canvas.md` (`schemas/poc-canvas.md`), um por épico de PoC.
- Feature Canvas: `templates/artefatos/feature-canvas.md`, um por épico de Feature (ADR 0031); título `Feature Canvas — <nome da Feature>`.
- MVP Canvas: `templates/artefatos/mvp-canvas.md` (documento por fases: checklist "Fases" em vez de `status`, ADR 0043; ciclo de vida em `transversal/ciclo-de-vida.md`). A seção 1 só aponta para a Lista; o destino de cada hipótese não é mantido aqui (ADR 0029).

## Cards
- Épico de PoC: `templates/cards/epico-poc.md`
- Épico de MVP: `templates/cards/epico-mvp.md`
- Épico de Feature: `templates/cards/epico-feature.md`
Campos e regras: `schemas/epico.md` (o card de Feature aponta para o Feature Canvas).

## Validações
- Todo item elegível da Lista tem `destino` (confirmado na Fase 1) e todo destino de épico tem o épico correspondente; `discovery_continuo` e `fora_do_escopo` não têm card.
- Cada hipótese está em exatamente um épico (ou no Discovery contínuo); os IDs nos cards coincidem com o `destino` e o `grupo_feature` da Lista.
- Toda hipótese de importância `alta` tem épico de destino ou está no Discovery contínuo, com motivo e confirmação (critério de conclusão).
- Cada épico tem `hipoteses` (≥ 1) e `ciclo`; a duração máxima coincide com o `tempo` do ciclo ou com um ajuste para menos registrado no Canvas (Aviso se não se rastreia a um dos dois; Erro se maior que o ciclo).
- Há um único épico de MVP (exceção registrada no MVP Canvas). Todo épico de PoC tem `valida_para` apontando para um épico `mvp` ou `feature` existente, quando há ciclo `mvp` ou `feature` (senão, vazio).
- Cada ID de hipótese nos cards existe na Lista.
- O PoC Canvas (seções 1 a 5), o MVP Canvas e cada Feature Canvas têm todas as seções, métrica e critérios para cada hipótese do épico, coincidindo com a Lista; as seções de abordagem e resultado (PoC Canvas 6 a 10; MVP Canvas 6 a 10) em branco nesta fase.
- Cada épico tem `ciclo` com `escopo` igual ao seu tipo (Feature: de mesmo nome do `grupo_feature`) e `duracao_maxima` ≤ `tempo` desse ciclo; não há épico de um tipo sem ciclo no escopo.

## Critério de conclusão
Cada destino de épico da Lista tem o épico criado em `Backlog`, cada épico tem uma duração máxima e os Canvas (de PoC, de MVP e de Feature) foram escritos e confirmados. Verificável pelo validador de fase. Nos Canvas (PoC, MVP, Feature), "confirmados" quer dizer a linha da Fase 2 marcada; alterar as seções 1 a 5 depois desmarca só essa linha (`ciclo-de-vida.md`, ADR 0043) e a fase fica não concluída até nova confirmação.

## Em aberto
(nada que dependa desta fase; o título do PoC Canvas foi resolvido pelo ADR 0032.)
