# Plano 006 — Atualização da planilha TSW

## Pré-requisitos e dependências

- Spec 003 aprovada (leitura da TSW).
- Spec 004 aprovada (consulta Hapag-Lloyd por booking/container).
- Spec 005 aprovada (regra preencher/preservar coluna I).
- Cópia da `Planilha TSW.xlsx` em diretório de desenvolvimento (nunca o operacional).

## Arquivos/componentes esperados

- Script de atualização da cópia (ex.: `scripts/atualizar_tsw_copia.py`) — a criar em implementação.
- Cópia da TSW com coluna I atualizada (apenas células previstas).
- Relatório de alterações (saída de console ou arquivo de texto).

## Etapas e tarefas

### Etapa 1 — Preparar cópia e identificar linhas In Container

- [ ] Copiar a TSW para diretório de desenvolvimento.
  - Verificação: cópia existe; operacional intacto.
- [ ] Ler a cópia e listar linhas com status `In Container`, com booking (D), container (E), invoice# (H) e I atual.
  - Verificação: relatório lista essas linhas.

### Etapa 2 — Consultar portal e aplicar regra

- [ ] Para cada linha `In Container`, consultar Hapag-Lloyd por booking + container (usar coluna E quando houver vários containers para o mesmo booking).
  - Verificação: consulta realizada para cada linha; container selecionado pela coluna E quando aplicável.
- [ ] Aplicar regra: saída efetiva confirmada → preparar gravação da data em I; somente previsão → marcar como preservar.
  - Verificação: decisão (gravar/preservar) registrada para cada linha.

### Etapa 3 — Simular e gravar na cópia

- [ ] Simular a gravação (dry-run) e mostrar quais células de I seriam alteradas.
  - Verificação: dry-run lista as células-alvo sem modificar a cópia.
- [ ] Após confirmação do usuário sobre o dry-run, gravar somente as células previstas da coluna I na cópia.
  - Verificação: cópia alterada apenas nas células de I previstas; outras colunas/linhas intactas.

### Etapa 4 — Gerar relatório e verificar integridade

- [ ] Gerar relatório de alterações: proforma/booking, I antigo, I novo (ou preservado).
  - Verificação: relatório gerado e coerente com as decisões.
- [ ] Verificar que a `Planilha TSW.xlsx` operacional não foi modificada.
  - Verificação: hash/data do operacional inalterado (ou conferência visual de que não foi aberto para gravação).

## Verificação final

Todos os critérios de aceite da `spec.md` estão verificados: leitura das linhas In Container, consulta por booking+container, regra preencher/preservar aplicada, gravação exclusiva nas células previstas da cópia, relatório gerado e operacional inalterado. A especificação 006 pode passar para `Validada` após aprovação do usuário.
