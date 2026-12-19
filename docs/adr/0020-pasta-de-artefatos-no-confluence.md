# ADR 0020: Artefatos ficam numa pasta "Artefatos", filha da página raiz

Status: aceito (2026-12-18). Altera `specs/transversal/backends.md`, `config/atlassian.yml` e
`templates/artefatos/enquadramento.md` e `lean-canvas.md` (campo "Pai"). Ajusta, sem revogar, o procedimento de
localização da ADR 0006.

Contexto: pedido do usuário, ao ver os artefatos do Palco Pro (Enquadramento, 5 Formulários Canvas, Lean Canvas)
todos como filhos diretos da página raiz — com vários Formulários Canvas (um por stakeholder), a página raiz fica
poluída. Durante a mudança, notei uma divergência pré-existente: `templates/artefatos/lean-canvas.md` já dizia
"Pai: página de enquadramento do projeto" (Lean Canvas filho do Enquadramento), enquanto a ADR 0006 e
`backends.md` descrevem todo artefato como filho direto da `pagina_raiz`. Essa divergência nunca tinha sido notada
nem seguida (o Lean Canvas do Palco Pro foi criado como filho da raiz). Resolvida nesta ADR: flat, dentro da nova
pasta.

Decisão:
- Dentro da `pagina_raiz` do projeto, a automação cria (se não existir) uma pasta chamada **"Artefatos"** (tipo
  `folder` do Confluence), filha direta da `pagina_raiz`.
- **Todo artefato de `templates/artefatos/` é filho direto dessa pasta**, não mais da `pagina_raiz` diretamente.
  Continuam flat entre si (nenhum artefato é filho de outro artefato) — corrige a divergência do Lean Canvas.
- `localizar` (ADR 0006) passa a buscar por título exato dentro da pasta "Artefatos" (que é descendente da
  `pagina_raiz`), não mais só filho direto dela. O restante do procedimento (criar, ambiguidade, pergunta em caso de
  dúvida) não muda.
- A pasta em si **não é um artefato**: não tem template, status nem confirmação. É criada uma vez por projeto, na
  primeira escrita no Confluence.

Consequências:
- Projetos já existentes com artefatos soltos na raiz (caso do Palco Pro) são reorganizados: a pasta é criada e os
  artefatos existentes movidos para dentro dela, preservando conteúdo, histórico e versões (operação de mover, não
  de recriar).
- `config/atlassian.yml` ganha o nome da pasta.
