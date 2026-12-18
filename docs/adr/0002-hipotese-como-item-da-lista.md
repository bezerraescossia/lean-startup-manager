# ADR 0002: Hipótese é item da lista de hipóteses (artefato), não card

Status: **revisado** (2026-12-18). A versão anterior, "hipótese como issue type no Jira", contradizia a METHODOLOGY.md.

Decisão: hipóteses vivem no artefato **Lista de hipóteses** (Confluence ou local, conforme ADR 0004), cada uma
com ID estável (`H-<nnn>`), classe, importância, nível de evidência, critérios de sucesso e de falha, dependências
e status. Cards (épicos, stories, PoCs) são criados nas Fases 2 e 3 e **referenciam** os IDs das hipóteses
que validam. A hipótese em si nunca é um card.

Consequências:
- Não há issue type de hipótese no Jira nem arquivos de card para hipóteses no backend local.
- A lista é editável e é a fonte; a matriz de evidência x importância é derivada dela.
- A rastreabilidade hipótese -> trabalho vem dos cards (campo "hipóteses que valida"), não da lista.
