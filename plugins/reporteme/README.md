# Reporte.me

Plugin oficial do [Reporte.me](https://reporte.me) para o Claude Code. Ele liga o Claude às suas
tarefas, histórias, quadros, formulários, notas e ao planejamento ágil do Reporte.me, pelo servidor
MCP `https://mcp.reporte.me/mcp` com login OAuth.

## O que faz

- Executa uma tarefa pelo código: o Claude lê a descrição, o print e o trecho de HTML capturados,
  corrige no repositório em que você está, registra no checklist o que fez e move a tarefa para
  revisão. Com o código de uma história, você escolhe quais tarefas executar; com o de um fluxo,
  os agentes do quadro rodam etapa a etapa: o Claude Code abre um subagente por agente do fluxo, em
  uma cópia de trabalho separada quando ele edita código, e roda os testes que o projeto já usa.
- Planeja um projeto no Ágil a partir da conversa: OKRs, squads, sprints, feriados de cada cidade e
  tarefas estimadas e alocadas, gravados só depois do seu OK.
- Com as permissões escolhidas no login, cria quadros, listas e tarefas, edita formulários,
  envia formulários por e-mail, escreve em notas e cursos, registra contas a pagar e monta e publica
  o site da organização.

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

## Como usar

Adicione o plugin pelo diretório da Claude e entre com a sua conta: no menu MCP, escolha
`reporteme` e **Authenticate**. O navegador abre no Reporte.me para você escolher os espaços, as
permissões e os projetos. Depois:

- `/reporteme:run RPM-42` executa a tarefa, a história ou o fluxo com esse código.
- `/reporteme:org Acme` escolhe o espaço da conversa.
- `/reporteme:planejar-projeto` monta um projeto no Ágil.
- Ou peça em texto: "O que eu tenho para hoje no Reporte.me?"

## Vários espaços

Marque na autorização todos os espaços em que você trabalha: é um login só, com permissões e
projetos próprios em cada um. O `/reporteme:run` acha o código no espaço certo e só pergunta quando
ele existe em mais de um. O `/reporteme:org` escolhe o espaço da conversa; dois terminais podem
trabalhar em espaços diferentes ao mesmo tempo.

## Dados

O plugin conversa com `https://mcp.reporte.me`. O que chega ao Reporte.me é o que o agente escreve no
seu espaço (checklist, comentários, tarefas e quadros criados) e os arquivos que você pedir para
enviar (anexo, imagem, vídeo ou material de aula), enviados direto ao armazenamento do Reporte.me por um endereço temporário. O
resto do seu código, dos seus arquivos e o transcript ficam na sua máquina. A conexão vê só os projetos escolhidos e pode ser revogada a
qualquer momento em Central › Integrações › Tokens.

- [Documentação](https://reporte.me/recursos/agentes-de-ia)
- [Política de privacidade](https://reporte.me/terms#privacidade)
- Suporte e vulnerabilidades: contato@reporte.me
- Licença: MIT
