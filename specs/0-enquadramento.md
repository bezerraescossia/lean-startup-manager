# Spec: Fase 0: Enquadramento

Fonte humana: METHODOLOGY.md, seção "Fase 0: Enquadramento".

**Objetivo:** definir o que está em jogo, quem participa e quem decide, antes de qualquer Discovery. Sem decisor nomeado a Fase 5 não funciona; sem limite de tempo e de dinheiro a decisão de encerrar nunca chega.

## Entradas
- Uma ideia ou um produto existente (descrição livre do usuário, ou fontes em `projects/<slug>/fontes/`; ADR 0005).
- `projects/<slug>/project.yml` já existente (backends e ponteiros; `schemas/project.md`).

## Passos da automação

Convenção: "Artefato de destino" é sempre o nome de um template em `templates/artefatos/`; o backend vem do `project.yml`.
Esta fase tem um único artefato, o Enquadramento, e cada passo preenche uma seção dele.

| # | Passo | Produz | Artefato de destino | Confirmação humana |
|---|---|---|---|---|
| 1 | Registrar nome e objetivo do projeto | Seção "Nome e objetivo" | Enquadramento | sim |
| 2 | Classificar o tipo: produto próprio ou startup parceira (única fonte do tipo; não existe em `project.yml`) | Seção "Tipo" | Enquadramento | sim |
| 3 | Listar os stakeholders, com papel e interesse de cada um | Tabela de stakeholders | Enquadramento | sim |
| 4 | Nomear o decisor (uma pessoa, não um comitê), respondendo "quem pode encerrar o projeto?" | Seção "Decisor" | Enquadramento | **sim, sempre; nunca inferido** |
| 5 | Definir o orçamento (tempo e dinheiro) e dividi-lo por ciclo, informando o escopo de cada ciclo (`apenas_poc` ou `mvp_completo`) | Tabela de orçamento por ciclo | Enquadramento | **sim, sempre; nunca estimado pela automação** |
| 6 | Definir o limite de duração do épico de MVP e o limite do épico de PoC. Se nenhum ciclo inclui construção de MVP, registrar "não aplicável" com o motivo | Seção "Limites do MVP" | Enquadramento | **sim, sempre** |
| 7 | Definir a duração fixa do sprint (cadência de revisão do mapa de hipóteses; toda fatia vertical deve caber nele) | Seção "Sprint" | Enquadramento | **sim, sempre; nunca estimado pela automação** |
| 8 | Registrar as restrições conhecidas | Lista de restrições | Enquadramento | sim |

Referência da metodologia para o passo 6: MVP até 8 semanas, sendo as 2 primeiras para o PoC, ajustáveis. Para o passo 7: 1 a 4 semanas, ajustável. É sugestão a oferecer ao usuário, nunca valor assumido.

## Como a automação obtém as informações
1. Se existem fontes, extrair delas o que houver, citando `F-<nnn>` e trecho (regras de derivação em `specs/1-discovery.md`, aplicáveis aqui).
2. Para o que as fontes não sustentam, escrever "sem resposta" e **perguntar ao usuário**; não completar lacunas.
3. Fontes conflitantes: registrar as duas versões com suas fontes e pedir a decisão.
4. Apresentar a página inteira ao usuário antes de publicar. A página fica `Rascunho` até a confirmação; não há marcação por item.
5. Itens com fonte a citam; itens sem fonte não levam nenhuma marcação de origem.

## Artefatos
- Enquadramento: `templates/artefatos/enquadramento.md`; campos em `schemas/enquadramento.md`

## Cards
Nenhum. Esta fase só produz o artefato de enquadramento.

## Validações
- A página existe (criada se ainda não houver, conforme ADR 0006 no Confluence).
- Nome e objetivo preenchidos.
- Tipo é `produto_proprio` ou `startup_parceira`.
- Cada stakeholder tem papel e interesse.
- Decisor é **uma pessoa nomeada**. Rejeitar comitê, equipe, cargo sem nome ou "a definir".
- O decisor aparece também na lista de stakeholders.
- Orçamento tem tempo e dinheiro, e está dividido por ciclo. Se não há dinheiro, registrar explicitamente "sem orçamento financeiro" em vez de deixar em branco.
- Cada ciclo tem `escopo` válido.
- Se algum ciclo tem `mvp_completo`: o limite do épico de MVP é maior que zero e o limite do épico de PoC cabe dentro dele. Se todos são `apenas_poc`: `limites_mvp` é `nao_aplicavel`, com motivo.
- A duração do sprint está preenchida, é maior que zero e não foi estimada pela automação.
- Nenhum valor de decisor, orçamento, limite ou duração do sprint foi preenchido pela automação sem confirmação humana.

## Critério de conclusão
A página de enquadramento existe e o decisor foi nomeado (METHODOLOGY.md). Verificável pelas validações acima.

**Portão:** a Fase 1 não começa sem este critério. Se o decisor não puder ser nomeado, parar e avisar, em vez de seguir com "a definir".

## Atualizações posteriores
- Um ciclo `apenas_poc` termina na Fase 5. Se o decisor escolher seguir para construção, o próximo ciclo entra com `escopo = mvp_completo` e os limites do MVP passam a ser exigidos.
- A Fase 5 define o orçamento do próximo ciclo; essa atualização é feita na tabela de orçamento do Enquadramento, acrescentando o ciclo sem apagar o anterior.
- Mudança de decisor, de stakeholders ou de restrições é registrada com data e motivo, sem sobrescrever o histórico.

## Em aberto
- Se o orçamento aceita unidades diferentes por ciclo (semanas, horas-pessoa, moeda) e como representar "sem orçamento financeiro".
- Quem pode confirmar a página: só o decisor, ou também o responsável pelo projeto.
