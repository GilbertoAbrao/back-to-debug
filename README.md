# Back to Debug

Ferramentas do canal para quem desenvolve software com agentes de IA.

## Episódio 02 · Como eu gerencio uma equipe de desenvolvedores que não existem

**[Agent Manager](skills/agent-manager/SKILL.md)** ajuda você a dividir uma entrega, repassar tarefas e descobrir quando a equipe precisa de uma decisão sua. Se três tarefas dependem da mesma resposta, você recebe uma pergunta com o impacto das três.

A skill funciona no Claude Code e no Codex. Com autorização e suporte a subagentes, o gestor pode delegar tarefas independentes. Em uma única sessão, ele pode executar em sequência ou preparar instruções para outra conversa.

## Instalação no seu projeto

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

## Experimente com os quatro cartões do vídeo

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

## Use no seu trabalho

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
