## Criar comunidade
| **Nome da Tarefa**   | Criar Comunidade |
|----------------------|------------------|
| **Dados de Entrada** | Nome da comunidade, Tema da comunidade |
| **Passo a Passo**    | 1. O usuário/psicólogo seleciona a opção de criar comunidade no sistema. <br> 2. O usuário/psicólogo insere o nome e o tema da comunidade. <br> 3. O sistema registra a nova comunidade. <br> 4. O sistema confirma a criação da comunidade para o usuário/psicólogo. |
| **Dados de Saída**   | Comunidade criada|

## Criar postagem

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

## Solicitar cadastro de psicólogo

| **Nome da Tarefa**   | Solicitar Cadastro de Psicólogo |
|----------------------|------------------|
| **Dados de Entrada** | Informações do psicólogo (nome, e-mail, senha, número do CRP)|
| **Passo a Passo**    | 1. O psicólogo solicita o cadastro. <br> 2. O psicólogo preenche e envia o formulário de cadastro com seus dados (nome completo, e-mail, senha, número do CRP). <br> 3. O sistema recebe os dados e verifica se já existe um usuário cadastrado com o mesmo e-mail. <br> 4. O sistema envia o CRP informado para a API do CRP, solicitando a validação. <br> 5. A API do CRP verifica a validade do número CRP <br> 6. O sistema encaminha um código de verificação para o e-mail informado pelo psicólogo. <br> 7. O psicólogo insere o código de verificação recebido em seu e-mail no campo indicado. <br> 8. O sistema valida o código de verificação inserido <br> 9. O sistema confirma ao psicólogo a criação da conta e finaliza o processo de cadastro. |
| **Dados de Saída**   | Conta criada|

## Solicitar cadastro de usuário

| **Nome da Tarefa**   | Solicitar Cadastro de Usuário                                                                                                        
|----------------------|------------------|
| **Dados de Entrada** | Informações do usuário (nome, e-mail, senha)|
| **Passo a Passo**    | 1. O usuário solicita cadastro. <br> 2. O usuário preenche e envia o formulário de cadastro com seus dados (nome completo, e-mail, senha). <br> 3. O sistema recebe os dados e verifica se já existe um usuário cadastrado com o mesmo e-mail. <br> 4. O sistema envia um código de verificação para o e-mail informado pelo usuário. <br> 5. O usuário insere o código de verificação recebido em seu e-mail no campo indicado. <br> 6. O sistema valida o código de verificação informado pelo usuário <br> 7. O sistema confirma ao usuário a criação da conta e finaliza o processo de cadastro. |
| **Dados de Saída**   | - Conta de usuário criada no sistema|


## Solicitar chat com psicólogo
| **Nome da Tarefa**   | Solicitar Chat com Psicólogo |
|----------------------|------------------|
| **Dados de Entrada** | ID do usuário, ID do psicólogo |
| **Passo a Passo**    | 1. O usuário acessa o perfil do psicólogo a partir de uma postagem destacada. <br> 2. O sistema recebe o ID do psicólogo selecionado. <br> 3. O sistema retorna as informações do psicólogo e exibe o perfil para o usuário. <br> 4. O usuário solicita iniciar um chat com o psicólogo". <br> 5. O sistema recebe a solicitação de chat contendo o ID do usuário e o ID do psicólogo. <br> 6. O sistema cria uma nova solicitação de chat e armazena essa solicitação em seu banco de dados. <br> 7. O sistema notifica o psicólogo de que há uma nova solicitação de chat pendente. <br> 8. O psicólogo acessa a lista de solicitações de chat e visualiza a nova solicitação. <br> 9. O psicólogo responde à solicitação de chat, escolhendo entre "Aceitar" ou "Rejeitar". <br> 10. O sistema notifica o usuário solicitante sobre o resultado. |
| **Dados de Saída**   |Notificação ao usuário sobre a aceitação ou rejeição da solicitação de chat|



