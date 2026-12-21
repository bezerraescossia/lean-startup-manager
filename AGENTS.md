# AGENTS.md

Este repositório automatiza a metodologia descrita em `METHODOLOGY.md` (Lean Startup, fases 0 a 5).
Abordagem SDD: as specs em `specs/` mandam; templates, schemas e skills derivam delas.

## Princípio
O repositório é o **método**. O estado de cada projeto vive no backend escolhido em
`projects/<slug>/project.yml` (ADR 0004): artefatos em `confluence` ou `local`, cards (épicos, stories, PoCs) em `jira` ou `local`.
Specs, schemas e templates são agnósticos de backend.

## Ordem de leitura
1. `METHODOLOGY.md` (fonte humana) e `CONTEXT.md` (glossário)
2. `specs/<fase>.md` e `specs/transversal/`
3. `templates/`, `schemas/`, `config/atlassian.yml`, `config/local.yml`
4. `projects/<slug>/project.yml` do projeto em questão (schema em `schemas/project.md`; para saber os backends)

Para escrever código, ler `codigo` em `projects/<slug>/project.yml` (um repositório por componente, ADR 0044); só a Fase 4 escreve código.

## Próximos passos
`TODO.md` na raiz lista o que está previsto. Consultar antes de começar um trabalho novo e
atualizar ao concluir ou ao surgir uma pendência.

## Regras
- Se a spec e a METHODOLOGY.md divergirem, parar e perguntar; não decidir sozinho.
- Detalhes do Atlassian só em `config/atlassian.yml`; detalhes do backend local só em `config/local.yml`.
- Nas specs, a coluna "Artefato de destino" nomeia sempre um template de `templates/artefatos/` (e "Card", um de `templates/cards/`); nunca cita o backend.
- Fontes em `projects/<slug>/fontes/` são entradas (ADR 0005). Ao derivar conteúdo delas, citar `F-<nnn>` e trecho; nunca preencher lacuna sem suporte e nunca tratar derivação como validação.
- Contêineres (espaço e página raiz do Confluence, projeto Jira) já existem e nunca são criados pela automação; se faltarem, parar e avisar. Artefatos e cards são criados pela automação, a partir dos templates, se ainda não existirem; antes de criar, localizar pelo procedimento do ADR 0006 (título exato) e, em caso de dúvida, perguntar em vez de criar.
- Estados e confirmação de artefatos seguem `specs/transversal/ciclo-de-vida.md`: documentos só `Rascunho` ou `Confirmado`, com quem confirmou e quando registrados no Histórico; PoC Canvas, MVP Canvas e Feature Canvas não têm status e usam checklist por fase (ADR 0043); só um humano confirma.
- Ler `backends` do `project.yml` antes de qualquer leitura ou escrita; nunca assumir Atlassian.
- Escrita no Confluence/Jira é ação externa: confirmar com o usuário antes, salvo autorização explícita. Escrita local não exige confirmação extra.
- Hipótese **não é card**: é item da lista de hipóteses (artefato). Cards (épicos, stories, PoCs) referenciam os IDs `H-<nnn>` que validam (ADR 0002).
- Decisões de design do repositório viram ADR em `docs/adr/`. Mudança de processo (ADR, `METHODOLOGY.md`, `specs/`, `templates/`, `schemas/`) exige aprovação explícita do usuário sobre o conteúdo concreto (a redação proposta e o que muda em cascata) mostrado na conversa — concordar só com a ideia em geral não basta. Aprovado esse conteúdo, redigir o ADR já como `aceito` e aplicar as mudanças em cascata na mesma leva, sem precisar de uma rodada extra de aprovação sobre o arquivo do ADR em si (ADR 0027).
- ADR `aceito` nunca é editado, nem para refletir mudança de arquitetura posterior, nem para corrigir a decisão original. Mudança que invalida um ADR anterior cria um ADR novo, que diz qual(is) ADR(s) invalida e por quê; o antigo fica intocado (ADR 0026).
- Idioma: português do Brasil.
