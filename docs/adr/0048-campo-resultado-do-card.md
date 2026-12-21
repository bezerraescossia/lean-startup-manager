# ADR 0048: Campo Resultado do card (resposta do spike e commit do código)

Status: aceito (2026-12-21). Altera `schemas/card.md`, `specs/4-execucao.md`, `templates/cards/spike.md`, `enabler.md`, `experiment.md` e `bug.md`, `METHODOLOGY.md`, `config/atlassian.yml`, `config/local.yml` e a skill `fase-4`. Complementa os ADRs 0041, 0044 e 0045 e invalida em parte o ADR 0045, só quanto a onde o resultado do enabler fica (comentário do card, agora o campo `resultado`). Os ADRs anteriores ficam intocados.

Contexto: o resultado de um card ficava espalhado em comentários (um por subtarefa e um no card pai), sem um lugar único para ler o desfecho. O humano quer ver, no próprio card, a resposta do spike e o commit do código.

Decisão:
- **Campo `resultado`** do card (no Jira, o campo "Resultado"; no backend local, a seção "Resultado" do arquivo do card), preenchido pela automação na última task do plano, antes de o humano mover o card para `Closed`.
- **Spike:** a resposta à `pergunta`, com a base (achados, fonte, nível de evidência). O detalhe fica nos comentários das subtarefas e na evidência da Lista.
- **Card que gera código:** o commit (hash, `componente`, `remoto` se houver, mensagem). Spike que também escreve código traz a resposta e o commit. No enabler, o campo traz como ficou, como reproduzir e a saída da verificação, mais o commit, se houver código.
- **Commit:** a automação o cria no `caminho` do componente, só com os arquivos do card e a chave do card na mensagem, **sem push**. Se o `caminho` não é um repositório git, para e abre pendência; nunca roda `git init` nem clona (ADR 0044).
- **Autorização:** a automação pode editar o campo `resultado` do card, só ele e só nesse fluxo. Se o campo não existir no backend, avisa e registra o resultado em comentário no card pai. Ela não cria campos.

Consequências:
- O desfecho de cada card fica num lugar só, rastreável até o commit.
- O experimento mantém o resultado do teste no PoC Canvas (seção 10); o campo traz o commit, se houver código.
- Cards fechados antes desta decisão não são reescritos pela automação, salvo pedido do humano.
