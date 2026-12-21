# Spec: Fase 3: Stories

Fonte humana: METHODOLOGY.md, seção "Fase 3: Stories". A elaboração (detalhamento), a execução, a medição e o registro de resultados são da Fase 4 (`4-execucao.md`). Roteamento: `transversal/roteamento.md`; épicos: `schemas/epico.md`; cards: `schemas/card.md`; PoC Canvas: `schemas/poc-canvas.md`.

**Objetivo:** pegar os épicos em `Elaboration` e **criar os cards** de cada um, todos em `Backlog` (ponto de partida de qualquer card), com título, tipo, hipóteses e o card que habilita ou afeta. A Fase 3 não detalha, não executa, não mede e não registra resultados. As stories **não são as hipóteses**: nascem do que é preciso para validá-las.

## Entradas
- Épicos da Fase 2 (cards), **somente os em `Elaboration`**.
- PoC Canvas (épico de PoC) ou MVP Canvas (épico de MVP), e a decisão do PoC que destrava o épico (Fase 4), quando houver.
- Lista de hipóteses (enunciados e critérios).
- Lean Canvas (seção "Abordagens candidatas" e a pergunta-guia "a equipe sabe como implementar?", no bloco Solução).
- Enquadramento (orçamento do ciclo, `escopo`).

## Portão (restrição da Fase 3)
**A Fase 3 só cria cards de épicos com `status = Elaboration`.** Épico em `Backlog`, `Implementation` ou `Closed` não recebe cards desta fase; a skill para e informa o estado.
- O épico em `Elaboration` tem `revisoes` com `backlog` e um `responsavel` (decisão humana, `schemas/epico.md`, ADR 0034).
- **Fatias:** o ponto de chegada está registrado e confirmado por um humano (ou, se o humano pediu investigação, o spike que o produz está criado; ADR 0042).
- **Épico de PoC:** a linha da Fase 2 do PoC Canvas está marcada (seções 1 a 5 confirmadas; ADR 0043). Completar as seções 6 a 8 nesta fase não mexe nessa linha; a linha da Fase 3 é marcada por um humano ao fim, e alterar depois uma seção de uma fase marcada desmarca só a linha dela (`ciclo-de-vida.md`).
- **Épico de MVP:** a linha da Fase 2 do MVP Canvas está marcada e o épico de PoC dele, se houver, está `Closed` com a abordagem decidida (`schemas/epico.md`, regra 6).
- **Épico de Feature:** as hipóteses de que ele depende foram validadas e o épico de PoC dele, se houver, está `Closed`.
- Cards de construção (MVP e Feature) só se criam em épico `Elaboration` cujo ciclo tem escopo `mvp` ou `feature`; num ciclo de escopo `poc` só o épico de PoC roda (ADR 0030).
- Todo card nasce em `Backlog`. **A automação nunca move um card de estado**; toda transição é humana (exceção: as subtarefas da Fase 4, que a automação move entre `Backlog`, `UAT` e `Closed`, ADRs 0039, 0040 e 0047).

## Regra do ponto de chegada (fatiamento reprodutível)
Fatiar é partir de um **ponto de chegada** conhecido e ir de trás para a frente: a última fatia coincide com ele, e as anteriores são os caminhos mais simples até ele. Sem ponto de chegada, a ordem das fatias não tem critério. Vale para os experimentos do PoC e para as stories de MVP e de Feature.
1. **Ponto de chegada:** para cada hipótese do épico, perguntar *"o que, concretamente observável, faria o critério de sucesso passar?"* (por exemplo, os cenários finais e os elementos de cada um).
2. **Teste de portão:** dá para listá-lo **sem inventar nada** (cada cenário e elemento com fonte: F-nnn, a Lista ou decisão humana)? Se sim, fatiar (passo 5). **Se não, a Fase 3 conduz a definição no prompt** (item 3) e **não cria as fatias** antes da confirmação humana.
3. **Definição no prompt (ADR 0042):** a skill levanta candidatos nas fontes (`F-nnn` e trecho), pergunta ao humano o que falta (cenários finais, elementos de cada um, dimensões de complexidade e a ordem delas), registra cada resposta como decisão humana (quem e quando) e preenche a seção "Ponto de chegada" do Canvas, que é **confirmada por um humano**. Nunca inventa cenário, elemento ou número. **Spike por exceção:** só se cria o spike com `produz: ponto_de_chegada` se o humano disser que precisa investigar algo que a definição no prompt não resolve.
4. **Dimensões ordenadas** por dependência e custo.
5. **Fatias:** a primeira é o menor caminho que atravessa todas as camadas; cada seguinte soma uma dimensão, tem a sua pergunta de passa ou falha e aponta para o elemento do ponto de chegada que cobre; a última coincide com o ponto de chegada. Quando houve spike, as fatias dependem (`depende_de`) dele.
Consequência: a Fase 3 roda em **uma rodada** por épico quando o ponto de chegada é conhecido ou definido no prompt. Só há **duas rodadas** se houver spike: a primeira o cria (e os enablers e spikes que não dependem dele); a segunda, depois que o spike fechou (Fase 4) e o ponto de chegada foi confirmado, cria as fatias.

## O que a Fase 3 cria, por tipo de épico
- **Épico de PoC:** experimentos (`experiment`, label `PoC`) em **fatias verticais progressivas**, além de spikes e enablers necessários. Cada fatia atravessa todas as camadas da abordagem escolhida, responde a uma pergunta de passa ou falha e aumenta em complexidade e em cenários (por exemplo, uma rua; depois uma rua com curva; depois uma rua com uma árvore), até onde o PoC conseguir chegar. Novas fatias entram em nova rodada da Fase 3, conforme o que se aprende. As abordagens e as fatias são registradas no **PoC Canvas** (seções 6 a 8).
- **Épico de MVP ou de Feature:** stories de construção, como fatias verticais da mais simples à mais complexa, cada uma com a hipótese que permite medir, mais spikes, enablers e bugs. Antes, o **MVP Canvas** (épico de MVP) ou o **Feature Canvas** (épico de Feature) é completado (seções 6 a 11): resumo do PoC, abordagem técnica decidida, primeira fatia e fatias seguintes.
- **Detalhamento é da Fase 4** (estado `Elaboration` do card): stories em EARS, templates próprios para spikes, enablers e bugs, e, nos experimentos, entradas de teste, critérios de comparação e resultado esperado, sempre antes de executar.

## Passos da automação

| # | Passo | Produz | Artefato / Card de destino | Confirmação humana |
|---|---|---|---|---|
| 0 | Verificar o **ponto de chegada** (regra acima): se não é conhecido, defini-lo com o humano no prompt e **parar antes das fatias** até a confirmação (spike só por exceção) | Ponto de chegada | PoC Canvas (seção 6) ou MVP Canvas (seção 8); card spike, se houver exceção | sim, o ponto de chegada |
| 1 | Para cada hipótese do épico, perguntar "o que precisa existir ou acontecer para validá-la?" e propor os cards (tipo, hipóteses, título curto) | Lista de cards propostos | proposta | sim, a lista |
| 2 | (PoC) Levantar as abordagens candidatas (Lean Canvas e fontes; se a equipe não sabe um caminho, ver "Abordagens propostas pelo agente") e registrá-las no PoC Canvas com numeração única `A<n>` e origem | Abordagens | PoC Canvas (seção 7) | sim, as abordagens a testar |
| 3 | (PoC, só com ponto de chegada confirmado) Propor as fatias progressivas do PoC, derivadas do ponto de chegada (pergunta de passa ou falha de cada uma, hipóteses a que contribui) e registrá-las no PoC Canvas | Fatias | PoC Canvas (seção 8) | sim, a lista de fatias |
| 4 | Criar spikes e enablers necessários | Cards | card spike, card enabler | sim |
| 5 | Criar os experimentos (um por fatia do PoC) | Cards `experiment` | card experiment | sim |
| 6 | (MVP ou Feature) Completar o MVP Canvas (épico de MVP) ou o Feature Canvas (épico de Feature) com a abordagem decidida no PoC | Seções 6 a 11 | MVP Canvas ou Feature Canvas | sim, antes de confirmar |
| 7 | (MVP ou Feature) Escrever as stories de construção como fatias verticais, cada uma com a hipótese que permite medir | Cards story | card story | sim |
| 8 | Marcar `blocked` os cards que dependem de algo ainda não decidido | Labels | cards | não |

## Regras
- Todo card carrega `hipoteses` (≥ 1) e o épico pai, exceto `enabler` e `bug`, que apontam o card que habilitam ou afetam. Hipótese medida pelo conjunto do épico, sem card próprio (por exemplo, o prazo do PoC), fica registrada no Canvas com o motivo.
- **Fatia só com ponto de chegada confirmado:** sem ele, só enablers e, se houver, o spike que o produz.
- **Fatia vertical:** atravessa todas as camadas, rapidamente testável, cabe em um sprint, deixa a solução utilizável e mede algo. Cada componente é real, ainda que na forma mais simples: uma resposta pronta, escrita à mão, para uma pergunta fixa não é fatia vertical, porque não exercita nenhuma camada real. Fatia que não cabe no sprint ou não é testável logo é dividida.
- A primeira fatia é a menor possível, com cada componente na forma mais simples; as seguintes aumentam em complexidade e em cenários. Feature é extensão da solução já validada.
- **PoC:** alternativas para a mesma hipótese compartilham as mesmas entradas de teste e os mesmos critérios de comparação, definidos antes de executar (na elaboração, Fase 4).
- Resposta "Não sabe" do Lean Canvas mantém a hipótese de factibilidade no nível 0 (PoC necessário); "Sabe", com base concreta, permite dispensar o PoC, por decisão humana (`1-discovery.md`).

## Abordagens propostas pelo agente
Quando o Lean Canvas responde "Não sabe" ou "em parte" para a implementação, ou há menos de duas abordagens candidatas para a hipótese, a skill aciona o agente `proponente-de-abordagens` (somente leitura, com pesquisa na web). Regras:
- A proposta do agente é **nível 0**: sugestão, não evidência. Entra no PoC Canvas com `origem = proposta_agente` e a base citada (URL e data, ou "conhecimento geral, não verificado"). Abordagens do Lean Canvas ou das fontes têm `origem = fonte` (com `F-nnn`); as definidas pelo humano, `origem = decisao_humana`.
- **Numeração única `A<n>`** para todas as abordagens (as das fontes e as do agente), para não haver ambiguidade na decisão.
- **O humano lê antes de decidir:** a skill grava o relatório do agente como artefato **Propostas de abordagens** (`Rascunho`), um por épico, e só depois o humano o lê e decide, na seção "Decisão do humano". A apresentação no prompt, sem o artefato, não basta. Nenhuma fatia do PoC é criada para uma proposta do agente antes dessa decisão registrada. A skill nunca decide.
- **Privacidade:** o agente não envia ao exterior o nome do projeto, de pessoas, de clientes nem texto das fontes; as consultas são genéricas, no nível da técnica.
- O agente só devolve texto; quem grava o artefato de propostas, o PoC Canvas e os cards é a skill.

## Estados e tipos de card
Definidos em `schemas/card.md` e `schemas/epico.md`, e **operados na Fase 4**:
- **Épico:** `Backlog` → `Elaboration` → `Implementation` → `Closed`.
- **Cards que não são épicos:** `Backlog`, `Elaboration`, `Plan`, `Ready for Implementation`, `Implementation`, `Testing`, `Closed`.
- **Tipos** (um template por tipo, `templates/cards/`): `story`, `experiment`, `spike`, `enabler`, `bug`. **PoC** é uma label de `experiment` (a testar inicialmente; há experimentos que não tentam provar um conceito).
- **Pausa e descarte:** label `blocked` marca card pausado, sem mudar o estado; descartado vai a `Closed`, com a evidência da falha na Lista.

## Artefatos
- PoC Canvas: `templates/artefatos/poc-canvas.md` (`schemas/poc-canvas.md`), criado na Fase 2 e completado aqui nas seções 6 a 8 (ponto de chegada, abordagens e fatias); os resultados e a decisão são da Fase 4.
- MVP Canvas: `templates/artefatos/mvp-canvas.md`, criado na Fase 2 e completado aqui nas seções 6 a 11. Um só documento; o Histórico registra as versões, e completá-lo não desmarca a linha da Fase 2: a linha da Fase 3 é marcada por um humano (ADR 0043).
- Propostas de abordagens: `templates/artefatos/propostas-abordagens.md`, gravado antes das fatias quando o agente é acionado.

## Cards
`templates/cards/story-fatia-vertical.md`, `experiment.md`, `spike.md`, `enabler.md`, `bug.md`. Campos comuns em `schemas/card.md`; específicos de cada tipo nos templates.

## Validações
- Nenhum card criado por esta fase pertence a épico fora de `Elaboration`, e todo card nasce em `Backlog`.
- Todo card tem tipo válido, épico pai existente e `hipoteses` existentes e do épico (exceto `enabler` e `bug`).
- Toda hipótese do épico em `Elaboration` tem ao menos um card que a valida, ou motivo registrado (por exemplo, "construção em outro ciclo" ou "medida pela conclusão do épico").
- **Ponto de chegada:** fatia (experimento ou story) só existe com o ponto de chegada confirmado; cada fatia aponta para o elemento que cobre e a última coincide com ele; fatia criada antes disso é inválida.
- **Épico de PoC:** o PoC Canvas registra as abordagens (numeração única `A<n>`, origem e decisão) e as fatias; cada experimento é uma fatia vertical com pergunta de passa ou falha, hipóteses e a abordagem; a primeira fatia é a mais simples. Proposta do agente só é testada com decisão do humano registrada.
- **Épico de MVP ou de Feature:** cada story é fatia vertical, com a hipótese que permite medir, e `blocked` se depende de algo ainda não decidido; seções 6 a 11 do MVP Canvas (MVP) ou do Feature Canvas (Feature) só com a abordagem decidida no PoC (ou dispensa com motivo).
- Nenhuma hipótese ficou `Validada` ou `Refutada` por obra desta fase.

## Critério de conclusão
Cada hipótese de cada épico em `Elaboration` tem ao menos um card em `Backlog` que a valida (ou motivo registrado), e os cards são fatias verticais com a hipótese que medem. No épico de PoC, as abordagens e as fatias estão registradas no PoC Canvas. Verificável pelo validador de fase.

## Pontos de confirmação humana
A lista de cards propostos; as abordagens a testar e as fatias do PoC; o MVP Canvas; as stories; a passagem de estado de qualquer card ou épico (sempre humana).

## Em aberto
- Prefixos dos IDs dos cards (`config/local.yml`).
- Workflow e campos no Jira (`config/atlassian.yml`).
