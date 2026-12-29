# Reporte.me — plugin para o Claude Code

Executa tarefas, histórias e fluxos de agentes do [Reporte.me](https://reporte.me) pelo código, no
repositório em que você está trabalhando:

```text
/reporteme:run RPM-42              # uma tarefa
/reporteme:run RPM-42 use o design system
/reporteme:run RPM-1               # uma história: você escolhe as listas/tarefas
/reporteme:run RPM-57              # um fluxo: agentes e ações do quadro, etapa a etapa
```

O agente lê a tarefa (descrição, print, URL, caminho e trecho de HTML capturados), corrige no seu
projeto, move a tarefa no quadro e registra o que fez no checklist.

<!-- tools: execucao -->
| Tool | O que faz | Permissão |
|---|---|---|
| `resolve_code` | Resolver código | Ler tarefas e histórias |
| `get_task` | Ler tarefa | Ler tarefas e histórias |
| `get_story` | Ler história | Ler tarefas e histórias |
| `search_tasks` | Buscar tarefas | Ler tarefas e histórias |
| `get_task_attachment` | Ver anexo | Ler anexos |
| `start_task_upload` | Iniciar envio de anexo | Enviar anexos |
| `finish_task_upload` | Concluir envio de anexo | Enviar anexos |
| `start_task` | Iniciar tarefa | Executar tarefas |
| `set_task_checklist` | Atualizar checklist | Executar tarefas |
| `finish_task` | Concluir tarefa | Executar tarefas |
| `cancel_task` | Cancelar execução | Executar tarefas |
| `queue_story_tasks` | Enfileirar tarefas da história | Executar tarefas |
| `finish_story_run` | Concluir história | Executar tarefas |
<!-- /tools -->

## Vários espaços de trabalho

Na autorização, marque todos os espaços em que você trabalha. É um login só, e cada espaço tem as
permissões e os projetos dele:

```text
/reporteme:run RPM-42              # procura nos espaços do login; pergunta se houver repetido
/reporteme:org                     # lista os espaços e escolhe o desta conversa
/reporteme:org Acme
```

- A escolha vale só para a conversa: outro terminal pode estar em outro espaço.
- Nada é gravado sem o espaço definido: com vários no login, a chamada sem espaço é recusada.
- Para incluir um espaço num login já feito, saia e entre de novo:
  `claude mcp logout plugin:reporteme:reporteme` e `claude mcp login plugin:reporteme:reporteme`.
- Cada espaço aparece em **Central › Integrações › Tokens** dele; revogar ali tira só aquele espaço.

## Fluxos de agentes

Um fluxo é montado na aba **Fluxo** do quadro: um gatilho manual escolhe as tarefas (por status,
listas ou códigos) e as etapas seguem em série. Etapa de **agentes** roda vários agentes do
catálogo ao mesmo tempo; etapa de **ação** move a tarefa, aplica tag, cria checklist ou comenta.

O `/reporteme:run <código do fluxo>` mostra o plano e pede uma aprovação. Depois, para cada tarefa:

- cria um worktree em `.claude/worktrees/<código>` e uma branch `reporteme/<código>` quando algum
  agente edita código, sem tocar nos seus arquivos (para o `git status` não listar a pasta, ponha
  `.claude/worktrees/` no `.gitignore`);
- lança um subagente por agente (`reporteme:executor` para quem edita, `reporteme:reviewer` para
  quem só lê), cada um com as instruções e as skills do agente;
- segue a saída de falha quando um agente pede ação de alguém; sem ela, a tarefa volta ao status em
  que entrou, com "Ação necessária".

Cada agente comenta com o próprio nome, e a execução aparece ao vivo na aba Fluxo do quadro.

<!-- tools: fluxos -->
| Tool | O que faz | Permissão |
|---|---|---|
| `get_workflow_plan` | Ler plano do fluxo | Ler tarefas e histórias |
| `start_workflow_run` | Iniciar execução do fluxo | Executar tarefas |
| `start_agent_step` | Abrir etapa do agente | Executar tarefas |
| `get_agent_skill` | Ler skill do agente | Ler tarefas e histórias |
| `add_task_comment` | Comentar como agente | Executar tarefas |
| `apply_task_tag` | Aplicar tag existente | Executar tarefas |
| `finish_agent_step` | Fechar etapa do agente | Executar tarefas |
| `apply_workflow_action` | Aplicar ação do quadro | Executar tarefas |
| `finish_workflow_task` | Fechar tarefa no fluxo | Executar tarefas |
| `finish_workflow_run` | Fechar execução do fluxo | Executar tarefas |
<!-- /tools -->

## Planejar pelo agente

Com a permissão **Criar e editar tarefas e quadros**, o agente também monta o trabalho no
Reporte.me, em projetos kanban (Projeto e Projeto Ágil):

```text
Crie no projeto RPM um quadro "Lançamento" com as tarefas do arquivo plano.md,
com prazo, estimativa e dependências.
```

<!-- tools: planejamento -->
| Tool | O que faz | Permissão |
|---|---|---|
| `list_spaces` | Listar espaços do login | — |
| `get_workspace` | Espaço do token | — |
| `list_projects` | Listar projetos, quadros e listas | Ler tarefas e histórias |
| `create_board` | Criar quadro | Criar e editar tarefas e quadros |
| `update_board` | Editar quadro | Criar e editar tarefas e quadros |
| `create_list` | Criar lista | Criar e editar tarefas e quadros |
| `create_task` | Criar tarefa | Criar e editar tarefas e quadros |
| `create_tasks` | Criar várias tarefas | Criar e editar tarefas e quadros |
| `create_boards` | Criar vários quadros | Criar e editar tarefas e quadros |
| `update_task` | Editar tarefa | Criar e editar tarefas e quadros |
| `set_task_alert` | Agendar alerta da tarefa | Criar e editar tarefas e quadros |
| `remove_task_alert` | Remover alerta da tarefa | Criar e editar tarefas e quadros |
| `list_task_icons` | Catálogo de ícones da tarefa | — |
| `list_agents` | Listar agentes | Ler tarefas e histórias ou Criar e editar tarefas e quadros |
| `get_day_summary` | Resumo do dia | Ler tarefas e histórias ou Criar e editar tarefas e quadros |
<!-- /tools -->

- Criar é idempotente pelo título: repetir o pedido devolve o item que já existe, sem duplicar.
- Ao executar uma tarefa, a descrição é sua: o agente registra o resto no checklist.
- Tarefa que veio de formulário, de automação com resposta ou de membro sem papel de administrador
  só é executada depois que um administrador clica em **Liberar para agentes** no card.
- A permissão **não vem marcada** no login. Conexão criada antes dela existir não a recebe:
  revogue em **Central › Integrações › Tokens** e entre de novo marcando a opção.

## Planejar um projeto no Ágil (com IA)

Com **Ler o Ágil**, **Planejar no Ágil** e **Criar e editar tarefas e quadros**, peça
`/reporteme:planejar-projeto` (ou, no claude.ai e no Desktop, o prompt **Planejar projeto no Ágil**
do conector). A IA pergunta o contexto, o período e as pessoas (nome, cidade, cargo, senioridade e
especialidade, só na conversa), sugere os feriados de cada cidade para você confirmar e propõe OKRs,
épicos, squads, sprints, histórias e tarefas estimadas e alocadas. Nada é gravado antes do seu OK; no
fim ela confere cada sprint com `get_sprint_plan` ("vai dar tempo?").

<!-- tools: agil -->
| Tool | O que faz | Permissão |
|---|---|---|
| `get_agile_overview` | Retrato do Ágil | Ler o Ágil |
| `list_sprints` | Listar sprints | Ler o Ágil |
| `list_people` | Pessoas do espaço | Ler o Ágil |
| `list_objectives` | OKRs do quarter | Ler o Ágil |
| `list_absences` | Feriados e ausências | Ler o Ágil |
| `get_sprint_plan` | Vai dar tempo? (plano da sprint) | Ler o Ágil |
| `create_quarter` | Criar quarter | Planejar no Ágil |
| `create_squad` | Criar squad | Planejar no Ágil |
| `set_squad_member` | Definir membro da squad | Planejar no Ágil |
| `create_sprint` | Criar sprint | Planejar no Ágil |
| `create_epic` | Criar épico | Planejar no Ágil |
| `create_objective` | Criar OKR | Planejar no Ágil |
| `add_absences` | Lançar feriados e ausências | Planejar no Ágil |
| `remove_absence` | Remover ausência (pede confirmação) | Planejar no Ágil |
| `plan_stories` | Planejar histórias | Planejar no Ágil |
| `assign_task` | Definir responsáveis da tarefa | Planejar no Ágil ou Criar e editar tarefas e quadros |
| `update_quarter` | Editar quarter | Planejar no Ágil |
| `update_squad` | Editar squad | Planejar no Ágil |
| `remove_squad_member` | Remover membro da squad (pede confirmação) | Planejar no Ágil |
| `update_sprint` | Editar sprint | Planejar no Ágil |
| `update_epic` | Editar épico | Planejar no Ágil |
| `update_objective` | Editar objetivo | Planejar no Ágil |
| `update_key_result` | Editar resultado-chave | Planejar no Ágil |
| `add_key_result_checkin` | Registrar medição do resultado-chave | Planejar no Ágil |
| `open_sprint` | Abrir sprint | Planejar no Ágil |
| `close_sprint` | Fechar sprint (pede confirmação) | Planejar no Ágil |
| `cancel_sprint` | Cancelar sprint (pede confirmação) | Arquivar e excluir no Ágil |
| `archive_agile_item` | Arquivar no Ágil (pede confirmação) | Arquivar e excluir no Ágil |
| `restore_agile_item` | Restaurar no Ágil | Arquivar e excluir no Ágil |
| `delete_agile_item` | Excluir de vez no Ágil (pede confirmação) | Arquivar e excluir no Ágil |
| `list_story_statuses` | Fluxo da história | Ler o Ágil |
| `create_story_status` | Criar status da história | Planejar no Ágil |
| `update_story_status` | Editar status da história | Planejar no Ágil |
| `reorder_story_statuses` | Ordenar o fluxo da história | Planejar no Ágil |
| `set_story_status` | Mover histórias no fluxo | Planejar no Ágil |
| `reopen_story` | Reabrir história (pede confirmação) | Planejar no Ágil |
| `list_story_resources` | Recursos da história | Ler o Ágil |
| `set_story_resource` | Definir recurso da história | Planejar no Ágil |
| `remove_story_resource` | Remover recurso da história (pede confirmação) | Planejar no Ágil |
<!-- /tools -->

## Editar descrição, excluir e formulários

Permissões à parte, também desmarcadas no login: **Editar descrição e excluir tarefas**,
**Ler formulários**, **Editar formulários** e **Respostas de formulários**.

<!-- tools: tarefas formularios -->
| Tool | O que faz | Permissão |
|---|---|---|
| `update_description` | Reescrever descrição (pede confirmação) | Editar descrição e excluir tarefas |
| `update_checklist_item` | Renomear item do checklist | Executar tarefas |
| `remove_checklist_item` | Remover item do checklist (pede confirmação) | Editar descrição e excluir tarefas |
| `remove_task_attachment` | Excluir anexo da tarefa (pede confirmação) | Editar descrição e excluir tarefas |
| `archive_task` | Excluir (arquivar) tarefa (pede confirmação) | Editar descrição e excluir tarefas |
| `restore_task` | Restaurar tarefa | Editar descrição e excluir tarefas |
| `update_list` | Editar lista | Criar e editar tarefas e quadros |
| `archive_list` | Excluir (arquivar) lista (pede confirmação) | Editar descrição e excluir tarefas |
| `archive_board` | Excluir (arquivar) história (pede confirmação) | Editar descrição e excluir tarefas |
| `list_forms` | Listar formulários | Ler formulários ou Editar formulários |
| `get_form` | Ler formulário | Ler formulários ou Editar formulários |
| `list_form_responses` | Ler respostas do formulário | Respostas de formulários |
| `create_form_response` | Criar resposta do formulário | Respostas de formulários |
| `update_form_response` | Editar resposta do formulário | Respostas de formulários |
| `delete_form_response` | Excluir resposta do formulário (pede confirmação) | Respostas de formulários |
| `create_form` | Criar formulário | Editar formulários |
| `archive_form` | Excluir (arquivar) formulário (pede confirmação) | Editar formulários |
| `send_form_email` | Enviar formulário por e-mail (pede confirmação) | Editar formulários |
| `update_form` | Editar formulário | Editar formulários |
| `add_form_fields` | Criar campos | Editar formulários |
| `update_form_field` | Editar campo | Editar formulários |
| `remove_form_field` | Remover campo (pede confirmação) | Editar formulários |
| `set_form_calculation` | Calcular um campo | Editar formulários |
| `set_form_installments` | Gerar parcelas em outro formulário | Editar formulários |
| `set_form_payment_control` | Painel de parcelas | Editar formulários |
| `set_form_balance` | Movimentar saldo | Editar formulários |
| `set_form_api_lookup` | Buscar dados de API | Editar formulários |
| `set_form_api_options` | Carregar opções de API | Editar formulários |
| `remove_form_rule` | Remover regra (pede confirmação) | Editar formulários |
| `list_api_connections` | Listar APIs dos formulários | Ler formulários ou Editar formulários |
| `create_api_connection` | Cadastrar API sem credencial (pede confirmação) | Editar formulários |
| `test_api_connection` | Testar API | Editar formulários |
| `list_response_installments` | Ver parcelas de uma resposta | Respostas de formulários |
| `generate_response_installments` | Gerar parcelas de uma resposta antiga | Respostas de formulários |
| `list_open_payments` | Listar contas em aberto | Respostas de formulários |
| `register_payments` | Registrar pagamentos (pede confirmação) | Respostas de formulários |
| `undo_payments` | Desfazer pagamentos (pede confirmação) | Respostas de formulários |
| `match_bank_statement` | Conciliar extrato (OFX) | Respostas de formulários |
| `set_form_response_editors` | Definir editores das respostas (pede confirmação) | Editar formulários |
| `set_form_response_readers` | Definir quem vê as respostas (pede confirmação) | Editar formulários |
| `list_response_moves` | Ver movimentações de um registro | Respostas de formulários |
<!-- /tools -->

- Reescrever descrição, excluir tarefa, remover item do checklist, remover campo, excluir formulário, excluir resposta e enviar formulário por e-mail **pedem a sua confirmação**: o agente
  mostra a prévia e só aplica depois que você aprova.
- Tudo fica na auditoria com quem, quando e por qual conexão; a descrição anterior fica guardada.
- Excluir o formulário de vez continua na Lixeira do Reporte.me.

## Agentes

Permissão à parte, desmarcada no login: **Criar e editar agentes** (só proprietários e
administradores do espaço).

<!-- tools: agentes -->
| Tool | O que faz | Permissão |
|---|---|---|
| `create_agent` | Criar agente | Criar e editar agentes |
| `update_agent` | Editar agente | Criar e editar agentes |
| `add_agent_skill` | Adicionar skill ao agente | Criar e editar agentes |
| `update_agent_skill` | Editar skill do agente | Criar e editar agentes |
| `remove_agent_skill` | Remover skill do agente (pede confirmação) | Criar e editar agentes |
| `delete_agent` | Excluir agente (pede confirmação) | Criar e editar agentes |
<!-- /tools -->

- Remover skill e excluir agente **pedem a sua confirmação**.
- Agentes do Reporte.me são só leitura: para personalizar, use **Duplicar** no Reporte.me.
- Tudo fica na auditoria; o conteúdo do agente excluído fica guardado nela.

## Vínculos na descrição (#)

Na descrição da tarefa, digitar `#` vincula um projeto, uma nota, outra tarefa ou um formulário.
O `get_task` e o `start_task` trazem esses vínculos numa seção própria: a nota vinculada (o
refinamento da tarefa) vem com o conteúdo quando a conexão tem **Ler páginas, notas e cursos**.

## Páginas, notas, cursos, favoritos, arquivos e contas

Permissões à parte, desmarcadas no login: **Ler páginas, notas e cursos**, **Criar e editar
páginas, notas e cursos** e **Ler arquivos**. Contas usam as permissões de tarefa.

<!-- tools: paginas cursos favoritos arquivos contas -->
| Tool | O que faz | Permissão |
|---|---|---|
| `list_pages` | Listar páginas | Ler páginas, notas e cursos |
| `get_page` | Ler página | Ler páginas, notas e cursos |
| `create_page` | Criar página | Criar e editar páginas, notas e cursos |
| `update_page` | Renomear ou mover página | Criar e editar páginas, notas e cursos |
| `start_cover_upload` | Iniciar envio de imagem de capa | Criar e editar tarefas e quadros ou Criar e editar páginas, notas e cursos |
| `finish_cover_upload` | Concluir envio de imagem de capa | Criar e editar tarefas e quadros ou Criar e editar páginas, notas e cursos |
| `append_note` | Acrescentar à nota | Criar e editar páginas, notas e cursos |
| `replace_note` | Substituir o conteúdo da nota (pede confirmação) | Criar e editar páginas, notas e cursos |
| `archive_page` | Mandar página para a Lixeira (pede confirmação) | Criar e editar páginas, notas e cursos |
| `get_course` | Ler curso | Ler páginas, notas e cursos |
| `update_course` | Editar curso | Criar e editar páginas, notas e cursos |
| `create_course_content` | Criar módulos e aulas do curso | Criar e editar páginas, notas e cursos |
| `reorder_course_modules` | Reordenar módulos do curso | Criar e editar páginas, notas e cursos |
| `reorder_lessons` | Reordenar aulas do módulo | Criar e editar páginas, notas e cursos |
| `create_course_module` | Criar módulo do curso | Criar e editar páginas, notas e cursos |
| `update_course_module` | Renomear módulo do curso | Criar e editar páginas, notas e cursos |
| `archive_course_module` | Mandar módulo para a Lixeira (pede confirmação) | Criar e editar páginas, notas e cursos |
| `create_lesson` | Criar aula | Criar e editar páginas, notas e cursos |
| `update_lesson` | Editar aula | Criar e editar páginas, notas e cursos |
| `replace_lesson_text` | Substituir o texto da aula (pede confirmação) | Criar e editar páginas, notas e cursos |
| `archive_lesson` | Mandar aula para a Lixeira (pede confirmação) | Criar e editar páginas, notas e cursos |
| `start_lesson_video_upload` | Iniciar envio do vídeo da aula | Criar e editar páginas, notas e cursos |
| `finish_lesson_video_upload` | Concluir envio do vídeo da aula | Criar e editar páginas, notas e cursos |
| `start_lesson_file_upload` | Iniciar envio do material da aula | Criar e editar páginas, notas e cursos |
| `finish_lesson_file_upload` | Concluir envio do material da aula | Criar e editar páginas, notas e cursos |
| `remove_lesson_media` | Remover vídeo ou material da aula (pede confirmação) | Criar e editar páginas, notas e cursos |
| `list_lesson_comments` | Dúvidas da aula | Ler páginas, notas e cursos |
| `add_lesson_comment` | Comentar na aula | Criar e editar páginas, notas e cursos |
| `resolve_lesson_comment` | Resolver dúvida da aula | Criar e editar páginas, notas e cursos |
| `get_course_progress` | Progresso dos alunos | Ler páginas, notas e cursos |
| `list_bookmarks` | Listar favoritos | Ler páginas, notas e cursos |
| `create_bookmark` | Criar favorito | Criar e editar páginas, notas e cursos |
| `create_bookmarks` | Criar vários favoritos | Criar e editar páginas, notas e cursos |
| `update_bookmark` | Editar favorito | Criar e editar páginas, notas e cursos |
| `archive_bookmark` | Mandar favorito para a Lixeira (pede confirmação) | Criar e editar páginas, notas e cursos |
| `list_files` | Listar arquivos | Ler arquivos |
| `list_bills` | Listar contas do mês | Ler tarefas e histórias |
| `create_bill` | Criar conta | Criar e editar tarefas e quadros |
| `update_bill` | Editar conta | Criar e editar tarefas e quadros |
| `set_bill_status` | Marcar mês da conta | Criar e editar tarefas e quadros |
| `archive_bill` | Mandar conta para a Lixeira (pede confirmação) | Criar e editar tarefas e quadros |
<!-- /tools -->

- Substituir o conteúdo de uma nota ou o texto de uma aula e mandar qualquer item para a Lixeira
  **pedem a sua confirmação**. O conteúdo anterior fica na auditoria.

## Site

Permissões à parte, desmarcadas no login e só para proprietários e administradores: **Ler o site** e
**Editar e publicar o site**. O agente edita os blocos do editor do site da organização; imagens
você envia pelo editor.

<!-- tools: site -->
| Tool | O que faz | Permissão |
|---|---|---|
| `get_site` | Ler o site | Ler o site |
| `list_site_block_types` | Catálogo de blocos do site | Ler o site |
| `add_site_block` | Adicionar bloco ao site | Editar e publicar o site |
| `start_site_image_upload` | Iniciar envio de imagens do site | Editar e publicar o site |
| `finish_site_image_upload` | Concluir envio de imagens do site | Editar e publicar o site |
| `update_site_blocks` | Editar blocos do site (pede confirmação) | Editar e publicar o site |
| `remove_site_block` | Remover bloco do site (pede confirmação) | Editar e publicar o site |
| `publish_site` | Publicar o site (pede confirmação) | Editar e publicar o site |
<!-- /tools -->

- Editar vários blocos de uma vez, remover bloco e publicar **pedem a sua confirmação**.

## O que as ferramentas podem fazer

O servidor MCP lê e também altera dados do seu espaço. As ferramentas que enviam, publicam, apagam,
lidam com contas ou mudam quem participa de algo são estas:

- **Enviam:** `send_form_email` manda por e-mail o link de um formulário aos endereços que você
  informar, e e-mail enviado não se desfaz. `set_task_alert` agenda uma notificação push para os
  responsáveis da tarefa. `add_task_comment` comenta na tarefa e `add_lesson_comment`,
  na aula de um curso, com aviso a quem participa da conversa. As tools `start_*_upload` e
  `finish_*_upload` enviam um arquivo seu: anexo de tarefa (`task`), imagem de quadro ou capa de
  página (`cover`), vídeo da aula (`lesson_video`), material da aula (`lesson_file`) e imagens do
  site (`site_image`), que ficam públicas.
- **Enviam dados a uma API externa:** com as regras `set_form_api_lookup` e `set_form_api_options`, o
  formulário manda à API escolhida os campos que a regra citar, a cada preenchimento, e a API pode
  receber métodos que alteram dados, se a organização liberar. `create_api_connection` cadastra uma
  API sem senha nem token (com credencial, só um administrador, pela tela) e `test_api_connection`
  faz uma consulta de teste.
- **Publicam:** `publish_site` põe o site da organização no ar para qualquer visitante. Com o site já
  publicado, `add_site_block`, `update_site_blocks` e `remove_site_block` mudam a página na hora.
  `create_form` cria um formulário que já fica no ar pelo link. `update_course` pode publicar um
  curso.
- **Apagam de vez:** `delete_form_response` (resposta de formulário), `delete_agent` (agente e
  versões) e `delete_agile_item` (squad, sprint, épico, objetivo, status, quarter ou
  resultado-chave). `remove_lesson_media` apaga de vez o vídeo de uma aula; o material sai da aula e
  continua nos arquivos.
- **Mandam para a Lixeira ou arquivam, com volta:** `archive_task`, `archive_list`, `archive_board`,
  `archive_form`, `archive_page`, `archive_course_module`, `archive_lesson`, `archive_bookmark`,
  `archive_bill`, `archive_agile_item` e `remove_task_attachment`.
- **Removem ou substituem conteúdo:** `remove_checklist_item`, `remove_form_field`, `remove_form_rule`,
  `remove_agent_skill`, `remove_absence`, `remove_story_resource`, `remove_task_alert`,
  `update_description`, `replace_note` e `replace_lesson_text`. `close_sprint` e `cancel_sprint`
  encerram uma sprint e não se desfazem; `reopen_story` tira uma história de concluída.
- **Contas a pagar:** `create_bill`, `update_bill`, `set_bill_status` e `archive_bill` só mantêm o
  registro das contas (valor, vencimento, pago ou pendente). Nos formulários, `register_payments` e
  `undo_payments` marcam e desmarcam uma parcela como paga, e `match_bank_statement` lê o extrato OFX
  que você fornecer, sem gravá-lo. Nenhuma ferramenta faz pagamento, transfere dinheiro ou acessa
  banco.
- **Pessoas e acesso:** `set_squad_member` e `remove_squad_member` mudam quem está numa squad, e
  `assign_task` muda os responsáveis de uma tarefa. `set_form_response_readers` e
  `set_form_response_editors` mudam quem vê e quem edita as respostas de um formulário.
  Nenhuma ferramenta convida pessoas para o espaço nem muda o papel delas. `create_agent`,
  `update_agent`, `add_agent_skill` e `update_agent_skill` criam e editam agentes de IA do espaço.

As demais criam, editam ou leem tarefas, quadros, planejamento ágil, formulários, páginas, cursos,
favoritos e contas. As ações marcadas como destrutivas, entre elas enviar e-mail, publicar o site,
apagar, arquivar e substituir texto, mostram uma prévia e só valem depois da sua confirmação. Criar e
editar, adicionar bloco ao site e publicar curso não têm essa segunda etapa no servidor. Cada
conexão só usa as permissões que você marcar no login.

## Instalação

1. Instale e entre, pelo terminal:

   ```sh
   claude plugin marketplace add reporteme/claude-plugins
   claude plugin install reporteme@reporteme
   claude mcp login plugin:reporteme:reporteme
   ```

   O último comando abre o navegador no Reporte.me: escolha as permissões e os projetos e
   autorize. Dentro do Claude Code (terminal ou VS Code), o mesmo login fica em `/mcp` →
   `reporteme` → **Authenticate**. Não há token para copiar: o Claude Code guarda o acesso e renova
   sozinho — é uma vez por computador.

2. Pronto: `/reporteme:run RPM-42`. Com o Claude Code já aberto durante a instalação, rode
   `/reload-plugins` ou abra uma conversa nova.

A conexão aparece em **Central › Integrações › Tokens**, onde você revoga quando quiser. Testado
com o Claude Code 2.1.287; uma versão sem login OAuth para servidores MCP mostra o `reporteme` com
erro no `/mcp` — atualize o Claude Code.

Documentação pública: <https://reporte.me/recursos/agentes-de-ia>. Já logado, o passo a passo de
cada forma de integrar fica em <https://reporte.me/integrations/manual>.

## Se o comando não aparecer

1. Rode `/reload-plugins` (ou feche e abra a conversa).
2. Ainda não? `claude plugin list` mostra o erro do plugin. Um registro antigo do marketplace
   (por exemplo, adicionado a partir de uma pasta local) impede o carregamento — refaça:

   ```sh
   claude plugin marketplace remove reporteme
   claude plugin marketplace add reporteme/claude-plugins
   claude plugin install reporteme@reporteme
   ```

## O que o plugin instala

| Parte | O que faz |
|---|---|
| `/reporteme:run` | Comando que conduz a execução de uma tarefa, história ou fluxo |
| `/reporteme:planejar-projeto` | Skill que monta um projeto no Ágil a partir da conversa |
| Subagentes `reporteme:executor` e `reporteme:reviewer` | Uma etapa de fluxo com o agente do catálogo: o primeiro edita no worktree da tarefa, o segundo só lê |
| Servidor MCP `reporteme` | `https://mcp.reporte.me/mcp`, com login OAuth no Reporte.me |

O seu código não é enviado ao Reporte.me: só o que o agente escreve no seu espaço e os arquivos que
você pedir para anexar.

## Exemplos de pedido

```text
/reporteme:run RPM-42
O que eu tenho para hoje no Reporte.me?
Crie no projeto RPM um quadro "Lançamento" com as tarefas do arquivo plano.md, com prazo e estimativa.
/reporteme:planejar-projeto
Liste as respostas da última semana do formulário de inscrição.
```

## Privacidade e segurança

- O plugin conversa com `https://mcp.reporte.me`. O que chega ao Reporte.me é o que o agente escreve
  no seu espaço (checklist, comentários, tarefas e quadros criados) e os arquivos que você pedir para
  anexar a uma tarefa, enviados direto ao armazenamento do Reporte.me por um endereço temporário. O
  resto do código, dos arquivos e o transcript ficam na sua máquina.
- Cada conexão vê só os projetos e as permissões escolhidos no login, e é revogada em
  **Central › Integrações › Tokens**.
- Política de privacidade: <https://reporte.me/terms#privacidade>.
- Vulnerabilidades: escreva para <contato@reporte.me> (também em
  <https://reporte.me/.well-known/security.txt>).

---

Licença MIT (arquivo `LICENSE`). Este repositório é gerado a partir do monorepo do Reporte.me; mudanças feitas aqui são
sobrescritas na próxima publicação.
