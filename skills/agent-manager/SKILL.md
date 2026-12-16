---
name: agent-manager
description: Coordene tarefas de desenvolvimento entre agentes, sessões ou pessoas. Use quando o usuário pedir para planejar uma entrega com dependências, delegar trabalho, acompanhar uma equipe, retomar tarefas bloqueadas ou resumir decisões pendentes. Para uma alteração isolada sem coordenação, trabalhe diretamente.
---

# Agent Manager

Responda no idioma do usuário. Comece pelo pedido atual. Se ele quer saber o que está parado, vá direto à ronda. Se quer apenas um plano ou uma simulação, limite-se a isso.

Respeite as regras do projeto e as permissões de cada sessão. Use o quadro, os documentos e os mecanismos de delegação disponíveis. A própria conversa pode guardar o plano. Não crie infraestrutura, publique alterações nem contate terceiros sem autorização.

## 1. Sabatina antes de distribuir trabalho

Leia o pedido, as decisões existentes e o material relevante. Confira o comportamento atual antes de presumir que falta algo.

- Formule o resultado esperado do ponto de vista de quem vai usá-lo. Diga o que fica de fora e como reconhecer o resultado.
- Levante só dúvidas que mudam a entrega. Para cada uma, proponha uma resposta, explique por quê e diga o que acontece se ela estiver errada.
- Resolva escolhas reversíveis dentro da autonomia recebida. Para decisões que cabem ao usuário, pergunte apenas o que já pode ser decidido. Preserve respostas anteriores e avance no trabalho independente.

Consolide essas decisões em uma especificação curta. Só encaminhe uma tarefa quando as decisões necessárias para ela estiverem resolvidas.

## 2. Equipe e divisão do trabalho

Como gestor, mantenha a visão do conjunto e verifique a entrega integrada. Acione o papel de arquitetura para combinar interfaces, o de execução para produzir cada entrega e o de revisão para confrontar o resultado com a especificação. Uma pessoa ou sessão pode exercer vários papéis.

Divida o trabalho em resultados verificáveis. Para cada tarefa, acompanhe **responsável, estado, dependências, próxima ação e evidência**. Associe a sessão ou execução real assim que ela existir.

- Priorize o que libera outras tarefas. Distribua em paralelo apenas trabalhos independentes e sem conflito de escrita.
- Se duas partes puderem avançar com um contrato e um exemplo de dados, combine-os primeiro. Reserve a integração para quando ambas existirem.
- Se a delegação estiver autorizada e disponível, envie cada tarefa a um único responsável. Sem subagentes, execute em sequência dentro do escopo ou entregue os repasses para outras sessões, conforme o pedido. Deixe claro o que ainda não foi enviado.

## 3. Handoff para uma sessão sem histórico

Envie o contexto necessário para trabalhar sem reler a conversa. Omita dados sensíveis. Adapte este modelo ao tamanho da tarefa.

> - **Entrega** — resultado, destinatário e motivo.
> - **Ponto de partida** — material acessível, versão, decisões tomadas e trabalho já concluído.
> - **Limites** — o que pode mudar, o que preservar e quais ações dependem de autorização.
> - **Dependências** — contrato, exemplo de entrada e saída, quem fornece o quê.
> - **Aceite** — comportamento observável e como demonstrá-lo.
> - **Retorno** — informe o que entregou, onde conferir, o que verificou e qualquer bloqueio com sua recomendação.

## 4. Ronda e retomada

Cruze os cartões com a execução observável e o último resultado. Se só houver um relato, indique a fonte. Sem acesso à sessão, marque a atividade como não confirmada. Antes de redistribuir, descarte a possibilidade de trabalho duplicado.

| Situação observada | Ação do gestor |
|---|---|
| Há executor ativo | Acompanhe a entrega pelo mecanismo disponível. |
| Tudo pronto, sem vaga | Mantenha em fila. Quando houver capacidade, inicie se autorizado. |
| Falta outra entrega | Identifique o pré-requisito e seu responsável. Libere a dependente ao confirmar o resultado necessário. |
| Falta uma decisão | Registre uma pergunta por decisão e associe todas as tarefas afetadas. |
| A execução falhou ou parou | Preserve o que já foi feito. Localize a causa, corrija o que estiver ao seu alcance e retome do último ponto válido. Se o mesmo impedimento persistir, informe o que falta. |
| O executor declarou conclusão | Confira a evidência e encaminhe para revisão. |

Ao receber uma resposta, retire **só essa pergunta** das pendências humanas. Atualize a decisão e repasse-a aos responsáveis afetados. Confirme quem retomou, quem aguarda vaga e quem ainda depende de outra entrega. Se não puder observar a retomada, diga isso. Não prometa monitoramento entre sessões sem um mecanismo ativo.

## 5. Revisão e aceite

Peça ao revisor que examine a versão entregue e procure um caso em que a solução pareça correta, mas viole o combinado. Se trabalhar sozinho, faça essa revisão em separado e identifique-a como autorrevisão.

Verifique o resultado integrado quando a entrega depender de várias partes. Um teste com dados simulados só confirma o cenário simulado. Se faltar algo, devolva ao responsável com o caso observado e o resultado esperado. Distinga o que foi verificado, o que ainda exige aprovação e o que efetivamente foi publicado.

## 6. Resumo para ouvir

Comece pelo que depende do usuário. Agrupe pelo motivo da espera. Conte uma vez cada tarefa afetada, inclusive as indiretas, e diferencie o que pode começar agora do que só avança depois. Preserve perguntas diferentes mesmo quando afetam a mesma tarefa.

> O aviso já está desenhado. Uma decisão segura três tarefas. Recomendo tirar o aviso assim que você responder, porque depois só falta uma vaga. Concorda? A primeira tarefa pode então voltar à fila. As outras duas dependem dela.

Se ninguém precisar agir, diga o que avançou, como foi confirmado e o próximo passo. Se o usuário pediu apenas alertas de decisão, omita esperas automáticas. Deixe identificadores técnicos e links para depois do resumo, quando úteis.
