## Operações Candidatas

| Operação Candidata                 | Modelo To Be                        | Casos de Uso                             |
|-----------------------------------|-------------------------------------|------------------------------------------|
| Criar Comunidade                  | Criar Comunidade                    | UC-01 - Criar Comunidade                 |
| Destacar Comunidade              | Criar Comunidade                    | UC-01 - Criar Comunidade                 |
| Criar Postagem                    | Criar Postagem                      | UC-02 - Criar Postagem                   |
| Destacar Postagem                | Criar Postagem                      | UC-02 - Criar Postagem                   |
| Criar Comentário                  | Comentar em Postagem                | UC-03 - Criar Comentário                 |
| Destacar Comentário              | Comentar em Postagem                | UC-03 - Criar Comentário                 |
| Obter Psicólogo by ID            | Iniciar chat com o Psicólogo        | UC-04 - Acessar perfil da postagem       |
| Verificar CRP via API            | Cadastro de Psicólogo               | UC-08 - Verificar CRP                    |
| Criar Conta Psicólogo            | Cadastro de Psicólogo               | UC-07 - Solicitar cadastro               |
| Criar Solicitação de Chat        | Iniciar chat com o Psicólogo        | UC-05 - Solicitar início de chat         |
| Atualizar Solicitação de Chat    | Iniciar chat com o Psicólogo        | UC-06 - Responder solicitação de chat    |
| Buscar Usuário por email         | Cadastro de Usuário                 | UC-07 - Solicitar cadastro               |
| Criar Conta Usuário              | Cadastro de Usuário                 | UC-07 - Solicitar cadastro               |
| Enviar código de verificação     | Cadastro de Usuário/Psicólogo       | UC-09 - Confirmar código de verificação  |


## Serviços Candidatos
![Untitled Diagram (1) (2) (1)](https://github.com/user-attachments/assets/90dc3f75-25ef-4b61-ace5-210d0ca6f2d3)

## Camadas de Serviços

### Criar Conta
![image](https://github.com/user-attachments/assets/4fb4afed-deeb-46e2-83aa-c999ec382385)

### Registrar Comunidade
![image](https://github.com/user-attachments/assets/c3657049-0d4a-4a01-bcb9-fe9db13e6cd0)

### Destacar Comunidade
![image](https://github.com/user-attachments/assets/c325ec82-d978-42b9-bcfc-6c90a9b5fd98)

### Criar postagem
![image](https://github.com/user-attachments/assets/ca2c5f8a-bc8c-4ff6-9aec-dc5143959cd0)

### Destacar Postagem
![image](https://github.com/user-attachments/assets/b1b39640-8c25-446e-8991-6c7fc2ad49ea)

### Criar Comentário
![image](https://github.com/user-attachments/assets/29d54de5-9e4c-4f0d-b3f0-d3f14ef0e60f)

### Destacar Comentário
![image](https://github.com/user-attachments/assets/a6d4ca5a-ad27-45a3-97a1-f058276b3f0e)

### Obter Psicólogo By Id
![image](https://github.com/user-attachments/assets/918484a8-cace-4747-ba4e-87460a8d23bc)

### Verificar CRP via API
![image](https://github.com/user-attachments/assets/475ba200-961f-43a7-8c49-33daeb40423d)

### Criar Solicitação de Chat
![image](https://github.com/user-attachments/assets/67551597-38a0-492c-bf6c-401e8f56abf1)

### Atualizar Solicitação de Chat
![image](https://github.com/user-attachments/assets/6e5d8b98-2678-478c-bf39-3e0809f4122e)

### Buscar Usuário por Email
![image](https://github.com/user-attachments/assets/5b383909-c709-4a8c-83e7-61bf2cad6fe5)

### Enviar Código de Verificação
![image](https://github.com/user-attachments/assets/1cf770d6-adf7-40b5-bb3c-c931a4bd12c1)

### Enviar Notificação
![image](https://github.com/user-attachments/assets/65aaea84-7501-4a78-9912-681c3cfd8d05)

## Análise de gaps
Analisamos que não teremos gaps em nosso projeto. Como todos os serviços que utilizaremos para fazer a integração do fluxo do projeto serão projetados por nós ao decorrer do desenvolvimento do projeto, teremos garantia que: <br/>
•	Todos os dados retornados dos serviços serão condizentes com o necessário. <br/>
•	Todas as estruturas de dados de request e response serão condizentes na comunicação entre os serviços. <br/>
•	Não utilizaremos serviços legados. Todos serão projetados conforme o andamento do projeto. <br/>
•	O modelo de comunicação que teremos com nossos serviços será em REST, através da estrutura JSON. <br/>









