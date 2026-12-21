---
name: fase-4
description: Executa a Fase 4 (Execução) da metodologia Lean Startup para um card: trabalha o card conforme o estado em que um humano o colocou (Elaboration, Plan, Implementation, Testing, Closed), seguindo o template do tipo do card. Por ora só o template do spike tem seções por estado; os demais tipos param com aviso.
argument-hint: <slug-do-projeto> <ID-do-card>
---

# Fase 4: Execução

A spec manda. Esta skill é só o procedimento; em divergência, valem `specs/4-execucao.md` ("Como cada estado é preenchido"), `schemas/card.md` e o template do tipo em `templates/cards/`.

**Argumento:** `cenarium CEN-6` = slug do projeto e ID do card. Se faltar o slug, listar `projects/` e perguntar; se faltar o card, listar os cards que não estão em `Backlog` nem `Closed` e perguntar. Sem `projects/<slug>/project.yml`, parar e avisar.

## 1. Preparar
Ler, nesta ordem: `AGENTS.md`; `projects/<slug>/project.yml` (schema `schemas/project.md`); `specs/4-execucao.md`, `specs/transversal/ciclo-de-vida.md`, `specs/transversal/backends.md`, `specs/transversal/niveis-de-evidencia.md`; `schemas/card.md`, `schemas/evidencia.md`; a config do backend escolhido. Verificar os pré-requisitos do backend; faltando contêiner, **parar e avisar**.

## 2. Ler o card
Ler o card e o épico pai (estado, `revisoes`, `responsavel`, duração máxima do ciclo). Dizer ao usuário o tipo e o estado. Ler o template do tipo (`templates/cards/<tipo>.md`).
- **O template não tem seção para o estado atual** (ou o tipo não tem template com seções por estado): dizer que a Fase 4 desse tipo ou estado ainda não está definida (`specs/4-execucao.md`, "Em aberto") e **parar**.
- **Estado `Backlog` ou `Ready for Implementation`:** nada a fazer; dizer que um humano precisa mover o card. **Nunca mover card.**

## 3. Agir conforme o estado
Seguir a seção do estado no template do tipo e as regras comuns da spec:
- **`Elaboration`:** preencher os campos que o template pede, a partir do card, da Lista, dos Canvas e das fontes (`F-nnn` e trecho). O que não tem suporte fica "a definir" e vira pergunta. Mostrar e, com a confirmação, gravar na Description do card.
- **`Plan`:** escrever as tasks, que viram subtarefas do card (tipo `task`; no Jira, Subtarefa; título "T<n>: <acao>"; `entrada`, `saida` e `depende_de` pelo número na descrição; `executor` automação = label `automacao`), nunca na Description do card (ADR 0038). Cada task tem (número, `acao`, `entrada`, `saida`, `executor`, `depende_de`), cobrindo cada critério de fechamento, com a última task conferindo a saída e registrando-a no destino. Não perguntar nem estimar duração de task nem `timebox` (opcionais e do humano, no card); se constarem, avisar quando a soma passar do `timebox`. Não inventar tasks. Mostrar e, com a confirmação, gravar.
- **`Implementation`:** executar só as subtarefas `automação`, registrar o resultado nelas e movê-las de `Backlog` para `UAT` (ADR 0039; confirmar a escrita antes, salvo a autorização do ADR 0039); levar a `Closed` só depois que o usuário confirmar o resultado (registrar quem e quando), ou de volta a `Backlog` se pedir ajuste; nas `humano`, acompanhar e registrar o que o usuário informar. Quem as conclui é o humano. Nunca inventar dado, fonte, número ou prazo; lacuna vira pergunta.
- **`Testing`:** conferir a saída contra os critérios do template e listar o que falta.
- **`Closed`:** conferir que o resultado está registrado onde o template destina; se o destino é um artefato confirmado, ele volta a `Rascunho` (anotar no Histórico) e pede a confirmação humana; se o resultado libera uma rodada da Fase 3, lembrar de `/fase-3 <slug>`.

## 4. Gravar
Escrita no Confluence ou Jira é ação externa: **confirmar antes** (AGENTS.md). Localizar pelo procedimento do ADR 0006. Local: sem confirmação extra.

## Nunca
- Mover card ou épico de estado (exceção: as subtarefas com label `automacao`, ADR 0039).
- Marcar hipótese `Validada` ou `Refutada`, ou elevar nível sem observação.
- Confirmar documento por conta própria.
- Perguntar, preencher ou estimar `timebox` ou duração de task; presumir cenário, elemento, número, critério ou fonte.
- Enviar a pesquisas externas nome de projeto, de pessoas ou clientes, ou texto das fontes.
- Trabalhar tipo ou estado que o template ainda não define.
- Criar contêineres, apagar artefatos ou cards, ou alterar fontes.
