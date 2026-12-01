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

- [ ] Verificar a existência de `AGENTS.md` na raiz.
  - Verificação: arquivo `AGENTS.md` legível na raiz do repositório.
- [ ] Verificar a existência de `.agents/fluxo-sdd.md`.
  - Verificação: arquivo `.agents/fluxo-sdd.md` legível.
- [ ] Verificar a existência de `specs/README.md`.
  - Verificação: arquivo `specs/README.md` legível.
- [ ] Verificar a existência de `spec.md` e `plan.md` em cada especificação 001–010.
  - Verificação: 20 arquivos presentes (2 por especificação).

### Etapa 2 — Conferir conteúdo obrigatório

- [ ] Confirmar que `AGENTS.md` lista as regras: ler specs antes de agir; uma especificação por vez; refinar antes de implementar; atualizar tarefas; usar cópias de planilhas; manter credenciais/sessões fora do Git; preservar alterações do usuário.
  - Verificação: cada regra aparece no texto de `AGENTS.md`.
- [ ] Confirmar que `AGENTS.md` referencia `.agents/fluxo-sdd.md` explicitamente.
  - Verificação: citação ao caminho `.agents/fluxo-sdd.md` presente em `AGENTS.md`.
- [ ] Confirmar que `.agents/fluxo-sdd.md` cobre entrevista, revisão, aprovação, execução, verificação e encerramento.
  - Verificação: cada uma das seis etapas aparece como seção em `.agents/fluxo-sdd.md`.
- [ ] Confirmar que `specs/README.md` é o índice com objetivo, dependências, links para `spec.md` e `plan.md` e estado de cada especificação.
  - Verificação: tabela ou lista em `specs/README.md` com essas colunas/itens para as 10 specs.

### Etapa 3 — Conferir estados

- [ ] Confirmar que todas as especificações 001–010 estão em estado `Rascunho`.
  - Verificação: `specs/README.md` lista `Rascunho` para todas as 10.
- [ ] Confirmar que nenhuma especificação está `Validada`.
  - Verificação: nenhum estado `Validada` no índice.

### Etapa 4 — Revisão com o usuário

- [ ] Apresentar a estrutura criada (`AGENTS.md`, `.agents/fluxo-sdd.md`, `specs/README.md`, specs 001–010) para aprovação explícita.
  - Verificação: usuário confirma a estrutura antes de iniciar a spec 002.

## Verificação final

Todos os critérios de aceite da `spec.md` estão marcados como verificados nesta `plan.md`. A especificação 001 passa para `Validada` somente após o usuário aprovar explicitamente a estrutura.
