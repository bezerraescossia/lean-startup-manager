---
name: fase-1
description: Executa a Fase 1 (Discovery) da metodologia Lean Startup para um projeto: monta o Formulário Canvas (por entrevista ou derivado de fontes), consolida o Lean Canvas, classifica as sentenças do Canvas (só afirmações sobre o mundo viram fato ou hipótese), e produz a Lista de hipóteses (classificadas, priorizadas e relacionadas), e a matriz de evidência x importância (seção da Lista). Usar depois da Fase 0 concluída, quando o usuário pedir para fazer o Discovery, o Canvas ou levantar hipóteses de um projeto em projects/<slug>/.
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
O estado vem dos artefatos existentes, não de memória. Localizar (`backends.md`): formulários Canvas, Lean Canvas, Lista de hipóteses (com a seção da matriz). Dizer ao usuário o que já existe e **retomar do primeiro passo incompleto**. Nunca recriar o que existe; atualizar só as seções afetadas.

Salvar ao fim de cada passo (documentos como `Rascunho`), para o trabalho não se perder. Os estados e a confirmação seguem `specs/transversal/ciclo-de-vida.md`: só `Rascunho` e `Confirmado`, e só um humano confirma.

## 4. Passos
Seguir a ordem da tabela de `specs/1-discovery.md`.

**Passo 1: Formulário Canvas.**
- Há fontes em `fontes/`: **derivar**. No bloco Solução, registrar o quê em linhas próprias e o como mencionado numa linha de "abordagens candidatas (não decididas)". Ler `INDEX.md` e as fontes; fontes binárias: ler `fontes/texto/F-<nnn>.txt`; se não existir, extrair o texto com `python3 -I` para esse arquivo, uma vez, conforme `templates/fontes-indice.md`. Um formulário por stakeholder, se as fontes o identificam; senão um único, "Fontes". Cada resposta leva `F-<nnn>` e trecho e a **base** que a fonte mostra (opinião, relato ou comportamento observado), nunca a assertividade do texto. Sem suporte: "sem resposta". Conflito entre fontes: registrar as duas.
- Sem fontes, ou para completar lacunas relevantes: **entrevistar** o usuário bloco a bloco, registrando a resposta, a base e o contexto. Gravação ou transcrição da entrevista entra em `fontes/` como nova fonte (`F-<nnn>`, registrada no `INDEX.md`), e o formulário a cita.
- Não marcar a origem (entrevista ou fontes); só citar a fonte nas respostas que vêm de uma.

**Passo 2: Lean Canvas.** Consolidar os formulários nos nove blocos (alternativas sob problema, early adopters sob segmento). **Solução descreve o quê** (capacidades observáveis), nunca o como: abordagens, ferramentas e fluxos ficam no Formulário Canvas como abordagens candidatas, para a épico de PoC (Fases 2 e 3). Divergência entre formulários: perguntar, não escolher. Mostrar ao usuário; o Canvas só vira `Confirmado` com a confirmação humana (quem e quando; `specs/transversal/ciclo-de-vida.md`). A revisão externa não é status, é o passo 3.

**Passo 3: Revisão externa.** Só se o `tipo` do Enquadramento é `produto_proprio`: o Canvas precisa ser questionado por alguém de fora do time do produto **antes** de extrair hipóteses. Perguntar quem revisa, registrar os questionamentos e respostas na seção "Revisão externa" e **não passar ao passo 4 sem isso registrado**. Em `startup_parceira`, informar que o passo não se aplica. **Revisão simulada:** só em piloto ou teste e **somente com autorização explícita do usuário**, que a registra no Histórico. Usar um agente independente que lê apenas o Canvas, registrar o revisor como "simulado (agente de IA, não é uma pessoa)", responder só o que o Canvas, o Enquadramento e as fontes sustentam e deixar "sem resposta" no resto. Nunca apresentar como revisão real.

**Passo 4: Classificar as sentenças.** Para cada sentença do Canvas, classificar o **tipo** (`specs/1-discovery.md`, "Tipos de sentença"): afirmação sobre o mundo, decisão, restrição, objetivo, contexto ou lacuna. **Só a afirmação sobre o mundo vai à Lista.** Sentença mista é quebrada; em dúvida, perguntar. Apresentar a tabela (sentença, tipo) ao usuário e pedir confirmação. Depois, para as afirmações sobre o mundo, classificar pelo que foi **observado** (`niveis-de-evidencia.md`). Só comportamento observado, com dado, data e contexto, é candidato a fato (nível 2): o usuário confirma, e ele entra na Lista de hipóteses (passo 5) com nível 2, status `Validada` e a evidência no próprio item. O resto é hipótese. **Não marcar o Canvas**: ele fica limpo. A classificação é apresentada ao usuário e gravada na Lista de hipóteses no passo 5 (campo `bloco_canvas` aponta a origem). Fonte derivada de outra não sobe de nível.

**Passos 5 a 8: Lista de hipóteses.** Uma hipótese por item, na ordem do template.
- **5:** redigir no formato "Acreditamos que X. Saberemos que estamos certos se Y, medido por Z, até D.", com critério de sucesso e de falha. Hipótese composta vira duas. ID `H-<nnn>`: ler a lista, continuar a sequência, **nunca renumerar**. O prazo D e os critérios são propostas; o usuário confirma. Não inventar prazo.
- **6:** classe única (desejabilidade, adoção, viabilidade, factibilidade técnica).
- **7:** importância alta ou baixa, com a regra da herança. O usuário confirma cada importância.
- **8:** `depende_de` entre IDs, sem ciclos.
- Status inicial `Levantada`; nível conforme a evidência existente (0 ou 1).

**Passo 9: Matriz.** Gerar a seção "Matriz de evidência x importância" no topo da Lista, a partir dos itens da própria Lista, nunca à mão e sem editar hipótese. Regenerar sempre que a Lista mudar.

## 5. Validar
Aplicar as validações de `specs/1-discovery.md` e as regras de `schemas/hipotese.md` e `schemas/evidencia.md`: critérios presentes, uma classe, importância herdada, dependências sem ciclo, nível coerente com a evidência. Corrigir ou perguntar; não declarar a fase concluída com falhas. **Checkpoints:** ao fim dos passos 2 e 3, e ao fim do passo 8, acionar o `validador-de-fase` com `ate_passo = N` e relatar ao usuário antes de seguir. Ao fim da fase, acionar o agente `validador-de-fase` (fase 1, sem `ate_passo`) para uma verificação independente; a fase só é declarada concluída se o relatório dele for `CONCLUÍDA`.

## 6. Encerrar
Informar contra o **critério de conclusão**: cada hipótese tem classe, importância, nível, critério de sucesso e de falha, e dependências. Listar o que faltou, os itens não confirmados e os "sem resposta". Concluída a fase, lembrar que a revisão do mapa a cada sprint (duração fixa do Enquadramento) é feita pela skill `revisar-mapa`.

## Nunca
- Elevar um nível sem apontar a observação que o sustenta.
- Marcar hipótese `Validada` ou `Refutada` (a automação não decide isso aqui).
- Preencher lacunas ou inventar prazo, critério ou fonte.
- Pular a revisão externa em produto próprio.
- Criar contêineres, apagar artefatos ou alterar fontes.
