# Spec transversal: Ciclo de vida e confirmação dos artefatos

Padrão único para todos os artefatos. As specs de fase só dizem **quando** um artefato precisa de confirmação; **como** ela é registrada está aqui.

## Dois tipos de artefato

| Tipo | Artefatos | Status do artefato |
|---|---|---|
| **Documento** (ponto de acordo) | Enquadramento, Formulário Canvas, Lean Canvas, PoC Canvas, MVP Canvas, Propostas de abordagens, Registro de decisão | `Rascunho` \| `Confirmado` |
| **Registro vivo** (atualizado continuamente) | Lista de hipóteses (inclui os fatos, as evidências e a seção da matriz) | Sem status de documento. Cada item tem seu próprio status e histórico; a Matriz é gerada e não é confirmada. |

## Documento: estados e metadados
- **Só dois estados:** `Rascunho` e `Confirmado`. Não existem `Revisado`, `Publicado` ou outros: etapas intermediárias (como a revisão externa do Canvas) são **seções do artefato** e **portões da skill**, nunca status. "Publicar" no Confluence é uma operação do backend, não um estado.
- **Metadados comuns** (frontmatter no local; tabela de propriedades no topo da página no Confluence):

| Campo | Regra |
|---|---|
| `artefato` | Tipo do artefato. |
| `projeto` | `nome` do `project.yml`. |
| `status` | `Rascunho` \| `Confirmado`. |
| `confirmado_por` | Pessoa nomeada (nome completo). Vazio se `Rascunho`. |
| `confirmado_em` | Data ISO (AAAA-MM-DD). Vazio se `Rascunho`. |
| `atualizado_em` | Data ISO da última alteração. |

- Estados de domínio **não** usam o campo `status`: o PoC usa `execucao` (`Planejado` \| `Em execução` \| `Concluído`), e cada hipótese tem seu `status` próprio na Lista. Assim `status` sempre significa confirmação do documento.

## Regras
1. **Só um humano confirma.** A automação nunca grava `Confirmado` por conta própria; apresenta o artefato, pergunta quem confirma e registra.
2. **Toda confirmação entra no Histórico** do artefato (data, quem, o quê), além de atualizar `confirmado_por` e `confirmado_em` (que guardam só a última).
3. **Alterar um documento `Confirmado` o devolve a `Rascunho`** até nova confirmação. Acrescentar uma linha ao Histórico (por exemplo, registrar uma autorização ou uma confirmação) não altera o conteúdo e não devolve o documento a `Rascunho`. Mudanças posteriores ao fechamento (novo ciclo no Enquadramento, por exemplo) acrescentam, não sobrescrevem, e entram no Histórico.
4. **`Confirmado` exige o conteúdo obrigatório do schema do artefato** preenchido.
5. **A confirmação de um documento não confirma itens que dependem de decisão humana própria** (por exemplo, a importância de uma hipótese): essas confirmações são por item.
6. **Quem pode confirmar:** pessoa nomeada pelo projeto. O Registro de decisão (Fase 5) é do decisor. Para os demais, a pergunta segue aberta (TODO).

## Registro vivo
- Cada item (hipótese ou fato) tem seu histórico com data e motivo; a confirmação humana de uma mudança é registrada no histórico do item, com quem e quando.
- Mudanças que a automação não pode decidir sozinha continuam por item: `Validada` ou `Refutada` (`niveis-de-evidencia.md`), importância, critérios.

## O que a automação nunca faz
- Inventar estados fora dos dois acima.
- Marcar `Confirmado` sem quem confirmou e quando.
- Deixar `confirmado_por` ou `confirmado_em` em um documento `Rascunho`.
