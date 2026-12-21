# Template de artefato: Lista de hipóteses

**Tipo:** registro vivo (`specs/transversal/ciclo-de-vida.md`): sem status de documento; cada item tem status e histórico próprios.

**Título:** `Lista de hipóteses`
**Natureza:** artefato-fonte das hipóteses (ADR 0002). Editado e revisado a cada sprint. Campos em `schemas/hipotese.md`.
**Cabeçalho:** data da última revisão, ciclo, contagem por status e por destino.

## Matriz de evidência x importância
Seção **gerada** a partir dos itens abaixo (nunca editada à mão), regenerada a cada mudança da Lista. Eixos: importância x nível de evidência (0, 1 e 2). Cada célula lista os IDs e a classe; nível 2 são os fatos e as hipóteses refutadas, mantidos para rastreabilidade.

| | Nível 0 | Nível 1 | Nível 2 (fatos e refutadas) |
|---|---|---|---|
| **Importância alta** | Testar primeiro | Candidatas ao MVP/PoC | Resolvidas |
| **Importância baixa** | Candidatas a Feature | Monitorar | Resolvidas |

Formato: só a tabela 2x2, igual nos dois backends (ADR 0007). Snapshot por sprint no histórico da Lista.

## Tabela resumo
| ID | Enunciado | Classe | Importância | Nível | Status | Depende de | Destino |
|---|---|---|---|---|---|---|---|

## Detalhe por item
Uma seção por item (hipótese ou fato), com o ID no título (`### H-001`). Fatos têm nível 2 e status `Validada`:

```
Acreditamos que <X>.
Saberemos que estamos certos se <Y>, medido por <Z>, até <D>.

- Critério de sucesso: <...>
- Critério de falha: <...>
- Bloco do Canvas de origem: <bloco>
- Destino: <poc | mvp | feature (grupo) | discovery_continuo | fora_do_escopo>, com o motivo do roteamento (ADR 0029 e 0030); em `fora_do_escopo`, o destino natural. Fato e `Refutada` não têm destino.
- Evidências (níveis 1 e 2; nível 0 fica justificado pela fonte): ver tabela abaixo
- Fonte do enunciado: <F-nnn e trecho, quando existir>
- Histórico: <data: mudança de nível, importância ou status, e motivo>
```

Tabela de evidências do item (campos em `schemas/evidencia.md`):
| Data | Método | Contexto | O que foi observado | Nível | Resultado | Conforme critério | Fonte |
|---|---|---|---|---|---|---|---|

## Itens retirados
Seção opcional (`schemas/hipotese.md`): ID, enunciado, motivo, data e quem decidiu.

## Rastreabilidade
Quais cards validam cada hipótese não é mantido aqui: está nos cards (épicos, stories, PoCs), que listam os IDs.
A automação pode gerar essa visão sob demanda.

## Formato (decidido, ADR 0007)
Tabela resumo no topo + uma seção por hipótese, em **uma única página ou arquivo**, igual nos dois backends. O ID (`### H-001`) é a âncora usada por cards, evidências e dependências.
