---
name: fase-4
description: Executa a Fase 4 (Execução) da metodologia Lean Startup para um card: trabalha o card conforme o estado em que um humano o colocou (Elaboration, Plan, Implementation, Testing, Closed). Por ora só o tipo spike está definido (ADR 0035); os demais tipos param com aviso.
argument-hint: <slug-do-projeto> <ID-do-card>
---

# Fase 4: Execução (versão parcial: spike)

A spec manda. Esta skill é só o procedimento; em divergência, valem `specs/4-execucao.md` ("Spike"), `schemas/card.md` e `templates/cards/spike.md`.

**Argumento:** `cenarium CEN-6` = slug do projeto e ID do card. Se faltar o slug, listar `projects/` e perguntar; se faltar o card, listar os cards que não estão em `Backlog` nem `Closed` e perguntar. Sem `projects/<slug>/project.yml`, parar e avisar.

## 1. Preparar
Ler, nesta ordem: `AGENTS.md`; `projects/<slug>/project.yml` (schema `schemas/project.md`); `specs/4-execucao.md`, `specs/transversal/ciclo-de-vida.md`, `specs/transversal/backends.md`, `specs/transversal/niveis-de-evidencia.md`; `schemas/card.md`, `schemas/evidencia.md`; `templates/cards/spike.md`; a config do backend escolhido. Verificar os pré-requisitos do backend; faltando contêiner, **parar e avisar**.

## 2. Ler o card
Ler o card e o épico pai (estado, `revisoes`, `responsavel`, duração máxima do ciclo). Dizer ao usuário o tipo e o estado.
- **Tipo diferente de `spike`:** dizer que a Fase 4 desse tipo ainda não está definida (`specs/4-execucao.md`, "Em aberto") e **parar**.
- **Estado `Backlog` ou `Ready for Implementation`:** nada a fazer; dizer que um humano precisa mover o card. **Nunca mover card.**

## 3. Agir conforme o estado (spike)
- **`Elaboration`:** preencher `pergunta`, `saida_esperada`, `criterio_de_fechamento`, `timebox` e `fontes` a partir do card, da Lista, do PoC Canvas e das fontes (`F-nnn` e trecho). No `produz: ponto_de_chegada`, a saída esperada é a da spec da Fase 3 (cenários finais, elementos, dimensões de complexidade, com fonte). **`timebox` vem do humano**: perguntar, nunca presumir, e nunca acima da duração restante do épico. O que não tem suporte fica "a definir" e vira pergunta. Mostrar ao usuário e, com a confirmação, gravar na Description do card.
- **`Plan`:** escrever as tasks numeradas, cada uma com ação, entrada, saída verificável e quem executa (`automação` ou `humano`). Não inventar tasks de execução que o time não pediu. Mostrar e, com a confirmação, gravar na Description.
- **`Implementation`:** executar só as tasks `automação` (ler fontes, pesquisar na web com termos genéricos, redigir rascunho); nas tasks `humano`, acompanhar e registrar o que o usuário informar. Registrar os `achados` com fonte e nível. **Nunca inventar** cenário, elemento, número, fonte ou prazo; lacuna vira pergunta. Para `ponto_de_chegada`, cada item da saída cita `F-nnn` com trecho, a Lista ou a decisão nomeada de uma pessoa.
- **`Testing`:** conferir a saída contra o `criterio_de_fechamento` e listar o que falta.
- **`Closed`:** conferir que há resultado registrado. No `ponto_de_chegada`, registrar a saída na seção 6 do PoC Canvas (o documento volta a `Rascunho`, anotar no Histórico) e pedir a confirmação humana; lembrar que a Fase 3 retoma com a rodada das fatias (`/fase-3 <slug>`). Em levantamento, registrar os achados como evidência no item da Lista (`schemas/evidencia.md`, nível 1 sem execução).

## 4. Gravar
Escrita no Confluence ou Jira é ação externa: **confirmar antes** (AGENTS.md). Localizar pelo procedimento do ADR 0006. Local: sem confirmação extra.

## Nunca
- Mover card ou épico de estado.
- Marcar hipótese `Validada` ou `Refutada`, ou elevar nível sem observação.
- Confirmar documento (PoC Canvas) por conta própria.
- Presumir `timebox`, cenário, elemento, número, critério ou fonte.
- Enviar a pesquisas externas nome de projeto, de pessoas ou clientes, ou texto das fontes.
- Trabalhar tipo de card que a spec ainda não define.
- Criar contêineres, apagar artefatos ou cards, ou alterar fontes.
