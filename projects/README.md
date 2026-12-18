# projects/

Um diretório por projeto: `projects/<slug>/`.

- `project.yml`: backends escolhidos e ponteiros (ADR 0004).
- `fontes/`: documentos, transcrições e notas que servem de entrada, com `INDEX.md` (ADR 0005). Sempre local.
- `artefatos/`: artefatos, só se o backend de artefatos for `local`.
- `cards/`: cards, só se o backend de cards for `local`.

Formato: `schemas/project.md`. Modelo: `templates/project.yml`.

Mínimo para um projeto 100% local:

```yaml
slug: meu-projeto
nome: Meu projeto
backends: { artefatos: local, cards: local }
ciclo_atual: 1
```

Com `artefatos: local` e `cards: local`, o projeto vive inteiro no repositório e não exige acesso ao Atlassian.
Os backends são independentes: é possível, por exemplo, artefatos no Confluence e cards locais.
