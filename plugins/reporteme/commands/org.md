---
description: "Mostra os espaços do Reporte.me deste login e escolhe em qual trabalhar nesta conversa (ex.: /reporteme:org Acme)"
argument-hint: "[nome do espaço]"
---

Você vai escolher em qual espaço de trabalho do Reporte.me esta conversa atua. Pedido do usuário: `$ARGUMENTS`.

Se a tool `list_spaces` do servidor `reporteme` não estiver disponível, diga ao usuário, e pare, que ele precisa entrar no Reporte.me: `/mcp` → `reporteme` → **Authenticate** ou, num terminal, `claude mcp login plugin:reporteme:reporteme`.

1. Chame `list_spaces`.
2. Só um espaço: diga qual é e que, para incluir outros, ele entra de novo (`claude mcp logout plugin:reporteme:reporteme` e depois `claude mcp login plugin:reporteme:reporteme`) e marca os espaços na tela de autorização. Não rode esses comandos por conta própria. Pare.
3. Com um nome no pedido: escolha o espaço com esse nome, sem diferenciar maiúsculas nem acentos. Se nenhum ou mais de um casar, mostre a lista e pergunte.
4. Sem nome: pergunte qual usar, com a ferramenta de perguntas (AskUserQuestion) quando houver até 4 espaços, ou mostrando a lista.
5. Confirme numa linha, com o nome do espaço, e use o `id` dele.

A escolha vale só para esta conversa; outros terminais não mudam. Daqui em diante:

- passe `space` com esse `id` em **toda** tool do Reporte.me, inclusive nos pedidos a subagentes;
- exceção: um código (ex.: `RPM-42`) que `resolve_code` ache só em outro espaço. Avise o usuário em qual ele está e use o `space` devolvido para aquele item, sem trocar o espaço da conversa.
