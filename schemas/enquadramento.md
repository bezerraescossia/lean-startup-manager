# Schema: Enquadramento

Conteúdo do artefato Enquadramento (`templates/artefatos/enquadramento.md`). Um por projeto. Spec: `specs/0-enquadramento.md`.

## Campos

| Campo | Tipo | Obrigatório | Regra |
|---|---|---|---|
| `nome` | texto | sim | Igual ao `nome` do `project.yml` (compõe o título da página). |
| `objetivo` | texto | sim | O que o projeto busca alcançar. |
| `tipo` | enum | sim | `produto_proprio` \| `startup_parceira`. Única fonte do tipo. |
| `stakeholders[]` | lista | sim, ao menos 1 | Ver abaixo. |
| `decisor` | objeto | sim | Ver abaixo. |
| `orcamento[]` | lista, por ciclo | sim, ao menos o ciclo 1 | Ver abaixo. |
| `sprint` | duração | sim | Duração fixa do sprint (cadência de revisão do mapa de hipóteses; toda fatia vertical deve caber nele). Maior que zero. Referência da metodologia (sugestão, não padrão): 1 a 4 semanas. Nunca estimado pela automação. |
| `restricoes[]` | lista | sim (pode ser "nenhuma conhecida", explícito) | Descrição e origem. |
| `status` | enum | sim | `Rascunho` \| `Confirmado`. |

### `stakeholders[]`
| Campo | Regra |
|---|---|
| `nome` | Pessoa (ou grupo, se a pessoa ainda não é conhecida). |
| `papel` | Obrigatório. |
| `interesse` | Obrigatório. |
| `fonte` | Opcional. `F-<nnn>` + trecho, quando a informação vem de uma fonte. Sem fonte, fica em branco. |

### `decisor`
| Campo | Regra |
|---|---|
| `nome` | **Uma pessoa nomeada.** Inválidos: comitê, equipe, cargo sem nome, "a definir". |
| `base` | Como se sabe que pode encerrar o projeto (resposta a "quem pode encerrar o projeto?") e `fonte`. |
| — | Deve constar também em `stakeholders[]`. |

### `orcamento[]` (um item por ciclo)
| Campo | Regra |
|---|---|
| `ciclo` | Inteiro a partir de 1. |
| `escopo` | Obrigatório. O tipo de épico que o ciclo executa: `poc` (o PoC do MVP e os PoCs de Feature: experimentos e spikes, sem construção) \| `mvp` (construção e medição do MVP) \| `feature` (construção e medição de uma Feature, nomeada em `feature`). Um escopo por ciclo. Os ciclos listados dizem o que se espera do projeto (ADR 0030). |
| `feature` | Obrigatório só se `escopo = feature`. Nome livre da Feature, único no projeto (por exemplo, "Feature 1"). O `grupo_feature` da Lista aponta para ele. |
| `tempo` | Duração e unidade (proposta: semanas e quantidade de pessoas). Obrigatório. |
| `dinheiro` | Valor e moeda, ou o texto fixo `sem orçamento financeiro`. Nunca vazio. |
| `observacao` | Opcional. |

## Regras de validade
0. Cada ciclo tem `escopo`. O escopo vem do usuário, nunca da automação.
1. `decisor.nome` é uma pessoa nomeada e consta em `stakeholders[]`.
2. Nenhum valor de `decisor`, `orcamento` (inclusive o `escopo` de cada ciclo) ou `sprint` pode vir apenas da automação: exige confirmação humana registrada.
3. Item que vem de fonte cita `F-<nnn>` e trecho. Não há marcação de origem além disso; a página inteira é `Rascunho` até a confirmação.
4. `status = Confirmado` exige todos os campos obrigatórios preenchidos e uma entrada de confirmação (quem e quando) no Histórico.
5. Novo ciclo acrescenta item em `orcamento[]`; não altera os anteriores.
6. Mudança de decisor, stakeholder ou restrição entra no histórico com data e motivo; nunca sobrescreve.
7. `escopo` é `poc`, `mvp` ou `feature`, um por ciclo; `feature` é obrigatório (e único no projeto) quando o escopo é `feature`.
8. O Discovery contínuo está sempre no escopo, sem ciclo nem orçamento. A duração máxima de cada épico não é do Enquadramento: é definida no Canvas do épico (ou no card, na Feature), no máximo o `tempo` do ciclo (ADR 0030).

## Em aberto
- Unidades de tempo e de esforço do orçamento (proposta: semanas e pessoas); como tratar ciclos com unidades diferentes.
- Quem pode confirmar: só o decisor, ou também o responsável pelo projeto.
