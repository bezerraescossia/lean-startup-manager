# ADR 0041: Resultados em comentários da subtarefa; execução contínua do plano

Status: aceito (2026-12-21). Altera `schemas/card.md`, `specs/4-execucao.md`, `templates/cards/spike.md`, `config/atlassian.yml`, `config/local.yml`, a skill `fase-4` e `METHODOLOGY.md`. Invalida em parte o ADR 0040, só quanto a onde o resultado e as anotações ficam, à forma da execução, à dependência entre subtarefas e à forma da confirmação. O ADR 0040 fica intocado.

Contexto: o humano quer que a automação rode o plano inteiro de uma vez, mas poder validar resultados intermediários. Para isso o resultado de cada subtarefa precisa ficar visível e rastreável por subtarefa.

Decisão:
- **Resultado em comentário:** o resultado de cada subtarefa é registrado em comentário na própria subtarefa, com o título "Resultado (data)", o conteúdo, as fontes e o nível de evidência. Cada execução cria um comentário novo e nunca edita o anterior. A Description da subtarefa guarda só o plano (entrada, saída, `depende_de`, `cobre`). As respostas às pendências e o registro de "parei no passo X" também são comentários da subtarefa.
- **Execução contínua:** a automação executa todas as subtarefas do plano de uma vez, na ordem de `depende_de`, e para ao final ou antes, se surgir pendência (dúvida, inconsistência ou decisão). A pendência para só a subtarefa afetada e as que dependem dela; as independentes continuam. O humano pode pedir, ao invocar, que a execução pare depois de uma subtarefa específica, para validar o resultado intermediário.
- **Dependência:** uma subtarefa depende do resultado entregue da anterior (`UAT` ou `Closed`), e não da confirmação. Se o humano pedir ajuste, a subtarefa volta a `Backlog`, e as que usaram o resultado dela voltam também.
- **Confirmação:** ao final da execução, a automação abre uma única pendência de `confirmação` no card pai, listando as subtarefas em `UAT` com o link do comentário de resultado de cada uma. O responsável confirma todas ou indica quais precisam de ajuste, em comentário no card pai: as confirmadas vão para `Closed`, e as com ajuste voltam a `Backlog`. A confirmação de um resultado intermediário, dada antes do fim, vale da mesma forma.
- **Autorização:** amplia a do ADR 0040 com comentar nas subtarefas.

Consequências:
- O histórico de cada subtarefa fica nos comentários dela.
- O humano responde uma vez, no card pai, e pode interromper a execução para validar um passo.
- Subtarefas anteriores a esta decisão, com resultado na Description, não são reescritas; a regra vale daqui para frente.
