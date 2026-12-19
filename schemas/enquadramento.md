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
| `limites_mvp` | objeto | sim | Ver abaixo. Valor `nao_aplicavel` (com motivo) se nenhum ciclo tem `escopo = mvp_completo`. |
| `sprint` | duração | sim | Duração fixa do sprint (cadência de revisão do mapa de hipóteses; toda fatia vertical deve caber nele). Maior que zero. Referência da metodologia (sugestão, não padrão): 1 a 4 semanas. Nunca estimado pela automação. |
| `restricoes[]` | lista | sim (pode ser "nenhuma conhecida", explícito) | Descrição e origem. |
| `status` | enum | sim | `Rascunho` \| `Confirmado`. |
| `confirmado_por` / `confirmado_em` | texto / data | se `Confirmado` | Quem confirmou e quando. |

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
| `escopo` | Obrigatório. `apenas_poc` (o ciclo vai só até o PoC: experimentos e spikes, sem construção; a duração do ciclo é o limite) \| `mvp_completo` (inclui construção e medição do MVP). |
| `tempo` | Duração e unidade (proposta: semanas e quantidade de pessoas). Obrigatório. |
| `dinheiro` | Valor e moeda, ou o texto fixo `sem orçamento financeiro`. Nunca vazio. |
| `observacao` | Opcional. |

### `limites_mvp`
Obrigatório quando algum ciclo tem `escopo = mvp_completo`. Se todos os ciclos são `apenas_poc`, registrar `nao_aplicavel` com o motivo e a nota de que os limites serão definidos no ciclo que incluir construção (via Fase 5).

| Campo | Regra |
|---|---|
| `duracao_maxima` | Maior que zero, mesma unidade do `tempo` do ciclo do MVP. |
| `fracao_poc` | Maior que zero e menor que `duracao_maxima`. Referência da metodologia (sugestão, não padrão): 8 semanas, sendo 2 para o PoC. |

## Regras de validade
0. Cada ciclo tem `escopo`. O escopo vem do usuário, nunca da automação.
1. `decisor.nome` é uma pessoa nomeada e consta em `stakeholders[]`.
2. Nenhum valor de `decisor`, `orcamento`, `limites_mvp` ou `sprint` pode vir apenas da automação: exige confirmação humana registrada.
3. Item que vem de fonte cita `F-<nnn>` e trecho. Não há marcação de origem além disso; a página inteira é `Rascunho` até a confirmação.
4. `status = Confirmado` exige todos os campos obrigatórios preenchidos e `confirmado_por`/`confirmado_em`.
5. Novo ciclo acrescenta item em `orcamento[]`; não altera os anteriores.
6. Mudança de decisor, stakeholder ou restrição entra no histórico com data e motivo; nunca sobrescreve.

## Em aberto
- Unidades de tempo e de esforço do orçamento (proposta: semanas e pessoas); como tratar ciclos com unidades diferentes.
- Quem pode confirmar: só o decisor, ou também o responsável pelo projeto.
