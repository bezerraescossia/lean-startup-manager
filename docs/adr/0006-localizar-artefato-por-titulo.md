# ADR 0006: Artefato no Confluence é localizado por título

Status: aceito (2026-12-18)

Contexto: a automação cria o artefato se ele não existir (schemas/project.md, regra 6) e precisa saber se já existe,
sem guardar IDs em outro lugar.

Decisão: o título é a identidade do artefato. Padrões em `config/atlassian.yml` (`confluence.titulos`), sempre
prefixados com o `nome` do projeto, o que também evita colisão entre projetos no mesmo espaço (títulos são únicos por espaço).

Procedimento antes de criar um artefato:
1. Montar o título pelo padrão.
2. Buscar por título exato no espaço.
3. **Nenhum resultado:** criar como filho direto da `pagina_raiz`, a partir do template.
4. **Um resultado sob a `pagina_raiz`:** usar essa página (ler e atualizar; nunca recriar).
5. **Um resultado fora da `pagina_raiz`:** parar e perguntar (mover, usar ou renomear?). Não criar.
6. **Título quase igual, mas não exato** (renomeado, erro de grafia): parar e perguntar. Não criar.

Consequências:
- Renomear uma página fora do padrão faz a automação não a reconhecer; ela pergunta em vez de duplicar.
- Nenhum estado extra para manter sincronizado.
- O `nome` do projeto passa a ser parte da identidade: mudá-lo exige renomear as páginas (tratar como migração).
