---
name: fase-2
description: Executa a Fase 2 (Épicos) da metodologia Lean Startup para um projeto: roteia cada hipótese da Lista para um épico (PoC, MVP ou Feature), escreve o PoC Canvas e o MVP Canvas e cria os épicos em Backlog (o de PoC referencia o MVP ou a Feature que destrava). Usar depois da Fase 1 concluída, quando o usuário pedir para gerar os épicos, rotear as hipóteses ou escrever o MVP Canvas de um projeto em projects/<slug>/.
argument-hint: <slug-do-projeto>
---

# Fase 2: Épicos

A spec manda. Esta skill é só o procedimento; em caso de divergência, valem `specs/2-epicos.md` e `specs/transversal/roteamento.md`.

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
- **Enquadramento:** precisa existir e estar `Confirmado`. Ler o orçamento por ciclo (`escopo`, `tempo`, `dinheiro`), `limites_mvp` e o ciclo atual (`ciclo_atual` do `project.yml`).
- **Lista de hipóteses:** precisa existir, com ao menos uma hipótese de importância `alta` e nível 0 ou 1. A Fase 1 deve estar concluída (relatório `CONCLUÍDA` do `validador-de-fase`; se não houver registro, perguntar ao usuário).

Se algo faltar, parar e orientar (`/fase-0`, `/fase-1`).

## 3. Descobrir onde retomar
O estado vem dos artefatos e cards existentes, não de memória. Localizar o MVP Canvas e os cards de épico (`backends.md`; no Confluence, por título exato, ADR 0006). Dizer ao usuário o que já existe e **retomar do primeiro passo incompleto**. Nunca recriar o que existe nem alterar um épico fora de `Backlog`; atualizar só o que falta. Salvar ao fim de cada passo (o MVP Canvas como `Rascunho`).

## 4. Passos
Seguir a ordem da tabela de `specs/2-epicos.md`.

**Passo 1: Roteamento.** Para cada item elegível da Lista (nível 0 ou 1; `Levantada`, `Em validação` ou `Em revisão`; fora fatos e `Refutada`), aplicar a regra de `roteamento.md`, na ordem (a regra 0, Discovery contínuo, vem primeiro), e escrever o **motivo** de cada destino. Para a regra 0, perguntar se a hipótese pode ser validada por pesquisa, com pessoas (entrevista, workshop, protótipo, mock) ou documental (alternativas, benchmark, dados existentes), sem construir o produto; adoção só vai para cá se um protótipo ou mock puder medir o uso; a decisão de enviar ao Discovery contínuo é humana.
- Regra 2 (dispensa de PoC): só propor se houver evidência de nível 1 **sólida** registrada no item (benchmark, documentação confiável, experiência prévia equivalente). A resposta "a equipe sabe como implementar?" do Formulário Canvas é insumo; "Não sabe" ou "em parte" mantém o item na regra 1. Sem base, nunca propor a dispensa.
- Dependência aberta: premissa em outro épico ainda não validada. Se houver dúvida na leitura, perguntar.
- Hipótese que parece testável por pesquisa, com pessoas ou documental: **propor** o Discovery contínuo e perguntar. Hipótese no Discovery contínuo não tem épico nem card; fica só na tabela de roteamento do MVP Canvas.
- Mostrar a tabela (ID, classe, importância, destino, regra, motivo) e **pedir a confirmação de cada destino e de cada dispensa de PoC**. Ajustes do usuário valem; registrar o motivo. Não seguir sem a confirmação.

**Passo 2: Agrupar as Features.** Com os itens destinados a Feature, propor grupos por funcionalidade da Solução do Lean Canvas, usando `bloco_canvas` e o conteúdo do item. Hipótese sem funcionalidade clara fica **listada para decisão do usuário**, nunca agrupada à força. Pedir a confirmação do agrupamento.

**Passo 3: PoC Canvas** (só se há épico de PoC). Preencher as seções 1 a 5 de `templates/artefatos/poc-canvas.md`: o épico que o PoC destrava (`valida_para`), as hipóteses de factibilidade com métrica e critérios **copiados da Lista** (com a data do instantâneo), escopo (entra e fica de fora, a partir do Lean Canvas e do roteamento; o usuário ajusta), duração e orçamento do Enquadramento (`limites_mvp.fracao_poc` ou a do ciclo; nunca presumidos) e riscos e dependências. Seções 6 a 11 em branco (Fases 3 e 4). Gravar como `Rascunho`; **só um humano confirma**.

**Passo 4: MVP Canvas.** Preencher `templates/artefatos/mvp-canvas.md`:
- Seção Roteamento: a tabela confirmada, inclusive as Features.
- Hipóteses do MVP: ID, enunciado (resumo), classe, importância, métrica, critérios de sucesso e de falha **copiados da Lista**, com a data do instantâneo.
- Escopo (entra e fica de fora): propor a partir do Lean Canvas (Solução, "fora do escopo") e do roteamento; o usuário ajusta. Não inventar.
- Duração e orçamento: do Enquadramento. Ciclo `apenas_factibilidade`: construção marcada "fora do ciclo n", com o motivo; `limites_mvp` "não aplicável" se for o caso. Duração máxima do épico dentro do ciclo, nunca presumida.
- Riscos e dependências abertas: das hipóteses, da Revisão externa do Canvas e do que ficou "sem resposta".
- Seções 6 a 11 em branco (preenchidas na Fase 3, depois que o épico de PoC fechar).
- Gravar como `Rascunho`. **Só um humano confirma**: perguntar quem confirma (nome) e registrar `confirmado_por`, `confirmado_em` e a linha no Histórico (`ciclo-de-vida.md`).

**Passos 5 a 7: Épicos de MVP, Feature e PoC.** Só depois do roteamento confirmado, criar os cards em `Backlog` (`schemas/epico.md`), **nesta ordem**: o de MVP (`tipo = mvp`, `construcao_no_ciclo`, `mvp_canvas`), os de Feature, e por último o de PoC (`tipo = poc`, `valida_para` apontando para um desses, `poc_canvas`), todos com `hipoteses` (IDs), `ciclo` e `duracao_maxima`. Antes de criar, localizar (`backends.md`); em dúvida, perguntar. Local: sem confirmação extra. Jira: **confirmar antes de escrever**.

Épico de Feature: um card por grupo confirmado, com a duração que o usuário informar ou herdada do ciclo, **nunca presumida**; pedir se faltar. Cada épico de PoC referencia o MVP ou a Feature que destrava.

A Fase 2 só cria épicos em `Backlog`. Quem move para `Elaboration` é um humano, com `revisado_por` e `revisado_em` (`schemas/epico.md`); isso é feito fora desta skill.

## 5. Validar
Aplicar as validações de `specs/2-epicos.md` e as regras de `schemas/epico.md`: cada hipótese elegível em exatamente um épico, toda hipótese `alta` com épico ou no Discovery contínuo, destinos conforme a regra (desvios com motivo e confirmação), `hipoteses` ≥ 1 com IDs existentes, duração e ciclo presentes, um único MVP, ciclo `apenas_factibilidade` coerente. Corrigir ou perguntar; não declarar concluída com falhas. Ao fim, acionar o agente `validador-de-fase` para a fase 2 e relatar o resultado; a fase só é concluída se o relatório for `CONCLUÍDA`. 

## 6. Encerrar
Informar contra o **critério de conclusão**: toda hipótese de importância alta tem épico de destino ou foi ao Discovery contínuo, cada épico tem duração máxima e os Canvas (de PoC e de MVP) estão escritos e confirmados. Listar o que faltou, o que ficou "sem resposta" e os épicos em `Backlog` aguardando a decisão humana de ir a `Elaboration` (Fase 3).

## Nunca
- Rotear sem confirmação do usuário, nem dispensar PoC sem base de nível 1 sólida e decisão humana.
- Marcar hipótese `Validada` ou `Refutada`.
- Criar épico fora de `Backlog`, sem hipótese, ou com duração presumida.
- Criar contêineres, apagar artefatos ou cards, ou alterar fontes.
- Confirmar o MVP Canvas por conta própria.
