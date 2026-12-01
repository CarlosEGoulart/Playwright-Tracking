# Especificação 001 — Estrutura AGENTS.md e fluxo SDD

## Objetivo

Revisar e validar a estrutura inicial de desenvolvimento orientado por especificações (SDD) criada nesta etapa, ou seja: `AGENTS.md` (raiz), `.agents/fluxo-sdd.md`, `specs/README.md` (índice) e os esqueletos de `spec.md` e `plan.md` das especificações 001 a 010. Nenhum código de automação, gravação de planilha operacional, execução de Codegen ou configuração de servidor faz parte deste escopo.

## Contexto

A Logística da Millpar consulta portais de armadores para atualizar datas de embarque e chegada. O desenvolvimento e a homologação inicial serão locais; a migração para o servidor da Millpar será tratada em especificação própria, após a validação local. Esta especificação 001 valida que a estrutura do repositório está coerente com esse plano antes de prosseguir para as próximas etapas.

## Dependências

Nenhuma. É a especificação de entrada.

## Limites de escopo

- Inclui: revisão do conteúdo de `AGENTS.md`, `.agents/fluxo-sdd.md`, `specs/README.md` e dos arquivos `spec.md`/`plan.md` das specs 001–010.
- Exclui: implementação de código Python/Playwright, instalação de dependências, edição de `Planilha TSW.xlsx` ou `Totvs.xls` operacionais, execução de `playwright codegen`, configuração de servidor e agendamento.

## Entradas

- Conteúdo atual dos arquivos listados acima (criados nesta entrega).
- `AGENTS.md`, `.agents/fluxo-sdd.md` e `specs/README.md` já presentes no repositório.

## Saídas

- Confirmação de que a estrutura do repositório está completa e coerente.
- Eventuais ajustes em `AGENTS.md`, `.agents/fluxo-sdd.md` ou `specs/README.md` decorrentes da revisão.
- Registro de decisões pendentes da entrevista (destino da coluna I, origem da TSW, campos do EXA3035, resultado parcial, ambiente do servidor).

## Requisitos funcionais

1. `AGENTS.md` deve listar as regras aplicáveis a todo o repositório (ler specs antes de agir, uma especificação por vez, refinar antes de implementar, atualizar tarefas, usar cópias de planilhas, manter credenciais/sessões fora do Git, preservar alterações do usuário).
2. `AGENTS.md` deve referenciar explicitamente `.agents/fluxo-sdd.md`.
3. `.agents/fluxo-sdd.md` deve documentar entrevista, revisão, aprovação, execução, verificação e encerramento de cada especificação.
4. `specs/README.md` deve ser o índice: objetivo, dependências, links para `spec.md` e `plan.md`, e estado de cada especificação.
5. As specs 001–010 devem existir com `spec.md` e `plan.md`, todas iniciando em estado `Rascunho`.
6. A spec 001 deve descrever como revisar e validar a estrutura criada nesta etapa.
7. As instruções devem ser objetivas, sem persona.

## Regras confirmadas

- Desenvolvimento e homologação inicial são locais.
- Migração para o servidor da Millpar é especificação própria (010), após validação local.
- Todas as especificações iniciam como `Rascunho`; somente `Validada` quando critérios de aceite forem verificados.

## Decisões propostas

- Usar `specs/README.md` como índice único de estados e dependências.
- Manter `.agents/` exclusivo para instruções de trabalho do repositório.

## Perguntas em aberto (entrevista)

- O usuário confirma a estrutura de pastas e nomes de arquivo propostos?
- Há alguma instrução existente do usuário que deva ser preservada ou incorporada ao `AGENTS.md`?

## Critérios de aceite verificáveis

- [x] `AGENTS.md` existe na raiz e contém as seis regras de trabalho listadas acima.
- [x] `AGENTS.md` referencia `.agents/fluxo-sdd.md` explicitamente.
- [x] `.agents/fluxo-sdd.md` existe e cobre entrevista, revisão, aprovação, execução, verificação e encerramento.
- [x] `specs/README.md` existe, é o índice, e lista as 10 especificações com objetivo, dependências, links e estados.
- [x] Cada especificação 001–010 possui `spec.md` e `plan.md`.
- [x] Todas as especificações estavam em estado `Rascunho` no índice no momento do commit inicial.
- [x] Spec 001 marcada como `Validada` após verificação dos critérios de aceite.
