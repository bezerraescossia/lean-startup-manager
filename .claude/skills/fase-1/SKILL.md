---
name: fase-1
description: Executa a Fase 1 (Discovery) da metodologia Lean Startup para um projeto: cria o Lean Canvas em branco com as perguntas-guia de cada bloco, o preenche (a partir das fontes, a pedido, ou pelo próprio usuário) e o revisa, classifica as sentenças do Canvas (só afirmações sobre o mundo viram fato ou hipótese), e produz a Lista de hipóteses (classificadas, priorizadas, relacionadas e roteadas para PoC, MVP, Feature ou Discovery contínuo), e a matriz de evidência x importância (seção da Lista). Usar depois da Fase 0 concluída, quando o usuário pedir para fazer o Discovery, o Canvas ou levantar hipóteses de um projeto em projects/<slug>/.
argument-hint: <slug-do-projeto>
---

# Fase 1: Discovery

A spec manda. Esta skill é só o procedimento; em caso de divergência, vale `specs/1-discovery.md`.

**Argumento:** `$ARGUMENTS` é o `slug` do projeto. Uso: `/fase-1 cenarium`. Se vier vazio, listar `projects/` e perguntar. Se não existir `projects/<slug>/project.yml`, parar e avisar.

## 1. Preparar
Ler, nesta ordem:
1. `AGENTS.md`
2. `projects/<slug>/project.yml`, validado contra `schemas/project.md`
3. `specs/1-discovery.md`, `specs/transversal/niveis-de-evidencia.md`, `specs/transversal/backends.md`
4. `schemas/hipotese.md`, `schemas/evidencia.md` e os templates de `templates/artefatos/` usados nesta fase
5. A config do backend escolhido (`config/local.yml` ou `config/atlassian.yml`)

Verificar os pré-requisitos do backend. Se faltar contêiner, **parar e avisar**; nunca criar.

## 2. Portão: Fase 0 concluída
Localizar o Enquadramento. A Fase 1 só começa se ele **existe, está `Confirmado` e tem decisor nomeado**. Senão, parar e orientar a rodar `/fase-0 <slug>`. Ler dele o `tipo` e os stakeholders.

## 3. Descobrir onde retomar
O estado vem dos artefatos existentes, não de memória. Localizar (`backends.md`): Lean Canvas, Lista de hipóteses (com a seção da matriz). Dizer ao usuário o que já existe e **retomar do primeiro passo incompleto**. Nunca recriar o que existe; atualizar só as seções afetadas.

Salvar ao fim de cada passo (documentos como `Rascunho`), para o trabalho não se perder. Os estados e a confirmação seguem `specs/transversal/ciclo-de-vida.md`: só `Rascunho` e `Confirmado`, e só um humano confirma.

## 4. Passos
Seguir a ordem da tabela de `specs/1-discovery.md` (passos 1 a 11).

**Passo 1: Lean Canvas, criar e preencher (ADR 0028).** Não existe Formulário Canvas. Se o Lean Canvas não existe, criá-lo **em branco** como `Rascunho`, a partir de `templates/artefatos/lean-canvas.md`: os nove blocos, cada um com suas perguntas-guia, mais as seções "Abordagens candidatas (não decididas)", "Encerramento", "Revisão externa" e "Histórico". Perguntar ao usuário como quer preencher:
- **"Use as fontes":** ler `INDEX.md` e as fontes (fontes binárias: ler `fontes/texto/F-<nnn>.txt`; se não existir, extrair o texto com `python3 -I` para esse arquivo, uma vez, conforme `templates/fontes-indice.md`) e responder as perguntas citando `F-<nnn>` e o trecho. Sem suporte: "sem resposta". Conflito entre fontes: registrar as duas versões e perguntar. O "como" que as fontes trazem (arquitetura, ferramentas, fluxos) vai para "Abordagens candidatas", nunca para a Solução. O usuário revisa o que foi respondido. Nunca marcar a origem; só citar a fonte.
- **O usuário responde direto no documento:** não reescrever o conteúdo dele (ver passo 2).
- Para completar lacunas relevantes, **entrevistar** o usuário pergunta a pergunta e escrever a resposta no Canvas. Gravação ou transcrição da entrevista entra em `fontes/` como nova fonte (`F-<nnn>`, registrada no `INDEX.md`), e o Canvas a cita.
- Formato da resposta: prosa onde a pergunta pede texto; bullets onde pede lista.

**Passo 2: Lean Canvas, revisar e confirmar.** **Solução descreve o quê** (capacidades observáveis, ligadas ao problema que resolvem, ADR 0025), nunca o como. Se as respostas vieram das fontes, o usuário as revisa. Se o usuário respondeu no documento, fazer **só revisão gramatical, sugerir melhorias e destacar inconsistências** (entre blocos, com o Enquadramento e com as fontes), e o usuário decide: não reescrever o conteúdo dele. Divergência: perguntar, não escolher. O Canvas só vira `Confirmado` com a confirmação humana (quem e quando; `specs/transversal/ciclo-de-vida.md`). A revisão externa não é status, é o passo 3.

**Passo 3: Revisão externa.** Só se o `tipo` do Enquadramento é `produto_proprio`: o Canvas precisa ser questionado por alguém de fora do time do produto **antes** de extrair hipóteses. Perguntar quem revisa, registrar os questionamentos e respostas na seção "Revisão externa" e **não passar ao passo 4 sem isso registrado**. Em `startup_parceira`, informar que o passo não se aplica. **Revisão simulada:** só em piloto ou teste e **somente com autorização explícita do usuário**, que a registra no Histórico. Usar um agente independente que lê apenas o Canvas, registrar o revisor como "simulado (agente de IA, não é uma pessoa)", responder só o que o Canvas, o Enquadramento e as fontes sustentam e deixar "sem resposta" no resto. Nunca apresentar como revisão real.

**Passo 4: Classificar as sentenças.** Para cada sentença do Canvas, classificar o **tipo** (`specs/1-discovery.md`, "Tipos de sentença"): afirmação sobre o mundo, decisão, restrição, objetivo, contexto ou lacuna. **Só a afirmação sobre o mundo vai à Lista.** Sentença mista é quebrada; em dúvida, perguntar. Apresentar a tabela (sentença, tipo) ao usuário e pedir confirmação. Depois, para as afirmações sobre o mundo, classificar pelo que foi **observado** (`niveis-de-evidencia.md`). Só comportamento observado, com dado, data e contexto, é candidato a fato (nível 2): o usuário confirma, e ele entra na Lista de hipóteses (passo 5) com nível 2, status `Validada` e a evidência no próprio item. O resto é hipótese. **Não marcar o Canvas**: ele fica limpo. A classificação é apresentada ao usuário e gravada na Lista de hipóteses no passo 5 (campo `bloco_canvas` aponta a origem). Fonte derivada de outra não sobe de nível.

**Passos 5 a 8: Lista de hipóteses.** Uma hipótese por item, na ordem do template.
- **5:** redigir no formato "Acreditamos que X. Saberemos que estamos certos se Y, medido por Z, até D.", com critério de sucesso e de falha. Hipótese composta vira duas. ID `H-<nnn>`: ler a lista, continuar a sequência, **nunca renumerar**. O prazo D e os critérios são propostas; o usuário confirma. Não inventar prazo.
- **6:** classe única (desejabilidade, adoção, viabilidade, factibilidade técnica).
- **7:** importância alta ou baixa, com a regra da herança. O usuário confirma cada importância.
- **8:** `depende_de` entre IDs, sem ciclos.
- Status inicial `Levantada`; nível conforme a evidência existente (0 ou 1).

**Passo 9: Matriz.** Gerar a seção "Matriz de evidência x importância" no topo da Lista, a partir dos itens da própria Lista, nunca à mão e sem editar hipótese. Regenerar sempre que a Lista mudar.

**Passo 10: Rotear (ADR 0029 e 0030).** Ler do Enquadramento o escopo dos ciclos (`poc`, `mvp`, `feature` com nome). Para cada item elegível da Lista (nível 0 ou 1; `Levantada`, `Em validação` ou `Em revisão`; fora fatos e `Refutada`), aplicar a regra de `specs/transversal/roteamento.md`, na ordem (a regra 0, Discovery contínuo, vem primeiro), e escrever o **motivo** de cada destino. Para a regra 0, perguntar se a hipótese pode ser validada por pesquisa, com pessoas ou documental, sem construir o produto; adoção só vai para cá se um protótipo ou mock medir o uso; a decisão de enviar ao Discovery contínuo é humana. Regra 2 (dispensa de PoC): só propor com evidência de nível 1 **sólida** registrada no item; "Não sabe" ou "em parte" na pergunta "a equipe sabe como implementar?" do Canvas mantém o item na regra 1; sem base, nunca propor a dispensa. Se o tipo do destino natural não tem ciclo correspondente no escopo (o Discovery contínuo está sempre no escopo), o destino é `fora_do_escopo`, com o destino natural no motivo; hipótese de importância alta `fora_do_escopo` é sinalizada ao usuário. Mostrar a tabela (ID, classe, importância, destino, regra, motivo), **pedir a confirmação de cada destino e de cada dispensa de PoC** e só então gravar `destino` e `motivo_roteamento` em cada item da Lista. Responsável pela trilha de Discovery contínuo: perguntar; se não houver, "a nomear".

**Passo 11: Agrupar as Features.** Com os itens de destino `feature`, propor grupos por funcionalidade da Solução do Canvas (use `bloco_canvas` e o conteúdo do item), gravar `grupo_feature` (igual ao nome de uma Feature de ciclo `feature` do Enquadramento; sem ciclo correspondente o item é `fora_do_escopo`) e pedir a confirmação. Hipótese sem funcionalidade clara fica **listada para decisão do usuário**, nunca agrupada à força. A Lista não guarda ID de épico.

## 5. Validar
Aplicar as validações de `specs/1-discovery.md` e as regras de `schemas/hipotese.md` e `schemas/evidencia.md`: critérios presentes, uma classe, importância herdada, dependências sem ciclo, nível coerente com a evidência. Corrigir ou perguntar; não declarar a fase concluída com falhas. **Checkpoints:** ao fim dos passos 2 e 3, ao fim do passo 8 e ao fim do passo 11, acionar o `validador-de-fase` com `ate_passo = N` e relatar ao usuário antes de seguir. Ao fim da fase, acionar o agente `validador-de-fase` (fase 1, sem `ate_passo`) para uma verificação independente; a fase só é declarada concluída se o relatório dele for `CONCLUÍDA`.

## 6. Encerrar
Informar contra o **critério de conclusão**: cada hipótese tem classe, importância, nível, critério de sucesso e de falha, e dependências, e cada item elegível tem destino confirmado com motivo (toda hipótese de importância alta com destino de épico ou no Discovery contínuo). Listar o que faltou, os itens não confirmados e os "sem resposta". Concluída a fase, lembrar que a revisão do mapa a cada sprint (duração fixa do Enquadramento) é feita pela skill `revisar-mapa`.

## Nunca
- Elevar um nível sem apontar a observação que o sustenta.
- Marcar hipótese `Validada` ou `Refutada` (a automação não decide isso aqui).
- Preencher lacunas ou inventar prazo, critério ou fonte.
- Pular a revisão externa em produto próprio.
- Criar contêineres, apagar artefatos ou alterar fontes.
