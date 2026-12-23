# Schema: Card (não épico)

Campos comuns dos cards de trabalho da Fase 3: `story`, `experiment`, `spike`, `enabler`, `bug`. O épico tem `schemas/epico.md`. Campos específicos de cada tipo estão nos templates (`templates/cards/`). Specs: `specs/3-stories.md` (criação) e `specs/4-execucao.md` (operação por estado).

| Campo | Tipo | Obrigatório | Regra |
|---|---|---|---|
| `id` | texto | sim | Prefixo por tipo (`config/local.yml`); no Jira, a chave do issue. |
| `tipo` | enum | sim | `story` \| `experiment` \| `spike` \| `enabler` \| `bug` \| `task` (subtarefa do `Plan`, ADR 0038) |
| `titulo` | texto | sim | |
| `epico` | ID | sim | Épico pai (`E-<nnn>`), que deve estar em `Elaboration` na criação. |
| `status` | enum | sim | `Backlog` \| `Elaboration` \| `Plan` \| `Ready for Implementation` \| `Implementation` \| `Testing` \| `Closed`. Inicial: `Backlog`. |
| `hipoteses[]` | lista de IDs | sim, exceto `enabler` e `bug` | `H-<nnn>` do épico que o card valida ou permite medir. |
| `labels[]` | lista | não | `blocked` (pausado; estado não muda); `PoC` (só em `experiment`, a testar). |
| `ciclo` | inteiro | sim | Ciclo do épico. |
| `depende_de[]` | lista de IDs | não | Outros cards; sem ciclos. |
| `produz` | enum | só em `spike`, opcional | `ponto_de_chegada`: o spike que produz o ponto de chegada exigido para fatiar, só por exceção, quando o humano pede investigação (`specs/3-stories.md`, ADR 0042). |
| `habilita` / `afeta` | ID | `enabler` / `bug` | Card que o enabler habilita ou o bug afeta (no lugar de `hipoteses`). |
| `saida_esperada`, `criterio_de_fechamento`, `fontes[]` | texto, texto, lista de referências | `spike`, a partir de `Elaboration` | Preenchidos na elaboração (`templates/cards/spike.md`). |
| `componente` | texto | só se o `project.yml` declara `codigo` e o card escreve código | `nome` de um item de `codigo` do `project.yml` onde o card atua (ADR 0044). Sem ele, a Fase 4 pergunta ao humano em vez de escolher. |
| `o_que_habilita`, `pronto_quando`, `restricoes` | texto, texto verificável, texto | `enabler`, a partir de `Elaboration` | Preenchidos na elaboração (`templates/cards/enabler.md`); o que não tem suporte fica "a definir". |
| `timebox` | duração e pessoas | não | Opcional, preenchido pelo humano no card (ADR 0037); a automação não o pergunta nem o preenche. |
| `resultado` | texto | sim para fechar o card (ADR 0048) | Campo "Resultado" do card (backend local: seção "Resultado"), preenchido pela automação na última task do plano, antes do `Closed`. **Spike:** a resposta à `pergunta`, com a base (achados, fonte, nível). **Card que gera código:** o commit (hash, `componente`, `remoto` se houver, mensagem). Os dois, se o spike também escreve código. **Enabler:** como ficou, como reproduzir e a saída da verificação, mais o commit, se houver código. |
| `abordagem`, `poc_canvas`, `fatia` | texto, referência, inteiro | `experiment` com label `PoC` | Abordagem `A<n>` testada, referência ao PoC Canvas do épico e número da fatia (seção 8 do PoC Canvas). |

## Rótulos no card (ADR 0046)
Os nomes de campo acima são identificadores. No card (descrição no Jira ou arquivo local), cada campo aparece com o rótulo em português normal, em negrito, seguido de dois-pontos:

| Campo | Rótulo | Campo | Rótulo |
|---|---|---|---|
| `o_que_habilita` | O que habilita | `criterio_de_fechamento` | Critério de fechamento |
| `pronto_quando` | Pronto quando | `produz` | Produz |
| `resultado` | Resultado | | |
| `restricoes` | Restrições | `abordagem` | Abordagem |
| `fontes` | Fontes | `poc_canvas` | PoC Canvas |
| `componente` | Componente | `fatia` | Fatia |
| `timebox` | Timebox | `hipoteses` | Hipóteses |
| `pergunta` | Pergunta | `habilita` / `afeta` | Habilita / Afeta |
| `saida_esperada` | Saída esperada | `observado`, `esperado`, `como_reproduzir`, `severidade` | Observado, Esperado, Como reproduzir, Severidade |

## Regras
0. **Toda transição de estado é humana** (decidido pelo usuário). A automação cria o card em `Backlog` e trabalha conforme o estado em que o humano o colocou, sem movê-lo. Exceção: as subtarefas `task`, cujo estado a automação gerencia (regra 4a, ADRs 0039 e 0040).
1. Card em épico que não está em `Elaboration` na criação: inválido.
2. `blocked` não altera `status`. Descarte: `Closed`, com a evidência da falha registrada como evidência no item da Lista afetado (`schemas/evidencia.md`).
3. `label PoC` só em `experiment`.
4. A passagem de estado exige o que o estado pede: `Elaboration` (detalhamento do tipo), `Plan` (tasks passo a passo, como subtarefas do card), `Closed` (resultado registrado no campo `resultado`, ADR 0048). O conteúdo de cada estado, por tipo, está no template do tipo (`templates/cards/`; regras comuns em `specs/4-execucao.md`). Hoje o `spike`, o `enabler` e o `experiment` o definem; `story` e `bug`, a definir.
4a. **`task` (ADR 0038):** filha de um card que não é épico, criada só em card em `Plan`. `titulo` = número da task e `acao` (por exemplo, "T1: ..."); `entrada` e `saida` verificável (toda subtarefa é executada pela automação; não há `executor` nem label, ADR 0040); `depende_de` = outras tasks do mesmo card pelo número, sem ciclos; `revisao_humana` opcional (padrão não, ADR 0047): marca a task cuja `saida` depende de julgamento humano. A Description guarda só o plano (entrada, saída, `depende_de`, `cobre`). Não tem `hipoteses` (herda as do pai). **Resultado (ADR 0041):** registrado em comentário na própria subtarefa ("Resultado (data)": conteúdo, fontes e nível de evidência), um comentário novo por execução, sem editar os anteriores; as respostas às pendências e o registro de "parei no passo X" também são comentários da subtarefa. `status`: `Backlog` \| `UAT` \| `Closed` (ADR 0039). A automação executa, **verifica a `saida`** e registra o resultado; sem pendência e sem `revisao_humana`, move `Backlog` → `Closed` (ADR 0047). Só a task com `revisao_humana` vai de `Backlog` a `UAT`, e de `UAT` a `Closed` só após a confirmação do responsável do card pai, por comentário no pai (quem e quando registrados em comentário na subtarefa); `UAT` → `Backlog` se o humano pedir ajuste. Se o responsável pedir refação de uma subtarefa já `Closed`, ela volta a `Backlog`. Em todos os casos de volta a `Backlog`, as subtarefas que usaram o resultado também voltam; a automação nunca move subtarefa que não executou. A subtarefa depende do resultado entregue da anterior (`Closed` ou `UAT`), não da confirmação. **Pendência (ADR 0040):** se precisa de decisão humana, a automação para no passo (e só nas subtarefas afetadas e nas que dependem delas), mantém a subtarefa em `Backlog`, registra em comentário da subtarefa o passo em que parou e comenta no card pai, uma pendência por comentário, com chave e número da subtarefa, passo, tipo (`dúvida`, `inconsistência`, `decisão` ou `confirmação`) e a pergunta (com opções, se houver). **Confirmação (ADR 0041, ajustada pelo ADR 0047):** ao fim da execução, se houver subtarefa em `UAT`, uma única pendência de `confirmação` no pai lista as subtarefas em `UAT` com o link do resultado de cada uma; o responsável confirma todas ou indica as que precisam de ajuste. Só o comentário do responsável do card pai vale como resposta; a automação retoma quando invocada de novo, registrando a resposta (quem e quando). Sem responsável no pai, avisa na conversa e não retoma.
5. Veredito de hipótese (`Validada`/`Refutada`) nunca é decidido pelo card nem pela automação; é do item da Lista, com confirmação humana.

## Em aberto
- Prefixos dos IDs.
