# Spec: Fase 4: Execução

Fonte humana: METHODOLOGY.md, seção "Fase 4: Execução". Os cards vêm da Fase 3 (`3-stories.md`); estados e tipos em `schemas/card.md` e `schemas/epico.md`.

**Objetivo:** trabalhar cada card conforme o **estado em que um humano o colocou**, como no *spec-kit*, e registrar os resultados na Lista de hipóteses. O time executa o trabalho; a automação ajuda a cada estado e **nunca move um card de estado**.

## O que a automação faz em cada estado (card que não é épico)
| Estado | O que a automação faz | Equivalente |
|---|---|---|
| `Backlog` | Nada. Ponto de partida; o card espera um humano movê-lo. | |
| `Elaboration` | Detalha o card conforme o tipo: **story em EARS**; **experiment**: entradas de teste, critérios de comparação e resultado esperado, **antes** de executar, registrados no PoC Canvas (seção 9); **spike, enabler e bug**: template próprio de cada tipo. | *specify* |
| `Plan` | Escreve o plano de execução, com tasks específicas, passo a passo. | *plan* |
| `Ready for Implementation` | Nada. Buffer em que o time vê os cards disponíveis. | |
| `Implementation` | Apoia a execução: conduz o que a automação pode fazer e registra o que o time informa. | *implement* |
| `Testing` | Apoia o teste e a conferência contra os critérios. | |
| `Closed` | Confere o registro de resultado e a evidência (inclusive de falha, no descarte). | |

## Spike (os demais tipos seguem a definir)
- **`Elaboration`:** a automação preenche `pergunta`, `saida_esperada` (o que o spike entrega, com fonte), `criterio_de_fechamento`, `timebox` (duração e pessoas, informado pelo humano e nunca acima da duração restante do épico) e `fontes` a consultar (`F-nnn`, Lista, PoC Canvas). O que não tem suporte fica "a definir" e vira pergunta ao humano.
- **`Plan`:** tasks numeradas na Description do card, cada uma com ação, entrada, saída verificável e quem executa (`automação` ou `humano`).
- **`Implementation`:** a automação executa só as tasks `automação` (ler fontes, pesquisar na web com termos genéricos, redigir rascunho) e registra os `achados` com fonte e nível; nas tasks `humano`, acompanha e registra o que for informado.
- **`Testing`:** a automação confere a saída contra o `criterio_de_fechamento` e lista o que falta.
- **`Closed`:** a saída é registrada onde o card a destina: no artefato que a pediu (ver Regras), que volta a `Rascunho` para confirmação humana, ou como evidência no item da Lista da hipótese afetada (`schemas/evidencia.md`; documentação ou levantamento sem execução é nível 1). A automação nunca marca `Validada` ou `Refutada`.

## Épicos
`Elaboration`: preparado, com os cards criados. `Implementation`: cards em trabalho. `Closed`: todos os cards concluíram ou o épico foi descartado (com a evidência da falha). O épico de PoC fecha com a decisão da abordagem (PoC Canvas) e só então o MVP ou a Feature que ele destrava pode sair de `Backlog`. Toda transição é humana (campo `revisoes` e `responsavel`, ADR 0034).

## Passos
1. Para cada card, agir conforme o estado em que está (tabela acima).
2. **Experimentos do PoC (fatias):** executar cada fatia sobre as entradas de teste, comparar pelos critérios definidos antes, registrar o resultado no PoC Canvas (seção 10: observado, conforme o critério, nível, data, contexto) e, havendo alternativas, a **abordagem escolhida e o motivo** (seção 11). Critério alterado depois de ver o resultado torna o resultado `inconclusivo`.
3. **Registro na Lista:** o resultado entra como evidência no item da hipótese afetada (`schemas/evidencia.md`). A automação **nunca marca `Validada` ou `Refutada`**: isso exige evidência de nível 2 conforme o critério e confirmação humana.
4. **Nenhuma abordagem passou:** no MVP, interromper e ir à Fase 5 sem esgotar o orçamento do ciclo; em Feature, falha local (`blocked` ou `Closed`, conforme a decisão humana).
5. **Abordagem escolhida e épico de PoC fechado:** voltar à Fase 3 para o épico que ele destrava (MVP ou Feature): MVP Canvas e stories de construção. Se a PoC deixou claro que há novas fatias a testar, voltar à Fase 3 no próprio épico de PoC.
6. Executar as stories, medir e registrar os resultados na Lista (método, data, contexto, nível).

## Regras
- O spike que produz o **ponto de chegada** (`produz: ponto_de_chegada`) é trabalhado antes de qualquer fatia: ao fechar, registra a saída na seção "Ponto de chegada" do Canvas, para confirmação humana, e a Fase 3 roda a rodada das fatias.
- Resultado de PoC que mede comportamento é nível 2; benchmark ou documentação, sem execução, é nível 1 (`niveis-de-evidencia.md`).
- Card concluído sem resultado registrado, ou com nível incoerente com o observado, é inválido.
- Veredito de hipótese e escolha de abordagem têm confirmação humana registrada.

## Artefatos
PoC Canvas (elaboração, resultados e decisão, `templates/artefatos/poc-canvas.md`) e a Lista de hipóteses (evidências).

## Cards
Os da Fase 3; esta fase não cria cards novos de épico, exceto `bug` e `enabler` descobertos durante a execução (a confirmar).

## Validações
- Cada transição de estado de card tem registro de quem a fez (humano).
- Card em `Plan` tem tasks; em `Implementation` ou depois, tem plano; em `Closed`, tem resultado registrado e a hipótese afetada.
- Nenhuma hipótese `Validada` ou `Refutada` sem evidência de nível 2 conforme o critério e confirmação humana.
- Alternativas de PoC compararam entradas e critérios iguais, e a escolha tem motivo e confirmação humana no PoC Canvas.
- Falha no MVP sem aprovação de seguir a Fase 5 é inconsistente.

## Critério de conclusão
Cada épico (PoC, MVP ou Feature) tem os resultados registrados para cada hipótese que se propôs a validar. Verificável pelo validador de fase.

## Pontos de confirmação humana
Toda transição de estado; o resultado de cada PoC; a escolha da abordagem; o veredito de qualquer hipótese.

## Em aberto
- Formato das tasks do `Plan` e do detalhamento (`Elaboration`) dos tipos `experiment`, `story`, `enabler` e `bug` (o do `spike` está acima).
- Se `bug` e `enabler` descobertos na execução podem ser criados nesta fase ou só na Fase 3.
- O que a automação pode de fato executar em `Implementation` nos tipos que não são `spike` (a execução é do time).
- Skill `fase-4` além do spike e validador da fase.
