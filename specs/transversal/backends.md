# Spec transversal: Backends

Fonte: ADR 0004 (backends configuráveis), ADR 0006 (localização por título), `schemas/project.md`.
Define como a automação lê, localiza, cria e atualiza **artefatos** e **cards** em cada backend. As specs de fase não
citam backend; é aqui que ele aparece. Estado atual: o backend local é o primeiro a ser testado; Confluence e Jira ficam
descritos, ainda sem teste.

## Operações (interface comum)
| Operação | Entrada | Efeito |
|---|---|---|
| `localizar(artefato)` | tipo do artefato (e qualificadores: stakeholder, ciclo) | Devolve a referência do artefato ou "inexistente". |
| `criar(artefato)` | tipo + conteúdo inicial vindo do template | Cria **só** se `localizar` devolveu "inexistente". |
| `ler(artefato)` | referência | Devolve o conteúdo e a versão atual. |
| `atualizar(artefato, mudança)` | referência + versão lida | Altera só as seções afetadas; falha se a versão mudou. |
| `listar(tipo)` | tipo (ex.: formulários do projeto) | Referências existentes. |

Não existe `apagar`. A automação nunca remove artefatos nem cards.

## Antes de qualquer operação
1. Ler `projects/<slug>/project.yml` e validar contra `schemas/project.md`.
2. Resolver os backends: `backends.artefatos` e `backends.cards`.
3. Resolver o título e os nomes de arquivo com `<Projeto>` = `nome` do `project.yml`.
4. Verificar os pré-requisitos do backend (abaixo). Se faltar algum, **parar e avisar**; nunca criar contêineres.

## Regras comuns
- **Idempotência:** rodar o mesmo passo duas vezes não duplica artefatos.
- **Dúvida vira pergunta:** se `localizar` for ambíguo (mais de um resultado, título quase igual, fora do lugar esperado), parar e perguntar.
- **Preservar o que é humano:** `atualizar` não reescreve seções que o passo não toca e nunca apaga conteúdo confirmado.
- **Histórico:** mudanças relevantes entram na seção "Histórico" do artefato, com data e motivo (ver cada template).
- **Falhas:** relatar a operação, o artefato e o motivo; não repetir às cegas.

## Backend `local` (artefatos)
**Pré-requisitos:** a pasta `projects/<slug>/` existe (e `fontes/`, se houver fontes).

| Operação | Como |
|---|---|
| Caminho | `projects/<slug>/<artefatos.diretorio>/<arquivo>`; nomes em `config/local.yml` (`artefatos.arquivos`). |
| `localizar` | Existência do arquivo no caminho. Se o nome tem qualificador (`<stakeholder>`, `<n>`), listar os que casam com o padrão. |
| `criar` | Criar o diretório se faltar; gerar o arquivo a partir do template (`templates/artefatos/<artefato>.md`): trocar `<Projeto>` e preencher o cabeçalho, mantendo as seções. |
| `ler` | Ler o arquivo; a versão é o hash do conteúdo. |
| `atualizar` | Reler, conferir o hash, editar as seções afetadas, gravar. |
| Metadados | Frontmatter YAML padrão de `specs/transversal/ciclo-de-vida.md`: `artefato`, `projeto`, `status`, `confirmado_por`, `confirmado_em`, `atualizado_em` (documentos); registros vivos levam só `artefato`, `projeto` e `atualizado_em`. |
| Confirmação | Escrita local não exige confirmação extra (AGENTS.md). Decisões que o método reserva ao humano continuam exigindo confirmação. |

## Backend `confluence` (artefatos)
**Pré-requisitos:** espaço e `pagina_raiz` existem (criados por pessoas). A autenticação vem do ambiente.

| Operação | Como |
|---|---|
| Título | Padrões em `config/atlassian.yml` (`confluence.titulos`). |
| Pasta | Todo artefato vive dentro de uma pasta "Artefatos" (`confluence.pasta_artefatos`), filha direta da `pagina_raiz`. A automação cria essa pasta uma vez por projeto, na primeira escrita (ADR 0020); a pasta em si não é artefato (sem template, status ou confirmação). |
| `localizar` | Procedimento do ADR 0006/0020: busca por título exato no espaço; sob a pasta "Artefatos" usa; fora dela, pergunta; título quase igual, pergunta; nenhum, inexistente. |
| `criar` | Página filha direta da pasta "Artefatos", com o conteúdo do template. |
| `ler` / `atualizar` | Ler a página e a versão; atualizar com a versão lida (falhar se mudou). |
| Confirmação | Escrever no Confluence é ação externa: pedir confirmação antes, salvo autorização explícita (AGENTS.md). |

## Cards (`jira` e `local`)
A definir junto com as Fases 2 e 3: formato dos cards, referência às hipóteses que o card valida e workflow
(`config/local.yml`, `config/atlassian.yml`, `templates/cards/`). As regras comuns acima valem para cards.

## Em aberto
- Como o formulário Canvas por stakeholder é listado e escolhido (padrão de nome e qualificador).
- Migração de um projeto entre backends (operação explícita, a definir).
