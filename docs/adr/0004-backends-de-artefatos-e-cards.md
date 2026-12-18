# ADR 0004: Backends configuráveis para artefatos e cards

Status: aceito (2026-12-18). Substitui o ADR 0001.

Decisão:
- Artefatos têm backend `confluence` ou `local`; cards têm backend `jira` ou `local`. A escolha é por projeto,
  em `projects/<slug>/project.yml`, e os dois backends são independentes.
- Para cada projeto, a fonte do estado é o backend escolhido; não há espelho entre backends.
- Specs, schemas e templates são agnósticos de backend. Detalhes de cada backend ficam em `config/atlassian.yml`
  e `config/local.yml`.
- No backend local, artefatos são `.md` em `projects/<slug>/artefatos/` e cards são `.md` com frontmatter YAML
  em `projects/<slug>/cards/`.

Consequências:
- Projeto 100% local funciona sem Atlassian e dá diff/versionamento; projeto no Atlassian não.
- A automação precisa de uma interface comum de leitura/escrita com duas implementações por tipo.
- Migrar um projeto de backend é uma operação explícita (a definir), não sincronização contínua.
- `projects/` deixa de ter só ponteiros: pode conter artefatos e cards.
