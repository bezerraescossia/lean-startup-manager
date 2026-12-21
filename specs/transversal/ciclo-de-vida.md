# Spec transversal: Ciclo de vida e confirmação dos artefatos

Padrão único para todos os artefatos. As specs de fase só dizem **quando** um artefato precisa de confirmação; **como** ela é registrada está aqui.

## Dois tipos de artefato

| Tipo | Artefatos | Status do artefato |
|---|---|---|
| **Documento** (ponto de acordo) | Enquadramento, Lean Canvas, PoC Canvas, MVP Canvas, Feature Canvas, Propostas de abordagens, Registro de decisão | `Rascunho` \| `Confirmado` |
| **Documento por fases** (completado por mais de uma fase; ADR 0043) | PoC Canvas, MVP Canvas, Feature Canvas | Sem `status` global: checklist de fases (ver abaixo) |
| **Registro vivo** (atualizado continuamente) | Lista de hipóteses (inclui os fatos, as evidências e a seção da matriz) | Sem status de documento. Cada item tem seu próprio status e histórico; a Matriz é gerada e não é confirmada. |

## Documento: estados e metadados
- **Só dois estados:** `Rascunho` e `Confirmado`. Não existem `Revisado`, `Publicado` ou outros: etapas intermediárias (como a revisão externa do Canvas) são **seções do artefato** e **portões da skill**, nunca status. "Publicar" no Confluence é uma operação do backend, não um estado.
- **Metadados comuns** (frontmatter no local; tabela de propriedades no topo da página no Confluence):

| Campo | Regra |
|---|---|
| `artefato` | Tipo do artefato. |
| `projeto` | `nome` do `project.yml`. |
| `status` | `Rascunho` \| `Confirmado`. |
| `atualizado_em` | Data ISO da última alteração. |

- Estados de domínio **não** usam o campo `status`: o PoC usa `execucao` (`Planejado` \| `Em execução` \| `Concluído`), e cada hipótese tem seu `status` próprio na Lista. Assim `status` sempre significa confirmação do documento.

## Documento por fases: checklist em vez de status (ADR 0043)
PoC Canvas, MVP Canvas e Feature Canvas são escritos por várias fases. Em vez de `status`, têm, logo abaixo do cabeçalho, a seção **Fases**, com uma linha por fase que escreve seções:

| Documento | Linhas |
|---|---|
| PoC Canvas | Fase 2 (seções 1 a 5), Fase 3 (6 a 8), Fase 4 (9 a 11) |
| MVP Canvas e Feature Canvas | Fase 2 (1 a 5), Fase 3 (6 a 11) |

- Linha aberta: `- [ ] Fase 3: seções 6 a 8`. Linha confirmada: `- [x] Fase 3: seções 6 a 8, confirmadas por <nome> em <data>`.
- Cabeçalho comum: `artefato`, `projeto` e `atualizado_em` (sem `status`). Quem confirmou e quando ficam na linha da fase e no Histórico.
- **Só um humano marca `[x]`**, depois de a automação completar as seções da fase e o humano as confirmar; a marcação entra também no Histórico (data, quem, o quê, seções).
- **Completar as seções de uma fase não mexe nas linhas das fases anteriores.**
- **Alterar uma seção já confirmada desmarca só a linha da fase dessa seção**, com a mudança e o motivo no Histórico. Se a mudança afeta seções de fases posteriores já marcadas, a automação avisa e o humano decide quais linhas desmarcar. Mudança só de redação ou de referência, sem mudar o sentido, é registrada no Histórico e o humano diz se a linha precisa ser reconfirmada. Acrescentar linha ao Histórico não desmarca nada.
- **Portões:** a Fase 3 exige a linha da Fase 2 marcada; a Fase 4, a da Fase 3.
- Confirmações de item (ponto de chegada, decisão da abordagem) seguem por item (regra 5).
- Documento existente com `status` vale até a próxima edição; nela, a skill o migra para a checklist, com as linhas ainda não reconfirmadas abertas.

## Regras
1. **Só um humano confirma.** A automação nunca grava `Confirmado` por conta própria; apresenta o artefato, pergunta quem confirma e registra.
2. **Toda confirmação entra no Histórico** do artefato (data, quem, o quê); é dali, não de campo no cabeçalho, que se sabe quem confirmou e quando (a última entrada de confirmação).
3. **Alterar um documento `Confirmado` o devolve a `Rascunho`** até nova confirmação (não vale para o documento por fases, que desmarca só a linha da fase alterada). Acrescentar uma linha ao Histórico (por exemplo, registrar uma autorização ou uma confirmação) não altera o conteúdo e não devolve o documento a `Rascunho`. Mudanças posteriores ao fechamento (novo ciclo no Enquadramento, por exemplo) acrescentam, não sobrescrevem, e entram no Histórico.
4. **`Confirmado` exige o conteúdo obrigatório do schema do artefato** preenchido.
5. **A confirmação de um documento não confirma itens que dependem de decisão humana própria** (por exemplo, a importância de uma hipótese): essas confirmações são por item.
6. **Quem pode confirmar:** pessoa nomeada pelo projeto. O Registro de decisão (Fase 5) é do decisor. Para os demais, a pergunta segue aberta (TODO).

## Registro vivo
- Cada item (hipótese ou fato) tem seu histórico com data e motivo; a confirmação humana de uma mudança é registrada no histórico do item, com quem e quando.
- Mudanças que a automação não pode decidir sozinha continuam por item: `Validada` ou `Refutada` (`niveis-de-evidencia.md`), importância, critérios.

## O que a automação nunca faz
- Inventar estados fora dos dois acima.
- Marcar `Confirmado` sem registrar quem confirmou e quando no Histórico.
