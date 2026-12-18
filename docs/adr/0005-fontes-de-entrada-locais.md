# ADR 0005: Fontes de entrada, sempre locais

Status: aceito (2026-12-18)

Contexto: as etapas iniciais (formulário Canvas, Canvas, hipóteses) podem ser derivadas de documentos, transcrições
de reunião e notas, em vez de entrevistas conduzidas pela automação. Isso é útil sobretudo para testar a metodologia
com um conjunto de documentos de uma ideia.

Decisão:
- Fontes ficam em `projects/<slug>/fontes/`, com `INDEX.md` (template em `templates/fontes-indice.md`) e IDs `F-<nnn>`.
- Fontes são entradas, não artefatos: não têm backend configurável e não vão para o Confluence.
- Conteúdo derivado de fontes mantém rastreabilidade: cada resposta cita o ID da fonte e o trecho.
- Derivar não é validar: o que vem de documento ou reunião não é evidência de nível 2 por si só. O nível depende do
  que foi observado (ex.: um dado de uso citado no documento é candidato a nível 2; uma opinião no documento é nível 0).

Fontes binárias (.docx, .pdf): o texto é extraído uma vez para `fontes/texto/F-<nnn>.txt`, para que qualquer agente, inclusive o validador somente leitura, consiga lê-lo e conferir as citações. A fonte original continua intacta.

Consequências:
- Dá para rodar o método inteiro sobre um pacote de documentos, sem stakeholders disponíveis.
- Informação que as fontes não trazem fica como "sem resposta"; a automação não completa lacunas por conta própria.
