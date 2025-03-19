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
| **Atores**        | Usuário, Psicólogo                                                                              |
| **Pré-condição**  | Comunidade possuir pelo menos uma postagem por um psicólogo                                     |
| **Pós-condição**  | Usuário pode solicitar um chat com o psicólogo                                                  |
| **Fluxo Principal** | 1. Usuário acessa perfil da postagem destacada. <br> 2. Sistema obtém o perfil do psicólogo por um ID. <br> 3. Sistema retorna o perfil do psicólogo para o usuário. <br> 4. Redireciona para UC-05.|
