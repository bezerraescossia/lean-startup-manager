# ADR 0035: Fase 4 definida por partes, começando pelo spike

Status: aceito (2026-12-21). Altera `specs/4-execucao.md`, `schemas/card.md`, `templates/cards/spike.md`, a skill `fase-4` e `METHODOLOGY.md`. Não invalida nenhum ADR.

Contexto: o teste do fluxo da Cenarium chegou à Fase 4 com o spike CEN-6 (`produz: ponto_de_chegada`) em `Elaboration`. A spec da Fase 4 listava em aberto o formato do detalhamento e das tasks por tipo de card, o que a automação executa em `Implementation` e a skill `fase-4`, e o template do spike só tinha `pergunta`, `timebox` e `achados`.

Decisão: a Fase 4 é definida por partes, um tipo de card por vez, começando pelo **spike**. Os outros tipos (`experiment`, `story`, `enabler`, `bug`) seguem "a definir" e a skill `fase-4` para ao encontrá-los, cada um com seu ADR quando for definido.

Spike, por estado:
- **`Elaboration`:** a automação preenche `pergunta`, `saida_esperada` (no `produz: ponto_de_chegada`, a da Fase 3: cenários finais, elementos e dimensões de complexidade, cada um com fonte), `criterio_de_fechamento`, `timebox` (duração e pessoas, informado pelo humano, nunca acima da duração restante do épico) e `fontes` a consultar. O que não tem suporte fica "a definir" e vira pergunta ao humano.
- **`Plan`:** tasks numeradas na Description do card, cada uma com ação, entrada, saída verificável e quem executa (`automação` ou `humano`).
- **`Implementation`:** a automação executa só as tasks `automação` (ler fontes, pesquisar na web com termos genéricos, redigir rascunho) e registra os `achados` com fonte e nível; nas tasks `humano`, acompanha e registra o que for informado.
- **`Testing`:** a automação confere a saída contra o `criterio_de_fechamento` e lista o que falta.
- **`Closed`:** no `ponto_de_chegada`, a saída vai à seção 6 do PoC Canvas, que volta a `Rascunho` para confirmação humana, e a Fase 3 retoma. Em levantamento, os achados entram como evidência no item da Lista (nível 1 sem execução); a automação nunca marca `Validada` ou `Refutada`.

Skill `fase-4`, primeira versão: recebe o slug e o ID do card, lê o estado, age conforme a tabela acima, nunca move card, para em tipo não definido e confirma antes de escrever no Jira.

Consequências:
- O CEN-6 pode ser elaborado e executado com procedimento definido; os demais tipos esperam.
- A Fase 4 cresce em ADRs pequenos, sem especificar de antemão o que ainda não foi exercitado.
