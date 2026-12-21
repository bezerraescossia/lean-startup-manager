# ADR 0028: Lean Canvas único, com perguntas-guia por bloco; o Formulário Canvas deixa de existir

Status: aceito (2026-12-21). Altera `specs/1-discovery.md`, `specs/2-epicos.md`, `specs/3-stories.md`,
`specs/transversal/backends.md`, `specs/transversal/ciclo-de-vida.md`, `templates/artefatos/lean-canvas.md`,
`templates/artefatos/propostas-abordagens.md`, `config/atlassian.yml`, `config/local.yml` e as skills e agentes da
Fase 1 a 3. Remove `templates/artefatos/formulario-canvas.md`. **Invalida, em parte,** o ADR 0007 (item 4: o
Formulário Canvas guarda resposta, base e citação), o ADR 0023 (a regra de que o Formulário continua na ordem
atual) e o ADR 0024 (a regra de que o Canvas é só prosa corrida e de que o Formulário não muda). Os ADRs 0018,
0020, 0021 e 0025 só citam o Formulário Canvas em listas ou exemplos e valem no resto. Nenhum ADR antigo é editado
(ADR 0026).

Contexto: ao executar a Fase 1 da Cenarium, o usuário apontou que o Formulário Canvas e o Lean Canvas são dois
documentos com o mesmo conteúdo: o Formulário reúne as respostas por bloco e o Canvas as reescreve consolidadas.
Propôs ter só o Lean Canvas, criado em branco com as perguntas que guiam cada bloco, respondido nele mesmo e
confirmado depois. Uma primeira redação minha (síntese em prosa mais tabela de respostas com colunas de base e
fonte) foi recusada: a formatação do que o usuário escreve não deve mudar. A redação abaixo é a aprovada.

Decisão:
- Existe um só artefato na etapa de Canvas: o **Lean Canvas**. O `Formulário Canvas` deixa de ser artefato.
- A automação cria o Lean Canvas **em branco**, como `Rascunho`: os nove blocos (ordem do ADR 0023), cada um com
  suas **perguntas-guia**, e mais duas seções fora dos blocos, **Abordagens candidatas (não decididas)** (o "como"
  que o Canvas não crava e que alimenta o PoC) e **Encerramento**, seguidas de **Revisão externa** e **Histórico**.
- A resposta é escrita livremente embaixo de cada pergunta: **prosa onde a pergunta pede texto, lista de bullets
  onde a pergunta pede lista**. Isso substitui a regra do ADR 0024 de prosa sem bullets.
- Quem preenche:
  - Se o usuário pede "use as fontes", a automação responde as perguntas citando `F-<nnn>` e o trecho, escreve
    "sem resposta" onde as fontes não sustentam e o usuário revisa. Não completa lacunas, não marca origem e, em
    fontes conflitantes, registra as duas versões e pergunta.
  - Se o usuário responde direto no documento, a automação só faz **revisão gramatical, sugere melhorias e destaca
    inconsistências**; o usuário decide. Não reescreve o conteúdo dele.
- Passos da Fase 1 (a numeração não muda): o passo 1 é criar o Lean Canvas em branco e preenchê-lo (sem
  confirmação); o passo 2 é a revisão e a confirmação humana, que o marca `Confirmado`. Os passos 3 a 9 não mudam.
- A tabela "Base / Quando e contexto / Fonte" por resposta deixa de existir. A base (opinião, relato ou
  comportamento observado), a data e o contexto são perguntados no **passo 4**, só para as afirmações candidatas a
  fato (nível 2). A regra de que o Canvas fica limpo (sem marcar tipo, fato ou hipótese) continua.
- Os insumos que viviam no Formulário passam a viver no Lean Canvas: a resposta "a equipe sabe como implementar?"
  (pergunta-guia do bloco Solução) e as abordagens candidatas (seção própria). Fases 2 e 3 e os agentes leem de lá.
- O ADR 0023 (ordem de leitura) e o ADR 0025 (Solução ligada ao problema, só o quê) continuam valendo.

Consequências:
- Removidos `templates/artefatos/formulario-canvas.md` e a entrada `formulario-canvas` de `config/atlassian.yml` e
  `config/local.yml`. `lean-canvas.md` é reestruturado.
- Formulários Canvas já criados (Palco Pro) ficam como histórico e não são migrados em massa. Um Lean Canvas
  existente é migrado para o novo formato na próxima edição; a migração é uma alteração de conteúdo e devolve o
  documento `Confirmado` a `Rascunho` (`ciclo-de-vida.md`). Na Cenarium, a migração foi feita junto com este ADR.
- Como o Lean Canvas é o único lugar das respostas, a revisão externa lê o documento inteiro, com as respostas a
  cada pergunta, e não uma síntese separada.
- A automação nunca apaga artefatos: a página "Formulário Canvas — Fontes" da Cenarium, depois de migrada, é
  removida por uma pessoa.
