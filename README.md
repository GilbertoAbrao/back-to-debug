# Back to Debug

**Back to Debug Dev Kit** · Ferramentas do canal para quem desenvolve software com agentes de IA.

[02 · Agent Manager](#instalação-no-seu-projeto) · [03 · Requirement Check](#requirement-check) · [05 · Spec Interview](#spec-interview)

## Episódio 02 · Como eu gerencio uma equipe de desenvolvedores que não existem

**[Agent Manager](skills/agent-manager/SKILL.md)** ajuda você a dividir uma entrega, repassar tarefas e descobrir quando a equipe precisa de uma decisão sua. Se três tarefas dependem da mesma resposta, você recebe uma pergunta com o impacto das três.

A skill funciona no Claude Code e no Codex. Com autorização e suporte a subagentes, o gestor pode delegar tarefas independentes. Em uma única sessão, ele pode executar em sequência ou preparar instruções para outra conversa.

### Instalação no seu projeto

Salve o [arquivo SKILL.md](https://raw.githubusercontent.com/GilbertoAbrao/back-to-debug/main/skills/agent-manager/SKILL.md) no caminho da sua ferramenta. É o único arquivo necessário.

| Ferramenta | Caminho a partir da raiz do projeto | Como chamar |
|---|---|---|
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/agent-manager/SKILL.md` | `/agent-manager` |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/agent-manager/SKILL.md` | `$agent-manager` |

Se preferir usar o terminal, execute o bloco da sua ferramenta na raiz do projeto. Os comandos criam uma pasta nova e param se ela já existir.

**Claude Code**

```sh
mkdir -p .claude/skills && mkdir .claude/skills/agent-manager &&
  curl -fsSL https://raw.githubusercontent.com/GilbertoAbrao/back-to-debug/main/skills/agent-manager/SKILL.md -o .claude/skills/agent-manager/SKILL.md
```

**Codex**

```sh
mkdir -p .agents/skills && mkdir .agents/skills/agent-manager &&
  curl -fsSL https://raw.githubusercontent.com/GilbertoAbrao/back-to-debug/main/skills/agent-manager/SKILL.md -o .agents/skills/agent-manager/SKILL.md
```

### Experimente com os quatro cartões do vídeo

Abra uma sessão no projeto. Comece a mensagem com `/agent-manager` ou `$agent-manager` e cole o texto abaixo.

```text
Simule uma ronda sem executar tarefas, abrir sessões ou alterar arquivos.
O quadro tem quatro cartões marcados como “Em andamento”.

A — A exportação está pronta para começar assim que houver vaga.
B — O responsável pelos avisos espera que eu decida se o aviso some
    quando respondo ou quando o agente volta a trabalhar.
C — A interface espera a entrega de B.
D — O teste de integração espera a entrega de B.

O que depende de mim? Resuma em voz alta em até três frases.
```

O gestor deve separar a espera por vaga da decisão que afeta B, C e D. Você pode continuar a simulação na mesma conversa.

```text
O aviso some assim que eu responder. Ainda não há vaga disponível.
O que mudou e o que continua parado?
```

A pergunta foi resolvida. A e B aguardam vaga. C e D continuam esperando a entrega de B. Nenhuma execução foi iniciada nessa simulação.

### Use no seu trabalho

**Antes de implementar**

```text
Quero que o painel me avise quando alguma coisa depender de mim.
Leia o projeto e faça uma sabatina curta. Recomende uma resposta para cada
decisão em aberto. Prepare o plano e os repasses, sem alterar arquivos.
```

**Para coordenar uma entrega aprovada**

```text
Execute o plano aprovado nesta conversa. Pode usar subagentes para tarefas
independentes. Combine as interfaces antes de dividir o trabalho, revise
o resultado integrado e mostre o que foi verificado. Não publique nada.
```

A skill orienta a sessão em que foi chamada. Para acompanhar trabalho externo, ela precisa de acesso ao estado das tarefas ou de um resumo que você forneça. Instalar o arquivo não inicia um serviço de monitoramento.

## Requirement Check

**Episódio 03 · Se a IA escreve o código, pra que serve um desenvolvedor sênior?**

A [Requirement Check](skills/requirement-check/SKILL.md) ajuda a encontrar uma suposição escondida num requisito. Ela propõe um segundo teste, mudando uma coisa de cada vez, e aponta a decisão que cabe a quem conhece o negócio.

### Instale no seu projeto

Escolha a sua ferramenta e rode o comando na raiz do projeto. Você pode usar a Requirement Check sozinha.

**Claude Code** · Chame com `/requirement-check`.

```sh
mkdir -p .claude/skills/requirement-check &&
  curl -fsSL https://raw.githubusercontent.com/GilbertoAbrao/back-to-debug/main/skills/requirement-check/SKILL.md -o .claude/skills/requirement-check/SKILL.md
```

**Codex** · Chame com `$requirement-check`.

```sh
mkdir -p .agents/skills/requirement-check &&
  curl -fsSL https://raw.githubusercontent.com/GilbertoAbrao/back-to-debug/main/skills/requirement-check/SKILL.md -o .agents/skills/requirement-check/SKILL.md
```

### Experimente com o café do vídeo

Abra uma conversa no projeto. Comece a mensagem com `/requirement-check` ou `$requirement-check` e cole este pedido.

```text
Coloca um botão no histórico pra pessoa repetir o último pedido sem precisar
escolher tudo de novo. Ontem o café custava R$ 5. Hoje custa R$ 7.
```

Qual preço deve aparecer no carrinho ao clicar em “Pedir de novo”? O pedido ainda deixa essa decisão em aberto. Responda na mesma conversa.

```text
A dona confirmou que toda compra nova usa o preço do cardápio do dia.
A segunda via tem que mostrar o valor pago na compra original.
```

Agora confira se o teste cobre os dois valores. O carrinho novo deve mostrar R$ 7 e a segunda via de ontem deve continuar em R$ 5.

Depois, escolha uma tarefa do seu projeto. Antes de chamar a skill, anote o que você testaria. Cole o requisito original e compare os dois testes. O que cada um consegue revelar?

## Spec Interview

**Episódio 05 · Por que eu faço a IA me entrevistar antes de escrever código?**

A [Spec Interview](skills/spec-interview/SKILL.md) faz uma pergunta por vez sobre o que você quer construir. Cada resposta orienta a próxima pergunta. No fim, você recebe uma especificação curta com o que muda, o que fica de fora e como testar a entrega. A entrevista termina antes da implementação.

### Como instalar a Spec Interview

Na raiz do projeto, rode o comando da sua ferramenta. A skill funciona sozinha.

**Claude Code** · Chame com `/spec-interview`.

```sh
mkdir -p .claude/skills/spec-interview &&
  curl -fsSL https://raw.githubusercontent.com/GilbertoAbrao/back-to-debug/main/skills/spec-interview/SKILL.md -o .claude/skills/spec-interview/SKILL.md
```

**Codex** · Chame com `$spec-interview`.

```sh
mkdir -p .agents/skills/spec-interview &&
  curl -fsSL https://raw.githubusercontent.com/GilbertoAbrao/back-to-debug/main/skills/spec-interview/SKILL.md -o .agents/skills/spec-interview/SKILL.md
```

### Experimente com a oficina do vídeo

Abra uma conversa nova, chame a skill e cole só o pedido inicial.

```text
Organizo uma oficina todo sábado. O sistema já conta os inscritos e me deixa corrigir e aprovar a quantidade de marmitas. Quero que toda sexta às 11h ele gere o pedido em PDF e mande automaticamente pro restaurante. Tenho medo de esquecer.
```

Responda uma pergunta por vez. A ordem pode variar. Para reproduzir o caso do vídeo, use estas informações conforme a conversa avançar.

- Às 11h termina o prazo do restaurante. O que você costuma esquecer é a aprovação.
- Se o pedido de sábado ainda estiver pendente na sexta às 10h, você quer um único aviso no aplicativo.
- Você já baixa e envia o PDF manualmente e quer continuar assim. Com 30 inscritos e 28 marmitas aprovadas, o PDF deve mostrar 28.

Confira a especificação antes de confirmar. O que acontece se você aprovar às 9h50? O envio automático que você pediu no início ainda faz sentido?

No seu projeto, comece com uma tarefa que você ia delegar hoje. Compare o pedido inicial com a especificação. Qual pergunta mudou o que você vai construir?
