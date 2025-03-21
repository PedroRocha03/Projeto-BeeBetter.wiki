## Criar Comunidade
| **Nome da Tarefa**   | Criar Comunidade |
|----------------------|------------------|
| **Dados de Entrada** | Nome da comunidade, Tema da comunidade |
| **Passo a Passo**    | 1. O usuário/psicólogo seleciona a opção de criar comunidade no sistema. <br> 2. O usuário/psicólogo insere o nome e o tema da comunidade. <br> 3. O sistema registra a nova comunidade. <br> 4. O sistema confirma a criação da comunidade para o usuário/psicólogo. |
| **Dados de Saída**   | Comunidade criada|

## Criar Postagem

| **Nome da Tarefa**   | Criar Postagem |
|----------------------|------------------|
| **Dados de Entrada** | Conteúdo da postagem (texto, imagem, vídeo) |
| **Passo a Passo**    | 1. O usuário/psicólogo seleciona a opção de criar postagem no sistema. <br> 2. O usuário/psicólogo insere o conteúdo da postagem. <br> 3. O sistema publica a postagem. <br> 4. O sistema verifica se o autor da postagem é um psicólogo. <br> 5. Se for um psicólogo, a postagem é destacada. <br> 6. O sistema confirma a publicação para o usuário/psicólogo. |
| **Dados de Saída**   | Postagem publicada|

## Comentar postagem

| **Nome da Tarefa**   | Comentar em Postagem |
|----------------------|------------------|
| **Dados de Entrada** | Conteúdo do comentário |
| **Passo a Passo**    | 1. O usuário/psicólogo seleciona a opção de comentar em uma postagem. <br> 2. O usuário/psicólogo insere o conteúdo do comentário. <br> 3. O sistema publica o comentário. <br> 4. O sistema verifica se o autor do comentário é um psicólogo. <br> 5. Se for um psicólogo, o comentário é destacado. <br> 6. O sistema confirma a publicação do comentário para o usuário/psicólogo. |
| **Dados de Saída**   | Comentário publicado|

## Solicitar Cadastro

| **Nome da Tarefa**           | Solicitar Cadastro                                                                                                 |
|------------------------------|-------------------------------------------------------------------------------------------------------------------|
| **Dados de Entrada**         | Informações do psicólogo: <br> - Nome completo <br> - E-mail <br> - Número do CRP <br> - Outros dados de identificação exigidos pelo sistema |
| **Passo a Passo da Tarefa**  | 1. O psicólogo acessa o sistema e seleciona a opção "Solicitar Cadastro". <br> 2. O psicólogo preenche o formulário de cadastro com seus dados pessoais e profissionais (nome completo, e-mail, número do CRP, etc.). <br> 3. O psicólogo envia a solicitação de cadastro para o sistema. <br> 4. O sistema recebe os dados do usuário e busca no banco de dados se já existe um usuário cadastrado com o mesmo e-mail. <br> 5. O sistema verifica se o usuário existe: <br> - Se SIM, o sistema exibe uma mensagem para o psicólogo informando "Usuário já existente" e encerra o processo. <br> - Se NÃO, o sistema prossegue para a próxima etapa. <br> 6. O sistema envia o número do CRP informado pelo psicólogo para a API do CRP, solicitando a validação. <br> 7. A API do CRP verifica a validade do número CRP: <br> - Se o CRP for INVÁLIDO, o sistema exibe uma mensagem ao psicólogo informando "CRP inválido" e encerra o processo. <br> - Se o CRP for VÁLIDO, o sistema prossegue para a próxima etapa. <br> 8. O sistema encaminha um código de verificação para o e-mail informado pelo psicólogo. <br> 9. O psicólogo acessa seu e-mail e recupera o código de verificação. <br> 10. O psicólogo retorna ao sistema e insere o código de verificação no campo indicado. <br> 11. O sistema valida o código de verificação inserido: <br> - Se o código for inválido, o sistema solicita nova tentativa de inserção. <br> - Se o código for válido, o sistema cria a conta do psicólogo no sistema. <br> 12. O sistema confirma ao psicólogo a criação da conta e finaliza o processo de cadastro. |
| **Dados de Saída**           | Conta do psicólogo criada e disponível para acesso no sistema. <br> Notificações enviadas sobre a situação do cadastro (usuário existente, CRP inválido ou sucesso na criação da conta). |

