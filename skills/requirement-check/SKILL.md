---
name: requirement-check
description: Analise um requisito antes de implementar. Separe fatos de suposições e use uma variação simples do caso básico para revelar uma decisão de negócio que precisa ser confirmada.
---

# Requirement Check

Responda no idioma do usuário. Use o requisito e as decisões já disponíveis. Se faltar o requisito, peça que o usuário descreva o comportamento desejado em uma frase.

## Antes de implementar

1. Separe o que foi declarado ou confirmado do que você teria de presumir para implementar. Escolha a suposição que mais muda o resultado para quem usa a funcionalidade.
2. Parta de um caso básico. Proponha um segundo teste que mude só uma condição relevante e revele onde interpretações plausíveis dão resultados diferentes. Descreva o cenário sem fixar um resultado que ainda depende de decisão.
3. Faça uma pergunta concreta ao responsável pela regra sobre o que deve acontecer nesse cenário. Se o responsável não estiver na conversa, deixe a pergunta pronta para encaminhamento. Registre a decisão como pendente até receber a resposta.
4. Registre o comportamento já combinado que deve ser preservado nos dois cenários. Quando a regra for confirmada, acrescente o resultado esperado do segundo teste em uma frase.

Entregue até cinco itens curtos com os títulos **Fatos**, **Suposição**, **Segundo teste**, **Pergunta** e **O que preservar**. Se a regra já estiver definida, descreva o segundo teste com o resultado esperado e o que deve continuar igual. Não invente uma dúvida. Uma pergunta basta por análise. Encerre antes de implementar.
