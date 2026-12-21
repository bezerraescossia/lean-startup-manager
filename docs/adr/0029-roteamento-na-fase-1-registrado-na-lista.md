# ADR 0029: Roteamento das hipóteses na Fase 1, registrado na Lista

Status: aceito (2026-12-21). Altera a METHODOLOGY.md (Fases 1 e 2), `specs/1-discovery.md`, `specs/2-epicos.md`, `specs/transversal/roteamento.md`, `schemas/hipotese.md` e os templates da Lista de hipóteses, do MVP Canvas e do PoC Canvas. Invalida em parte o ADR 0010 e o ADR 0014 (ver "O que invalida").

Contexto: o roteamento decidia, na Fase 2, a que destino pertencia cada hipótese (PoC, MVP, Feature ou Discovery contínuo) e gravava o resultado numa tabela dentro do MVP Canvas. Mas a decisão só usa o que a Fase 1 já produz: classe, importância, nível de evidência, dependências, a pergunta "a equipe sabe como implementar?" do Lean Canvas e a Solução do Canvas (para agrupar as Features). Nada nela depende do orçamento ou dos épicos. Deixá-la na Fase 2 tinha três custos: a Lista, fonte das hipóteses, não dizia para onde cada uma foi; as hipóteses enviadas ao Discovery contínuo, que não têm card, só existiam numa tabela de outro documento; e o caso "projeto sem MVP" obrigava a tabela a migrar para o PoC Canvas.

Decisão:
- O roteamento passa à **Fase 1**, como dois passos depois do passo 9 (a numeração dos anteriores não muda): **passo 10**, rotear cada item elegível pela regra de `transversal/roteamento.md` (a regra 0, Discovery contínuo, vem primeiro), com o motivo; **passo 11**, agrupar as hipóteses de Feature por funcionalidade da Solução. O humano confirma cada destino, cada dispensa de PoC e o agrupamento.
- O destino fica **na própria Lista de hipóteses**, em três campos novos de `schemas/hipotese.md`: `destino` (`poc` | `mvp` | `feature` | `discovery_continuo`), `grupo_feature` (a funcionalidade, só quando o destino é `feature`) e `motivo_roteamento` (obrigatório; numa dispensa de PoC, traz a base de nível 1 e quem decidiu). Itens que não são elegíveis (fatos e `Refutada`) ficam sem destino.
- A Lista **não guarda o ID do épico**. Quem referencia as hipóteses continua sendo o card (ADR 0002); a "Rastreabilidade" da Lista não muda.
- A regra de roteamento não muda, exceto a definição de "dependência aberta": passa a ser a premissa que está em **outro destino** (outro grupo) e ainda não foi validada, porque o épico não existe na Fase 1.
- O destino é revisto quando a classe, a importância ou o nível de um item mudam de modo que altere a condição de uma regra (revisão do mapa a cada sprint). A revisão exige nova confirmação humana. Se já existe card do épico, mudar o item de épico é decisão humana, e a automação nunca altera um épico fora de `Backlog`.
- O critério de conclusão da Fase 1 ganha: todo item elegível tem destino confirmado, com motivo. O da Fase 2 passa a ser: cada destino de épico da Lista tem o épico criado, cada épico tem duração máxima e os Canvas (de PoC e de MVP) foram escritos e confirmados. Toda hipótese de importância alta continua tendo épico de destino ou estando no Discovery contínuo.
- Na Fase 2, saem os passos de roteamento e de agrupamento. Os passos restantes são: PoC Canvas, MVP Canvas, épico de MVP, épicos de Feature e épico de PoC, nessa ordem. O portão da Fase 2 exige a Lista com destino confirmado.
- A seção 1 do MVP Canvas deixa de ter a tabela de roteamento e passa a só apontar para a Lista; a numeração das demais seções não muda. O PoC Canvas aponta para a Lista em vez de para a tabela do MVP Canvas.
- A matriz de evidência x importância continua sendo uma visão por importância e nível; o destino é um campo do item, não uma célula da matriz.

O que invalida:
- ADR 0010: só a parte que diz que a hipótese no Discovery contínuo é "registrada na tabela de roteamento do MVP Canvas" e que o roteamento é feito na Fase 2. A regra 0 em si, o fato de a hipótese no Discovery contínuo não ter épico nem card e o critério de conclusão (alta com épico ou no Discovery contínuo) continuam valendo.
- ADR 0014: só a parte que põe o roteamento entre as seções 1 a 5 do MVP Canvas criadas na Fase 2. O MVP Canvas como documento único continua valendo.
- ADR 0010 e ADR 0014 ficam intactos (ADR 0026).

Consequências:
- A Lista, ao fim da Fase 1, já diz para onde cada hipótese vai. A Fase 2 só constrói os Canvas e cria os épicos.
- Hipóteses do Discovery contínuo ficam registradas num lugar só, a Lista, onde a revisão do mapa já as lê.
- A Fase 1 fica mais longa (11 passos). O validador da Fase 1 passa a cobrar o roteamento.
- Alterar o destino de um item de Lista já usado por um card não é automático: há uma decisão humana e, se o card sai de `Backlog`, a mudança de épico exige cuidado fora desta automação.
- Em aberto, e não resolvido aqui: o título do PoC Canvas ("PoC Canvas — E-nnn") depende do ID do épico, que só existe depois da criação do card, depois do Canvas (`specs/2-epicos.md`, "Em aberto").
