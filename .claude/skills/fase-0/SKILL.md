---
name: fase-0
description: Executa a Fase 0 (Enquadramento) da metodologia Lean Startup para um projeto: cria ou atualiza o artefato Enquadramento (nome, objetivo, tipo, stakeholders, decisor, orçamento por ciclo, limites do MVP, duração do sprint, restrições), derivando de fontes quando houver e perguntando o que faltar. Usar quando o usuário pedir para enquadrar, iniciar ou definir decisor e orçamento de um projeto em projects/<slug>/.
argument-hint: <slug-do-projeto>
---

# Fase 0: Enquadramento

A spec manda. Esta skill é só o procedimento; em caso de divergência, vale `specs/0-enquadramento.md`.

**Argumento:** `$ARGUMENTS` é o `slug` do projeto (pasta em `projects/`). Uso: `/fase-0 cenarium`. Se vier vazio, listar `projects/` e perguntar. Se não existir `projects/<slug>/project.yml`, parar e avisar (a skill não cria o projeto).

## 1. Preparar
Ler, nesta ordem:
1. `AGENTS.md`
2. `projects/<slug>/project.yml`, validado contra `schemas/project.md`
3. `specs/0-enquadramento.md`, `schemas/enquadramento.md`, `templates/artefatos/enquadramento.md`
4. `specs/transversal/backends.md` e a config do backend escolhido (`config/local.yml` ou `config/atlassian.yml`)

Verificar os pré-requisitos do backend (`backends.md`). Se faltar contêiner (espaço, página raiz, projeto), **parar e avisar**; nunca criar.

## 2. Localizar o Enquadramento
Usar `localizar(enquadramento)` (`backends.md`).
- **Inexistente:** seguir para o passo 3 com o template em branco.
- **Existe com status `Rascunho`:** ler e continuar preenchendo o que falta.
- **Existe com status `Confirmado`:** dizer ao usuário e perguntar se quer registrar uma atualização (novo ciclo, mudança de decisor, stakeholder ou restrição). Se não, encerrar. Se sim, só acrescentar, nunca sobrescrever, e registrar no Histórico com data e motivo.
- **Ambíguo:** parar e perguntar (ADR 0006).

## 3. Coletar
1. Se `projects/<slug>/fontes/` tem fontes, ler `INDEX.md` e as fontes relevantes (fontes binárias: ler `fontes/texto/F-<nnn>.txt`; se não existir, extrair o texto com `python3 -I` para esse arquivo, uma vez, conforme `templates/fontes-indice.md`). Extrair só o que responde aos passos da spec.
2. Itens que vêm de uma fonte citam `F-<nnn>` e trecho. Não marcar origem de nenhum outro modo (sem etiquetas "derivado" ou "informado"). A página inteira fica `Rascunho` até a confirmação.
3. O que as fontes não sustentam não é completado. Se o campo é **obrigatório** (ex.: interesse de cada stakeholder), perguntar ao usuário no passo 4; "sem resposta" só serve para campos opcionais ou enquanto se espera a resposta, nunca na página a confirmar.
4. Fontes conflitantes: registrar as duas versões e perguntar qual vale.
5. Fontes sugerem um candidato a decisor, a orçamento ou a limite? Apresentar como **candidato a confirmar**, nunca como valor definitivo.

## 4. Perguntar
Perguntar ao usuário o que falta, poucos itens por vez, e **sempre** estes três, mesmo que as fontes pareçam responder:
- **Decisor:** "Quem pode encerrar o projeto?" Exigir uma pessoa nomeada. Recusar comitê, equipe, cargo sem nome, "a definir".
- **Orçamento por ciclo:** escopo do ciclo (`apenas_poc` ou `mvp_completo`), tempo (duração e pessoas) e dinheiro (valor e moeda, ou `sem orçamento financeiro`).
- **Limites do MVP:** duração máxima e limite do épico de PoC, exigidos só se algum ciclo for `mvp_completo`. Se todos forem `apenas_poc`, registrar "não aplicável" com o motivo (não pedir nem inventar limite). Pode citar a referência da metodologia (MVP até 8 semanas, 2 para o PoC) como sugestão; nunca adotá-la sem resposta.
- **Sprint:** duração fixa (cadência de revisão do mapa de hipóteses; toda fatia vertical deve caber nele). Pode citar a referência da metodologia (1 a 4 semanas) como sugestão; nunca adotá-la sem resposta.

Nunca estimar, arredondar ou escolher um valor por conta própria.

## 5. Validar
Aplicar as validações de `specs/0-enquadramento.md` e as regras de `schemas/enquadramento.md`. Se algo falhar, explicar e voltar ao passo 4. Não publicar página inválida. Depois de gravar, acionar o agente `validador-de-fase` (fase 0) para uma verificação independente e relatar o resultado dele ao usuário.

## 6. Confirmar e gravar
1. Mostrar a página inteira.
2. Pedir a confirmação. Perguntar quem confirma (nome) e registrar a data.
3. Sem confirmação: gravar como `Rascunho`. Com confirmação: `Confirmado`, com `confirmado_por`, `confirmado_em` e entrada no Histórico (`specs/transversal/ciclo-de-vida.md`).
4. Gravar com `criar` ou `atualizar` (`backends.md`). Local: sem confirmação extra. Confluence: confirmar antes de escrever.

## 7. Encerrar
Informar o resultado contra o **critério de conclusão**: a página existe e o decisor foi nomeado.
- Cumprido: dizer que a Fase 1 pode começar.
- Não cumprido: dizer o que falta. **A Fase 1 não começa** sem decisor nomeado; não seguir com "a definir".
Listar pendências (campos "sem resposta", itens não confirmados).

## Nunca
- Preencher decisor, orçamento, limites ou duração do sprint sem confirmação humana.
- Criar espaço, página raiz ou projeto.
- Apagar ou sobrescrever histórico.
- Alterar fontes.
