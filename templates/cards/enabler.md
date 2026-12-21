# Template de card: enabler

Trabalho que habilita outros cards (ambiente, ferramenta, infraestrutura, dado de teste). Campos comuns em `schemas/card.md`; regras comuns de cada estado em `specs/4-execucao.md` ("Como cada estado é preenchido"). Aponta `habilita` (o card) no lugar de `hipoteses`.

No card, os campos aparecem com o rótulo em português normal (`schemas/card.md`, "Rótulos no card", ADR 0046); os identificadores abaixo não mudam.

## Criação (Fase 3, `Backlog`)
Título, tipo e `habilita` (o card que ele habilita; os demais ficam nos vínculos "blocks" do Jira).

## `Elaboration`
- `o_que_habilita`: o que passa a existir ou a funcionar depois dele, e quais cards dependem disso (os vínculos "blocks").
- `pronto_quando`: critério **verificável**: comando ou observação que mostra que o enabler está pronto (por exemplo, "o comando X roda sem interface e gera o arquivo Y"). Sem suporte nas fontes ou nas decisões, fica "a definir" e vira pergunta ao humano.
- `restricoes`: as do projeto que valem aqui (Enquadramento, Lean Canvas, fontes: por exemplo, só software livre, execução local, versão exigida). O que não tem resposta fica "a definir".
- `fontes[]`: onde a automação consulta (`F-nnn`, Lean Canvas, Canvas).
- `componente`: só se o projeto declara `codigo` e o enabler escreve código (ADR 0044).
- `timebox`: opcional e do humano, informado no card (ADR 0037); a automação não o pergunta nem o preenche.

## `Plan`
Tasks como subtarefas do card, conforme a regra comum. Os critérios a cobrir são os do `pronto_quando`; a última task roda a verificação do `pronto_quando` e registra o resultado.

## `Implementation`
A automação executa todas as subtarefas do plano: instalar, configurar, escrever scripts, rodar a verificação. Regras próprias:
- **Mudança fora da pasta do projeto ou do `caminho` do componente** (instalar pacote no sistema, alterar configuração global, baixar binário): vira pendência de confirmação no card pai antes de executar (ADR 0040); a automação nunca a faz por conta própria.
- Só software livre e execução local, salvo decisão humana registrada; nada de segredo, token ou dado do projeto em comando, URL ou pesquisa externa.
- Registra em comentário da subtarefa ("Resultado (data)", ADR 0041) o que fez, os comandos relevantes, as versões e a saída da verificação. Falha ou lacuna vira pendência no card pai; nunca se inventa versão, resultado ou saída.

## `Testing`
Rodar de novo a verificação do `pronto_quando` e listar o que falta.

## `Closed`
O resultado é registrado **só no próprio card**, no campo `resultado` (ADR 0048): como ficou, como reproduzir (comandos e versões), a saída da verificação e, se escreveu código, o commit. **Não** vira evidência na Lista: o enabler não valida hipótese. Ao fechar, os cards que ele bloqueia deixam de ter esse bloqueio; quem os move de estado é um humano.

As subtarefas do plano seguem `schemas/card.md` (regra 4a): estados `Backlog`, `UAT` e `Closed`, movidos pela automação: `Closed` direto quando a saída é verificada sem pendência, `UAT` só na task com `revisao_humana` (ADRs 0039 e 0047).

_a definir: issue type e workflow no Jira._
