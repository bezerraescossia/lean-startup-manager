# Spec transversal: roteamento de hipóteses

Fonte humana: METHODOLOGY.md (Fase 2, "Regra de roteamento"). Usada na Fase 2 e na revisão de cada iteração (`discovery-continuo`).

Roteamento decide **a que épico** (PoC, MVP ou Feature) cada item da Lista de hipóteses pertence. Não decide como validar (isso é a Fase 3).

## Discovery contínuo
A regra 0 vem antes das demais (exceto que a factibilidade técnica de importância alta não vai para cá). A hipótese no Discovery contínuo **não tem épico nem card de construção**: continua na Lista (`Levantada` ou `Em validação`) e é registrada na tabela de roteamento do MVP Canvas com o destino "Discovery contínuo" e o motivo. Conduzida em paralelo ao MVP, pode subir de nível por qualquer meio (`niveis-de-evidencia.md`) e é revista a cada iteração (skill `revisar-mapa`). Responsável pela trilha: a nomear (a automação não presume).

**Adoção:** a classe `adocao` ("vai usar de verdade, no fluxo real?") costuma exigir o **uso real do produto**, então tende à regra 3 ou 4. Só vai ao Discovery contínuo se um protótipo ou mock puder **medir o uso** (nível 2, `niveis-de-evidencia.md`). Desejabilidade e viabilidade verificáveis por pesquisa são os casos típicos da regra 0.

## Quais itens entram
Todo item da Lista com `nivel_evidencia` 0 ou 1 e `status` `Levantada`, `Em validação` ou `Em revisão`. Ficam de fora os fatos (nível 2, `Validada`) e as `Refutada`. Item `Em revisão` por premissa refutada entra só depois de a revisão confirmar a hipótese.

## Regra (nesta ordem; cada item cai em exatamente um destino)

| # | Condição | Destino |
|---|---|---|
| 0 | Hipótese que pode ser validada por **pesquisa** (com pessoas: entrevista, workshop, protótipo, mock; ou documental: levantamento de alternativas, benchmark, dados existentes) **sem construir o produto**, de qualquer classe e importância, exceto `factibilidade_tecnica` de importância `alta` | **Discovery contínuo** (sem épico): trilha paralela, em geral da equipe de design, revista a cada iteração |
| 1 | Classe `factibilidade_tecnica`, importância `alta`, evidência insuficiente (nível 0, ou nível 1 que a equipe julgue insuficiente) | **Épico de PoC** (o PoC do MVP; o épico de PoC referencia o MVP em `valida_para`) |
| 2 | Classe `factibilidade_tecnica`, importância `alta`, nível 1 **sólido** (benchmark, documentação confiável, experiência prévia equivalente) | **MVP**; dispensa o PoC. Decisão humana, com o motivo registrado |
| 3 | Classe `desejabilidade`, `adocao` ou `viabilidade`, importância `alta`, sem dependência aberta, que precisa do produto construído para ser medida | **MVP** |
| 4 | Importância `baixa` que exige construção ou medição do produto, ou depende de o MVP ter sido validado antes | **Feature** (qualquer classe; se for `factibilidade_tecnica`, a Feature tem um **épico de PoC próprio**, que referencia a Feature em `valida_para`) |

**Dependência aberta** (interpretação desta spec, a confirmar): premissa que não está no mesmo épico e ainda não foi validada. Premissa dentro do mesmo épico não bloqueia o roteamento; só impõe ordem. O épico de MVP (ou de Feature) só sai de `Backlog` depois que o épico de PoC dele fechou.

Se nenhuma hipótese cair na regra 1, o épico de PoC não existe.

## Escopo do ciclo
Toda hipótese de importância alta tem épico de destino **ou** foi enviada ao Discovery contínuo. O roteamento **não** depende de o ciclo ser `apenas_factibilidade` ou `mvp_completo`: todas as hipóteses de importância alta têm épico de destino (critério de conclusão da Fase 2). O que o escopo muda é o que **executa** no ciclo: com `apenas_factibilidade` (Enquadramento, orçamento do ciclo), executa só o **épico de PoC** (seus experimentos, spikes e enablers). O épico de MVP fica em `Backlog` e a construção marcada "fora do ciclo n". As hipóteses de construção continuam atribuídas ao épico de MVP.

## Confirmação humana
A automação **propõe** o destino de cada item, com o motivo (inclusive o envio ao Discovery contínuo, que é decisão humana). O usuário confirma **cada destino** e cada dispensa de PoC antes de gravar. O agrupamento das hipóteses de Feature em épicos (um por funcionalidade da Solução, a partir do bloco `bloco_canvas` e da Solução do Canvas) também é proposto e confirmado. Hipótese sem funcionalidade clara fica listada para decisão do usuário, nunca agrupada à força.

## Decidido (Cenarium, 2026-12-18)
- (Substituído pela regra 0, 2026-12-18.) Hipótese que só precisa de pesquisa vai ao Discovery contínuo; o `spike` continua existindo na Fase 3 para pesquisa técnica dentro de um épico.
- A classe vem da pergunta que a hipótese faz: se ela pergunta se a solução **pode ser construída e rodada** (mesmo com restrição de custo ou ambiente), é `factibilidade_tecnica`, e não `viabilidade`.
