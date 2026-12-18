# Spec: Fase 2: Épicos

Fonte humana: METHODOLOGY.md, seção "Fase 2: Épicos". Regra de roteamento: `transversal/roteamento.md`.

**Objetivo:** a partir da Lista de hipóteses (Fase 1), atribuir cada hipótese a um épico (ou enviá-la ao Discovery contínuo), criar o épico de PoC (se houver hipóteses que o exijam), o de MVP (único, salvo ocasião especial registrada) e os de Feature, e escrever o PoC Canvas e o MVP Canvas. O trabalho (stories) só é definido na Fase 3.

## Entradas
- Lista de hipóteses (artefato), com a matriz.
- Enquadramento `Confirmado`: orçamento por ciclo (`escopo`, `tempo`, `dinheiro`) e `limites_mvp`.
- Lean Canvas (bloco Solução, para agrupar Features) e Formulário Canvas (resposta "a equipe sabe como implementar?", que é insumo da dispensa de PoC).
- `projects/<slug>/project.yml` (backends).

## Portão
A Fase 2 só começa com: Enquadramento `Confirmado`, Fase 1 concluída (validador `CONCLUÍDA`) e a Lista com ao menos uma hipótese de importância alta. Senão, parar e orientar.

## Passos da automação

| # | Passo | Produz | Artefato / Card de destino | Confirmação humana |
|---|---|---|---|---|
| 1 | Aplicar a regra de roteamento a cada item elegível, com o motivo; propor dispensas de PoC | Tabela de roteamento (item, destino, motivo) | MVP Canvas (seção Roteamento) | sim, cada destino e cada dispensa |
| 2 | Propor o agrupamento das hipóteses de Feature por funcionalidade | Grupos de Feature | MVP Canvas (seção Roteamento) | sim |
| 3 | Escrever o PoC Canvas (seções 1 a 5: épico que destrava, hipóteses com métricas e critérios, escopo, duração e orçamento, riscos), se há épico de PoC | Documento | PoC Canvas | sim, antes de confirmar |
| 4 | Escrever o MVP Canvas (hipóteses, métricas e critérios, escopo e fora de escopo, duração e orçamento da Fase 0, riscos e dependências abertas; seções 6 a 11 em branco) | Documento de uma página | MVP Canvas | sim, antes de confirmar |
| 5 | Criar o épico de MVP em `Backlog` | Card do épico de MVP | Card epico-mvp | local: não; Jira: sim (escrita externa) |
| 6 | Criar um épico de Feature em `Backlog` por grupo confirmado | Cards de Feature | Card epico-feature | local: não; Jira: sim |
| 7 | Criar o épico de PoC em `Backlog` (`tipo = poc`, `valida_para` apontando para o MVP ou a Feature) | Card do épico de PoC | Card epico-poc | local: não; Jira: sim |

Ordem: 1 a 4 e só então 5 a 7 (os épicos nascem do roteamento confirmado). O épico de PoC é criado por último porque `valida_para` aponta para um card de MVP ou de Feature que já existe.

## Regras
- **Cada hipótese elegível tem exatamente um destino:** um épico ou o Discovery contínuo (`roteamento.md`, regra 0). Não há hipótese sem destino nem em dois. No Discovery contínuo, não há card.
- **Duração máxima do épico:** o de PoC usa `limites_mvp.fracao_poc` quando algum ciclo é `mvp_completo`, ou a do ciclo (`orcamento.tempo`) se o ciclo é `apenas_factibilidade` (no ciclo `apenas_factibilidade` executa só o épico de PoC; o MVP fica em `Backlog` e a construção "fora do ciclo n"). O de MVP usa `limites_mvp.duracao_max`. Épico de Feature: duração definida pelo usuário ou herdada do ciclo; nunca presumida.
- **Épico de PoC referencia o épico que destrava** (`valida_para`): o MVP ou a Feature. O MVP (ou a Feature) só sai de `Backlog` depois que o PoC dele fechou (`schemas/epico.md`, regra 6).
- **Referência às hipóteses:** o card guarda só os IDs `H-<nnn>` (ADR 0002). O enunciado e os critérios vivem na Lista.
- Itens de nível 2 (fatos) e `Refutada` não recebem épico.
- A automação nunca marca hipótese `Validada` ou `Refutada`.

## Artefatos
- PoC Canvas: `templates/artefatos/poc-canvas.md` (`schemas/poc-canvas.md`), um por épico de PoC.
- MVP Canvas: `templates/artefatos/mvp-canvas.md` (documento: `Rascunho` | `Confirmado`, ciclo de vida em `transversal/ciclo-de-vida.md`). A tabela de roteamento fica na seção 1 do MVP Canvas (no PoC Canvas, se o projeto não tem MVP).

## Cards
- Épico de PoC: `templates/cards/epico-poc.md`
- Épico de MVP: `templates/cards/epico-mvp.md`
- Épico de Feature: `templates/cards/epico-feature.md`
Campos e regras: `schemas/epico.md`.

## Validações
- Toda hipótese elegível tem exatamente um destino (épico ou Discovery contínuo) e consta na tabela de roteamento.
- Toda hipótese de importância `alta` tem épico de destino ou foi enviada ao Discovery contínuo, com motivo e confirmação (critério de conclusão).
- Os destinos obedecem à regra de roteamento; qualquer desvio (dispensa de PoC, exceção) tem motivo registrado e confirmação humana.
- Cada épico tem `hipoteses` (≥ 1), duração máxima e `ciclo`.
- Há um único épico de MVP (exceção registrada no MVP Canvas). Todo épico de PoC tem `valida_para` apontando para um épico `mvp` ou `feature` existente.
- Cada ID de hipótese nos cards existe na Lista.
- O PoC Canvas (seções 1 a 5) e o MVP Canvas têm todas as seções, métrica e critérios para cada hipótese do épico; as seções de abordagem e resultado (PoC Canvas 6 a 10; MVP Canvas 6 a 10) em branco nesta fase.
- Se o ciclo é `apenas_factibilidade`, a construção está marcada "fora do ciclo n", o MVP em `Backlog` e a duração do épico não passa a do ciclo.

## Critério de conclusão
Toda hipótese de importância alta tem um épico de destino ou foi enviada ao Discovery contínuo, cada épico tem uma duração máxima e os Canvas (de PoC e de MVP) foram escritos e confirmados. Verificável pelo validador de fase. Um Canvas `Confirmado` que for alterado volta a `Rascunho` (`ciclo-de-vida.md`) e a fase fica não concluída até nova confirmação.

## Pontos de confirmação humana
Cada destino de hipótese e cada dispensa de PoC; o agrupamento de Features; a confirmação do PoC Canvas e do MVP Canvas por pessoa nomeada; no Jira, a criação dos cards.

## Em aberto
- Estados do épico: definidos em `schemas/epico.md`. A Fase 2 cria todos os épicos em `Backlog`; a Fase 3 começa nos que estão em `Elaboration`. Quem move para `Elaboration` e o fim de uma Feature pausada ficam em aberto no mesmo schema; workflow no Jira em `config/atlassian.yml`.
- Duração dos épicos de Feature (quem define).
- Se o PoC Canvas e o MVP Canvas copiam os critérios da Lista (instantâneo) ou só referenciam os IDs.
- Feature que tem hipóteses de factibilidade técnica: o épico de PoC da Feature e a Feature compartilham a regra "cada hipótese em exatamente um épico"; como tratar a Feature que só tem hipóteses de factibilidade ainda não está decidido.
