# 0042: Ponto de chegada definido no prompt; spike só por exceção

Status: aceito (2026-12-21). Altera `specs/3-stories.md`, `specs/4-execucao.md`, a skill `fase-3`, `templates/artefatos/poc-canvas.md`, `mvp-canvas.md` e `feature-canvas.md`, `schemas/poc-canvas.md`, `schemas/card.md`, `templates/cards/spike.md`, `METHODOLOGY.md`, `.claude/agents/validador-de-fase.md` e `TODO.md`. Invalida em parte o ADR 0016, só quanto ao spike ser o caminho obrigatório quando o ponto de chegada não é conhecido, e a Fase 3 rodar em duas rodadas por causa dele. O ADR 0016 fica intocado.

Contexto: no teste do fluxo da Cenarium, o spike do ponto de chegada (CEN-6) teve 8 subtarefas, 3 delas decisões do responsável (cenários, lacunas, dimensões) e 3 executadas pela automação em segundos (levantar candidatos nas fontes, listar elementos, montar a saída). Boa parte do tempo foi o ritual de cards, plano, subtarefas e comentários, não a definição em si. A mesma definição pode ser conduzida no prompt, pela skill da Fase 3, com o humano.

Decisão:
- O ponto de chegada continua sendo o que, concretamente observável, faz o critério de sucesso passar (cenários finais, elementos de cada um, dimensões de complexidade ordenadas), com fonte ou decisão humana em cada item, e continua exigindo confirmação humana antes das fatias.
- **Definição no prompt:** quando a skill não consegue listá-lo sem inventar nada, ela conduz a definição na conversa, na própria Fase 3: levanta candidatos nas fontes (`F-nnn` e trecho), pergunta ao humano o que falta (cenários, elementos, dimensões e a ordem delas), registra cada resposta como decisão humana (quem e quando), preenche a seção "Ponto de chegada" do Canvas e pede a confirmação. Nunca inventa cenário, elemento ou número.
- **Spike por exceção:** só se cria o spike com `produz: ponto_de_chegada` se o humano disser que precisa investigar algo que a definição no prompt não resolve.
- **Rodadas:** a Fase 3 roda em uma rodada quando a definição resolve no prompt, e em duas só se houver spike (a segunda depois que o spike fechar e o ponto de chegada for confirmado).
- As fatias dependem do spike apenas quando ele existe.

Consequências:
- O fluxo fica mais curto: seções 6 e 8 do PoC Canvas (e as equivalentes do MVP e da Feature) são preenchidas na mesma conversa, sem Fase 4 para isso.
- O validador não exige mais o spike enquanto não há ponto de chegada; continua tratando fatia sem ponto de chegada confirmado como Erro.
- O que já foi feito na Cenarium (spike CEN-6 fechado, seções 6 e 8 preenchidas, CEN-19 a CEN-23) não muda.
