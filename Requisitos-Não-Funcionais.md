# Desempenho
RNF01 - O tempo de resposta do back-end deve ser inferior a 500ms para 95% das requisições. <br>
RNF02 - O front-end deve carregar a interface principal em menos de 2 segundos. <br>
RNF03 - O front-end deve ser projetado na tecnologia Flutter e o back-end em .NET. <br>
RNF04 - A API do Mercado Pago deve ser chamada e processada em um tempo máximo de 3 segundos. <br>
RNF05 - A API do Consulta CRM deve ser chamada e processada em um tempo máximo de 3 segundos. <br>
RNF06 - As filas de mensagens na AWS devem garantir processamento em tempo real ou com latência máxima de 1 segundo. <br>
RNF07 - A integração com a API do limitador de conteúdo deve ter tempo de resposta máximo de 3 segundos. <br>

# Segurança
RNF08 - Todos os dados sensíveis dos usuários devem ser criptografados em repouso e em trânsito utilizando AES-256 e TLS 1.2+. <br>
RNF09 - O acesso ao backend deve ser protegido por autenticação e autorização via token JWT. <br>
RNF10 - Logs e trilhas de auditoria devem ser mantidos para rastrear atividades críticas. <br>
RNF11 - A API do Consulta CRM deve ser acessada apenas por serviços autenticados e autorizados. <br>
RNF12 - A API do limitador de conteúdo deve criptografar todos os dados pessoais do telefone do usuário. <br>
RNF13 - O limitador de conteúdo integrado não deve guardar logs dos conteúdos limitados do telefone do usuário. <br>

# Escalabilidade
RNF14 - A infraestrutura na AWS deve suportar escalabilidade automática para lidar com picos de acesso. <br>
RNF15 - O banco de dados deve ser capaz de suportar ao menos 10.000 consultas simultâneas sem degradação perceptível do desempenho. <br>

# Disponibilidade
RNF16 - Ambos os sistemas devem possuir um uptime de 99.9% do tempo. <br>
RNF17 - Os sistemas devem estar disponíveis para ecossistema Android e IOS. <br>

# Manutenibilidade
RNF18 - Deploys devem ser automatizados em pipelines Azure e contar com rollback seguro em caso de erro. <br>
RNF19 - Todas as integrações com terceiros devem ser monitoradas para identificar problemas rapidamente. <br>