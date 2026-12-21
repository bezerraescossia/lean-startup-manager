# ADR 0032: Cards dos épicos criados antes dos Canvas na Fase 2

Status: aceito (2026-12-21). Altera `specs/2-epicos.md`, `schemas/epico.md`, `templates/cards/epico-poc.md`, `METHODOLOGY.md` (Fase 2), a skill `fase-2` e o agente `validador-de-fase`. Resolve o "Em aberto" do ADR 0030 (título do PoC Canvas); complementa os ADRs 0030 e 0031; não invalida nenhum ADR.

Contexto: o título do PoC Canvas é "PoC Canvas — E-nnn" e o ID do épico só existe depois da criação do card, mas a Fase 2 escrevia os Canvas antes dos cards. Além disso, a validação da spec ainda exigia `valida_para` em todo épico de PoC, o que contradiz o ADR 0030 (vazio em projeto só de PoC), e o título do card só previa "PoC do MVP" e "PoC da Feature".

Decisão:
- **Ordem da Fase 2:** primeiro os **cards** dos épicos em `Backlog`, na ordem MVP, Features e PoC (o PoC por último porque `valida_para` aponta para um card existente); depois os **Canvas** (PoC, MVP, Feature), que usam o ID do card no título (PoC Canvas) e a que o card passa a apontar (`poc_canvas`, `mvp_canvas`, `feature_canvas`).
- **`duracao_maxima` no `Backlog`:** a duração é definida pelo humano no Canvas (ADR 0030), então o card nasce com ela **vazia** e a preenche quando o Canvas é escrito. O épico só sai de `Backlog` (para `Elaboration`) com a duração preenchida e o Canvas escrito.
- **Título do card de PoC:** "<Projeto> — PoC do MVP", "<Projeto> — PoC da Feature <nome>" ou, quando o projeto só tem PoC no escopo, "<Projeto> — PoC do projeto".
- **Validação:** `valida_para` do épico de PoC é exigido só quando há ciclo `mvp` ou `feature` (o texto da spec é alinhado ao ADR 0030 e à regra 5 do schema).

Consequências:
- O título do PoC Canvas não fica mais sem identidade; atualiza-se o card com o ponteiro ao Canvas (no Jira, uma edição do card).
- Os cards de épico existem em `Backlog` sem duração até o Canvas ser escrito; o validador trata a duração ausente em `Backlog` como Aviso e, fora de `Backlog`, como Erro.
