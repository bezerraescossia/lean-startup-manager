---
name: fase-4
description: Executa a Fase 4 (Execução) da metodologia Lean Startup para um card: trabalha o card conforme o estado em que um humano o colocou (Elaboration, Plan, Implementation, Testing, Closed), seguindo o template do tipo do card. Os templates de spike, enabler e experiment têm seções por estado; story e bug param com aviso.
argument-hint: <slug-do-projeto> <ID-do-card>
---

# Fase 4: Execução

A spec manda. Esta skill é só o procedimento; em divergência, valem `specs/4-execucao.md` ("Como cada estado é preenchido"), `schemas/card.md` e o template do tipo em `templates/cards/`.

**Argumento:** `cenarium CEN-6` = slug do projeto e ID do card. Se faltar o slug, listar `projects/` e perguntar; se faltar o card, listar os cards que não estão em `Backlog` nem `Closed` e perguntar. Sem `projects/<slug>/project.yml`, parar e avisar.

## 1. Preparar
Ler, nesta ordem: `AGENTS.md`; `projects/<slug>/project.yml` (schema `schemas/project.md`); `specs/4-execucao.md`, `specs/transversal/ciclo-de-vida.md`, `specs/transversal/backends.md`, `specs/transversal/niveis-de-evidencia.md`; `schemas/card.md`, `schemas/evidencia.md`; a config do backend escolhido. Verificar os pré-requisitos do backend; faltando contêiner, **parar e avisar**.

**Código (ADR 0044):** se o projeto declara `codigo` no `project.yml`, ler a lista. Antes de escrever código, o card precisa ter `componente` (um `nome` de `codigo`); sem ele, perguntar ao humano, nunca escolher. Escrever só no `caminho` desse componente; se não existir, parar e avisar (nunca criar nem clonar o repositório).

## 2. Ler o card
Ler o card e o épico pai (estado, `revisoes`, `responsavel`, duração máxima do ciclo). Dizer ao usuário o tipo e o estado. Ler o template do tipo (`templates/cards/<tipo>.md`).
- **O template não tem seção para o estado atual** (ou o tipo não tem template com seções por estado): dizer que a Fase 4 desse tipo ou estado ainda não está definida (`specs/4-execucao.md`, "Em aberto") e **parar**.
- **Estado `Backlog` ou `Ready for Implementation`:** nada a fazer; dizer que um humano precisa mover o card. **Nunca mover card.**

## 3. Agir conforme o estado
Seguir a seção do estado no template do tipo e as regras comuns da spec:
- **`Elaboration`:** preencher os campos que o template pede, a partir do card, da Lista, dos Canvas e das fontes (`F-nnn` e trecho). O que não tem suporte fica "a definir" e vira pergunta. Mostrar e, com a confirmação, gravar na Description do card.
- **`Plan`:** escrever as tasks, que viram subtarefas do card (tipo `task`; no Jira, Subtarefa; título "T<n>: <acao>"; `entrada`, `saida`, `depende_de` e, só se a saída depende de julgamento humano, `revisao_humana`, pelo número na descrição; sem `executor` nem label, toda subtarefa é da automação), nunca na Description do card (ADR 0038). Cada task é um passo que a automação executa e tem (número, `acao`, `entrada`, `saida`, `depende_de`); decisão ou confirmação humana não vira task, vira pendência. As tasks cobrem cada critério de fechamento, com a última task conferindo a saída e registrando-a no destino. Não perguntar nem estimar duração de task nem `timebox` (opcionais e do humano, no card); se constarem, avisar quando a soma passar do `timebox`. Não inventar tasks. Mostrar e, com a confirmação, gravar.
- **`Implementation`:** ler os comentários do card pai (respostas do responsável às pendências) e retomar do passo em que cada subtarefa parou, registrando a resposta em comentário da subtarefa (quem e quando). Executar **todas** as subtarefas de uma vez, na ordem de `depende_de`, parando ao final ou antes, se surgir pendência (só a subtarefa afetada e as que dependem dela param; as independentes continuam). Se o usuário pedir, parar depois de uma subtarefa indicada. Registrar o resultado de cada subtarefa em **comentário nela** ("Resultado (data)": conteúdo, fontes, nível; um comentário novo por execução, nunca editar o anterior) **verificar a `saida`** e, sem pendência, movê-la de `Backlog` para `Closed` (ADR 0047); só a task com `revisao_humana` vai para `UAT`; uma subtarefa depende do resultado entregue da anterior, não da confirmação. Ao final, havendo subtarefa em `UAT`, abrir **uma única** pendência de `confirmação` no card pai, listando-as com o link do resultado de cada uma (sem `UAT`, informar o resultado no pai e na conversa); levar a `Closed` as que o responsável confirmar e a `Backlog` as que pedir ajuste (e as que usaram o resultado delas). Antes e durante cada passo, conferir o que entra contra o já decidido (fontes, decisões, artefatos confirmados). Se precisar de decisão humana (dúvida, inconsistência ou decisão): parar no passo, manter a subtarefa em `Backlog`, registrar em comentário dela onde parou e comentar a pendência no pai (uma por comentário: chave e número da subtarefa, passo, tipo, pergunta e opções). Só o comentário do responsável do pai vale como resposta; sem responsável, avisar na conversa. **Última task (ADR 0048):** preencher o campo `resultado` do card pai: no spike, a resposta à `pergunta` (com a base); no card que gera código, o commit, que a automação cria no `caminho` do componente, só com os arquivos do card e a chave do card na mensagem, sem push; `caminho` que não é repositório git: parar e abrir pendência, nunca `git init`; campo ausente no backend: avisar e registrar em comentário no pai. Mover subtarefas, comentar nelas e no pai e editar o campo `resultado` estão autorizados pelos ADRs 0040, 0041, 0047 e 0048; confirmar antes qualquer outra escrita no Jira. Nunca inventar dado, fonte, número ou prazo.
- **`Testing`:** conferir a saída contra os critérios do template e listar o que falta.
- **`Closed`:** conferir que o campo `resultado` está preenchido (ADR 0048) e que o resultado está registrado onde o template destina; se o destino é um artefato confirmado, ele volta a `Rascunho` (anotar no Histórico) e pede a confirmação humana (num Canvas por fases, desmarca só a linha da fase da seção alterada, ADR 0043); se o resultado libera uma rodada da Fase 3, lembrar de `/fase-3 <slug>`.

## 4. Gravar
Ao gravar a descrição do card, usar os **rótulos em português normal** de `schemas/card.md` ("Rótulos no card", ADR 0046), nunca os identificadores em snake case.

Escrita no Confluence ou Jira é ação externa: **confirmar antes** (AGENTS.md). Localizar pelo procedimento do ADR 0006. Local: sem confirmação extra.

## Nunca
- Mover card ou épico de estado (exceção: as subtarefas do plano, ADRs 0039 e 0040).
- Marcar hipótese `Validada` ou `Refutada`, ou elevar nível sem observação.
- Confirmar documento por conta própria.
- Perguntar, preencher ou estimar `timebox` ou duração de task; presumir cenário, elemento, número, critério ou fonte.
- Enviar a pesquisas externas nome de projeto, de pessoas ou clientes, ou texto das fontes.
- Trabalhar tipo ou estado que o template ainda não define.
- Criar contêineres, apagar artefatos ou cards, ou alterar fontes.
