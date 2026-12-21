---
name: fase-2
description: Executa a Fase 2 (Épicos) da metodologia Lean Startup para um projeto: a partir dos destinos já confirmados na Lista (roteamento da Fase 1, ADR 0029), escreve o PoC Canvas e o MVP Canvas e cria os épicos em Backlog (o de PoC referencia o MVP ou a Feature que destrava). Usar depois da Fase 1 concluída, quando o usuário pedir para gerar os épicos ou escrever o MVP Canvas de um projeto em projects/<slug>/.
argument-hint: <slug-do-projeto>
---

# Fase 2: Épicos

A spec manda. Esta skill é só o procedimento; em caso de divergência, valem `specs/2-epicos.md` e `specs/transversal/roteamento.md` (o roteamento é da Fase 1).

**Argumento:** `$ARGUMENTS` é o `slug` do projeto. Uso: `/fase-2 cenarium`. Se vier vazio, listar `projects/` e perguntar. Se não existir `projects/<slug>/project.yml`, parar e avisar.

## 1. Preparar
Ler, nesta ordem:
1. `AGENTS.md`
2. `projects/<slug>/project.yml`, validado contra `schemas/project.md`
3. `specs/2-epicos.md`, `specs/transversal/roteamento.md`, `specs/transversal/ciclo-de-vida.md`, `specs/transversal/backends.md`
4. `schemas/epico.md`, `schemas/hipotese.md`, `templates/artefatos/mvp-canvas.md`, `templates/cards/epico-mvp.md`, `templates/cards/epico-feature.md`
5. A config do backend escolhido (`config/local.yml` ou `config/atlassian.yml`)

Verificar os pré-requisitos do backend. Se faltar contêiner, **parar e avisar**; nunca criar.

## 2. Portão
Localizar e ler:
- **Enquadramento:** precisa existir e estar `Confirmado`. Ler o orçamento e o escopo de cada ciclo (`escopo`, `feature`, `tempo`, `dinheiro`) e o ciclo atual (`ciclo_atual` do `project.yml`). Só se criam Canvas e épicos dos tipos que estão no escopo.
- **Lista de hipóteses:** precisa existir, com ao menos uma hipótese de importância `alta` e nível 0 ou 1, e com `destino` confirmado em todo item elegível. A Fase 1 deve estar concluída (relatório `CONCLUÍDA` do `validador-de-fase`; se não houver registro, perguntar ao usuário). Sem destino na Lista, parar e orientar `/fase-1`.

Se algo faltar, parar e orientar (`/fase-0`, `/fase-1`).

## 3. Descobrir onde retomar
O estado vem dos artefatos e cards existentes, não de memória. Localizar o MVP Canvas e os cards de épico (`backends.md`; no Confluence, por título exato, ADR 0006). Dizer ao usuário o que já existe e **retomar do primeiro passo incompleto**. Nunca recriar o que existe nem alterar um épico fora de `Backlog`; atualizar só o que falta. Salvar ao fim de cada passo (os Canvas com a linha da Fase 2 aberta).

## 4. Passos
Seguir a ordem da tabela de `specs/2-epicos.md`.

**Os destinos já estão na Lista** (`destino`, `grupo_feature`, `motivo_roteamento`, confirmados na Fase 1). Esta fase não roteia nem reagrupa: se um destino precisa mudar, voltar à Lista (`roteamento.md`, "Revisão do destino") e confirmar com o usuário antes de seguir.

**Passos 1 a 3: Épicos de MVP, Feature e PoC (cards).** Primeiro os cards em `Backlog` (`schemas/epico.md`), **nesta ordem**: o de MVP (`tipo = mvp`; só se há ciclo `mvp`), os de Feature (um por ciclo `feature`) e por último o de PoC (`tipo = poc`; `valida_para` apontando para o MVP ou a Feature, se há, senão vazio "nenhum, projeto só de PoC"), todos com `hipoteses` (IDs) e `ciclo` (o de escopo igual ao tipo). **`duracao_maxima` herdada do `tempo` do ciclo** (ADR 0033): preenchida no card, sem perguntar; o humano só a reduz, se quiser, no Canvas. Título do PoC em projeto só de PoC: "<Projeto> — PoC do projeto". Antes de criar, localizar (`backends.md`); em dúvida, perguntar. Local: sem confirmação extra. Jira: **confirmar antes de escrever**. A Fase 2 só cria épicos em `Backlog`; quem move para `Elaboration` é um humano, com `revisoes` (com `backlog`) e `responsavel` (ADR 0034).

**Passo 4: PoC Canvas** (um por épico de PoC; título com o ID do card; só se há ciclo de escopo `poc` e destino `poc` ou Feature com PoC próprio; sem ciclo `poc`, não há PoC). Preencher as seções 1 a 5 de `templates/artefatos/poc-canvas.md`: o épico que o PoC destrava (`valida_para`), as hipóteses de factibilidade com métrica e critérios **copiados da Lista** (com a data do instantâneo), escopo (entra e fica de fora, a partir do Lean Canvas e dos destinos da Lista; o usuário ajusta), duração e orçamento do Enquadramento (a do ciclo; a duração máxima é herdada dele, ADR 0033) e riscos e dependências. Seções 6 a 11 em branco (Fases 3 e 4). Gravar com a checklist "Fases" e a linha da Fase 2 aberta; **só um humano a marca** `[x]`, com nome e data, e a entrada vai ao Histórico (ADR 0043).

**Passo 5: MVP Canvas** (só se há ciclo de escopo `mvp`). Preencher `templates/artefatos/mvp-canvas.md`:
- Seção 1 (Roteamento): só o ponteiro para a Lista; não copiar a tabela (ADR 0029).
- Hipóteses do MVP (as de `destino = mvp`): ID, enunciado (resumo), classe, importância, métrica, critérios de sucesso e de falha **copiados da Lista**, com a data do instantâneo.
- Escopo (entra e fica de fora): propor a partir do Lean Canvas (Solução, "fora do escopo") e dos destinos da Lista; o usuário ajusta. Não inventar.
- Duração e orçamento: o ciclo de escopo `mvp` e seu `tempo`, do Enquadramento; a duração máxima do épico é herdada do `tempo` do ciclo (registrar "herdada do ciclo N"); o humano pode reduzi-la aqui, nunca aumentá-la (ADR 0033).
- Riscos e dependências abertas: das hipóteses, da Revisão externa do Canvas e do que ficou "sem resposta".
- Seções 6 a 11 em branco (preenchidas na Fase 3, depois que o épico de PoC fechar).
- Criar com a checklist "Fases" e a linha da Fase 2 aberta. **Só um humano confirma**: perguntar quem confirma (nome), marcar a linha `[x]` com nome e data e registrar a entrada no Histórico (`ciclo-de-vida.md`, ADR 0043).

**Passo 6: Feature Canvas** (um por Feature; só se há ciclo de escopo `feature`). Preencher as seções 1 a 5 de `templates/artefatos/feature-canvas.md`: o ponteiro para a Lista, as hipóteses da Feature (`destino = feature`, `grupo_feature` igual ao nome) com métrica e critérios **copiados da Lista** e a data do instantâneo, a funcionalidade da Solução que cobre (entra e fica de fora, a partir do Lean Canvas), o ciclo `feature` e seu `tempo` do Enquadramento com a duração máxima definida pelo humano (nunca presumida), e os riscos e dependências (inclusive se depende de o MVP ter sido validado antes). Título `Feature Canvas — <nome da Feature>`. Seções 6 a 11 em branco. Gravar com a checklist "Fases" e a linha da Fase 2 aberta; **só um humano a marca** `[x]`, com nome e data, e a entrada vai ao Histórico (ADR 0043).

**Depois de cada Canvas:** atualizar o card do épico com o ponteiro (`poc_canvas`, `mvp_canvas` ou `feature_canvas`) e, se o humano reduziu a `duracao_maxima` no Canvas, o novo valor (no Jira, edição do card: confirmar antes). Cada épico de PoC referencia o MVP ou a Feature que destrava.

## 5. Validar
Aplicar as validações de `specs/2-epicos.md` e as regras de `schemas/epico.md`: cada hipótese elegível em exatamente um épico ou no Discovery contínuo, conforme o `destino` e o `grupo_feature` da Lista, toda hipótese `alta` com épico ou no Discovery contínuo, `hipoteses` ≥ 1 com IDs existentes, duração e ciclo presentes, um único MVP, ciclo `apenas_poc` coerente. Corrigir ou perguntar; não declarar concluída com falhas. Ao fim, acionar o agente `validador-de-fase` para a fase 2 e relatar o resultado; a fase só é concluída se o relatório for `CONCLUÍDA`. 

## 6. Encerrar
Informar contra o **critério de conclusão**: cada destino de épico da Lista tem o épico criado em `Backlog`, cada épico tem duração máxima e os Canvas (de PoC e de MVP) estão escritos e confirmados. Listar o que faltou, o que ficou "sem resposta" e os épicos em `Backlog` aguardando a decisão humana de ir a `Elaboration` (Fase 3).

## Nunca
- Mudar o destino de uma hipótese sem voltar à Lista e sem confirmação do usuário, nem dispensar PoC sem base de nível 1 sólida e decisão humana.
- Marcar hipótese `Validada` ou `Refutada`.
- Criar épico fora de `Backlog`, sem hipótese, ou com duração presumida.
- Criar contêineres, apagar artefatos ou cards, ou alterar fontes.
- Confirmar o MVP Canvas por conta própria.
