# Spec: Fase 4: Execução

Fonte humana: METHODOLOGY.md, seção "Fase 4: Execução". Os cards vêm da Fase 3 (`3-stories.md`); estados e tipos em `schemas/card.md` e `schemas/epico.md`.

**Objetivo:** trabalhar cada card conforme o **estado em que um humano o colocou**, como no *spec-kit*, e registrar os resultados na Lista de hipóteses. O time executa o trabalho; a automação ajuda a cada estado e **nunca move um card de estado**.

## O que a automação faz em cada estado (card que não é épico)
| Estado | O que a automação faz | Equivalente |
|---|---|---|
| `Backlog` | Nada. Ponto de partida; o card espera um humano movê-lo. | |
| `Elaboration` | Detalha o card conforme o tipo: **story em EARS**; **experiment**: entradas de teste, critérios de comparação e resultado esperado, **antes** de executar, registrados no PoC Canvas (seção 9); **spike, enabler e bug**: template próprio de cada tipo. | *specify* |
| `Plan` | Escreve o plano de execução, com tasks específicas, passo a passo (regras em "Como cada estado é preenchido"). | *plan* |
| `Ready for Implementation` | Nada. Buffer em que o time vê os cards disponíveis. | |
| `Implementation` | Apoia a execução: conduz o que a automação pode fazer e registra o que o time informa. | *implement* |
| `Testing` | Apoia o teste e a conferência contra os critérios. | |
| `Closed` | Confere o registro de resultado e a evidência (inclusive de falha, no descarte). | |

## Como cada estado é preenchido
O conteúdo de cada estado, por tipo de card, está no template do tipo (`templates/cards/`). Aqui ficam só as regras comuns a todos os tipos.
- **`Elaboration`:** a automação preenche os campos que o template do tipo pede para esse estado. O que não tem suporte fica "a definir" e vira pergunta ao humano.
- **`Plan`:**
  - Cada task é uma subtarefa do card (tipo `task`, `schemas/card.md`) com número, `acao`, `entrada`, `saida` verificável e `depende_de`, sem ciclos. Toda task é um passo que a automação executa; decisão ou confirmação humana não vira task e aparece como pendência (ver `Implementation`). O plano não vai para a descrição do card.
  - Cada critério de fechamento do tipo é coberto por ao menos uma task, e toda task aponta o que serve.
  - A última task confere a saída e a registra onde o card a destina.
  - A duração das tasks e o `timebox` são opcionais e do humano, informados no card. A automação não os pergunta nem os estima; se constarem, avisa quando a soma das durações passar do `timebox`.
  - O plano só é gravado com a confirmação do humano.
- **`Implementation`:** a automação executa todas as subtarefas do plano de uma vez, na ordem de `depende_de`, e para ao final ou antes, se surgir pendência (dúvida, inconsistência ou decisão); a pendência para só a subtarefa afetada e as que dependem dela, e as independentes continuam. O humano pode pedir, ao invocar, que pare depois de uma subtarefa para validar o resultado intermediário. O resultado de cada subtarefa é registrado em comentário na própria subtarefa (um novo por execução; ADR 0041); a automação verifica a `saida` e, sem pendência, a subtarefa vai direto de `Backlog` para `Closed` (ADR 0047). Só a task marcada `revisao_humana` vai para `UAT` (resultado entregue, esperando conferência). Uma subtarefa depende do resultado entregue da anterior, não da confirmação. Ao final, havendo subtarefa em `UAT`, a automação abre uma única pendência de `confirmação` no card pai, listando-as com o link do resultado de cada uma; o responsável confirma todas ou indica as que precisam de ajuste, em comentário no pai: as confirmadas vão a `Closed`, as com ajuste voltam a `Backlog` (e as que usaram o resultado delas também). Sem subtarefa em `UAT`, não há essa pendência; a automação informa o resultado no card pai. Pedido de refação de subtarefa `Closed` a devolve a `Backlog`. Quando precisa de decisão humana, para no passo, mantém a subtarefa em `Backlog`, registra em comentário dela onde parou e comenta a pendência no card pai; o responsável responde em comentário no pai, e a automação retoma quando invocada de novo (ADR 0040). Antes e durante a execução, confere o que entra contra o já decidido (fontes, decisões, artefatos confirmados) e abre pendência de `inconsistência` em vez de escolher um lado. Nunca inventa dado, fonte ou número.
- **Mudança fora da pasta do projeto (ADR 0045):** em qualquer card, ação que altera a máquina fora da pasta do projeto ou do `caminho` do componente (instalar pacote no sistema, configuração global, baixar binário) vira pendência de confirmação no card pai antes de executar.
- **Código (ADR 0044):** quando o projeto declara `codigo` no `project.yml`, a automação só escreve código no repositório do `componente` do card, no `caminho` declarado; sem `componente`, pergunta ao humano em vez de escolher; `caminho` inexistente para e avisa.
- **Resultado do card (ADR 0048):** na última task do plano, a automação preenche o campo `resultado` do card, antes de o humano o mover para `Closed`. **Spike:** a resposta à `pergunta`. **Card que gera código:** o commit do código, criado pela automação no `caminho` do componente, só com os arquivos do card e a chave do card na mensagem, **sem push**; se o `caminho` não é um repositório git, para e abre pendência (nunca roda `git init` nem clona). A edição do campo `resultado` está autorizada nesse fluxo; se o campo não existir no backend, avisa e registra o resultado em comentário no card pai.
- **`Testing`:** a automação confere a saída contra os critérios do template do tipo e lista o que falta.
- **`Closed`:** a automação confere que o campo `resultado` está preenchido (ADR 0048) e que o resultado está registrado onde o template do tipo destina. Nunca marca `Validada` ou `Refutada`.

## Épicos
`Elaboration`: preparado, com os cards criados. `Implementation`: cards em trabalho. `Closed`: todos os cards concluíram ou o épico foi descartado (com a evidência da falha). O épico de PoC fecha com a decisão da abordagem (PoC Canvas) e só então o MVP ou a Feature que ele destrava pode sair de `Backlog`. Toda transição é humana (campo `revisoes` e `responsavel`, ADR 0034).

## Passos
1. Para cada card, agir conforme o estado em que está (tabela acima).
2. **Experimentos do PoC (fatias):** com as entradas, os critérios e o resultado esperado da fatia confirmados por um humano na seção 9 antes do `Plan` (ADR 0049), executar cada fatia sobre as entradas de teste, comparar pelos critérios definidos antes, registrar o resultado no PoC Canvas (seção 10: observado, conforme o critério, nível, data, contexto) e, havendo alternativas, a **abordagem escolhida e o motivo** (seção 11). Critério alterado depois de ver o resultado torna o resultado `inconclusivo`.
3. **Registro na Lista:** o resultado entra como evidência no item da hipótese afetada (`schemas/evidencia.md`). A automação **nunca marca `Validada` ou `Refutada`**: isso exige evidência de nível 2 conforme o critério e confirmação humana.
4. **Nenhuma abordagem passou:** no MVP, interromper e ir à Fase 5 sem esgotar o orçamento do ciclo; em Feature, falha local (`blocked` ou `Closed`, conforme a decisão humana).
5. **Abordagem escolhida e épico de PoC fechado:** voltar à Fase 3 para o épico que ele destrava (MVP ou Feature): MVP Canvas e stories de construção. Se a PoC deixou claro que há novas fatias a testar, voltar à Fase 3 no próprio épico de PoC.
6. Executar as stories, medir e registrar os resultados na Lista (método, data, contexto, nível).

## Regras
- O spike que produz o **ponto de chegada** (`produz: ponto_de_chegada`), que só existe por exceção (ADR 0042), é trabalhado antes de qualquer fatia: ao fechar, registra a saída na seção "Ponto de chegada" do Canvas, para confirmação humana, e a Fase 3 roda a rodada das fatias.
- Resultado de PoC que mede comportamento é nível 2; benchmark ou documentação, sem execução, é nível 1 (`niveis-de-evidencia.md`).
- Card concluído sem resultado registrado, ou com nível incoerente com o observado, é inválido.
- Veredito de hipótese e escolha de abordagem têm confirmação humana registrada.

## Artefatos
PoC Canvas (elaboração, resultados e decisão, `templates/artefatos/poc-canvas.md`) e a Lista de hipóteses (evidências).

## Cards
Os da Fase 3; esta fase não cria cards novos de épico, exceto `bug` e `enabler` descobertos durante a execução (a confirmar).

## Validações
- Cada transição de estado de card tem registro de quem a fez (humano; no caso das subtarefas, a automação, com a confirmação do humano, por comentário do responsável no card pai, registrada para `Closed`).
- Card em `Plan` tem subtarefas (tasks) com todos os campos, sem ciclo em `depende_de`, com cada critério de fechamento coberto e, se o humano informou `timebox` e durações, a soma das durações dentro do `timebox`; em `Implementation` ou depois, tem plano; em cada estado, tem o que o template do tipo pede para ele; em `Closed`, tem resultado registrado e a hipótese afetada.
- Nenhuma hipótese `Validada` ou `Refutada` sem evidência de nível 2 conforme o critério e confirmação humana.
- Alternativas de PoC compararam entradas e critérios iguais, e a escolha tem motivo e confirmação humana no PoC Canvas.
- Falha no MVP sem aprovação de seguir a Fase 5 é inconsistente.

## Critério de conclusão
Cada épico (PoC, MVP ou Feature) tem os resultados registrados para cada hipótese que se propôs a validar. Verificável pelo validador de fase.

## Pontos de confirmação humana
Toda transição de estado (exceto as subtarefas, em que o responsável confirma o resultado por comentário no card pai antes de `Closed`); as entradas, os critérios e o resultado esperado de cada fatia, antes de executar; o resultado de cada PoC; a escolha da abordagem; o veredito de qualquer hipótese.

## Em aberto
- Seções por estado dos templates de `story` e `bug` (os do `spike`, do `enabler` e do `experiment` já as têm, ADRs 0045 e 0049).
- Se `bug` e `enabler` descobertos na execução podem ser criados nesta fase ou só na Fase 3.
- O que a automação pode de fato executar em `Implementation` nos tipos que não têm seções por estado no template (a execução é do time).
- Skill `fase-4` para `story` e `bug`, e validador da fase.
