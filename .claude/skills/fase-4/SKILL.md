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
- **`Elaboration`:** preencher os campos que o template pede, a partir do card, da Lista, dos Canvas e das fontes (`F-nnn` e trecho). O que não tem suporte fica "a definir" e vira pergunta. Valor que só o humano dá (por exemplo, `timebox`) é perguntado, nunca presumido, e nunca passa da duração restante do épico. Mostrar e, com a confirmação, gravar na Description do card.
- **`Plan`:** escrever as tasks (número, `acao`, `entrada`, `saida`, `executor`, `depende_de`), cobrindo cada critério de fechamento, com a última task conferindo a saída e registrando-a no destino. Pedir ao humano a duração de cada task `humano` e avisar se a soma passar do `timebox`; nunca estimar. Não inventar tasks. Mostrar e, com a confirmação, gravar.
- **`Implementation`:** executar só as tasks `automação`; nas tasks `humano`, acompanhar e registrar o que o usuário informar. Nunca inventar dado, fonte, número ou prazo; lacuna vira pergunta.
- **`Testing`:** conferir a saída contra os critérios do template e listar o que falta.
- **`Closed`:** conferir que o resultado está registrado onde o template destina; se o destino é um artefato confirmado, ele volta a `Rascunho` (anotar no Histórico) e pede a confirmação humana; se o resultado libera uma rodada da Fase 3, lembrar de `/fase-3 <slug>`.

## 4. Gravar
Escrita no Confluence ou Jira é ação externa: **confirmar antes** (AGENTS.md). Localizar pelo procedimento do ADR 0006. Local: sem confirmação extra.

## Nunca
- Mover card ou épico de estado.
- Marcar hipótese `Validada` ou `Refutada`, ou elevar nível sem observação.
- Confirmar documento por conta própria.
- Presumir `timebox`, duração de task, cenário, elemento, número, critério ou fonte.
- Enviar a pesquisas externas nome de projeto, de pessoas ou clientes, ou texto das fontes.
- Trabalhar tipo ou estado que o template ainda não define.
- Criar contêineres, apagar artefatos ou cards, ou alterar fontes.
