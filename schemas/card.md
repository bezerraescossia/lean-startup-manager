# Schema: Card (não épico)

Campos comuns dos cards de trabalho da Fase 3: `story`, `experiment`, `spike`, `enabler`, `bug`. O épico tem `schemas/epico.md`. Campos específicos de cada tipo estão nos templates (`templates/cards/`). Specs: `specs/3-stories.md` (criação) e `specs/4-execucao.md` (operação por estado).

| Campo | Tipo | Obrigatório | Regra |
|---|---|---|---|
| `id` | texto | sim | Prefixo por tipo (`config/local.yml`); no Jira, a chave do issue. |
| `tipo` | enum | sim | `story` \| `experiment` \| `spike` \| `enabler` \| `bug` |
| `titulo` | texto | sim | |
| `epico` | ID | sim | Épico pai (`E-<nnn>`), que deve estar em `Elaboration` na criação. |
| `status` | enum | sim | `Backlog` \| `Elaboration` \| `Plan` \| `Ready for Implementation` \| `Implementation` \| `Testing` \| `Closed`. Inicial: `Backlog`. |
| `hipoteses[]` | lista de IDs | sim, exceto `enabler` e `bug` | `H-<nnn>` do épico que o card valida ou permite medir. |
| `labels[]` | lista | não | `blocked` (pausado; estado não muda); `PoC` (só em `experiment`, a testar). |
| `ciclo` | inteiro | sim | Ciclo do épico. |
| `depende_de[]` | lista de IDs | não | Outros cards; sem ciclos. |
| `produz` | enum | só em `spike`, opcional | `ponto_de_chegada`: o spike que produz o ponto de chegada exigido para fatiar (`specs/3-stories.md`). |
| `habilita` / `afeta` | ID | `enabler` / `bug` | Card que o enabler habilita ou o bug afeta (no lugar de `hipoteses`). |
| `saida_esperada`, `criterio_de_fechamento`, `fontes[]`, `timebox` | texto, texto, lista de referências, duração e pessoas | `spike`, a partir de `Elaboration` | Preenchidos na elaboração (`templates/cards/spike.md`); `timebox` informado pelo humano e nunca acima da duração restante do épico. |
| `abordagem`, `poc_canvas`, `fatia` | texto, referência, inteiro | `experiment` com label `PoC` | Abordagem `A<n>` testada, referência ao PoC Canvas do épico e número da fatia (seção 8 do PoC Canvas). |

## Regras
0. **Toda transição de estado é humana** (decidido pelo usuário). A automação cria o card em `Backlog` e trabalha conforme o estado em que o humano o colocou, sem movê-lo.
1. Card em épico que não está em `Elaboration` na criação: inválido.
2. `blocked` não altera `status`. Descarte: `Closed`, com a evidência da falha registrada como evidência no item da Lista afetado (`schemas/evidencia.md`).
3. `label PoC` só em `experiment`.
4. A passagem de estado exige o que o estado pede: `Elaboration` (detalhamento do tipo), `Plan` (tasks passo a passo), `Closed` (resultado registrado). O conteúdo de cada estado, por tipo, está no template do tipo (`templates/cards/`; regras comuns em `specs/4-execucao.md`). Hoje só o `spike` o define; os demais a definir.
5. Veredito de hipótese (`Validada`/`Refutada`) nunca é decidido pelo card nem pela automação; é do item da Lista, com confirmação humana.

## Em aberto
- Prefixos dos IDs.
