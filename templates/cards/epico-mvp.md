# Template de card: epico-mvp

Campos em `schemas/epico.md` (`tipo = mvp`). Corpo do card: resumo do que o MVP precisa provar, link para o MVP Canvas e, se houver, o épico de PoC que o destrava (card `poc` cujo `valida_para` aponta para este).
_a definir: issue type e workflow no Jira (`config/atlassian.yml`)._

**Campo obrigatório:** `hipoteses`, IDs (`H-<nnn>`) da lista de hipóteses que este card valida (ou permite medir). Sem hipótese, fica fora do escopo.
