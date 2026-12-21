# Spec transversal: roteamento de hipóteses

Fonte humana: METHODOLOGY.md (Fase 1, "Regra de roteamento"). Usada na Fase 1 (passos 10 e 11) e na revisão de cada sprint (`discovery-continuo`). Origem: ADR 0029 (o roteamento saiu da Fase 2).

Roteamento decide **o destino** (PoC, MVP, Feature, Discovery contínuo ou fora do escopo) de cada item da Lista de hipóteses e o registra **na própria Lista**, nos campos `destino`, `grupo_feature` e `motivo_roteamento` (`schemas/hipotese.md`). Não cria épicos (isso é a Fase 2) e não decide como validar (isso é a Fase 3). A Lista não guarda o ID do épico.

## Discovery contínuo
A regra 0 vem antes das demais (exceto que a factibilidade técnica de importância alta não vai para cá). A hipótese no Discovery contínuo **não tem épico nem card de construção**: continua na Lista (`Levantada` ou `Em validação`) com `destino = discovery_continuo` e o motivo em `motivo_roteamento`. Conduzida em paralelo ao MVP, pode subir de nível por qualquer meio (`niveis-de-evidencia.md`) e é revista a cada sprint (skill `revisar-mapa`). Responsável pela trilha: a nomear (a automação não presume).

**Adoção:** a classe `adocao` ("vai usar de verdade, no fluxo real?") costuma exigir o **uso real do produto**, então tende à regra 3 ou 4. Só vai ao Discovery contínuo se um protótipo ou mock puder **medir o uso** (nível 2, `niveis-de-evidencia.md`). Desejabilidade e viabilidade verificáveis por pesquisa são os casos típicos da regra 0.

## Quais itens entram
Todo item da Lista com `nivel_evidencia` 0 ou 1 e `status` `Levantada`, `Em validação` ou `Em revisão`. Ficam de fora os fatos (nível 2, `Validada`) e as `Refutada`, que não têm destino. Item `Em revisão` por premissa refutada entra só depois de a revisão confirmar a hipótese.

## Regra (nesta ordem; cada item cai em exatamente um destino)

| # | Condição | Destino (`destino`) |
|---|---|---|
| 0 | Hipótese que pode ser validada por **pesquisa** (com pessoas: entrevista, workshop, protótipo, mock; ou documental: levantamento de alternativas, benchmark, dados existentes) **sem construir o produto**, de qualquer classe e importância, exceto `factibilidade_tecnica` de importância `alta` | `discovery_continuo` (sem épico): trilha paralela, em geral da equipe de design, revista a cada sprint |
| 1 | Classe `factibilidade_tecnica`, importância `alta`, evidência insuficiente (nível 0, ou nível 1 que a equipe julgue insuficiente) | `poc` (o PoC do MVP; o épico de PoC referencia o MVP em `valida_para`) |
| 2 | Classe `factibilidade_tecnica`, importância `alta`, nível 1 **sólido** (benchmark, documentação confiável, experiência prévia equivalente) | `mvp`; dispensa o PoC. Decisão humana, com a base e quem decidiu em `motivo_roteamento` |
| 3 | Classe `desejabilidade`, `adocao` ou `viabilidade`, importância `alta`, sem dependência aberta, que precisa do produto construído para ser medida | `mvp` |
| 4 | Importância `baixa` que exige construção ou medição do produto, ou depende de o MVP ter sido validado antes | `feature` com `grupo_feature` (qualquer classe; se for `factibilidade_tecnica`, a Feature terá um **épico de PoC próprio**, que referencia a Feature em `valida_para`) |

**Dependência aberta** (interpretação desta spec, a confirmar): premissa que está em **outro destino** (outro grupo de Feature, ou outro entre `poc`, `mvp` e `discovery_continuo`) e ainda não foi validada. Premissa no mesmo destino não bloqueia o roteamento; só impõe ordem. O épico de MVP (ou de Feature) só sai de `Backlog` depois que o épico de PoC dele fechou.

Se nenhuma hipótese cair na regra 1, o épico de PoC não existe.

## Escopo (ADR 0030)
O Enquadramento declara, por ciclo, o escopo: `poc`, `mvp` ou `feature` (com o nome da Feature). Os ciclos listados dizem o que se espera do projeto. O Discovery contínuo está sempre no escopo, sem ciclo. O roteamento só leva a um destino que está no escopo:
1. Aplicar a regra (0 a 4) e achar o destino natural.
2. Discovery contínuo vale sempre. Se o destino natural é `poc`, `mvp` ou `feature`, exige ciclo de escopo correspondente (para Feature, de mesmo nome do `grupo_feature`). Sem ele, o item recebe `destino = fora_do_escopo`, com o motivo e o destino natural em `motivo_roteamento`.
3. `fora_do_escopo` não tem épico nem card e continua na Lista (`Levantada`). Não é descarte (ADR 0007) nem fato.
4. Hipótese de importância alta `fora_do_escopo` é permitida, com confirmação humana, mas o validador a sinaliza (Aviso): o projeto declara que não vai testar algo de que depende.
5. Acrescentar um ciclo ao Enquadramento (por exemplo, pela Fase 5) reabre os `fora_do_escopo`.

Critério de conclusão do roteamento: toda hipótese de importância alta tem destino de épico, Discovery contínuo ou `fora_do_escopo` confirmado. Só se criam épicos dos tipos que estão no escopo (`specs/2-epicos.md`).

## Confirmação humana
A automação **propõe** o destino de cada item, com o motivo (inclusive o envio ao Discovery contínuo, que é decisão humana). O usuário confirma **cada destino** e cada dispensa de PoC antes de gravar na Lista (passo 10). O agrupamento das hipóteses de Feature (um grupo por funcionalidade da Solução, a partir de `bloco_canvas` e da Solução do Canvas) também é proposto e confirmado (passo 11). Hipótese sem funcionalidade clara fica listada para decisão do usuário, nunca agrupada à força.

## Revisão do destino
Mudança de classe, importância ou nível de um item que altere a condição de uma regra, ou um ciclo novo no Enquadramento que traga o escopo que faltava a um item `fora_do_escopo`, reabre o destino: a automação propõe o novo, e o usuário confirma antes de gravar (revisão do mapa a cada sprint). Se o item já consta em card de épico, mudá-lo de épico é decisão humana: a automação nunca altera um épico fora de `Backlog`.

## Decidido (Cenarium, 2026-12-18)
- (Substituído pela regra 0, 2026-12-18.) Hipótese que só precisa de pesquisa vai ao Discovery contínuo; o `spike` continua existindo na Fase 3 para pesquisa técnica dentro de um épico.
- A classe vem da pergunta que a hipótese faz: se ela pergunta se a solução **pode ser construída e rodada** (mesmo com restrição de custo ou ambiente), é `factibilidade_tecnica`, e não `viabilidade`.
