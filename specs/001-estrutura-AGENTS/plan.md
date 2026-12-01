# Plano 001 — Estrutura AGENTS.md e fluxo SDD

## Pré-requisitos e dependências

- Nenhuma dependência de especificação anterior.
- Acesso de leitura/escrito à raiz do repositório (`C:\Users\carlos.goulart\Desktop\Playwright-Tracking`).

## Arquivos esperados

- `AGENTS.md` (raiz)
- `.agents/fluxo-sdd.md`
- `specs/README.md`
- `specs/NNN-.../spec.md` e `specs/NNN-.../plan.md` para 001 a 010

## Etapas e tarefas

### Etapa 1 — Conferir arquivos da estrutura

- [x] Verificar a existência de `AGENTS.md` na raiz.
  - Verificação: arquivo `AGENTS.md` legível na raiz do repositório.
- [x] Verificar a existência de `.agents/fluxo-sdd.md`.
  - Verificação: arquivo `.agents/fluxo-sdd.md` legível.
- [x] Verificar a existência de `specs/README.md`.
  - Verificação: arquivo `specs/README.md` legível.
- [x] Verificar a existência de `spec.md` e `plan.md` em cada especificação 001–010.
  - Verificação: 20 arquivos presentes (2 por especificação).

### Etapa 2 — Conferir conteúdo obrigatório

- [x] Confirmar que `AGENTS.md` lista as regras: ler specs antes de agir; uma especificação por vez; refinar antes de implementar; atualizar tarefas; usar cópias de planilhas; manter credenciais/sessões fora do Git; preservar alterações do usuário.
  - Verificação: cada regra aparece no texto de `AGENTS.md`.
- [x] Confirmar que `AGENTS.md` referencia `.agents/fluxo-sdd.md` explicitamente.
  - Verificação: citação ao caminho `.agents/fluxo-sdd.md` presente em `AGENTS.md`.
- [x] Confirmar que `.agents/fluxo-sdd.md` cobre entrevista, revisão, aprovação, execução, verificação e encerramento.
  - Verificação: cada uma das seis etapas aparece como seção em `.agents/fluxo-sdd.md`.
- [x] Confirmar que `specs/README.md` é o índice com objetivo, dependências, links para `spec.md` e `plan.md` e estado de cada especificação.
  - Verificação: tabela ou lista em `specs/README.md` com essas colunas/itens para as 10 specs.

### Etapa 3 — Conferir estados

- [x] Confirmar que todas as especificações 001–010 estavam em estado `Rascunho` no commit inicial.
  - Verificação: `specs/README.md` listava `Rascunho` para todas as 10 no commit inicial.
- [x] Confirmar que a spec 001 agora está `Validada`.
  - Verificação: `specs/README.md` lista `Validada` para a spec 001.

### Etapa 4 — Revisão com o usuário

- [x] Apresentar a estrutura criada (`AGENTS.md`, `.agents/fluxo-sdd.md`, `specs/README.md`, specs 001–010) para aprovação explícita.
  - Verificação: usuário confirmou a estrutura (3 respostas positivas na entrevista).

## Verificação final

Todos os critérios de aceite da `spec.md` estão marcados como verificados nesta `plan.md`. A especificação 001 passa para `Validada` após aprovação explícita da estrutura pelo usuário.
