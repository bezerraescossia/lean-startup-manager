# ADR 0040: Subtarefas sempre automatizadas; decisão humana vira pendência no card pai

Status: aceito (2026-12-21). Altera `schemas/card.md`, `specs/3-stories.md`, `specs/4-execucao.md`, `templates/cards/spike.md`, `config/atlassian.yml`, `config/local.yml`, a skill `fase-4` e `METHODOLOGY.md`. Invalida em parte os ADRs 0038 e 0039, só quanto a `executor`, à label `automacao` e à tarefa `humano`. Os dois ficam intocados.

Contexto: o plano do spike tinha subtarefas para o humano (decidir, responder, confirmar), que ficavam paradas esperando alguém. O humano prefere responder num único lugar, no card pai.

Decisão:
- Toda subtarefa é executada pela automação. O campo `executor` e a label `automacao` saem. A automação gerencia o estado de todas as subtarefas (`Backlog`, `UAT`, `Closed`), nos termos do ADR 0039.
- **Pendência:** quando precisa de decisão humana, a automação para naquele passo, mantém a subtarefa em `Backlog`, anota na Description da subtarefa em que passo parou e cria um comentário no card pai por pendência, com a chave e o número da subtarefa (por exemplo, "CEN-13, T3"), o passo em que parou, o tipo (`dúvida`, `inconsistência`, `decisão` ou `confirmação`) e a pergunta, com as opções quando houver.
- **Resposta:** o responsável do card pai responde em comentário no próprio card pai; só o comentário do responsável vale como resposta. A automação retoma quando é invocada de novo (`/fase-4`): lê os comentários do pai desde a pendência, registra a resposta (quem e quando) na subtarefa e continua do passo em que parou. Sem responsável no card pai, avisa na conversa e não retoma.
- **Confirmação do resultado:** continua humana. A automação entrega o resultado, move a subtarefa para `UAT` e abre uma pendência do tipo `confirmação` no card pai. Só depois do comentário do responsável confirmando, leva a `Closed`; se ele pedir ajuste, a subtarefa volta a `Backlog`.
- **Inconsistência:** antes e durante a execução, a automação confere o que entra contra o que já foi decidido (fontes, decisões registradas, artefatos confirmados). Se houver conflito, para e abre pendência do tipo `inconsistência`, sem escolher um lado.
- **Autorização:** a automação pode mover as subtarefas e comentar no card pai dentro desse fluxo. Não vale para nenhum outro card.
- **Plano:** cada task é um passo que a automação consegue executar. Decisão ou confirmação humana não vira task: aparece como pendência quando o passo precisar dela.

Consequências:
- O humano responde tudo no card pai, sem subtarefas próprias.
- Subtarefas criadas antes desta decisão com executor humano não são apagadas pela automação; o humano as fecha ou exclui.
