Pessoa - Constante mudança de escopo de requisitos 

Pessoa - Indisponibilidade de um membro da equipe (talvez por motivação)

Pessoa - Baixa aderência por parte dos psicólogos

Projeto - Orçamento não ser o suficiente por conta da contratação serviços de terceiros

Projeto - Requisitos pré-definidos não serem o suficiente para composição da aplicação

Projeto - Tempo de desenvolvimento não ser o suficiente para finalização do projeto

Tecnologia - Baixa experiência dos desenvolvedores com as tecnologias utilizadas

Tecnologia - Serviço de hospedagem em nuvem cair

Tecnologia - Estouro de memória do banco de dados e perda de registros


## Tabela de riscos

ID | Risco | Probabilidade | Impacto | Importância | Plano de Mitigação | Ação de Contingência
-- | -- | -- | -- | -- | -- | --
RK01 | Constante mudança de escopo de requisitos | Alta | Alto | Alta importância | Estabelecer processos claros de controle de mudanças e envolvimento frequente do cliente. | Reavaliar o cronograma e renegociar escopo com as partes interessadas.
RK02 | Indisponibilidade de um membro da equipe (motivação ou ausência) | Média | Médio | Média importância | Realizar reuniões de alinhamento e acompanhamento frequente; incentivar engajamento. | Redistribuir tarefas entre os membros disponíveis e buscar substituição temporária.
RK03 | Baixa aderência por parte dos psicólogos | Média | Alto | Alta importância | Envolver os psicólogos desde o início no desenvolvimento e testes de usabilidade. | Adaptar a aplicação às novas necessidades e buscar apoio da liderança da área.
RK04 | Orçamento não ser suficiente por conta de contratação de terceiros | Média | Alto | Alta importância | Planejamento financeiro detalhado com margens de segurança e negociação com fornecedores. | Reduzir escopo ou priorizar funcionalidades essenciais.
RK05 | Requisitos pré-definidos não serem o suficiente para a aplicação | Alta | Médio | Alta importância | Realizar refinamentos contínuos e envolver stakeholders na validação de requisitos. | Replanejar com base nas descobertas e revisar entregas conforme prioridades.
RK06 | Tempo de desenvolvimento não ser suficiente | Média | Alto | Alta importância | Estimar com folga e realizar entregas iterativas; monitorar progresso constantemente. | Negociar prazos ou escopo com o cliente.
RK07 | Baixa experiência dos desenvolvedores com as tecnologias utilizadas | Alta | Médio | Alta importância | Oferecer treinamentos e promover práticas de pair programming. | Buscar apoio de especialistas externos ou mudar abordagem técnica.
RK08 | Serviço de hospedagem em nuvem cair | Baixa | Alto | Média importância | Escolher provedores confiáveis e configurar ambientes redundantes. | Ativar plano de contingência com backup e redundância em outro servidor.
RK09 | Estouro de memória do banco de dados e perda de registros | Média | Alto | Alta importância | Monitoramento ativo e escalabilidade automática do banco; backups frequentes. | Restaurar backups e escalar recursos de forma emergencial.

| ID    | Risco                                                                 | Probabilidade | Impacto | Importância       | Plano de Mitigação (probabilidade)                                                                             | Plano de Mitigação (impacto)                                                                                                                                  | Ação de Contingência                                                             |
|-------|------------------------------------------------------------------------|----------------|---------|--------------------|----------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| RK01  | Constante mudança de escopo de requisitos                             | Alta           | Alto    | Alta importância   | Definir e congelar escopo em fases com revisões formais de mudança.                                           | Utilizar metodologia ágil com entregas incrementais para adaptar alterações com menor impacto.                                                               | Reavaliar o cronograma e renegociar escopo com as partes interessadas.           |
| RK02  | Indisponibilidade de um membro da equipe (motivação ou ausência)      | Baixa          | Médio   | Baixa importância  | -                                                                                                              | -                                                                                                                                                             | -                                                                                |
| RK03  | Baixa aderência por parte dos psicólogos                              | Baixa          | Alto    | Média importância  | Envolver os psicólogos desde o início no desenvolvimento e testes de usabilidade.                            | Adicionar estudantes de psicologia como stakeholders, para que possam agregar à plataforma.                                                                  | Adaptar a aplicação às novas necessidades e buscar apoio da liderança da área.   |
| RK04  | Orçamento não ser suficiente por conta de contratação de terceiros    | Média          | Alto    | Alta importância   | Planejamento financeiro detalhado com margens de segurança e negociação com fornecedores.                     | Repriorizar entregas e negociar escopo com base no orçamento disponível.                                                                                      | Reduzir escopo ou priorizar funcionalidades essenciais.                          |
| RK05  | Requisitos pré-definidos não serem o suficiente para a aplicação      | Média          | Médio   | Média importância  | Realizar refinamentos contínuos e envolver stakeholders na validação de requisitos.                          | Incluir buffer de tempo para redefinir requisitos e adaptar a aplicação durante o desenvolvimento.                                                           | Replanejar com base nas descobertas e revisar entregas conforme prioridades.     |
| RK06  | Tempo de desenvolvimento não ser suficiente                            | Média          | Alto    | Alta importância   | Estimar com folga e realizar entregas iterativas; monitorar progresso constantemente.                         | Priorizar funcionalidades críticas e considerar entregas por fases.                                                                                           | Negociar prazos ou escopo com o cliente.                                         |
| RK07  | Baixa experiência dos desenvolvedores com as tecnologias utilizadas   | Alta           | Médio   | Alta importância   | Oferecer treinamentos e promover práticas de pair programming.                                                | Contratação de desenvolvedores experientes como mentores e revisão de código regularmente.                                                                   | Buscar apoio de especialistas externos ou mudar abordagem técnica.               |
| RK08  | Serviço de hospedagem em nuvem cair                                    | Baixa          | Alto    | Média importância  | Escolher provedores confiáveis e configurar ambientes redundantes.                                            | Implementar arquitetura tolerante a falhas (failover automático e balanceamento de carga) e manter ambiente de contingência ativo (backup em outra região). | Ativar plano de contingência com backup e redundância em outro servidor.         |
| RK09  | Estouro de memória do banco de dados e perda de registros             | Baixa          | Médio   | Baixa importância  | -                                                                                                              | -                                                                                                                                                             | -                                                                                |


