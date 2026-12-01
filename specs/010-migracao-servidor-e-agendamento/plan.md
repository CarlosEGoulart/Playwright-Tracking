# Plano 010 — Migração para servidor e agendamento

## Pré-requisitos e dependências

- Spec 009 aprovada (homologação local validada).
- Informações de TI da Millpar (SO, conta, acessos, horário da TSW) — a levantar na entrevista.

## Arquivos/componentes esperados

- Especificação de migração (documento) com SO, conta, acessos, estratégia .xls sem sessão interativa, cron e mecanismo de lock.
- Registro de pendências de ambiente para a TI da Millpar.

## Etapas e tarefas

### Etapa 1 — Levantar requisitos do servidor

- [ ] Confirmar o sistema operacional do servidor da Millpar com a TI.
  - Verificação: SO anotado no `spec.md` ou anexo.
- [ ] Confirmar a conta de execução e suas permissões (pastas de TSW, Totvs.xls, acesso aos portais).
  - Verificação: conta e permissões anotadas ou listadas como pendentes com a TI.

### Etapa 2 — Definir estratégia de geração do .xls sem sessão interativa

- [ ] Definir como o Playwright rodará headless no servidor (serviço ou tarefa agendada), sem sessão de usuário interativa.
  - Verificação: estratégia documentada (headless, variáveis de ambiente, diretório de perfis do navegador).

### Etapa 3 — Definir agendamento

- [ ] Definir o horário de execução em Brasília, depois da disponibilização da TSW do dia.
  - Verificação: horário e gatilho documentados (ex.: "08:00 America/Sao_Paulo, após confirmação da TSW").
- [ ] Confirmar a ferramenta de agendamento disponível no servidor (Task Scheduler, cron, outro).
  - Verificação: ferramenta anotada.

### Etapa 4 — Impedir execuções sobrepostas

- [ ] Definir mecanismo de lock (arquivo de lock ou mutex) para impedir execuções simultâneas.
  - Verificação: mecanismo de travamento documentado.

### Etapa 5 — Registrar pendências de ambiente

- [ ] Listar pendências para a TI da Millpar (conta, acesso a portais/arquivos, SO, credenciais).
  - Verificação: pendências listadas no `spec.md` ou anexo.

### Etapa 6 — Revisão com o usuário

- [ ] Apresentar a especificação de migração para aprovação (a execução da migração é etapa posterior, fora deste plano).
  - Verificação: usuário aprova o conteúdo da especificação 010.

## Verificação final

Todos os critérios de aceite da `spec.md` estão verificados: SO, conta/acessos, estratégia .xls sem sessão interativa, agendamento em Brasília depois da TSW, mecanismo contra sobreposição, pendências registradas. A especificação 010 pode passar para `Validada` após aprovação do usuário.
