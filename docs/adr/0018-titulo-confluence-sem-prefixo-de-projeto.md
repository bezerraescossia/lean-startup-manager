# ADR 0018: Título do artefato no Confluence sem o prefixo do projeto

Status: aceito (2026-12-18). Altera `config/atlassian.yml` e os templates de artefato que declaram "Título da página"
(`enquadramento.md`, `formulario-canvas.md`, `lean-canvas.md`, `lista-hipoteses.md`, `mvp-canvas.md`, `poc-canvas.md`,
`propostas-abordagens.md`). `registro-decisao.md` ainda está "a definir", sem essa linha; seu padrão de título já sai
sem prefixo direto de `config/atlassian.yml`. Não altera `templates/cards/*` (títulos de card no Jira, backend
diferente, sem a mesma redundância).

Contexto: a ADR 0006 prefixava todo título de artefato no Confluence com `<Projeto>` para evitar colisão entre
projetos que dividissem o mesmo espaço. No uso real, cada projeto tem seu próprio espaço dedicado (ex.: Palco Pro =
espaço `PP`), cujo nome já é o do projeto — o prefixo fica redundante (a página "Palco Pro — Enquadramento" vive
dentro do espaço "Palco Pro"). Pedido do usuário ao ver a primeira página criada (Palco Pro).

Decisão:
- Os títulos em `confluence.titulos` (`config/atlassian.yml`) perdem o prefixo `<Projeto> — `: por exemplo,
  `enquadramento` passa a "Enquadramento" (era "`<Projeto>` — Enquadramento"). Qualificadores como `<Stakeholder>`,
  `<E-nnn>` e `(ciclo <n>)` continuam.
- O procedimento de localização (ADR 0006) não muda: busca por título exato, escopo = espaço inteiro, filho direto da
  `pagina_raiz`. Só o padrão do título muda.
- **Se o título buscado tiver mais de um resultado** (caso, agora possível, de um espaço que viesse a hospedar mais
  de um projeto), isso já cai na regra geral de ambiguidade de `specs/transversal/backends.md` ("Dúvida vira
  pergunta"): parar e perguntar, nunca criar. A proteção que o prefixo dava passa a ser essa regra, não o nome.

Consequências:
- Páginas já criadas com o prefixo antigo (ex.: "Palco Pro — Enquadramento") são renomeadas na próxima alteração; não
  há migração em massa automática.
- `ADR 0006` não é editada (registro histórico); esta ADR a substitui nesse ponto específico.
