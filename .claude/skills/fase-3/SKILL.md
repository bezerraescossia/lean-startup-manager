---
name: fase-3
description: Executa a Fase 3 (Stories) da metodologia Lean Startup para um projeto: pega os épicos em Elaboration (de PoC, de MVP ou de Feature) e cria os cards de cada um (no PoC, experimentos em fatias verticais progressivas, spikes e enablers; no MVP e na Feature, stories como fatias verticais), todos em Backlog, e completa o MVP Canvas depois que o PoC decidiu a abordagem. Registra as abordagens e as fatias no PoC Canvas. Não executa nem registra resultados (Fase 4). Usar depois da Fase 2 concluída e com ao menos um épico em Elaboration, quando o usuário pedir para criar os cards, as stories ou os PoCs de um épico de projects/<slug>/.
argument-hint: <slug-do-projeto>
---

# Fase 3: Stories

A spec manda. Esta skill é só o procedimento; em caso de divergência, valem `specs/3-stories.md`, `schemas/card.md`, `schemas/epico.md` e `schemas/story.md`. A Fase 3 **só cria cards e artefatos**. Executar, medir e registrar resultados é da Fase 4.

**Argumento:** `$ARGUMENTS` é o `slug` do projeto. Uso: `/fase-3 cenarium`. Se vier vazio, listar `projects/` e perguntar. Se não existir `projects/<slug>/project.yml`, parar e avisar.

## 1. Preparar
Ler, nesta ordem:
1. `AGENTS.md`
2. `projects/<slug>/project.yml`, validado contra `schemas/project.md`
3. `specs/3-stories.md`, `specs/4-execucao.md` (para saber o que fica para depois), `specs/transversal/ciclo-de-vida.md`, `specs/transversal/backends.md`, `specs/transversal/niveis-de-evidencia.md`
4. `schemas/epico.md`, `schemas/card.md`, `schemas/story.md`, `schemas/poc-canvas.md`, `schemas/hipotese.md`
5. `templates/cards/` (story, experiment, spike, enabler, bug), `templates/artefatos/poc-canvas.md`, `templates/artefatos/propostas-abordagens.md`, `templates/artefatos/mvp-canvas.md`
6. A config do backend escolhido (`config/local.yml` ou `config/atlassian.yml`)

Verificar os pré-requisitos do backend. Se faltar contêiner, **parar e avisar**; nunca criar.

## 2. Portão
Localizar os cards de épico (`backends.md`). **Só se cria card em épico com `status = Elaboration`.**
- Épico em `Backlog`: parar e dizer que um humano precisa movê-lo para `Elaboration` (marcando `backlog` em `revisoes`, com `responsavel`; ADR 0034). **Nunca mover o épico.**
- Épico em `Implementation` ou `Closed`: não criar cards novos; informar o estado e, se o usuário insistir, perguntar.
- Épico `Elaboration` sem `backlog` em `revisoes` ou sem `responsavel`: parar e avisar.
- **Épico de PoC:** a linha da Fase 2 do PoC Canvas (seções 1 a 5) precisa estar marcada `[x]` (ADR 0043).
- **Épico de MVP:** a linha da Fase 2 do MVP Canvas (seções 1 a 5) precisa estar marcada `[x]` e o épico de PoC dele, se houver, `Closed` com a abordagem decidida.
- **Épico de Feature:** as hipóteses de que ela depende (`depende_de` na Lista) precisam estar validadas e o épico de PoC dela, se houver, `Closed`; senão, parar e avisar.
- Se o usuário não indicar o épico, listar os que estão em `Elaboration` e perguntar.

Ler do ciclo (Enquadramento) o `escopo`: só se criam cards de construção (MVP e Feature) em épico cujo ciclo tem escopo `mvp` ou `feature`; num ciclo de escopo `poc` só o épico de PoC roda (ADR 0030).

## 3. Descobrir onde retomar
O estado vem dos artefatos e cards existentes, não de memória. Localizar os cards do épico, o PoC Canvas ou o MVP Canvas e o artefato Propostas de abordagens. Dizer ao usuário o que já existe. Nunca recriar o que existe, nunca apagar cards; criar só o que falta (por exemplo, novas fatias do PoC). Em dúvida, perguntar.

## 4. Passos
Seguir a tabela de `specs/3-stories.md`. Todo card nasce em **`Backlog`** com `epico`, `ciclo`, título, tipo e `hipoteses` (exceto `enabler` e `bug`, que apontam `habilita` ou `afeta`). **Não detalhar** os cards: o detalhamento (stories em EARS, templates de spike, enabler e bug, e nos experimentos as entradas de teste, critérios e resultado esperado) é a elaboração da Fase 4.

**Passo 0: Ponto de chegada (regra de `specs/3-stories.md`).** Antes de propor fatias, verificar o ponto de chegada do épico: o que, concretamente observável, faz o critério de sucesso das hipóteses passar (cenários finais e seus elementos). Dá para listá-lo **sem inventar nada** (cada item com fonte: F-nnn, a Lista ou decisão do usuário)? **Sim:** registrar na seção "Ponto de chegada" do Canvas (PoC Canvas, 6; MVP Canvas, 8), pedir a confirmação e seguir para as fatias. **Não:** conduzir a definição **no prompt** (ADR 0042): levantar candidatos nas fontes (F-nnn e trecho), perguntar ao usuário o que falta (cenários finais, elementos de cada um, dimensões de complexidade e a ordem delas), registrar cada resposta como decisão humana (quem e quando), preencher a seção "Ponto de chegada" do Canvas e **parar antes das fatias** até a confirmação humana. Só criar o spike (`tipo = spike`, `produz: ponto_de_chegada`) se o usuário disser que precisa investigar algo que a definição no prompt não resolve; nesse caso, as fatias ficam para a segunda rodada, depois que o spike fechar (Fase 4) e o ponto de chegada for confirmado. Nunca inventar cenário, elemento ou número para destravar o fatiamento.

**Passo 1: Propor os cards.** Para cada hipótese do épico, perguntar "o que precisa existir ou acontecer para validá-la?" e propor os cards (tipo, hipóteses, título curto):
- Épico de PoC: `experiment` com a label `PoC`, em **fatias verticais progressivas** (ver o passo 3); pesquisa técnica que pode melhorar a evidência: `spike`; ambiente, ferramenta ou dado de teste necessário: `enabler`.
- Épico de MVP ou de Feature: `story` (fatias verticais), mais spikes, enablers e bugs.
- Resposta "Não sabe" ou "em parte" do Lean Canvas mantém o PoC necessário; "Sabe", com base concreta, **permite propor** dispensar o PoC, decisão humana registrada. Sem base, nunca dispensar.
- Hipótese sem card possível (por exemplo, construção fora do ciclo; ou medida pelo conjunto do épico, como o prazo do PoC): listar com o motivo.
Apresentar a lista e **pedir confirmação** antes de criar qualquer card.

**Passo 2: Abordagens (épico de PoC).** As **abordagens candidatas** vêm do Lean Canvas (seção "Abordagens candidatas") e das fontes. Registrá-las no PoC Canvas (seção 7) com **numeração única `A<n>`**, a origem (`fonte` com F-nnn e trecho; `proposta_agente` com a base; `decisao_humana`) e a decisão (testar, não seguida). Cada uma precisa ser **bem definida**: mecanismo, ferramentas, etapas, entradas e saídas. O que as fontes não definem fica "a definir"; **a skill não completa a abordagem**. Se vaga, perguntar.
- **Quando a equipe não sabe um caminho** (Lean Canvas "Não sabe" ou "em parte") **ou há menos de duas abordagens candidatas**: acionar o agente `proponente-de-abordagens`, passando a hipótese (enunciado e critérios), as restrições (Enquadramento, Lean Canvas), as abordagens já levantadas **com IDs únicos `A1…Ak`** (o agente continua em A(k+1)) e, se quiser mais variedade, uma ênfase por instância. **Nunca passar ao agente nome de projeto, de pessoas ou clientes, nem texto das fontes**: ele pesquisa na web e só recebe o problema técnico, em termos genéricos. **Gravar o relatório do agente** como artefato Propostas de abordagens (`Rascunho`), transcrevendo sem alterar o mérito, e **pedir ao usuário que o leia**: dizer onde está o arquivo e resumir em poucas linhas, sem substituir a leitura. **Parar** e esperar a decisão (quais abordagens testar, quais não seguir, o que ajustar), que a skill registra na seção "Decisão do humano" e no PoC Canvas. Nunca escolher por ele nem apresentar as propostas só no prompt. Ao falar com o usuário, citar sempre o ID `A<n>` e o nome.

**Passo 3: Fatias do PoC (épico de PoC), só com o ponto de chegada confirmado.** Propor as **fatias verticais progressivas, de trás para a frente a partir do ponto de chegada** (a última coincide com ele; cada uma aponta para o elemento que cobre; dependem do spike, se houve): a primeira é a menor que atravessa **todas** as camadas da abordagem escolhida, cada componente na forma mais simples; as seguintes aumentam em complexidade e em cenários (por exemplo, uma rua; uma rua com curva; uma rua e uma árvore), até onde o PoC chegar. Cada fatia tem a **pergunta de passa ou falha** que responde, as hipóteses a que contribui e a abordagem (`A<n>`). Os exemplos do usuário são ilustração, não fatias; **não inventar cenários nem números**. Registrar no PoC Canvas (seção 8), pedir confirmação. Fatias novas, conforme o que se aprender, em nova rodada. Camada técnica isolada **não** é fatia vertical, nem uma resposta pronta escrita à mão para uma entrada fixa (não exercita nenhuma camada real).

**Passo 4: Spikes e enablers.** Criar os necessários, cada um com o seu template, depois da confirmação do passo 1.

**Passo 5: Experimentos.** Criar um card `experiment` (label `PoC`) por fatia confirmada, com `poc_canvas`, `fatia`, `abordagem` (`A<n>`), `hipoteses` e `depende_de` (a fatia anterior).

**Passo 6: MVP Canvas (épico de MVP) ou Feature Canvas (épico de Feature).** Só com o épico de PoC fechado (ou dispensado, com motivo e decisão humana), preencher as seções 6 a 11 do `mvp-canvas.md` (MVP) ou do `feature-canvas.md` (Feature): resumo do PoC (do PoC Canvas e da Lista, sem reinterpretar o nível), abordagem técnica (copiada da **decisão do PoC Canvas**), primeira fatia vertical, fatias seguintes e ajustes. Isso não mexe na linha da Fase 2; registrar no Histórico, e **só um humano marca a linha da Fase 3** (`[x]`, com nome e data).

**Passo 7: Stories (épico de MVP ou de Feature).** Escrever como **fatias verticais**, da mais simples à mais complexa, depois da confirmação do passo 6: a primeira é a menor que atravessa todas as camadas; cada story tem `hipoteses` (as que permite medir) e `fatia`; cabe em um sprint, é rapidamente testável e deixa a solução utilizável; story grande demais ou não testável logo é dividida. Em Feature, a primeira fatia usa o que o MVP já construiu. Pedir confirmação da lista antes de criar. **Só o título, o tipo e as hipóteses**: o EARS e os critérios são da elaboração (Fase 4).

**Passo 8: Bloquear.** Pôr a label `blocked` nos cards que dependem de algo ainda não decidido.

## 5. Gravar
Nas descrições dos cards, usar os **rótulos em português normal** de `schemas/card.md` ("Rótulos no card", ADR 0046), nunca os identificadores em snake case.

Criar os cards com `criar` (`backends.md`), a partir dos templates de `templates/cards/`, e os artefatos. Antes de criar, localizar (título exato no Confluence, ADR 0006; arquivo `projects/<slug>/cards/<id>.md` no local); em dúvida, perguntar. Local: sem confirmação extra. Jira: **confirmar antes de escrever**. IDs sequenciais, nunca renumerados.

## 6. Validar
Aplicar as validações de `specs/3-stories.md`: nenhum card em épico fora de `Elaboration`, todo card em `Backlog`, tipo e épico pai válidos, `hipoteses` existentes e do épico, toda hipótese do épico com card ou motivo registrado; no PoC, abordagens com `A<n>`, origem e decisão e fatias verticais progressivas no PoC Canvas; em MVP ou Feature, stories como fatias verticais com a hipótese que medem. Corrigir ou perguntar; não declarar concluída com falhas. Ao fim, acionar o agente `validador-de-fase` para a fase 3 e relatar o resultado; a fase só é concluída se o relatório for `CONCLUÍDA`.

## 7. Encerrar
Informar contra o **critério de conclusão**: cada hipótese de cada épico em `Elaboration` tem ao menos um card em `Backlog` que a valida (ou motivo registrado), e os cards são fatias verticais com a hipótese que medem; no épico de PoC, as abordagens e as fatias estão registradas no PoC Canvas. Listar o que faltou, os itens não confirmados, as hipóteses sem card e os épicos que seguem em `Backlog`. Lembrar que **mover os cards e o épico de estado é decisão humana** e que a elaboração e a execução são da Fase 4 (`/fase-4`).

## Nunca
- Criar card em épico que não está em `Elaboration`, nem mover épico ou card de estado.
- Criar card fora de `Backlog`, sem hipótese (exceto `enabler` e `bug`), ou stories de construção antes do PoC dele fechar.
- Detalhar, executar, medir ou registrar resultados (elaboração e execução são da Fase 4).
- Marcar hipótese `Validada` ou `Refutada`, ou escolher a abordagem por conta própria.
- Inventar abordagem, cenário, entrada de teste, critério ou prazo (propostas vêm do agente ou do usuário, nunca da skill).
- Criar fatia (experimento ou story) sem o ponto de chegada confirmado, ou inventar o ponto de chegada.
- Criar fatia de PoC para proposta do agente sem a decisão do usuário registrada.
- Enviar ao agente de abordagens dado identificável do projeto ou texto das fontes, ou tratar proposta do agente como evidência.
- Marcar por conta própria uma linha da checklist de fases do PoC Canvas, do MVP Canvas ou do Feature Canvas.
- Criar contêineres, apagar artefatos ou cards, ou alterar fontes.
