# História de Usuário

Identificador | Histórias | Prioridade
-- | -- | --
HU1 | Como usuário, eu quero criar uma comunidade para ter um ambiente onde os usuários possam fazer postagens sobre o tema da comunidade. | Alta
HU2 | Como usuário dono da comunidade, eu quero excluir uma comunidade ativa para que ela não seja utilizada | Baixa
HU3 | Como psicólogo eu quero criar uma comunidade para ter um ambiente verificado e destacado, onde os usuários possam fazer postagens sobre o tema da comunidade. | Alto
HU4 | Como usuário de uma comunidade, eu quero criar uma postagem dentro da comunidade para interagir com outros membros da comunidade | Alto
HU5 | Como usuário psicólogo de uma comunidade, eu quero criar uma postagem verificada e destacada dentro da comunidade para interagir com outros membros da comunidade | Alto
HU6 | Como usuário dono da postagem, eu quero excluir uma postagem para que ela não seja mais vista por outros usuários | Média
HU7 | Como usuário dono da comunidade, eu quero excluir uma postagem de um usuário da comunidade para que ela não seja mais vista por outros usuários | Baixa
HU8 | Como usuário de uma comunidade, eu quero criar um comentário dentro de uma postagem da comunidade para me comunicar com outros membros | Alta
HU9 | Como usuário psicólogo de uma comunidade, eu quero criar um comentário dentro de uma postagem da comunidade para me comunicar com outros membros | Alta
HU10 | Como usuário, eu quero entrar em uma comunidade já criada para ver assuntos do meu interesse | Alta
HU11 | Como psicólogo, eu quero entrar em uma comunidade já criada para ver assuntos do meu interesse | Alta
HU12 | Como usuário, eu quero me cadastrar no BeeBetter para ter acesso as funcionalidades do aplicativo | Alta
HU13 | Como psicólogo, eu quero me cadastrar no BeeBetter para ter acesso as funcionalidades do aplicativo | Alta
HU14 | Como usuário já cadastrado, eu quero fazer login no aplicativo para ter acesso as funcionalidades oferecidas | Alta
HU15 | Como usuário, eu quero enviar uma mensagem no chat de um psicólogo para que possamos conversar em tempo real | Alta
HU16 | Como psicólogo, eu quero enviar uma mensagem no chat de um usuário para que possamos conversar em tempo real | Média
HU17 | Como usuário dono do comentário, eu quero excluir um comentário para que ele não seja mais visto por outros usuários | Alta
HU18 | Como dono de uma comunidade, eu quero excluir um comentário de um usuário para que não seja mais visto por outros usuários | Alta
HU19 | Como usuário, eu quero acessar o perfil de um psicólogo para ver os detalhes de seu perfil | Alta
HU20 | Como psicólogo, eu quero aceitar ou recusar uma solicitação de chat de um usuário para iniciar ou não uma conversa | Alta

# Critério de Aceitação (Gherkin)

Identificador da História | Critérios de aceitação
-- | --
HU1 | Dado que o usuário está autenticado na plataforma e acessa a página de criação de comunidade, quando ele preenche o nome, descrição e configurações da comunidade e confirma a criação, então a comunidade é criada com sucesso e o usuário é redirecionado para a página da comunidade
HU2 | Dado que o usuário é o dono de uma comunidade ativa e acessa a página de configurações da comunidade quando ele seleciona a opção de excluir comunidade e confirma a exclusão, então a comunidade é removida do sistema e não pode mais ser acessada pelos usuários
HU3 | Dado que o usuário é um psicólogo verificado e acessa a página de criação de comunidade, quando ele preenche o nome, descrição e configurações da comunidade e confirma a criação, então a comunidade é criada com sucesso e recebe um selo de verificação e destaque.
HU4 | Dado que o usuário é membro de uma comunidade e acessa a página da comunidade, quando ele escreve uma postagem e clica no botão de publicar, então a postagem é criada com sucesso e fica visível para os demais membros da comunidade.
HU5 | Dado que o usuário é um psicólogo verificado e membro de uma comunidade e acessa a página da comunidade, quando ele escreve uma postagem e clica no botão de publicar, então a postagem é criada com sucesso e recebe um selo de verificação e destaque, ficando visível para os demais membros da comunidade.
HU6 | Dado que o usuário é dono de uma postagem e acessa a página da comunidade, quando ele seleciona a opção de excluir postagem e confirma a exclusão, então a postagem é removida do sistema e não pode mais ser vista por outros usuários.
HU7 | Dado que o usuário é dono da comunidade e acessa a página da comunidade, quando ele seleciona a opção de excluir uma postagem de um membro e confirma a exclusão, então a postagem é removida do sistema e não pode mais ser vista por outros usuários.
HU8 | Dado que o usuário é membro de uma comunidade e acessa uma postagem da comunidade, quando ele escreve um comentário e clica no botão de publicar, então o comentário é criado com sucesso e fica visível para os demais membros da comunidade.
HU9 | Dado que o usuário é um psicólogo verificado e membro de uma comunidade e acessa uma postagem da comunidade, quando ele escreve um comentário e clica no botão de publicar, então o comentário é criado com sucesso e recebe um selo de verificação, ficando visível para os demais membros da comunidade.
HU10 | Dado que a comunidade já existe e está disponível para novos membros, quando o usuário acessa a página da comunidade e seleciona a opção de entrar, então ele se torna membro da comunidade e pode visualizar as postagens e interagir com outros membros.
HU11 | Dado que a comunidade já existe e está disponível para novos membros, quando o psicólogo acessa a página da comunidade e seleciona a opção de entrar, então ele se torna membro da comunidade verificada e pode visualizar as postagens e interagir com outros membros.
HU12 | Dado que o usuário acessa a página de cadastro do BeeBetter, quando ele preenche os campos obrigatórios com suas informações e confirma o cadastro, então o usuário é registrado com sucesso e tem acesso às funcionalidades do aplicativo.
HU13 | Dado que o psicólogo acessa a página de cadastro do BeeBetter, quando ele preenche os campos obrigatórios com suas informações profissionais e confirma o cadastro, então o psicólogo é registrado com sucesso e tem acesso às funcionalidades do aplicativo, incluindo recursos exclusivos para profissionais verificados.
HU14 | Dado que o usuário já está cadastrado no BeeBetter, quando ele preenche seu e-mail e senha corretamente e clica no botão de login, então ele é autenticado com sucesso e tem acesso às funcionalidades oferecidas pelo aplicativo.
HU15 | Dado que o usuário está autenticado no BeeBetter e acessa a página do psicólogo, quando ele escreve uma mensagem no campo de chat e clica no botão de enviar, então a mensagem é enviada com sucesso e fica disponível para o psicólogo responder em tempo real.
HU16 | Dado que o psicólogo está autenticado no BeeBetter e acessa a página do usuário, quando ele escreve uma mensagem no campo de chat e clica no botão de enviar, então a mensagem é enviada com sucesso e fica disponível para o usuário responder em tempo real.
HU17 | Dado que o usuário é dono do comentário e acessa a página da postagem quando ele seleciona a opção de excluir comentário e confirma a exclusão, então o comentário é removido do sistema e não pode mais ser visto por outros usuários.
HU18 | Dado que o usuário é dono da comunidade e acessa a página da postagem quando ele seleciona a opção de excluir um comentário de um membro e confirma a exclusão, então o comentário é removido do sistema e não pode mais ser visto por outros usuários.
HU19 | Dado que o usuário clica em um perfil de um psicólogo, então ele é redirecionado para a página de perfil do psicólogo e pode visualizar seus detalhes, como nome, especialidades e descrição profissional.  
HU20 | Dado que o psicólogo acessa a lista de solicitações de chat, quando ele seleciona uma solicitação e escolhe aceitar ou recusar, então a solicitação é atualizada de acordo com sua escolha e o usuário é notificado sobre a decisão.  






