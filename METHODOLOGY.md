---
title: Lean Startup
id: 1797595808
description: Metodologia de projetos para startups enxutas
author: Rafael B. Escóssia
created at: 2026-12-18
tags: []
---

## Visão geral

Esta metodologia organiza o trabalho de validação de ideias em seis fases: **Enquadramento** (Fase 0), **Discovery** (Fase 1), **Épicos** (Fase 2), **Stories** (Fase 3), **Execução** (Fase 4) e **Decisão** (Fase 5). Vale para produtos próprios e para projetos com startups. O Discovery é contínuo e corre em paralelo à entrega (*dual-track agile*), e não é uma etapa que se faz uma única vez.

### Fluxo

```mermaid
flowchart TD
    F0["Fase 0: Enquadramento<br/>projeto, stakeholders, decisor, orçamento"]
    F1["Fase 1: Discovery<br/>Lean Canvas → hipóteses<br/>classificar, priorizar, relacionar, rotear"]
    F2["Fase 2: Épicos<br/>PoC, MVP e Features"]
    F3["Fase 3: Stories<br/>criar os cards dos épicos em Elaboration"]
    F4["Fase 4: Execução<br/>1. épico de PoC<br/>2. construção e medição (MVP e Features)"]
    F5{"Fase 5: Decisão<br/>decisor"}
    INICIO(["Início"])
    FIM(["Projeto encerrado"])

    INICIO --> F0
    F0 --> F1
    F1 --> F2
    F2 --> F3
    F3 --> F4
    F4 --> F5
    F4 -.->|"abordagem decidida:<br/>nova onda de stories"| F3
    F5 -->|"ajustar"| F2
    F5 -->|"pivotar"| F1
    F5 -->|"encerrar"| FIM

    DT["Discovery contínuo (paralelo, a partir da Fase 1)<br/>entrevistas, workshops, protótipos, mocks etc.<br/>revisão do mapa a cada 2 a 4 semanas"]
    F1 -.->|"após o Canvas, abre a trilha contínua"| DT
    DT -.->|"nível 1: reclassifica importância<br/>nível 2: valida a hipótese"| F1
    F4 -.->|"evidência nível 2"| F1

    F4 -.->|"nenhum PoC passou,<br/>hipótese de importância alta falhou<br/>ou orçamento do ciclo acabou"| F5

    classDef inicio fill:#d4edda,stroke:#2e7d32,stroke-width:2px,color:#0f172a
    classDef principal fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    classDef paralelo fill:none,stroke:#f9a825,stroke-width:2px,stroke-dasharray: 6 4
    class F0,F1,F2,F3,F4,F5 principal
    class INICIO inicio
    class DT paralelo
```

### Artefatos

| Artefato | Nasce na | O que contém |
|---|---|---|
| Página de enquadramento | Fase 0 | Nome e objetivo, tipo de projeto, stakeholders, decisor, orçamento por ciclo, limites de duração do MVP, duração fixa do sprint e restrições. |
| Lean Canvas | Fase 1 | Os nove blocos do produto, com alternativas existentes e early adopters como subitens. |
| Lista de hipóteses | Fase 1, revista a cada sprint | Inclui, no topo, a matriz de evidência versus importância (*assumption mapping*), que posiciona cada item e apoia a priorização. Cada hipótese no formato "Acreditamos que X…", com classe, importância, nível de evidência, critérios de sucesso e de falha, dependências, status e destino de roteamento (PoC, MVP, Feature ou Discovery contínuo). Os fatos (evidência de nível 2) também ficam na lista, e cada item guarda as evidências que sustentam seu nível, com método, data e contexto. |
| PoC Canvas | Fase 2 (criação), Fase 3 (abordagem e fatias), Fase 4 (resultado e decisão) | Resumo do épico de PoC e do que ele destrava (o MVP ou a Feature): hipóteses de factibilidade que valida, critérios de sucesso e de falha, escopo, duração, riscos, as abordagens testadas, as fatias do PoC, os resultados e a abordagem escolhida, com o motivo. |
| MVP Canvas | Fase 2 (criação), Fase 3 (completado) | Resumo do épico de MVP: hipóteses que valida, critérios de sucesso e de falha, escopo, o que fica de fora, duração, orçamento, riscos e, depois do PoC, a abordagem técnica escolhida e a primeira fatia vertical. |
| Feature Canvas | Fase 2 (criação), Fase 3 (completado) | Resumo do épico de Feature, um por Feature: hipóteses que valida, critérios de sucesso e de falha, a funcionalidade que cobre, o que fica de fora, duração, riscos e, depois do PoC da Feature, a abordagem técnica escolhida e a primeira fatia vertical. |
| Épicos | Fase 2 | Épicos de PoC, de MVP e de Feature, cada um com a lista de hipóteses que valida. O épico de PoC referencia o MVP ou a Feature que ele destrava. |
| Stories (fatias verticais) | Fase 3 (criação), Fase 4 (execução) | Fatias do MVP e das Features, cada uma apontando para a hipótese que permite medir. Os experimentos do PoC também são fatias progressivas. |
| Registro de decisão | Fase 5 | Resultado de cada hipótese do ciclo (passou ou falhou), a decisão do decisor (pivotar, ajustar ou encerrar) e o orçamento do próximo ciclo. |
| Retrospectiva do método | Após os três primeiros projetos | Os três indicadores do método e os ajustes ao processo. |

### Fora do escopo

Esta metodologia **não** cobre:

- Engenharia depois do MVP validado (escala e operação).
- Vendas e marketing.
- Gestão financeira além do orçamento por ciclo definido na Fase 0.

### Glossário

- **Tipos de sentença do Lean Canvas**: cada sentença do Canvas é de um destes tipos: afirmação sobre o mundo (algo que pode ser falso; vira fato ou hipótese), decisão (estratégia, escopo, canal), restrição (limite dado de fora: tempo, orçamento, licença, ambiente), objetivo (resultado desejado), contexto (estado do próprio projeto) ou lacuna ("sem resposta", "não sabe"). **Só a afirmação sobre o mundo vai para a lista de hipóteses.**
- **Fato**: afirmação sobre o mundo com evidência de nível 2. Fica na lista de hipóteses, com nível de evidência 2.
- **Hipótese**: afirmação sobre o mundo que não tem evidência de nível 2. Toda hipótese é falsificável e segue o formato: *"Acreditamos que X. Saberemos que estamos certos se Y, medido por Z, até a data D."*
- **Evidência**: dado que sustenta ou refuta uma hipótese, em três níveis:
  - **Nível 0**: opinião (de stakeholder, do time). Continua sendo hipótese.
  - **Nível 1**: o que as pessoas dizem ou opinam de forma estruturada (entrevistas, pesquisas, workshops). Evidência fraca. Continua sendo hipótese.
  - **Nível 2**: comportamento observado (MVP, PoCs, dados de uso e também protótipos ou mocks, quando medem o que as pessoas fazem e não o que dizem). Evidência forte. Só ela transforma uma hipótese em fato (ou a refuta).
  - O nível depende **do que é observado**, e não do método usado. Um mesmo método pode produzir níveis diferentes: um protótipo mostrado para opinião é nível 1, e o mesmo protótipo com uso medido (por exemplo, cliques, cadastros ou pré-pedidos) é nível 2.
- **Classe da hipótese**: desejabilidade ("alguém quer isso?"), adoção ("vai usar de verdade, no fluxo real?"), viabilidade ("o negócio fecha a conta?") e factibilidade técnica ("conseguimos construir?"). Cada hipótese tem uma única classe primária. Hipótese composta é quebrada em duas.
- **Importância**: o quanto o projeto depende da hipótese, em duas faixas. É **alta** se, caso a hipótese seja falsa, o projeto cai ou muda de direção, e **baixa** caso contrário. Uma hipótese que é premissa de outra de importância alta herda a importância alta.
- **Épico**: agrupamento de trabalho que valida um conjunto de hipóteses. Há três tipos: de **PoC**, de **MVP** e de **Feature**. O épico de PoC referencia o épico (MVP ou Feature) que ele destrava.
- **Story**: unidade de trabalho de um épico. O épico registra quais hipóteses está validando, mas as stories não são as hipóteses. Elas são construídas a partir do que é necessário para validá-las.
- **Fatia vertical**: story que atravessa todas as camadas da solução (interface, lógica, dados, integrações) com cada componente real, ainda que em sua forma mais simples, e entrega um comportamento completo. Deve ser rapidamente testável e caber dentro de um sprint. A alternativa, dividir por camada técnica, não produz nada que se possa observar ou medir.
- **PoC (*Proof of Concept*)**: trabalho técnico curto que testa se uma abordagem de solução é factível. É um épico próprio, **de PoC**, que referencia o épico que ele destrava (o "PoC do MVP" ou o "PoC da Feature X"). Seus cards são experimentos, em fatias verticais progressivas. Pode haver mais de uma abordagem para a mesma hipótese, cada uma testada por experimentos próprios.
- **PoC Canvas**: documento que resume o épico de PoC (hipóteses, critérios, escopo, duração, riscos, abordagens, fatias, resultados e decisão da abordagem). Um só documento, criado na Fase 2 e completado nas Fases 3 e 4. O histórico registra as versões.
- **MVP Canvas**: documento de uma página que resume o épico de MVP. É um só documento: criado na Fase 2 e completado na Fase 3, depois do PoC. O histórico do documento registra as versões.
- **Feature Canvas**: o mesmo, para cada épico de Feature (um por Feature, nomeada no Enquadramento). Criado na Fase 2 e completado na Fase 3, depois do PoC da Feature, se há (ADR 0031).
- **Sprint**: período fixo, definido e confirmado por projeto na Fase 0 (Enquadramento), nunca estimado pela automação. É a cadência de revisão do mapa de hipóteses, e cada fatia vertical precisa caber em um sprint.
- **Ciclo**: período orçado que termina na Fase 5. Cada ciclo executa um tipo de épico: o de PoC, o de MVP (com vários sprints) ou o de uma Feature. O orçamento da Fase 0 é dividido por ciclo, e cada ciclo tem um escopo: PoC, MVP ou uma Feature.
- **Decisor**: pessoa nomeada na Fase 0, com poder de veto, responsável pelas decisões da Fase 5.

---

## Fase 0: Enquadramento

Antes de qualquer Discovery, é preciso definir o projeto: o que está em jogo, quem participa e quem decide. Sem decisor nomeado, a Fase 5 não funciona. Sem limite de tempo ou de dinheiro, a decisão de encerrar nunca chega, porque sempre dá para fazer "mais um experimento".

**Entradas**

- Uma ideia ou um produto existente.

**Atividades**

1. Escrever o nome e o objetivo do projeto.
2. Classificar o tipo: produto próprio ou startup parceira.
3. Listar os stakeholders, com o papel e o interesse de cada um.
4. Nomear o **decisor** do projeto. Deve ser uma pessoa, e não um comitê. Responder: *"quem pode encerrar o projeto?"*
5. Definir o orçamento (tempo e dinheiro) e dividi-lo por ciclo, informando o **escopo de cada ciclo**: PoC, MVP ou Feature (um por ciclo). Os ciclos listados dizem o que se espera do projeto: um projeto só de PoC tem só um ciclo de PoC. O roteamento da Fase 1 e os épicos da Fase 2 obedecem a esse escopo, e o Discovery contínuo está sempre no escopo. A duração máxima de cada épico é, por padrão, a do ciclo, e o humano pode reduzi-la no Canvas dele (ADR 0033).
6. Definir a duração fixa do sprint (cadência de revisão do mapa de hipóteses; toda fatia vertical deve caber nele). Como referência: 1 a 4 semanas, ajustável.
7. Registrar as restrições conhecidas.

**Saídas**

- Uma página de enquadramento com todos os itens acima.

**Critério de conclusão**

- A página existe e o decisor foi nomeado.

---

## Fase 1: Discovery

O primeiro passo de qualquer nova ideia é a etapa de **Discovery**, mesmo em projetos com negócio já validado. O objetivo final dessa etapa é obter uma lista priorizada, classificada, relacionada e roteada de hipóteses.

Tudo começa entrevistando os **stakeholders** da Fase 0 para obter o **Lean Canvas**. O Lean Canvas é um documento que resume o estado atual do produto. Tem nove blocos: problema, segmento de clientes, proposta de valor única, solução, canais, fontes de receita, estrutura de custos, métricas-chave e vantagem competitiva. As alternativas existentes ficam como subitem do problema, e os early adopters como subitem do segmento de clientes.

O Lean Canvas mistura tipos de sentença (afirmações sobre o mundo, decisões, restrições, objetivos, contexto e lacunas). Por isso é necessário um trabalho de extração: classificar cada sentença e, entre as afirmações sobre o mundo, identificar o que tem evidência de nível 2 (fato) e o que não tem (hipótese). Com a lista de hipóteses, é preciso classificá-las, priorizá-las e relacioná-las:

- **Classificar**: cada hipótese recebe uma classe primária (desejabilidade, adoção, viabilidade ou factibilidade técnica).
- **Priorizar**: usar a matriz de evidência versus importância (*assumption mapping*) como ferramenta auxiliar.
- **Relacionar**: criar dependências entre elas. Algumas hipóteses têm outras como premissa.
- **Rotear**: decidir o destino de cada hipótese elegível (PoC, MVP, Feature ou Discovery contínuo), conforme a regra de roteamento abaixo, e agrupar as de Feature por funcionalidade da solução.

![alt text](../.assets/1797595808.1.excalidraw.png)

**Entradas**

- A página de enquadramento (Fase 0).

**Atividades**

1. Entrevistar os stakeholders e preencher os nove blocos do Lean Canvas. Em produto próprio, o Canvas deve ser escrito por quem tem a ideia e revisado por alguém de fora do time do produto, que o questiona antes da extração de hipóteses.
2. Classificar cada sentença do Canvas por tipo e, entre as afirmações sobre o mundo, separar fatos (evidência nível 2) de hipóteses. Registrar, na lista de hipóteses e junto ao item, a data e o contexto de cada evidência de nível 2.
3. Escrever cada hipótese no formato definido no glossário, com critério de sucesso e de falha definidos antes do experimento.
4. Classificar cada hipótese e quebrar as compostas.
5. Posicionar as hipóteses na matriz de evidência versus importância.
6. Registrar as dependências entre hipóteses.
7. Rotear cada hipótese elegível, registrando na lista o destino e o motivo, e agrupar as de Feature por funcionalidade. O humano confirma cada destino.

**Saídas**

- Uma lista de hipóteses classificadas, priorizadas, relacionadas e roteadas.

**Critério de conclusão**

- Cada hipótese tem classe, importância, nível de evidência, critério de sucesso e de falha, e dependências, e cada hipótese elegível tem destino confirmado, com motivo. Toda hipótese de importância alta tem destino de épico, está no Discovery contínuo ou foi marcada fora do escopo, com motivo e confirmação.

**Regra de roteamento** (aplicada nesta fase, passos de roteamento e agrupamento; ADR 0029)

- **Discovery contínuo**: recebe as hipóteses, de qualquer classe e importância, que podem ser validadas por pesquisa, com pessoas (entrevistas, workshops, protótipos, mocks) ou documental (levantamento de alternativas, benchmarks, dados existentes), sem construir o produto. Adoção costuma exigir o uso real do produto e, por isso, tende a ir para o MVP; só vai para cá se um protótipo ou mock puder medir o uso. Não têm épico: seguem na lista de hipóteses, conduzidas em paralelo ao MVP (em geral pela equipe de design) e revistas a cada sprint. A decisão de enviar uma hipótese para cá é humana, com o motivo registrado. As hipóteses de factibilidade técnica de importância alta continuam indo para o épico de PoC.
- **PoC**: recebe as hipóteses de factibilidade técnica com importância alta e evidência insuficiente, ou seja, de nível 0 ou de nível 1 que a equipe julgue insuficiente. Se a evidência de nível 1 for sólida (por exemplo, benchmarks, documentação confiável ou experiência prévia equivalente), a hipótese dispensa o PoC e é validada pela própria construção do MVP. Em ambos os casos, a decisão e o motivo são registrados. Se nenhuma hipótese precisar de PoC, o épico de PoC não existe.
- **MVP**: recebe as hipóteses de desejabilidade, adoção e viabilidade com importância alta e sem dependência aberta, e que precisam do produto construído para serem medidas. O épico de MVP só começa depois que o épico de PoC dele fechou.
- **Feature**: recebe as hipóteses de importância baixa que exigem construção ou medição do produto, e as que dependem de o MVP ter sido validado antes. As hipóteses de factibilidade técnica que caírem aqui têm um épico de PoC da própria Feature, referenciado a ela.

O destino precisa estar no **escopo** dos ciclos (Fase 0): se o tipo do destino natural não tem ciclo correspondente, o item vai para `fora_do_escopo`, com o motivo e o destino natural, e não tem épico. O Discovery contínuo está sempre no escopo. Acrescentar um ciclo reabre os itens `fora_do_escopo`. O destino de cada hipótese (`destino`, o grupo de Feature quando for o caso, e o motivo) é registrado **na própria lista de hipóteses**, e a lista não guarda o ID do épico. O destino é revisto quando a classe, a importância ou o nível do item mudam de modo que altere a condição de uma regra, com nova confirmação humana. "Dependência aberta" é a premissa que está em outro destino (outro grupo) e ainda não foi validada.

**Regras**

- **Negócio já validado**: não há atalho. O Discovery é o mesmo, só fica rápido porque grande parte do Canvas já tem evidência. Evidência de nível 2 perde o status se o contexto mudou (novo segmento, novo mercado, nova versão do produto).
- **Discovery contínuo**: o mapa de hipóteses é revisto ao fim de cada sprint, na duração fixa definida pelo projeto. Nesse intervalo, a equipe pode validar hipóteses e subir o nível de evidência por qualquer meio: entrevistas, workshops, prototipagem, mocks, testes de uso, análise de dados ou outro que fizer sentido. O que vale é o nível de evidência que o resultado atinge:
  - Evidência de **nível 1** só reclassifica a importância ou a confiança em uma hipótese, e nunca a transforma em fato.
  - Evidência de **nível 2** transforma a hipótese em fato (ou a refuta), venha de onde vier (MVP, PoC, protótipo medido ou outro meio), desde que respeite o critério de sucesso e de falha definido de antemão.
  - Todo resultado é registrado na lista de hipóteses, junto ao item, com o método usado, a data, o contexto e o nível alcançado.
- **Premissa refutada**: hipóteses que dependem dela voltam para "em revisão". Não são descartadas.

---

## Fase 2: Épicos

Com a lista de hipóteses classificadas, priorizadas, relacionadas e roteadas (Fase 1), podemos gerar os épicos do projeto. Há três tipos: *Proof of Concept* (PoC), *Minimum Viable Product* (MVP) e *Features* específicas. Um projeto pode ter qualquer combinação deles, e o ciclo pode ser só de PoC. Exceto em ocasiões especiais, deve haver um único épico de MVP, enquanto os épicos de Feature podem ser vários, um para cada funcionalidade da solução.

O **épico de PoC** é separado do MVP e das Features. Ele valida as hipóteses de factibilidade técnica de importância alta e de evidência insuficiente, antes de gastar o orçamento com a construção: a falha técnica é descoberta cedo. Todo épico de PoC **referencia o épico que ele destrava**: o PoC do MVP aponta para o MVP, e o PoC de uma Feature aponta para a Feature. O MVP (ou a Feature) só entra em `Elaboration` depois que o épico de PoC dele fechou com as hipóteses de factibilidade validadas.

Cada épico registra **quais hipóteses está validando**. O trabalho em si, ou seja, as stories, é definido na Fase 3, a partir do que for necessário para validar essas hipóteses.

**Entradas**

- A lista de hipóteses da Fase 1, com o destino de cada hipótese.
- O orçamento e o escopo dos ciclos da Fase 0.

**Atividades**

1. Criar os **épicos** em `Backlog`, na ordem MVP, Features (um por grupo de Feature da lista) e PoC, se houver destino e ciclo correspondentes. A duração máxima é herdada do ciclo.
2. Escrever os **Canvas** de cada épico (PoC Canvas, MVP Canvas, Feature Canvas), com o ID do épico no título do PoC Canvas, registrando neles a duração máxima (herdada do ciclo, ou menor por decisão humana; ADR 0033).

Os destinos vêm da lista de hipóteses (Fase 1); a Fase 2 não roteia. Só se criam os épicos dos tipos que estão no escopo dos ciclos. Hipóteses no Discovery contínuo ou fora do escopo não têm épico.

**PoC Canvas, MVP Canvas e Feature Canvas**

O **PoC Canvas** registra o que o PoC precisa provar. Na Fase 2 ele contém as hipóteses de factibilidade que valida (com classe, importância, métrica e critérios de sucesso e de falha), o escopo (o que entra e o que fica de fora), a duração e o orçamento da Fase 0, os riscos e as dependências abertas, e o épico que o PoC destrava. As abordagens e as fatias entram na Fase 3, e o resultado e a decisão da abordagem na Fase 4.

O **MVP Canvas** é um documento de uma página que registra, antes de qualquer trabalho de construção, o que o MVP precisa provar. Na Fase 2 ele contém:

- As hipóteses que o MVP valida, com a classe e a importância de cada uma.
- A métrica e o critério de sucesso e de falha de cada hipótese.
- O escopo (o que entra) e o que fica de fora.
- A duração e o orçamento, vindos da Fase 0.
- Os riscos e as dependências abertas.

O campo da abordagem técnica fica em branco enquanto o PoC dele não termina, porque só será preenchido a partir da decisão do PoC.

O **Feature Canvas** tem a mesma estrutura do MVP Canvas, para uma única Feature: as hipóteses dela, a funcionalidade da solução que cobre (o que entra e o que fica de fora), a duração e o orçamento do ciclo dela, e os riscos e as dependências abertas, inclusive se depende de o MVP ter sido validado antes.

**Saídas**

- Os épicos, cada um com a lista de hipóteses que deve validar.
- O PoC Canvas, se houver épico de PoC, o MVP Canvas, se houver épico de MVP, e um Feature Canvas por épico de Feature.

**Critério de conclusão**

- Cada destino de épico da lista tem o épico criado, cada épico tem uma duração máxima e os Canvas (de PoC, de MVP e de Feature) foram escritos.

---

## Fase 3: Stories

A Fase 3 **cria os cards**. Ela pega os épicos em `Elaboration` e, para cada um, cria os cards de trabalho necessários para validar as hipóteses dele, todos em `Backlog` (o ponto de partida de qualquer card). Não executa, não mede, não registra resultados e **não detalha** os cards: o detalhamento (a *elaboração*) é da Fase 4. Só épicos em `Elaboration` recebem cards. A passagem de `Backlog` para `Elaboration`, como toda transição de estado, é decisão humana.

As hipóteses geradas na Fase 1 estão relacionadas aos épicos, e o épico guarda a lista das que ele valida. As **stories não são as hipóteses**: são construídas com base no que é necessário para validá-las. Uma hipótese de factibilidade técnica exige um épico de PoC. Já uma hipótese de desejabilidade exige que a solução esteja construída e sendo usada, para que as métricas possam ser medidas. O PoC e o MVP são a validação forte planejada. Em paralelo, o Discovery contínuo produz outras evidências, fracas ou fortes, por meio de entrevistas, workshops, protótipos, mocks e outros métodos: é o *dual-track agile*.

**Épico de PoC.** Quando há pouca evidência de que a solução é tecnicamente factível, a equipe levanta as abordagens possíveis, as registra e decide quais serão testadas. Os cards do épico de PoC são **experimentos em fatias verticais progressivas**: cada fatia atravessa todas as camadas da abordagem, responde a uma pergunta de passa ou falha e aumenta em complexidade e em cenários (por exemplo, uma rua; depois uma rua com curva; depois uma rua com uma árvore), até onde o PoC conseguir chegar. Novas fatias podem ser criadas conforme o que se aprende. Para cada experimento, define-se, antes de executar (na elaboração do card, Fase 4), o critério de comparação (desempenho, custo, qualidade, esforço) e o resultado esperado, no formato de hipótese. Ao fim da execução, a abordagem é escolhida e a decisão e o motivo são registrados no PoC Canvas. Se nenhuma abordagem passar, o projeto vai à Fase 5.

**Construção do MVP.** Com a abordagem escolhida, as stories são **fatias verticais** da solução, e não camadas técnicas. A primeira fatia é a menor possível que atravessa **todas** as camadas da solução, com cada componente presente em sua forma mais simples. As seguintes aumentam em complexidade e em cenários cobertos. Em um assistente RAG, por exemplo, a primeira fatia já inclui documentos, geração de embeddings, armazenamento, recuperação e geração da resposta, mas para um único documento pequeno e uma única pergunta, respondida de ponta a ponta. As próximas ampliam isso: mais documentos, tipos de pergunta diferentes, perguntas sem resposta nos documentos, qualidade da recuperação, e assim por diante. Uma resposta pronta, escrita à mão, para uma pergunta fixa não é uma fatia vertical, porque não exercita nenhuma camada real.

**Ponto de chegada.** Fatiar é partir de um ponto de chegada conhecido (os cenários finais observáveis que fazem o critério de sucesso passar, e os elementos de cada um) e ir de trás para a frente: a última fatia coincide com ele e as anteriores são os caminhos mais simples até ele. Se não dá para listá-lo sem inventar nada, a Fase 3 o define com o humano no prompt (cenários, elementos e dimensões, cada item com fonte ou decisão humana) e só depois, com a confirmação, cria as fatias; um spike que o produza só existe se o humano pedir investigação (ADR 0042). Vale para os experimentos do PoC e para as stories do MVP e das Features.

Toda fatia deve ser **rapidamente testável** e **caber dentro de um sprint**. Se uma fatia não puder ser testada logo ao ser concluída, ou se for grande demais para o sprint, é preciso dividi-la. Cada fatia deixa a solução utilizável e mede algo. Deve estar claro quais validações o MVP precisa responder.

**Construção das Features.** Os épicos de Feature, que reúnem as hipóteses de menor importância ou que dependem de o MVP ter sido validado, seguem **a mesma metodologia do MVP**. Suas stories também são fatias verticais, rapidamente testáveis e dentro de um sprint, cada uma apontando para a hipótese da Feature que ela permite medir. Cada Feature é uma extensão da solução já validada: a primeira fatia atravessa todas as camadas da Feature, usando o que o MVP já construiu, e as seguintes aumentam em complexidade e em cenários. Uma Feature só começa depois que as hipóteses das quais ela depende foram validadas. Se uma Feature tiver hipóteses de factibilidade técnica, ela tem o seu próprio épico de PoC, que referencia a Feature.

**Entradas**

- Os épicos da Fase 2 em `Elaboration`.
- O PoC Canvas, o MVP Canvas ou o Feature Canvas do épico, conforme o tipo.

**Atividades**

1. Para cada hipótese do épico, perguntar: *"o que precisa existir ou acontecer para validá-la?"* Os cards nascem da resposta, de um dos tipos: `story`, `experiment`, `spike`, `enabler` ou `bug`. Todos em `Backlog`, com título, tipo e hipóteses, sem o detalhamento da Fase 4.
2. **Épico de PoC:** levantar as abordagens possíveis, decidir quais serão testadas, registrá-las no PoC Canvas e criar os experimentos como fatias verticais progressivas, com as primeiras fatias definidas. Spikes e enablers, se necessários.
3. **Épico de MVP ou de Feature**, depois que o épico de PoC dele fechou (ou se não há PoC): completar o **MVP Canvas** (épico de MVP) ou o **Feature Canvas** (épico de Feature) com a abordagem técnica decidida no PoC e a primeira fatia vertical, e criar as stories de construção como fatias verticais, da mais simples para a mais complexa, cada uma apontando para a hipótese que permite medir.
4. Rodar de novo, no mesmo épico, quando surgirem novas fatias.

**Definição de pronto**

- **Card criado:** em `Backlog`, com tipo, título, hipóteses (ou o card que habilita ou afeta) e o épico pai. O detalhamento é feito na Fase 4.
- **Experimento do PoC:** é uma fatia vertical da abordagem escolhida, com a pergunta que responde e a hipótese que contribui para validar.
- **Story de construção (MVP ou Feature):** deve ser uma fatia vertical, rapidamente testável e caber dentro de um sprint, apontar para uma hipótese e deixar a solução utilizável. Story sem hipótese fica fora do escopo do épico.

**Critério de conclusão**

- Cada hipótese de cada épico em `Elaboration` tem ao menos um card em `Backlog` que a valida (ou um motivo registrado), e os cards são fatias verticais com a hipótese que medem. Em um épico de PoC, as abordagens e as fatias estão registradas no PoC Canvas.

---

## Fase 4: Execução

A Fase 4 **trabalha os cards** criados na Fase 3, conforme o estado em que um humano os colocou, como no *spec-kit*: em `Elaboration`, detalha o card (equivalente ao *specify*); em `Plan`, faz o plano de execução com as tasks passo a passo; em `Implementation`, executa. O time executa o trabalho; a automação ajuda a cada estado. Toda transição de estado é decisão humana.

Por ora, a automação da Fase 4 está definida só para o card do tipo `spike` (ADR 0035); os demais tipos serão definidos um a um. As tasks do plano são subtarefas (estados `Backlog`, `UAT` e `Closed`), todas executadas e movidas pela automação. Quando precisa de decisão humana (dúvida, inconsistência, decisão ou confirmação), a automação para no passo, mantém a subtarefa em `Backlog` e comenta a pendência no card pai; o responsável do card pai responde em comentário, e a confirmação do resultado para `Closed` também vem desse comentário (ADRs 0039 e 0040). A automação executa o plano inteiro de uma vez, registra o resultado de cada subtarefa em comentário nela e para ao final ou na primeira pendência; a subtarefa cuja saída a automação verifica, sem pendência, vai direto a `Closed`; só a marcada com revisão humana vai a `UAT`, e então o final do plano traz uma única confirmação no card pai (ADRs 0041 e 0047). Na última task, a automação preenche o campo Resultado do card: no spike, a resposta à pergunta; no card que gera código, o commit, que a automação cria no repositório do componente sem fazer push (ADR 0048).

**Estados dos cards que não são épicos:** `Backlog`, `Elaboration`, `Plan`, `Ready for Implementation` (buffer em que o time vê os cards disponíveis), `Implementation`, `Testing` e `Closed`. O épico tem `Backlog`, `Elaboration` (preparado, com os cards criados), `Implementation` (cards em trabalho) e `Closed` (todos os cards concluídos, ou épico descartado com a evidência da falha registrada). O épico de MVP ou de Feature que depende de um PoC só entra em `Elaboration` depois que o épico de PoC fechou.

**Entradas**

- Os cards da Fase 3, no estado em que o humano os colocou.
- O PoC Canvas, com as abordagens e as fatias.

**Atividades**

1. Detalhar, planejar e executar cada card, conforme o estado.
2. Elaborar cada card antes de executá-lo (stories em EARS, templates próprios para spikes, enablers e bugs; nos experimentos do PoC, o critério de comparação e o resultado esperado). Executar os experimentos do PoC e comparar as abordagens pelos critérios definidos antes. Registrar o resultado de cada um, o nível de evidência e a hipótese afetada no PoC Canvas e na Lista. Escolher a abordagem e registrar o motivo.
3. Se nenhuma abordagem passar no MVP, interromper a construção e ir direto à Fase 5, sem esgotar o orçamento do ciclo. Se for em uma Feature, a falha é local: registrar o resultado na lista de hipóteses e pausar a Feature (label `blocked`) ou descartá-la (`Closed`).
4. Executar as stories, medir e registrar os resultados na lista de hipóteses, com o método usado, a data, o contexto e o nível de evidência.
5. Quando a abordagem estiver escolhida e o épico de PoC fechado, voltar à Fase 3 para o épico que ele destrava (MVP ou Feature).

**Definição de pronto**

- **Experimento do PoC**: pronto quando o resultado, o nível de evidência e a hipótese afetada estão registrados e, se houver abordagens alternativas, a escolha e o motivo estão documentados no PoC Canvas.

**Critério de conclusão**

- Cada épico (PoC, MVP ou Feature) tem os resultados registrados para cada hipótese que se propôs a validar.

---

## Fase 5: Decisão

O ciclo só fecha quando alguém decide o que fazer com os resultados. Esta fase é do **decisor** nomeado na Fase 0.

**Quando é obrigatória**

- Quando o orçamento do ciclo acaba, mesmo que haja hipóteses abertas.
- Quando uma hipótese de importância alta falha, inclusive quando nenhuma abordagem do épico de PoC passa.

**Falha em Feature.** A falha de uma hipótese em um épico de Feature, ou do épico de PoC de uma Feature, é tratada localmente: o resultado é registrado, a Feature é pausada ou descartada e o decisor vê isso no próximo registro de decisão. A Fase 5 só é obrigatória se uma hipótese de importância alta depender dessa Feature.

**Atividades**

1. Apresentar ao decisor a lista de hipóteses do ciclo, com o resultado de cada uma (passou ou falhou). Nunca uma nota agregada.
2. Aplicar a regra do MVP: todas as hipóteses de importância alta precisam passar para o projeto seguir. As demais não bloqueiam e viram insumo para a decisão.
3. O decisor escolhe: **pivotar**, **ajustar** ou **encerrar**.
4. Registrar a decisão. Se o projeto continuar, voltar à Fase 2 em caso de **ajuste** ou à Fase 1 em caso de **pivô**, revisando o mapa de hipóteses.

**Critério de conclusão**

- A decisão foi registrada e o orçamento do próximo ciclo, se houver, foi definido.

---

## Retrospectiva do método

Esta metodologia também é uma hipótese. Para evitar que vire um ritual que ninguém avalia, acompanhe no máximo estes três indicadores:

1. Quantas hipóteses chegaram ao nível 2 por ciclo.
2. Quanto tempo se passou entre uma hipótese ser levantada e ser validada.
3. Quantos projetos chegaram à Fase 5 com uma decisão clara.

Revisar o processo após os três primeiros projetos.
