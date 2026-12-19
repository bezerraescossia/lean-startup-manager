# ADR 0024: Lean Canvas em prosa corrida, sem listas de bullets

Status: aceito (2026-12-18). Altera `templates/artefatos/lean-canvas.md`. Complementa o ADR 0023.

Contexto: depois de reescrever o bloco Problema como problem statement (ADR 0023), o usuário notou duas coisas:
(1) a prosa corrida ajuda a leitura de qualquer bloco, não só do Problema — bullets soltos, sem o porquê
amarrado entre eles, exigem que quem revisa monte a lógica sozinho; (2) no Problema do Palco Pro, a lista de
bullets ("Gerenciar fornecedores...", "Gerenciar bilheteria...") ficou redundante e sem contexto depois do
parágrafo novo, porque o mesmo conteúdo já está ali — dá para apagar a lista em vez de mantê-la ao lado do
parágrafo.

Decisão:
- Cada bloco do Lean Canvas (1 a 9) é escrito em prosa corrida — um ou poucos parágrafos — e não como lista de
  bullets. Isso vale para todos os blocos, não só o Problema.
- Bullets continuam só onde já são tabela por natureza: as seções **Revisão externa** e **Histórico** (que são
  tabelas, não listas dentro de um bloco).
- Conteúdo que hoje está em lista (bullets de Problema, Solução ou Segmento de clientes) é reescrito em prosa;
  se a lista for redundante com um parágrafo que já cobre o mesmo conteúdo, a lista é apagada, não duplicada.
- O Formulário Canvas (questionário de entrada por stakeholder) não muda: continua resposta por resposta,
  bloco a bloco, por natureza mais fragmentado que o Canvas consolidado.

Consequências:
- `templates/artefatos/lean-canvas.md`: os placeholders de Problema, Solução e Segmento de clientes deixam de
  sugerir lista e passam a ser texto corrido; "Alternativas existentes" e "Early adopters" continuam como frase
  rotulada (`**Rótulo:** texto`), não bullet.
- Lean Canvas já existentes (como o do Palco Pro) são reescritos em prosa na próxima edição, não migrados em
  massa (mesmo padrão dos ADRs 0021 e 0023).
