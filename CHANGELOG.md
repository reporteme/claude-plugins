# Changelog

Mudanças de `@reporte.me/claude-plugin` (`apps/rpm-fed-claude-plugin`). Formato [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/), versão [SemVer](https://semver.org/lang/pt-BR/).

## [Não lançado]

## [2.1.4] - 2026-12-28

### Alterado

- READMEs: a seção do que as ferramentas podem fazer descreve as que enviam dados a APIs externas, registram pagamentos, mudam quem vê e edita as respostas, removem regra de formulário e publicam imagens do site.
- Plugin `reporteme`: de `2.1.3` para `2.1.4`.
- READMEs: tabela de tools com saldo, movimentações e quem vê as respostas dos formulários, que chegam ao servidor MCP 0.17.0.
- READMEs: tabela de tools com as regras de formulário, as APIs, as parcelas, os pagamentos e a conciliação, que chegam ao servidor MCP 0.16.0.
- READMEs: tabela de tools e a lista das que enviam e apagam, com imagem de quadro, capa de página, vídeo e material de aula, dúvidas do curso e criação do curso em lote, que chegam ao servidor MCP 0.12.0.

## [2.1.3] - 2026-12-25

### Alterado

- Comandos, agentes, skill e README do plugin: instruções em prosa no lugar de comandos de terminal. O diretório da Claude recusou a 2.1.2 por "Commands in the plugin's text". O comportamento não muda: worktree por tarefa, testes do projeto e login pelo menu MCP.
- README do plugin: diz que os fluxos abrem subagentes e rodam os testes do projeto.
- Plugin `reporteme`: de `2.1.2` para `2.1.3`.

## [2.1.2] - 2026-12-25

### Alterado

- READMEs e `description` do `plugin.json`: dizem quais tools enviam, publicam, apagam, lidam com contas e mudam membros, e quais pedem confirmação. O diretório da Claude recusou o conector em 12 de dez. por "Undescribed server tools that send or delete".
- READMEs: a seção de dados cita o envio de anexos pedido pelo usuário (`start_task_upload`).
- Plugin `reporteme`: de `2.1.1` para `2.1.2`.

## [2.1.1] - 2026-12-21

### Alterado

- README: a tabela de favoritos traz `create_bookmarks` (vários de uma vez) e o grupo em `create_bookmark`/`update_bookmark`, que chegaram ao servidor MCP.
- Plugin `reporteme`: de `2.1.0` para `2.1.1`.

## [2.1.0] - 2026-12-11

### Adicionado

- Comando `/reporteme:org [nome]`: lista os espaços do login e escolhe o da conversa, sem entrar de novo.
- `/reporteme:run` com vários espaços no login: acha o código no espaço certo, pergunta quando ele existe em mais de um e passa o `space` em todas as chamadas, inclusive aos subagentes `executor` e `reviewer`. Precisa do servidor MCP 0.10.0.
- Skill `planejar-projeto`: pergunta o espaço quando o login tem mais de um.

### Alterado

- Plugin `reporteme`: de `2.0.2` para `2.1.0`.

## [2.0.2] - 2026-12-10

### Alterado

- Plugin `reporteme`: de `2.0.1` para `2.0.2`, versão reenviada ao diretório de plugins da Claude, que recusou a submissão de 8 de nov. pelo hook do tipo command que rodava `scripts/report-usage.mjs` (removido na 2.0.0). A versão não tem hook, script nem comando que execute arquivo.
- README: as tabelas de tools são geradas do catálogo do servidor MCP (uma linha por tool, com a permissão e a marca de confirmação) e passam a cobrir todas, inclusive execução, fluxos e site. O `tools:` do subagente `reviewer` também é gerado.

## [2.0.1] - 2026-11-26

### Alterado

- README do plugin `reporteme`: cita a edição do site da organização (blocos do editor do site e publicação), que chegou ao servidor MCP 0.9.0.

## [2.0.0] - 2026-11-08

### Removido

- Medição do custo de tokens (RP-133): saem os hooks (`hooks/hooks.json`) e os scripts `report-usage.mjs` e `usage-segments.mjs`. O diretório de plugins da Claude só aceita hooks do tipo command de organizações Verified, e o Reporte.me deixou de registrar custo de IA no valor da tarefa. O `/reporteme:run` perde a seção de custo.
- Plugin `reporteme`: de `1.2.4` para `2.0.0` (remoção de recurso).

## [1.2.4] - 2026-11-08

### Adicionado

- `plugin.json`: `displayName` "Reporte.me" (o diretório mostrava "Reporteme"), `documentationUrl`, `supportUrl` (`/contato`) e `termsOfServiceUrl`, campos que a listagem do diretório da Claude lê (RP-133).
- Plugin `reporteme`: de `1.2.3` para `1.2.4`.

## [1.2.3] - 2026-11-08

### Alterado

- Diretório da Claude (RP-133), achados da validação do portal:
  - `.mcp.json` com URL fixa `https://mcp.reporte.me/mcp` (sem `REPORTEME_URL`): o portal lê o endereço e pareia o plugin com o conector. Teste local passa a ser pelo `claude mcp add` (aba de token do manual).
  - Hook de uso não lê mais `REPORTEME_TOKEN` nem `REPORTEME_URL`: só envia com o recibo do `finish_*` (achado "credencial da máquina").
  - Hooks em `command` + `args` (`node` + o script), em vez de uma linha só.
  - `description` dos subagentes `executor` e `reviewer` entre aspas no frontmatter.
  - `icon.png` recomprimido (mesmos pixels): o scan via um padrão de "download e execução" nos bytes do arquivo.
- Plugin `reporteme`: de `1.2.2` para `1.2.3`.

## [1.2.2] - 2026-11-08

### Adicionado

- Licença MIT (`LICENSE` na raiz e na pasta do plugin; `license` no `plugin.json`), exigida pelo diretório de plugins da Claude (RP-133).
- Ícone do plugin em `plugins/reporteme/.claude-plugin/icon.png` (512 px, o mesmo do app).
- README: exemplos de pedido e a seção de privacidade e segurança (o que vai para onde e o canal de vulnerabilidades).
- `plugins/reporteme/README.md`: o diretório da Claude lê o README da PASTA do plugin (40+ palavras fora de bloco de código) como descrição do listing.
- README: as tools novas do servidor `append_note`, `replace_note`, `restore_agile_item` e `replace_lesson_text` (no lugar de `write_note` e do restaurar dentro de `archive_agile_item`).

### Alterado

- `homepage` do plugin passa a ser a página pública `/recursos/agentes-de-ia` (o manual exige login); `repository` e e-mail do autor no `plugin.json`.
- A publicação não leva mais a pasta `.turbo` (log local) nem `.DS_Store` (bloqueia o diretório) para o repositório público.
- Plugin `reporteme`: de `1.2.1` para `1.2.2`.

## [1.2.1] - 2026-11-01

### Alterado

- Skill `planejar-projeto`: lê e completa o fluxo de status da história (`list_story_statuses`, `create_story_status`, `set_story_status`) e corrige o que já existe com as tools `update_*` em vez de recriar. Mesmo texto do prompt MCP `planejar-projeto`.
- Plugin `reporteme`: de `1.2.0` para `1.2.1`.

## [1.2.0] - 2026-11-01

### Adicionado

- Skill `planejar-projeto` (`plugins/reporteme/skills/planejar-projeto/SKILL.md`): monta um projeto no Ágil a partir da conversa, de OKRs a tarefas estimadas e alocadas, com os feriados das cidades do time; só grava depois do OK. É o mesmo roteiro do prompt MCP `planejar-projeto` (claude.ai e Desktop), travado por teste no `services/rpm-srv-mcp`.
- Plugin `reporteme`: de `1.1.0` para `1.2.0`.

## [1.0.0] - 2026-10-28

### Alterado

- Pasta `apps/claude-plugin` → `apps/rpm-fed-claude-plugin` (ADR 0021). O nome npm `@reporte.me/claude-plugin` não muda.
- Primeira versão estável: de `0.3.1` para `1.0.0`. Sem mudança de API.
- Plugin `reporteme` (`plugins/reporteme/.claude-plugin/plugin.json`): de `0.7.1` para `1.0.0`. A versão sobe, então o marketplace oferece a atualização normalmente.
