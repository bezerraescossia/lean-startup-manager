# Template de artefato: Lean Canvas

**Título da página:** `Lean Canvas`
**Pai:** pasta "Artefatos" do projeto (ADR 0020; não é filho da página de enquadramento — correção de divergência).
**Metadados no topo:** padrão de `specs/transversal/ciclo-de-vida.md` (status `Rascunho` | `Confirmado`; quem confirmou e quando ficam no Histórico), mais versão do Canvas e revisor externo (produto próprio). A revisão externa é a seção abaixo e um portão da Fase 1, não um status.

O Canvas fica limpo: sem marcação de tipo (afirmação, decisão, restrição, objetivo, contexto ou lacuna) nem de Fato ou Hipótese nos itens. A classificação (fato, hipótese, nível, importância) vive na Lista de hipóteses, que aponta o bloco de origem de cada item **pelo nome do bloco**, nunca pelo número da seção abaixo.

**Ordem de leitura (ADR 0023):** os nove blocos são os da metodologia; a ordem de apresentação aqui é a que ajuda quem revisa de fora a entender o produto rápido — proposta de valor primeiro, problema e solução em seguida, só depois segmento, canais, receita, custos, métricas e vantagem.

**Escrita (ADR 0024):** cada bloco é prosa corrida (um ou poucos parágrafos), nunca lista de bullets. Bullets ficam só para as tabelas "Revisão externa" e "Histórico".

## 1. Proposta de valor única
Em uma frase: por que o cliente escolheria isto.
<...>

## 2. Problema
**Como escrever:** `<quem>` quer/precisa `<objetivo>`, porém `<problema específico>`, `<quando/contexto>`. Isso resulta em `<impacto concreto>`. Sem resolver, `<consequência>`. Um parágrafo corrido; não descrever a solução aqui — só o problema, de quem e por que importa.
*Exemplo: pequenos varejistas querem saber quanto estoque têm em tempo real, porém hoje dependem de contagens manuais semanais, o que atrasa decisões de compra. Sem isso, perdem vendas recorrentes por ruptura de estoque.*
<...>
**Alternativas existentes:** <...>

## 3. Solução
**Como escrever (ADR 0025):** para cada problema relevante do bloco 2, a capacidade (o quê) que o resolve e o resultado que ela entrega — poucas capacidades, as principais, nunca uma lista de tudo que o produto poderia fazer. Abordagens e mecanismos não entram aqui; ficam no Formulário Canvas e vão para o épico de PoC (Fases 2 e 3).
*Exemplo: para o atraso na reposição, a solução mostra o estoque atualizado em tempo real a cada venda, eliminando a contagem manual semanal.*
<...>

## 4. Segmento de clientes
<...>
**Early adopters:** <...>

## 5. Canais
<...>

## 6. Fontes de receita
<...>

## 7. Estrutura de custos
<...>

## 8. Métricas-chave
<...>

## 9. Vantagem competitiva
<...>

## Revisão externa (produto próprio)
| Questionamento | Bloco | Resposta | Gerou hipótese? |
|---|---|---|---|

## Histórico
| Data | Mudança | Motivo |
|---|---|---|
