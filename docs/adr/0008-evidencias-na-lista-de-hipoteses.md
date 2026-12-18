# ADR 0008: Evidências e fatos ficam na Lista de hipóteses

Status: aceito (2026-12-18). Altera a METHODOLOGY.md (tabela de artefatos, glossário e regras do Discovery contínuo).

Contexto: o Registro de evidências era um artefato separado. Na Cenarium ele nasceu vazio, e a única entrada (nível 0) não precisava de registro. A Lista de hipóteses já tem a coluna "nível de evidência".

Decisão:
- Não existe artefato Registro de evidências.
- Os **fatos** (itens do Canvas com evidência de nível 2) ficam na Lista de hipóteses, com `nivel_evidencia = 2` e `status = Validada`.
- Cada item guarda as evidências de nível 1 e 2 que sustentam seu nível, com data, método e contexto (`evidencias[]`). Evidência de nível 0 não tem entrada: o nível 0 fica justificado pela fonte citada.
- Nível 2 "tira da lista" deixa de ser a regra: transforma a hipótese em fato (ou a refuta), e o item permanece na lista. A Matriz mostra só itens de nível 0 e 1.

Consequências:
- Um artefato a menos; tudo sobre um item (enunciado, critérios, evidências, histórico) fica no mesmo lugar.
- A lista cresce com os fatos; a leitura por nível e status resolve isso.
- Alterações na METHODOLOGY.md: linha do Registro removida; linhas da Lista de hipóteses, do glossário (Fato, nível 2) e das regras do Discovery contínuo ajustadas. Cópia anterior guardada no scratchpad da sessão (`METHODOLOGY.md.bak`).
