# ADR 0030: Escopo do ciclo como tipo de épico, roteamento limitado ao escopo e fim dos limites do MVP no Enquadramento

Status: aceito (2026-12-21). Altera `METHODOLOGY.md` (Fases 0, 1 e 2 e o glossário), `schemas/enquadramento.md`, `schemas/epico.md`, `schemas/hipotese.md`, `specs/0-enquadramento.md`, `specs/1-discovery.md`, `specs/2-epicos.md`, `specs/3-stories.md`, `specs/transversal/roteamento.md`, os templates do Enquadramento, da Lista, do MVP Canvas e do PoC Canvas, as skills `fase-0`, `fase-1`, `fase-2` e `fase-3`, o agente `validador-de-fase` e `config/local.yml`. Invalida em parte o ADR 0017 e o ADR 0015 (ver "O que invalida"). Estende o ADR 0029.

Contexto: o escopo do ciclo (`apenas_poc` ou `mvp_completo`) dizia só o que **executa** no ciclo. Como o roteamento e a Fase 2 não dependiam dele, a Lista e os épicos planejavam o MVP e as Features mesmo num projeto que só previa PoC: o MVP ficava em `Backlog`, com a "construção fora do ciclo n", e hipóteses de MVP ficavam com um prazo que o ciclo não permitia cumprir. Além disso, o Enquadramento pedia `limites_mvp` (duração máxima do MVP e do PoC), que só fazem sentido quando há um MVP previsto, e que a Fase 2 já registra no Canvas do épico.

Decisão:
- O `escopo` de cada ciclo em `orcamento[]` passa a ser o **tipo de épico que o ciclo executa**: `poc`, `mvp` ou `feature`. Um escopo por ciclo. Para `feature`, o campo novo `feature` traz o nome livre da Feature, único no projeto (por exemplo, "Feature 1"). Os ciclos listados dizem **o que se espera do projeto**: um projeto só de PoC tem só um ciclo `poc`. O escopo vem do usuário, nunca da automação.
- O Discovery contínuo está sempre no escopo de qualquer projeto, sem ciclo nem orçamento.
- `limites_mvp` e `fracao_poc` saem do Enquadramento e da Fase 0. A **duração máxima de cada épico** passa a ser definida pelo humano no Canvas dele (seção "Duração e orçamento" do PoC Canvas e do MVP Canvas) ou, na Feature, no card, no máximo o `tempo` do ciclo, nunca presumida.
- Um épico executa num ciclo de **escopo igual ao seu tipo**: o épico de MVP num ciclo `mvp`; o de Feature num ciclo `feature` de mesmo nome do `grupo_feature`; o épico de PoC (do MVP ou de uma Feature) num ciclo `poc`. O `ciclo` do épico aponta para esse ciclo.
- **Roteamento limitado ao escopo.** A regra de `transversal/roteamento.md` (0 a 4) acha o destino natural. Se esse destino é `poc`, `mvp` ou `feature` e não existe ciclo de escopo correspondente (para Feature, de mesmo nome do `grupo_feature`), o item recebe o novo valor `destino = fora_do_escopo`, com o motivo e o destino natural registrado. A regra 0 (Discovery contínuo) está sempre disponível. `fora_do_escopo` não tem épico nem card, continua na Lista como `Levantada` e não é descarte (ADR 0007). Acrescentar um ciclo ao Enquadramento reabre os `fora_do_escopo` (revisão do destino, com confirmação humana).
- Hipótese de importância alta `fora_do_escopo` é permitida, com confirmação humana, e o validador a sinaliza como Aviso. O critério de conclusão da Fase 1 passa a ser: toda hipótese de importância alta tem destino de épico, Discovery contínuo ou `fora_do_escopo` confirmado.
- **Fase 2:** só cria os épicos dos tipos que estão no escopo dos ciclos (um por ciclo de escopo `mvp` ou `feature`, e o de PoC se há ciclo `poc`), todos em `Backlog`, cada um com o `ciclo` do seu escopo. Some o "MVP em `Backlog`, construção fora do ciclo n" e o campo `construcao_no_ciclo`.
- **`valida_para` do PoC:** obrigatório só quando há ciclo de escopo `mvp` ou `feature` (o épico existe). Num projeto só de PoC fica vazio ("nenhum, projeto só de PoC").

O que invalida:
- ADR 0017: o enum `apenas_poc` | `mvp_completo` do `escopo`. O resto (a troca do termo "factibilidade" por "PoC" nas referências de prazo) continua valendo.
- ADR 0015: a parte que diz que o escopo `apenas_factibilidade` (hoje `apenas_poc`) executa só o épico de PoC e deixa o MVP em `Backlog`.
- Os ADRs ficam intactos (ADR 0026).

Consequências:
- O Enquadramento passa a dizer o que se espera do projeto, e o roteamento e os épicos obedecem. A Cenarium, só com um ciclo `poc`, não tem épico de MVP nem de Feature, e as hipóteses que dependem deles ficam `fora_do_escopo`.
- Um projeto pode combinar ciclos de PoC, de MVP e de Feature em qualquer ordem. Acrescentar um ciclo é um novo item de `orcamento[]` (o Enquadramento `Confirmado` volta a `Rascunho` até nova confirmação do decisor) e reabre o roteamento dos itens `fora_do_escopo`.
- A Fase 0 pergunta uma coisa a menos (os limites do MVP). O item do `TODO.md` sobre a redundância entre o orçamento por ciclo e `limites_mvp.duracao_maxima` fica resolvido.
- Em aberto: o título do PoC Canvas ("PoC Canvas — E-nnn") continua dependendo do ID do épico (`specs/2-epicos.md`, "Em aberto").
