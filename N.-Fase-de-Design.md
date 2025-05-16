# Esquemas de mensagens
![Untitled Diagram (1) (2) (2)](https://github.com/user-attachments/assets/8e183d25-d937-4255-90af-6de55c140764)

# Interfaces dos serviços
![Diagrama sem nome (2)](https://github.com/user-attachments/assets/a95a4426-eeff-4ed1-b290-599ee0d559d7)

# Políticas e SLAs

## Comunidade

### Políticas de Serviço
- Controle de acesso por RBAC.
- Logs de atividades mantidos.
- Criptografia de dados em trânsito e repouso.

### SLAs
- Uptime mínimo garantido: 99,9%.
- Backend deve responder 95% das requisições em até 500ms.
- Taxa de sucesso das APIs ≥ 99,5%.

---

## Postagem

### Políticas de Serviço
- Limite de 10 postagens por hora por usuário.
- Dados protegidos com TLS 1.2+ e AES-256.
- Logs mantidos para auditoria.

### SLAs
- Taxa de sucesso das APIs ≥ 99,5%.
- Backend responde em até 500ms (95% das vezes).

---

## Comentário

### Políticas de Serviço
- Limite de 30 comentários por hora por usuário.
- Criptografia em trânsito e repouso.
- Controle de acesso por RBAC.
- Logs mantidos para auditoria.

### SLAs
- Backend responde em até 500ms (95% das vezes).
- Taxa de sucesso das APIs ≥ 99,5%.

---

## Psicólogo

### Políticas de Serviço
- Verificação obrigatória via API do CRP.
- Autenticação por e-mail/senha e JWT.
- Dados pessoais não compartilhados com terceiros.
- Controle de acesso via RBAC.

### SLAs
- Integração com Consulta CRP com tempo de resposta até 3s.
- Suporte por e-mail/formulário com resposta em até 24h úteis.
- Incidentes críticos respondidos em até 4h úteis.

---

## Chat

### Políticas de Serviço
- Limite de 80 mensagens por hora por par de usuários.
- Dados criptografados com TLS 1.2+ e AES-256.
- Controle por RBAC.
- Logs de mensagens importantes mantidos.

### SLAs
- Latência máxima de 1 segundo na fila de mensagens.
- Taxa de sucesso das APIs ≥ 99,5%.
- Monitoramento ativo com alertas em falhas.

---

## Usuário

### Políticas de Serviço
- Autenticação por e-mail/senha e JWT.
- Dados pessoais não compartilhados com terceiros.
- Controle de acesso via RBAC.

### SLAs
- Suporte por e-mail/formulário com resposta em até 24h úteis.
- Incidentes críticos respondidos em até 4h úteis.

---

## Autenticação

### Políticas de Serviço
- Autenticação com e-mail/senha e geração de JWT.
- Dados trafegam com TLS 1.2+ e são armazenados com AES-256.

### SLAs
- Backend responde em até 500ms (95% das vezes).
- Taxa de sucesso das APIs ≥ 99,5%.

---

## Verificação de CRP

### Políticas de Serviço
- Verificação automática via integração com a API do CRP.
- Comunicação segura com autenticação obrigatória.

### SLAs
- Tempo máximo de resposta da API: 3 segundos.
- Monitoramento com alertas em falhas consecutivas.

---

## Notificação

### Políticas de Serviço
- Notificações enviadas somente para eventos autorizados (ex: novas mensagens, respostas, alertas do sistema).
- Dados das notificações criptografados em trânsito (TLS 1.2+).

### SLAs
- Tempo máximo para envio após evento gerador: até 2 segundos.
- Backend responde solicitações de notificação em até 500ms (95% das vezes).


# Diagramas de realização

