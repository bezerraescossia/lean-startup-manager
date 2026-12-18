# Template: Índice de fontes

**Arquivo:** `projects/<slug>/fontes/INDEX.md`. Um índice por projeto. Os documentos ficam na mesma pasta (ou em subpastas).
Fontes são entradas do método: sempre locais, nunca vão para o Confluence. Não são artefatos nem evidências.

| ID | Arquivo | Tipo | Data | Participantes ou autor | Descrição |
|---|---|---|---|---|---|

- **ID:** `F-<nnn>`, estável. É o que as colunas "Fonte" dos artefatos citam (com trecho ou página: `F-003, p. 4`).
- **Tipo:** documento, transcrição de reunião, anotações, apresentação, planilha, e-mail, outro.
- **Data:** a data do conteúdo (a da reunião, a do documento), não a de quando foi adicionado.

## Fontes binárias (.docx, .pdf, apresentações)
Ao registrar uma fonte que não é texto puro, extrair o texto uma vez para `fontes/texto/F-<nnn>.txt` (conteúdo não editado, com um cabeçalho que diz de onde veio e o que não foi extraído, como imagens). Skills e agentes leem esse texto; a fonte original não é alterada. Citar com o ID da fonte, como de costume.

## Regras
- Não editar o conteúdo de uma fonte. Para corrigir, adicionar nova fonte.
- Registrar no índice toda fonte adicionada antes de usá-la.
- Fonte que contenha dado sensível ou de terceiros: avisar antes de versionar o repositório.
