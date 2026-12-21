# 0045: Seções por estado do template de enabler; ação fora da pasta do projeto vira pendência

Status: aceito (2026-12-21). Altera `templates/cards/enabler.md`, `schemas/card.md`, `specs/4-execucao.md` e `TODO.md`. Não invalida nenhum ADR anterior; segue o modelo do spike (ADR 0036) e usa os ADRs 0039 a 0041 (subtarefas, pendências e resultados em comentários).

Contexto: ao rodar `/fase-4 cenarium CEN-25` (enabler do ambiente de Blender), a skill parou porque o template do enabler só listava os campos `o_que_habilita` e `pronto_quando`, sem seções por estado.

Decisão:
- O template do enabler ganha as seções `Criação`, `Elaboration` (`o_que_habilita`, `pronto_quando` verificável, `restricoes`, `fontes[]`, `componente` se escreve código, `timebox` do humano), `Plan`, `Implementation`, `Testing` e `Closed`.
- **Resultado só no card:** ao fechar, o resultado (como ficou, como reproduzir, versões, saída da verificação) fica no próprio card, sem virar evidência na Lista nem entrar em outro artefato. O enabler não valida hipótese.
- **Ação fora da pasta do projeto vira pendência** de confirmação no card pai antes de executar (instalar pacote no sistema, configuração global, baixar binário). Regra comum a todos os tipos, em `specs/4-execucao.md`.
- Só software livre e execução local, salvo decisão humana registrada; nenhum segredo, token ou dado do projeto em comando, URL ou pesquisa externa.

Consequências:
- A Fase 4 do enabler passa a existir (Elaboration, Plan, Implementation, Testing, Closed). Os templates de `experiment`, `story` e `bug` continuam sem seções por estado.
- Na `Elaboration` do CEN-25, a automação pergunta ao humano a versão do Blender, o `pronto_quando` e se instalar fora da pasta do projeto é permitido; não presume nenhum.
