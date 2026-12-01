# Fluxo SDD — Procedimento por especificação

Este documento descreve o ciclo de vida de cada especificação do repositório (`specs/NNN-.../`). Aplique-o a uma especificação por vez.

## 1. Entrevista (entrada)

- Leia a `spec.md` e a `plan.md` da especificação ativa.
- Leia o que já foi decidido nas especificações anteriores (dependências listadas em `specs/README.md`).
- Faça **até três perguntas por rodada**, priorizando aquelas que alteram escopo, implementação ou critérios de aceite.
- Reaproveite decisões já registradas; não reabra pontos fechados.
- Anote as respostas como decisões propostas ou pendentes na `spec.md`, preservando a distinção entre:
  - regra confirmada (alinhada com a Logística),
  - proposta técnica (a ser validada com o usuário),
  - decisão pendente (aguardando entrevista).

## 2. Revisão da especificação

- Confira se `spec.md` contém: objetivo, contexto, dependências, limites de escopo, entradas, saídas, requisitos funcionais, regras confirmadas, decisões propostas, perguntas em aberto e critérios de aceite verificáveis.
- Confira se `plan.md` contém: pré-requisitos, dependências da etapa, etapas numeradas com tarefas em `- [ ]`, ação concreta e forma de verificar cada tarefa, arquivos/componentes esperados e verificação final pelos critérios de aceite.
- Evite itens genéricos (ex.: "implementar a integração"). Prefira tarefas verificáveis (ex.: "consultar um booking com vários containers e conferir se o detalhe aberto corresponde à coluna E").

## 3. Aprovação

- Apresente escopo, decisões e critérios de aceite para aprovação explícita do usuário **antes** de iniciar a implementação.
- Somente após aprovação, mude o estado da especificação para `Em implementação` em `specs/README.md` e execute o plano por etapas.
- Até a aprovação, a especificação permanece em `Rascunho` (ou `Em refinamento` durante a entrevista).

## 4. Execução

- Execute as etapas da `plan.md` em ordem.
- Marque `- [x]` somente após executar e verificar a tarefa; registre o resultado da verificação.
- Use cópias das planilhas para qualquer gravação durante o desenvolvimento.
- Não instale dependências, não execute Codegen, não edite planilhas operacionais e não configure o servidor sem aprovação explícita.

## 5. Verificação

- Para cada tarefa concluída, registre a ação concreta executada e a forma como a conclusão foi verificada.
- Ao final, execute a verificação final listada na `plan.md`, baseada nos critérios de aceite da `spec.md`.
- Registre pendências encontradas (ex.: origem da TSW, campos obrigatórios do EXA3035, resultado parcial, ambiente do servidor).

## 6. Encerramento da especificação

- Quando todos os critérios de aceite estiverem verificados, mude o estado para `Validada` em `specs/README.md`.
- Se houver pendências que impeçam a validação, mantenha em `Em implementação` e registre as pendências.
- Só então inicie a próxima especificação, respeitando a ordem de dependências.
