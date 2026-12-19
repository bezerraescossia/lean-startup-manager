# Spec: Fase 1: Discovery

Fonte humana: METHODOLOGY.md, seção "Fase 1: Discovery". Regras de nível: `transversal/niveis-de-evidencia.md`.

**Objetivo:** partir da página de enquadramento (Fase 0) e chegar a uma lista de hipóteses classificadas, priorizadas e relacionadas.

## Entradas
- Página de enquadramento do projeto (artefato), com stakeholders e decisor.
- `projects/<slug>/project.yml` (backends escolhidos e ponteiros; ver ADR 0004).
- Opcional: fontes em `projects/<slug>/fontes/` (documentos, transcrições, notas; ADR 0005), usadas quando o Formulário Canvas é derivado em vez de entrevistado.

## Passos da automação

Convenção: "Artefato de destino" é sempre o nome de um template em `templates/artefatos/`. O backend (Confluence ou local)
vem do `project.yml` e não aparece nas specs. O que fica dentro do artefato (seção ou campo) é descrito em "Produz".

| # | Passo | Produz | Artefato de destino | Confirmação humana |
|---|---|---|---|---|
| 1 | Montar o formulário para cada stakeholder, cobrindo os 9 blocos. Preencher por entrevista ou a partir das fontes (ver regras de derivação) | Perguntas por bloco e respostas | Formulário Canvas | não; a confirmação humana vem no passo 2 |
| 2 | Consolidar as respostas nos 9 blocos (alternativas sob problema, early adopters sob segmento) | Blocos preenchidos | Lean Canvas | sim, antes de publicar |
| 3 | Revisão externa do Canvas (produto próprio) | Seção "Revisão externa" com questionamentos e respostas | Lean Canvas | sim, a revisão é humana |
| 4 | Classificar cada sentença do Canvas por tipo (ver "Tipos de sentença") e, entre as afirmações sobre o mundo, separar fato (nível 2) de hipótese, sem marcar o Canvas | Tabela de classificação (sentença, tipo) e, para as afirmações sobre o mundo, as evidências nível 2 dos fatos (data e contexto), confirmadas pelo usuário e levadas ao passo 5 | Lista de hipóteses (gravada no passo 5) | sim |
| 5 | Redigir cada hipótese no formato "Acreditamos que X. Saberemos que estamos certos se Y, medido por Z, até D." com critério de sucesso e de falha | Hipóteses com ID | Lista de hipóteses | sim |
| 6 | Classificar (classe única; quebrar compostas) | Campo `classe` | Lista de hipóteses | não, mas revisável |
| 7 | Atribuir importância (alta/baixa; herança por dependência) | Campo `importancia` | Lista de hipóteses | sim |
| 8 | Registrar dependências | Campo `depende_de` | Lista de hipóteses | não |
| 9 | Posicionar na matriz evidência x importância (seção gerada no topo da Lista) | Seção "Matriz de evidência x importância" | Lista de hipóteses | não |

## Derivação a partir de fontes
- Cada resposta derivada cita o ID da fonte e o trecho (`F-<nnn>`, página ou minuto).
- O campo "Base" é classificado pelo que a fonte mostra (opinião, relato ou comportamento observado), não por quão assertivo é o texto.
- Sem suporte nas fontes, a resposta fica "sem resposta". A automação não completa lacunas.
- Fontes conflitantes: registrar as duas respostas com suas fontes e não escolher.
- Não há marcação de origem. O formulário só vira Canvas depois da confirmação humana (passo 2).

## Revisão externa simulada
Exceção para pilotos e testes da metodologia, **com autorização explícita do usuário, registrada no Histórico do Canvas**. Um agente independente, que lê só o Canvas, gera os questionamentos; o revisor consta como "simulado (agente de IA, não é uma pessoa)". As respostas vêm só do que o Canvas, o Enquadramento e as fontes sustentam; o resto fica "sem resposta". Nunca é apresentada como revisão real, e cumpre o portão do passo 3 apenas nesse caso.

## Solução no Canvas: o quê, não o como
O bloco Solução do Lean Canvas descreve **capacidades observáveis** (o que o produto faz para quem), não o mecanismo. O "como" que as fontes trazem (arquitetura, ferramentas, fluxos) fica no Formulário Canvas, como abordagens candidatas ainda não decididas. Elas alimentam a etapa de PoC (Fase 3), em que cada abordagem vira um PoC com critério de comparação definido antes. Razão: se o Canvas crava o como, a abordagem já foi escolhida e o PoC deixa de ser um experimento; e o MVP Canvas deixa a abordagem técnica em branco até os PoCs.

## Tipos de sentença do Canvas
Cada sentença do Canvas é de um destes tipos (pelo que ela **é**, não pelo nível de evidência). **Só a afirmação sobre o mundo vai para a Lista.**

| Tipo | O que é | Vai para a Lista? | Onde vive |
|---|---|---|---|
| Afirmação sobre o mundo | Algo que pode ser falso. Fato (nível 2) ou hipótese (nível 0 ou 1) | **Sim** | Lista de hipóteses |
| Decisão | O que se escolheu fazer: estratégia, escopo, canal. Não é verdadeira nem falsa; o que se testa é o resultado dela | Não | Canvas; escopo no MVP Canvas |
| Restrição | Limite dado de fora: tempo, orçamento, licença, ambiente. O que se testa é se a solução **cabe** nela | Não | Enquadramento (restrições) |
| Objetivo | Resultado desejado | Não | Canvas |
| Contexto | Estado do próprio projeto | Não | Canvas |
| Lacuna | "Sem resposta" ou "não sabe": algo a preencher, não afirmação | Não | Canvas ("sem resposta") e riscos |

Regras:
- A classificação é apresentada ao usuário e confirmada. Em dúvida entre afirmação sobre o mundo e outro tipo, perguntar.
- A sentença que mistura tipos é quebrada (por exemplo, "queremos X e X funciona" é objetivo mais afirmação).
- O Canvas não é marcado. Nada some: um item da Lista que se mostrar não-hipótese é retirado conforme `schemas/hipotese.md` ("Itens retirados").
- Origem: ADR 0011 (alterou a definição de hipótese da METHODOLOGY.md).

## Domínio técnico: a equipe sabe como implementar? (insumo do PoC)
O Formulário Canvas pergunta, no bloco Solução, se a equipe já sabe como implementar a solução e com base em quê. A resposta é uma **declaração** (nível 0 ou 1, nunca nível 2: não é comportamento observado) e não entra no Canvas como marca. Ela serve para as hipóteses de factibilidade técnica:
- "Não sabemos" ou "em parte": a hipótese de factibilidade fica no nível 0, e na Fase 2 vai a um épico de PoC (do MVP ou da Feature).
- "Sabemos", com base concreta (já entregou algo equivalente, referência sólida): pode ser registrada como evidência de nível 1 no item da Lista. Se o nível 1 for sólido, a metodologia permite dispensar o PoC (METHODOLOGY.md, Fase 3: MVP, etapa de PoC); a decisão é humana.
- Sem resposta: perguntar à equipe, nunca presumir.
O que a equipe cogita como "como" vai para as abordagens candidatas do Formulário; as abordagens bem definidas a testar são traçadas no momento da Fase 3, uma por PoC.

## Artefatos
- Formulário Canvas: `templates/artefatos/formulario-canvas.md`
- Lean Canvas: `templates/artefatos/lean-canvas.md`
- Lista de hipóteses (fonte das hipóteses): `templates/artefatos/lista-hipoteses.md`
- A matriz de evidência x importância é uma seção gerada da Lista de hipóteses (ADR 0009), não um artefato separado.

## Cards
Nenhum. Esta fase só produz artefatos. Os cards nascem nas Fases 2 e 3 e referenciam os IDs das hipóteses.

## Validações
- Só afirmações sobre o mundo estão na Lista: nenhuma hipótese é decisão, restrição, objetivo, contexto ou lacuna.
- Toda hipótese passa em `schemas/hipotese.md`.
- Toda evidência, dentro dos itens da lista, passa em `schemas/evidencia.md`.
- Nenhuma hipótese composta (uma classe por hipótese).
- Dependências sem ciclo.
- Hipótese que é premissa de outra de importância alta tem importância alta.

## Critério de conclusão
Cada hipótese tem classe, importância, nível de evidência, critério de sucesso e de falha, e dependências. Verificável pelo validador de fase.

## Regras contínuas (Discovery contínuo)
- Mapa revisto ao fim de cada sprint (duração fixa do Enquadramento): skill `revisar-mapa`.
- Nível 1 só reclassifica importância ou confiança; nunca transforma a hipótese em fato.
- Nível 2 transforma a hipótese em fato (ou a refuta), desde que respeite critérios definidos de antemão.
- Premissa refutada: dependentes voltam para "Em revisão", sem descarte.
- Evidência nível 2 perde o status se o contexto mudou (segmento, mercado, versão).

## Em aberto
- Perguntas adicionais do formulário conforme o tipo de projeto (ver `templates/artefatos/formulario-canvas.md`).

Decididos em ADR 0007: formato da lista de hipóteses, sem `Descartada`, matriz só em tabela, respostas brutas como fontes.
