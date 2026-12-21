# Template de artefato: Lean Canvas

**Título da página:** `Lean Canvas`
**Pai:** pasta "Artefatos" do projeto (ADR 0020; não é filho da página de enquadramento — correção de divergência).
**Metadados no topo:** padrão de `specs/transversal/ciclo-de-vida.md` (status `Rascunho` | `Confirmado`; quem confirmou e quando ficam no Histórico), mais versão do Canvas e revisor externo (produto próprio). A revisão externa é a seção abaixo e um portão da Fase 1, não um status.

**Documento único (ADR 0028):** não existe Formulário Canvas. O Canvas é criado **em branco**, só com os blocos e as perguntas-guia, e a resposta é escrita embaixo de cada pergunta. Quem preenche: as fontes, se o usuário pedir "use as fontes" (a automação responde citando `F-<nnn>` e trecho, e "sem resposta" onde não há suporte; o usuário revisa), ou o próprio usuário, direto no documento (a automação só revisa a gramática, sugere melhorias e destaca inconsistências; o usuário decide).

**Formato da resposta (ADR 0028):** prosa corrida onde a pergunta pede texto; lista de bullets onde a pergunta pede lista (marcadas "(lista)" abaixo; a marca é só desta orientação, não vai na página). As seções "Revisão externa" e "Histórico" são tabelas.

O Canvas fica limpo: sem marcação de tipo (afirmação, decisão, restrição, objetivo, contexto ou lacuna) nem de Fato ou Hipótese. A classificação (fato, hipótese, nível, importância) vive na Lista de hipóteses, que aponta o bloco de origem de cada item **pelo nome do bloco**, nunca pelo número da seção abaixo. A base, a data e o contexto de cada afirmação são perguntados no passo 4 da Fase 1, só para as candidatas a fato.

**Ordem de leitura (ADR 0023):** os nove blocos são os da metodologia; a ordem aqui ajuda quem revisa de fora a entender o produto rápido — proposta de valor primeiro, problema e solução em seguida, só depois segmento, canais, receita, custos, métricas e vantagem.

## 1. Proposta de valor única
**Perguntas-guia**
- Em uma frase, por que o cliente escolheria isto?
- O que o torna diferente e digno de atenção?

<...>

## 2. Problema
**Perguntas-guia**
- Qual problema o produto resolve e para quem é mais dolorido?
  **Como escrever:** `<quem>` quer/precisa `<objetivo>`, porém `<problema específico>`, `<quando/contexto>`. Isso resulta em `<impacto concreto>`. Sem resolver, `<consequência>`. Prosa; não descrever a solução aqui, só o problema, de quem e por que importa.
  *Exemplo: pequenos varejistas querem saber quanto estoque têm em tempo real, porém hoje dependem de contagens manuais semanais, o que atrasa decisões de compra. Sem isso, perdem vendas recorrentes por ruptura de estoque.*
- Quais são os três principais problemas, em ordem de importância? (lista)
- Como as pessoas resolvem isso hoje e o que não funciona? Alternativas existentes. (lista)

<...>

## 3. Solução
**Como escrever (ADR 0025):** para cada problema relevante do bloco 2, a capacidade (o quê) que o resolve e o resultado que ela entrega — poucas capacidades, as principais, nunca uma lista de tudo que o produto poderia fazer. Abordagens e mecanismos não entram aqui; vão na seção "Abordagens candidatas".
*Exemplo: para o atraso na reposição, a solução mostra o estoque atualizado em tempo real a cada venda, eliminando a contagem manual semanal.*

**Perguntas-guia**
- Para cada problema acima, que capacidade o resolve e que resultado entrega?
- O que já existe construído e o que é intenção?
- A equipe já sabe como implementar a solução? Com base em quê (já fez algo parecido, usa algo conhecido, há referência)? Se não, ou em parte, o que falta saber? (A resposta é uma declaração, nível 0 ou 1, e insumo para decidir se a factibilidade precisa de PoC; ver `specs/1-discovery.md`.)

<...>

## 4. Segmento de clientes
**Perguntas-guia**
- Quem são os clientes e os usuários? São a mesma pessoa?
- Quem sente o problema com mais intensidade e já procura solução? Early adopters. (lista)

<...>

## 5. Canais
**Perguntas-guia**
- Como o produto chega ao cliente (aquisição, entrega, suporte)?
- Algum canal já foi testado? Com que resultado?

<...>

## 6. Fontes de receita
**Perguntas-guia**
- Como o produto gera receita? Quanto o cliente paga ou pagaria?
- Alguém já pagou? Quem, quanto, quando?

<...>

## 7. Estrutura de custos
**Perguntas-guia**
- Quais são os principais custos para construir e operar? (lista)
- Qual é o custo estimado de adquirir e atender um cliente?

<...>

## 8. Métricas-chave
**Perguntas-guia**
- Quais números dizem se o produto está funcionando? (lista)
- Algum deles já é medido hoje? Qual o valor atual?

<...>

## 9. Vantagem competitiva
**Perguntas-guia**
- O que é difícil de copiar ou comprar (dados, acesso, patente, comunidade, time)? (lista)
- Por que um concorrente não faria o mesmo facilmente?

<...>

## Abordagens candidatas (não decididas)
Fora dos nove blocos. O "como" que o Canvas não crava: arquitetura, ferramentas, fluxos. Nenhuma está escolhida; alimentam o épico de PoC (Fases 2 e 3), em que cada abordagem bem definida vira um PoC com critério de comparação definido antes.

**Perguntas-guia**
- Que abordagens de implementação já foram cogitadas, e o que cada uma envolve? (lista)

<...>

## Encerramento
**Perguntas-guia**
- Qual é o maior risco do projeto? (lista)
- Com quem mais devemos falar? (lista)
- Algo que não perguntamos e deveríamos ter perguntado?

<...>

## Revisão externa (produto próprio)
| Questionamento | Bloco | Resposta | Gerou hipótese? |
|---|---|---|---|

## Histórico
| Data | Mudança | Motivo |
|---|---|---|
