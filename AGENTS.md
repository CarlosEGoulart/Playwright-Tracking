# AGENTS.md — Repositório de Automação de Tracking (Millpar Logística)

Este arquivo reúne as regras aplicadas a todo o repositório. Leia-o antes de agir, junto com `.agents/fluxo-sdd.md` e com os dois arquivos (`spec.md` e `plan.md`) da especificação ativa.

## Regras de trabalho (todas as especificações)

1. **Ler antes de atuar**: leia `specs/README.md`, `.agents/fluxo-sdd.md` e os dois arquivos da especificação ativa antes de qualquer mudança.
2. **Uma especificação por vez**: trabalhe em uma única especificação e consulte suas dependências registradas em `specs/README.md`.
3. **Refinar antes de implementar**: alinhe os requisitos com o usuário antes de implementar e respeite a aprovação explícita do plano (`plan.md`).
4. **Atualizar a lista de tarefas**: marque os itens de `plan.md` com base no trabalho executado e nas verificações realizadas.
5. **Planilhas e dados sensíveis**: use cópias das planilhas durante o desenvolvimento. Mantenha dados operacionais, credenciais e sessões de navegador fora do Git.
6. **Preservar alterações do usuário**: não apague nem sobrescreva conteúdo do usuário. Registre decisões que alterem escopo, regras de negócio ou arquivos de saída.

## Estado das especificações

Consulte `specs/README.md` para o índice, dependências e estados (Rascunho, Em refinamento, Aprovada, Em implementação, Validada). Uma especificação só é `Validada` quando seus critérios de aceite foram verificados.
