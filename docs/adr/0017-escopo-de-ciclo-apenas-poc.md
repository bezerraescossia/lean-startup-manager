# ADR 0017: Escopo de ciclo `apenas_factibilidade` vira `apenas_poc`

Status: aceito (2026-12-18). Altera `schemas/enquadramento.md`, `specs/0-enquadramento.md`, `specs/2-epicos.md`,
`specs/3-stories.md`, `specs/transversal/roteamento.md`, `templates/artefatos/enquadramento.md`,
`templates/artefatos/mvp-canvas.md`, `schemas/epico.md`, `.claude/skills/fase-0/SKILL.md`,
`.claude/skills/fase-2/SKILL.md`, `.claude/skills/fase-3/SKILL.md` e `.claude/agents/validador-de-fase.md`.
Resolve a pendência deixada em aberto pela ADR 0015 e em `TODO.md`.

Contexto: a ADR 0012 já havia trocado "etapa de factibilidade" por "etapa de PoC" em todo lugar, exceto no valor do
enum `escopo` do Enquadramento (`apenas_factibilidade`) e nas referências de prazo ("2 semanas para a factibilidade"),
porque o projeto Cenarium tinha Enquadramento e Lean Canvas já confirmados com o termo antigo. No estado atual do
ambiente não há projeto Cenarium nem em `projects/` nem no espaço Confluence acessível, de modo que esse motivo não
se aplica. Pedido do usuário: usar "PoC" em vez de "factibilidade" para o público geral, por ser mais compreensível.

Decisão:
- O enum `escopo` do Enquadramento passa a ser `apenas_poc` \| `mvp_completo` (era `apenas_factibilidade`).
- Toda referência de prazo "2 primeiras para a factibilidade" (sugestão da metodologia para o limite do épico de PoC)
  passa a "2 primeiras para o PoC", alinhando com `METHODOLOGY.md` (linha 114), que já usava "PoC" e nunca usou
  "factibilidade" nesse ponto.
- **Não muda:** a classe de hipótese `factibilidade_tecnica` ("conseguimos construir?") e toda prosa que se refere a
  ela ("hipótese de factibilidade técnica", "hipóteses de factibilidade" quando é elipse dessa classe). A classe é um
  atributo da hipótese; "PoC" é o tipo de épico que a testa — nem toda hipótese de `factibilidade_tecnica` passa por
  um PoC (evidência de nível 1 sólida pode dispensá-lo).
- Se um projeto futuro tiver um Enquadramento já confirmado com `apenas_factibilidade`, a migração do valor do campo
  é tratada como qualquer mudança em documento confirmado (`specs/transversal/ciclo-de-vida.md`): só na próxima
  alteração, não retroativa.

Consequências:
- `TODO.md`: item "Nome do escopo `apenas_factibilidade` e do campo `fracao_poc`" resolvido na parte do escopo;
  `fracao_poc` não muda (já usa "poc") e sai do item.
- ADRs 0012 e 0015 não são editadas (registro histórico); esta ADR as substitui nesse ponto específico.
