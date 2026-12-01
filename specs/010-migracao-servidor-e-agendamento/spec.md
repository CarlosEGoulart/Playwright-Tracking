# Especificação 010 — Migração para servidor e agendamento

## Objetivo

Especificar a migração para o servidor da Millpar: confirmar SO do servidor, conta de execução, acesso aos portais e arquivos, estratégia de geração do .xls sem sessão interativa, validação do agendamento no horário de Brasília (depois da disponibilização da TSW do dia) e impedimento de execuções sobrepostas. A migração será tratada nesta especificação própria, somente após a validação local (spec 009).

## Contexto

Após a homologação local, a execução diária pela manhã será configurada no servidor da Millpar. Esta especificação não executa a migração; apenas a especifica. Pendências de ambiente (conta de execução, acesso a portais/arquivos, SO do servidor) devem ser confirmadas com a equipe de TI da Millpar.

## Dependências

- 009 (execução local e homologação) aprovada — pré-requisito para qualquer migração.

## Limites de escopo

- Inclui: levantamento de requisitos do servidor (SO, conta, acesso), estratégia de geração do .xls sem sessão interativa (headless/service), definição do agendamento (horário de Brasília, depois da TSW do dia), mecanismo de bloqueio de execuções sobrepostas.
- Exclui: execução da migração, instalação no servidor, configuração real do agendador, acesso a credenciais do servidor.

## Entradas

- Resultado da homologação local (spec 009) validado.
- Informações de TI da Millpar: SO do servidor, conta de execução, caminhos de arquivos, acesso aos portais, horário de disponibilização da TSW.

## Saídas

- Especificação de migração: SO, conta de execução, acessos, estratégia de .xls sem sessão interativa, cron do agendamento (horário de Brasília), mecanismo de exclusão mútua (lock).
- Registro de pendências de ambiente para a equipe de TI.

## Requisitos funcionais

1. Confirmar sistema operacional do servidor da Millpar.
2. Confirmar conta de execução e permissões (acesso a pastas de TSW, Totvs.xls e portais).
3. Definir estratégia de geração do .xls sem sessão interativa (Playwright headless como serviço/tarefa agendada).
4. Definir agendamento no horário de Brasília, executando depois da disponibilização da TSW do dia.
5. Impedir execuções sobrepostas (mecanismo de lock/travamento).
6. Registrar pendências de ambiente (conta, acesso, SO) para a TI da Millpar.

## Regras confirmadas

- Migração somente após validação local completa (spec 009 aprovada).
- Execução diária pela manhã (horário de Brasília), depois da TSW do dia.
- Não permitir execuções sobrepostas.

## Decisões propostas

- Usar Playwright headless no servidor, disparado pelo agendador do SO (ex.: Task Scheduler no Windows ou cron em Linux).
- Arquivo de lock para impedir execuções sobrepostas.

## Perguntas em aberto (entrevista)

- Qual é o sistema operacional do servidor da Millpar?
- Qual conta de execução será usada e tem acesso aos portais e pastas de arquivos?
- A que horas a TSW do dia fica disponível?
- Qual ferramenta de agendamento está disponível no servidor (Task Scheduler, cron, outro)?
- Como será feita a geração do .xls sem sessão interativa no servidor?

## Critérios de aceite verificáveis

- [ ] SO do servidor confirmado.
- [ ] Conta de execução e acessos confirmados (ou pendentes com a TI).
- [ ] Estratégia de geração do .xls sem sessão interativa definida.
- [ ] Agendamento definido no horário de Brasília, depois da TSW do dia.
- [ ] Mecanismo de impedimento de execuções sobrepostas definido.
- [ ] Pendências de ambiente registradas para a TI da Millpar.
