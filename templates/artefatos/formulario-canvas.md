# Template de artefato: Formulário Canvas

**Título:** `Formulário Canvas — <Stakeholder>`
**Natureza:** um formulário por stakeholder, preenchido na entrevista da Fase 1 (passo 1). É a entrada do Lean Canvas (passo 2).
**Metadados:** padrão de `specs/transversal/ciclo-de-vida.md` (status `Rascunho` | `Confirmado`; quem confirmou e quando ficam no Histórico), mais stakeholder, papel e interesse (da página de enquadramento), entrevistador, data, formato (entrevista, formulário assíncrono, workshop).
O formulário pode ser por stakeholder (quando as fontes o identificam) ou único (`Fontes`). Não há marcação de origem (entrevista ou fontes): a resposta cita a fonte, quando existe.

## Como preencher
Para cada pergunta, registrar a resposta **e a base dela**. O formulário não decide o que é fato; ele coleta o necessário para o passo 4 separar fato (nível 2) de hipótese:

| Coluna | O que registrar |
|---|---|
| Resposta | O que o stakeholder afirma, nas palavras dele. |
| Base | Como ele sabe: `opinião`, `relato/pesquisa` ou `comportamento observado` (dados, uso, vendas). |
| Quando e contexto | Data e contexto da base (segmento, mercado, versão do produto), se houver. |
| Fonte | Link ou referência (dado, documento, gravação), se houver. Quando vem de uma fonte, o ID e o trecho (`F-003, p. 4`; ver `templates/fontes-indice.md`). |

Resposta sem base fica como opinião (nível 0). Quando a resposta vem de uma fonte, a base é a que a fonte mostra; sem suporte nas fontes, escrever "sem resposta" e não completar. Resposta com base em comportamento observado é candidata a fato (nível 2), sujeita à conferência no passo 4.

## 1. Problema
Perguntas:
- Qual problema o produto resolve? Para quem ele é mais dolorido?
- Quais são os três principais problemas, em ordem de importância?
- Como as pessoas resolvem isso hoje? (**alternativas existentes**)

| Pergunta | Resposta | Base | Quando e contexto | Fonte |
|---|---|---|---|---|

## 2. Segmento de clientes
Perguntas:
- Quem são os clientes e os usuários? São a mesma pessoa?
- Quem sente o problema com mais intensidade e já procura solução? (**early adopters**)

| Pergunta | Resposta | Base | Quando e contexto | Fonte |
|---|---|---|---|---|

## 3. Proposta de valor única
Perguntas:
- Em uma frase, por que o cliente escolheria este produto?
- O que o torna diferente e digno de atenção?

| Pergunta | Resposta | Base | Quando e contexto | Fonte |
|---|---|---|---|---|

## 4. Solução
Registrar o **o quê** (capacidades) e, em linha separada, as **abordagens candidatas** que as fontes mencionam (o como, ainda não decidido).
Perguntas:
- O que o produto faz, nas funcionalidades essenciais, para cada problema listado?
- O que já existe construído e o que é intenção?
- A equipe já sabe como implementar a solução? Se sim, com base em quê (já fez algo parecido, usa algo conhecido, há referência)? Se não, ou em parte, o que falta saber? (A resposta é insumo para decidir se a factibilidade precisa de PoC; ver `specs/1-discovery.md`.)

| Pergunta | Resposta | Base | Quando e contexto | Fonte |
|---|---|---|---|---|

## 5. Canais
Perguntas:
- Como o produto chega ao cliente (aquisição, entrega, suporte)?
- Algum canal já foi testado? Com que resultado?

| Pergunta | Resposta | Base | Quando e contexto | Fonte |
|---|---|---|---|---|

## 6. Fontes de receita
Perguntas:
- Como o produto gera receita? Quanto o cliente paga ou pagaria?
- Alguém já pagou? Quem, quanto, quando?

| Pergunta | Resposta | Base | Quando e contexto | Fonte |
|---|---|---|---|---|

## 7. Estrutura de custos
Perguntas:
- Quais são os principais custos para construir e operar?
- Qual é o custo estimado de adquirir e atender um cliente?

| Pergunta | Resposta | Base | Quando e contexto | Fonte |
|---|---|---|---|---|

## 8. Métricas-chave
Perguntas:
- Quais números dizem se o produto está funcionando?
- Algum deles já é medido hoje? Qual o valor atual?

| Pergunta | Resposta | Base | Quando e contexto | Fonte |
|---|---|---|---|---|

## 9. Vantagem competitiva
Perguntas:
- O que é difícil de copiar ou comprar? (dados, acesso, patente, comunidade, time)
- Por que um concorrente não faria o mesmo facilmente?

| Pergunta | Resposta | Base | Quando e contexto | Fonte |
|---|---|---|---|---|

## Encerramento
- O que o stakeholder acredita ser o maior risco do projeto?
- Com quem mais devemos falar?
- Algo que não perguntamos e deveríamos ter perguntado?

## Respostas brutas (decidido, ADR 0007)
Gravação ou transcrição da entrevista entra em `fontes/` como `F-<nnn>` (`templates/fontes-indice.md`). O formulário guarda a resposta, a base e a citação da fonte; não tem seção de anexo.

## Em aberto
- Se há perguntas adicionais conforme o tipo de projeto (produto próprio ou startup parceira).

## Histórico
| Data | Mudança | Motivo |
|---|---|---|
