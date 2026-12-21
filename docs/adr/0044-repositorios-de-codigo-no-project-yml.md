# 0044: Repositórios de código declarados no `project.yml`

Status: aceito (2026-12-21). Altera `templates/project.yml`, `schemas/project.md`, `schemas/card.md`, `specs/4-execucao.md`, a skill `fase-4` e `AGENTS.md`. Complementa o ADR 0004 (o `project.yml` guarda só ponteiros e escolhas de backend), sem invalidá-lo.

Contexto: a Fase 4 passa a escrever código, e o `project.yml` não dizia onde ele vive. Uma solução pode ter vários componentes (por exemplo, microserviços) em repositórios diferentes.

Decisão:
- Novo campo opcional `codigo[]` no `project.yml`: um item por componente, com `nome` (único, `[a-z0-9-]+`), `caminho` (pasta local, absoluta ou relativa à pasta do projeto), `remoto` (opcional, URL sem segredos) e `descricao` (opcional). Só o `caminho` local é obrigatório; o `remoto` é opcional.
- O código nunca é copiado para este repositório. O `caminho` precisa existir; a automação nunca cria nem clona o repositório e, se faltar, para e avisa (princípio dos contêineres).
- Novo campo `componente` no card, obrigatório só se o projeto declara `codigo` e o card escreve código: o `nome` do item onde o card atua. Sem ele, a Fase 4 pergunta ao humano em vez de escolher.
- Só a Fase 4 escreve código, e só no `caminho` do `componente` do card. As Fases 0 a 3 não tocam nele.

Consequências:
- Projetos sem `codigo` (como PoC só de levantamento) não mudam.
- Os cards existentes não são migrados: `componente` só é exigido quando o card for elaborado para escrever código.
