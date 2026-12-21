# Template de card: epico-poc

Campos em `schemas/epico.md` (`tipo = poc`). Corpo do card: o que o PoC precisa provar, **o épico que ele destrava** (`valida_para`: o MVP ou a Feature) e o link para o PoC Canvas (`poc_canvas`).
_a definir: issue type e workflow no Jira (`config/atlassian.yml`)._

**Campos obrigatórios:** `hipoteses` (IDs `H-<nnn>` de factibilidade técnica que o PoC valida; sem hipótese, fica fora do escopo) e `valida_para` (épico `mvp` ou `feature` que existe), este só quando há ciclo `mvp` ou `feature`; senão vazio ("nenhum, projeto só de PoC"). `duracao_maxima` herdada do ciclo (ADR 0033).
**Título:** "<Projeto> — PoC do MVP", "<Projeto> — PoC da Feature <nome>" ou, em projeto só de PoC, "<Projeto> — PoC do projeto".
