# Schema: project.yml

Arquivo `projects/<slug>/project.yml`. Modelo em `templates/project.yml`. É o primeiro arquivo lido pela automação (AGENTS.md).

| Campo | Tipo | Obrigatório | Regra |
|---|---|---|---|
| `slug` | texto | sim | Igual ao nome da pasta. `[a-z0-9-]+`. |
| `nome` | texto | sim | |
| `backends.artefatos` | enum | sim | `confluence` \| `local`. |
| `backends.cards` | enum | sim | `jira` \| `local`. |
| `confluence.space` | texto | se artefatos = confluence | Chave do espaço. |
| `confluence.pagina_raiz` | texto | se artefatos = confluence | Página-pai dos artefatos do projeto. **Já deve existir.** |
| `jira.project` | texto | se cards = jira | Chave do projeto Jira. |
| `fontes` | caminho | não | Relativo à pasta do projeto. Padrão `fontes`. |
| `codigo[]` | lista | não | Repositórios de código da solução, um por componente (por exemplo, um por microserviço). Cada item: `nome` (sim; único no projeto, `[a-z0-9-]+`), `caminho` (sim; pasta local, absoluta ou relativa à pasta do projeto), `remoto` (não; URL, sem segredos) e `descricao` (não). ADR 0044. |
| `ciclo_atual` | inteiro | sim | Começa em 1. |

## Regras
1. O que não é escolha de backend nem ponteiro não entra aqui. Tipo do projeto, decisor, orçamento, stakeholders e limites ficam na página de enquadramento (artefato da Fase 0), para não haver duas fontes.
2. Não guardar fase atual: ela é derivada dos artefatos existentes e dos critérios de conclusão.
3. Mudar `backends` de um projeto com conteúdo é migração (operação explícita, ainda a definir), não edição do arquivo.
4. Blocos de backend não escolhido são ignorados, nunca preenchidos.
5. Segredos e tokens nunca vão aqui; a autenticação é do ambiente.
6. **Contêineres existem antes; artefatos e cards, a automação cria.** Espaço e página raiz do Confluence e projeto Jira são pré-requisitos, criados por pessoas. A automação nunca os cria: se não existirem, para e avisa. Já cada artefato (ex.: Lean Canvas) e cada card é criado pela automação, a partir do template, se ainda não existir.

8. **Código (ADR 0044):** `codigo` só guarda ponteiros; o código nunca é copiado para este repositório. O `caminho` aponta para uma pasta que já existe: a automação nunca cria nem clona o repositório e, se faltar, para e avisa (como os contêineres, regra 6). Só a Fase 4 escreve código, nos cards que o pedem; as Fases 0 a 3 não tocam nele. Segredos nunca vão em `remoto` (regra 5).

7. No Confluence, o artefato é localizado por título exato (padrões em `config/atlassian.yml`; procedimento no ADR 0006). Por isso `nome` não deve mudar depois de haver páginas criadas.
