## UC-01 - Criar comunidade

| **Identificação**            | UC-01 - Criar comunidade                                                                                                                                                                   |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Função**                   | Criar comunidades no aplicativo                                                                                                                                                          |
| **Atores**                   | Usuário, Psicólogo                                                                                                                                                                        |
| **Pré-condição**             | -                                                                                                                                                                                        |
| **Pós-condição**             | Comunidade pode ser acessada por outras pessoas que usam o aplicativo                                                                                                                                |
| **Fluxo Principal**          | 1. Usuário/Psicólogo seleciona a opção de criar comunidade. <br> 2. Usuário/Psicólogo criam nome e escolhem o tema da comunidade. <br> 3. Sistema registra a comunidade no aplicativo. [FS001] <br> 4. Sistema notifica usuário/psicólogo da criação da comunidade com sucesso. |
| **Fluxo Secundário [FS001]** | Caso seja uma comunidade criada por um psicólogo, o sistema irá destacar a mesma.                                                                                                        |

## UC-02 - Criar Postagem

| **Identificação**            | UC-02 - Criar Postagem                                                                                                                                                                   |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Função**                   | Criar postagens em comunidades                                                                                                                                                        |
| **Atores**                   | Usuário, Psicólogo                                                                                                                                                                    |
| **Pré-condição**             | Estar dentro de uma comunidade                                                                                                                                                       |
| **Pós-condição**             | Postagens podem ser comentadas por outras pessoas que usam o aplicativo                                                                                                              |
| **Fluxo Principal**          | 1. Usuário/Psicólogo seleciona opção de criar uma postagem. <br> 2. Sistema publica a postagem na comunidade. [FS001] <br> 3. Sistema notifica usuário/psicólogo da publicação da postagem com sucesso. |
| **Fluxo Secundário [FS001]** | Caso seja uma postagem criada por um psicólogo, o sistema irá destacar a mesma.                                                                                                      |

## UC-03 - Comentar em Postagem

| **Identificação**            | UC-03 - Comentar em Postagem                                                                                                                                                          |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Função**                   | Comentar em postagens publicadas                                                                                                                                                   |
| **Atores**                   | Usuário, Psicólogo                                                                                                                                                                |
| **Pré-condição**             | Comunidade possuir pelo menos uma postagem                                                                                                                                        |
| **Pós-condição**             | Comentários podem ser comentados por outras pessoas que usam o aplicativo                                                                                                        |
| **Fluxo Principal**          | 1. Usuário/Psicólogo seleciona opção de comentar em uma postagem. <br> 2. Sistema publica o comentário na postagem. [FS001] <br> 3. Sistema notifica usuário/psicólogo da publicação do comentário na postagem com sucesso. |
| **Fluxo Secundário [FS001]** | Caso seja um comentário criado por um psicólogo, o sistema irá destacar o mesmo.                                                                                                 |

## UC-04 - Acessar perfil da postagem

| **Identificação**  | UC-04 - Acessar perfil da postagem                                                                 |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **Função**         | Usuário acessa perfil do psicólogo que criou a postagem destacada                               |
| **Atores**        | Usuário                                                                           |
| **Pré-condição**  | Comunidade possuir pelo menos uma postagem por um psicólogo                                     |
| **Pós-condição**  | Usuário pode solicitar um chat com o psicólogo                                                  |
| **Fluxo Principal** | 1. Usuário acessa perfil da postagem destacada. <br> 2. Sistema obtém o perfil do psicólogo por um ID. <br> 3. Sistema retorna o perfil do psicólogo para o usuário. <br> 4. Redireciona para UC-05.|

## UC-05 - Solicitar início de chat

| **Identificação**  | UC-05 - Solicitar início de chat                                                                   |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **Função**         | Usuário pede solicitação de chat com psicólogo                                                   |
| **Atores**        | Usuário                                                                                           |
| **Pré-condição**  | -                                                                                                |
| **Pós-condição**  | Psicólogo recebe solicitação de chat                                                              |
| **Fluxo Principal** | 1. Usuário solicita chat com o psicólogo desejado. <br> 2. Sistema obtém o ID do psicólogo e do usuário. <br> 3. Sistema cria a solicitação de chat. <br> 4. Sistema envia solicitação para o psicólogo, de acordo com o seu ID. <br> 5. Redireciona para UC-06. |

## UC-06 - Responder solicitação de chat

| **Identificação**            | UC-06 - Responder solicitação de chat                                                                 |
| ---------------------------- | --------------------------------------------------------------------------------------------------- |
| **Função**                   | Psicólogo responde solicitação de chat                                                             |
| **Atores**                   | Psicólogo                                                                                          |
| **Pré-condição**             | Psicólogo receber uma solicitação de chat                                                          |
| **Pós-condição**             | Chat entre usuário e psicólogo inicia                                                              |
| **Fluxo Principal**          | 1. Psicólogo recebe solicitação de chat. <br> 2. Psicólogo tem opção de aceitar ou rejeitar. <br> 3. Sistema atualiza solicitação de acordo com a escolha do psicólogo. [FS001] [FS002] |
| **Fluxo Secundário [FS001]** | 1. Sistema atualiza para solicitação aceita. <br> 2. Usuário recebe aviso de solicitação aceita.  |
| **Fluxo Secundário [FS002]** | 1. Sistema atualiza para solicitação rejeitada. <br> 2. Usuário recebe aviso de solicitação rejeitada. |

## UC-07 - Solicitar cadastro

| **Identificação**            | UC-07 - Solicitar cadastro                                                                 |
| ---------------------------- | ---------------------------------------------------------------------------------------- |
| **Função**                   | Solicitar cadastro no aplicativo                                                        |
| **Atores**                   | Usuário, Psicólogo                                                                     |
| **Pré-condição**             | Não possuir cadastro no aplicativo                                                      |
| **Pós-condição**             | Enviar código de verificação no e-mail do usuário/solicitar CRP do psicólogo           |
| **Fluxo Principal**          | 1. Usuário/Psicólogo selecionam opção para se cadastrar. <br> 2. Sistema faz uma busca de acordo com o e-mail solicitado. <br> 3. Sistema verifica se o usuário já existe ou não. [FS001] <br> 4. Sistema verifica que o usuário não existe. [FS002] [FS003] |
| **Fluxo Secundário [FS001]** | 1. Sistema verifica que o usuário já existe. <br> 2. Usuário/Psicólogo recebe aviso de usuário já existente. |
| **Fluxo Secundário [FS002]** | 1. Caso seja usuário, envia código de verificação no e-mail. <br> 2. Redireciona para UC-09. |
| **Fluxo Secundário [FS003]** | 1. Caso seja psicólogo, solicita CRP do mesmo. <br> 2. Redireciona para UC-08. |


## UC-08 - Verificar CRP

| **Identificação**            | UC-08 - Verificar CRP                                                                     |
| ---------------------------- | ---------------------------------------------------------------------------------------- |
| **Função**                   | Verificar CRP fornecido pelo psicólogo                                                  |
| **Atores**                   | API de Verificação de CRP                                                               |
| **Pré-condição**             | Psicólogo possuir CRP                                                                   |
| **Pós-condição**             | Enviar código de verificação no e-mail do psicólogo                                    |
| **Fluxo Principal**          | 1. Psicólogo envia seu CRP. <br> 2. API faz a verificação do CRP. <br> 3. Sistema recebe os dados do CRP. <br> 4. Sistema verifica se o CRP é válido ou não. [FS001] [FS002] |
| **Fluxo Secundário [FS001]** | 1. Sistema verifica que o CRP é inválido. <br> 2. Psicólogo recebe aviso de CRP inválido. |
| **Fluxo Secundário [FS002]** | 1. Sistema verifica que o CRP é válido. <br> 2. Sistema envia código de verificação por e-mail. <br> 3. Redireciona para UC-09. |

## UC-09 - Confirmar código de verificação

| **Identificação**            | UC-09 - Confirmar código de verificação                                   |
| ---------------------------- | ------------------------------------------------------------------------- |
| **Função**                   | Confirmar código de verificação recebido no e-mail.                      |
| **Atores**                   | Usuário, Psicólogo                                                       |
| **Pré-condição**             | Ter recebido código de verificação no e-mail                             |
| **Pós-condição**             | Usuário criado com sucesso                                               |
| **Fluxo Principal**          | 1. Usuário/Psicólogo recebem código de verificação no e-mail. <br> 2. Usuário/Psicólogo confirmam o código. <br> 3. Sistema recebe que o código foi validado. <br> 4. Sistema cria a conta do usuário/psicólogo. |
