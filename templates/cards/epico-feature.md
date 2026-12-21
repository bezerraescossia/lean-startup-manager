# Template de card: epico-feature

Campos em `schemas/epico.md` (`tipo = feature`). Aponta para o **Feature Canvas** (`feature_canvas`). Corpo do card: a funcionalidade da Solução que o épico cobre e, se houver, o épico de PoC que a destrava (card `poc` cujo `valida_para` aponta para esta Feature).
_a definir: issue type e workflow no Jira (`config/atlassian.yml`)._

**Campo obrigatório:** `hipoteses`, IDs (`H-<nnn>`) da lista de hipóteses que este card valida (ou permite medir). Sem hipótese, fica fora do escopo.
