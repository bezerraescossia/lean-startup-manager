# 0016: Ponto de chegada antes das fatias

Status: aceito (2026-12-18)

## Contexto
As fatias X-001 a X-003 da Cenarium foram criadas a partir de exemplos do usuário, sem um ponto de chegada conhecido. Sem saber aonde se quer chegar, a ordem das fatias não tem critério.

## Decisão
Fatiar parte de um ponto de chegada (cenários finais e elementos de cada um, com fonte), confirmado por um humano, e vai de trás para a frente. Se o ponto de chegada não é conhecido sem inventar, a Fase 3 cria primeiro um spike (`produz: ponto_de_chegada`) e só depois, em nova rodada, as fatias. Vale para experimentos do PoC e stories de MVP e Feature. PoC Canvas ganha a seção 6 (ponto de chegada) e MVP Canvas a seção 8; seções seguintes foram renumeradas.

## Consequências
Fase 3 em duas rodadas quando o ponto de chegada é desconhecido; o validador trata fatia sem ponto de chegada confirmado como Erro.
