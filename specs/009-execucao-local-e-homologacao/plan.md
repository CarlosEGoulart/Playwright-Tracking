# Plano 009 — Execução local e homologação

## Pré-requisitos e dependências

- Spec 006 aprovada (atualização da cópia da TSW).
- Spec 007 aprovada (geração do Totvs.xls).
- Spec 008 aprovada (demais armadores, se o lote envolver armadores além do piloto).
- Cópia da TSW e resultado da consulta manual da Logística para o mesmo lote.

## Arquivos/componentes esperados

- Script de execução do lote completo (orquestração das specs 003–008) — a criar em implementação.
- Cópia da TSW usada na homologação.
- Totvs.xls gerado para o lote.
- Registro de resultado por proforma (arquivo de acompanhamento).
- Evidência de reexecução.

## Etapas e tarefas

### Etapa 1 — Definir o lote de homologação

- [ ] Selecionar os bookings/proformas do lote (abrangendo In Container e Shipped, preferencialmente Hapag-Lloyd e outros armadores com amostra).
  - Verificação: lote definido e anotado (proformas, bookings, containers).

### Etapa 2 — Executar fluxo completo localmente

- [ ] Rodar a consulta aos portais para cada booking/container do lote.
  - Verificação: consulta realizada para cada item do lote.
- [ ] Atualizar a coluna I da cópia da TSW conforme a regra (preencher efetiva / preservar previsão).
  - Verificação: cópia da TSW atualizada apenas nas células previstas.
- [ ] Gerar o Totvs.xls para as linhas Shipped do lote.
  - Verificação: Totvs.xls gerado com proforma em A e datas em D/E.

### Etapa 3 — Comparar com consulta manual e registrar por proforma

- [ ] Comparar cada resultado automatizado com a consulta manual da Logística (saída, chegada porto descarga, chegada destino final).
  - Verificação: comparação feita para cada proforma.
- [ ] Emitir registro por proforma: atualizado / preservado / pendente, com motivo.
  - Verificação: arquivo de registro gerado com status de cada proforma.

### Etapa 4 — Registrar pendências

- [ ] Listar pendências por proforma: saída prevista não confirmada, ausência de resultado, divergências, dados ausentes.
  - Verificação: pendências listadas com motivo.

### Etapa 5 — Testar reexecução do mesmo lote

- [ ] Reexecutar o mesmo lote e comparar com a execução anterior.
  - Verificação: resultado consistente (sem duplicação nem divergência).

## Verificação final

Todos os critérios de aceite da `spec.md` estão verificados: lote executado, comparação manual feita, registro por proforma emitido, pendências listadas, reexecução consistente. A especificação 009 pode passar para `Validada` após aprovação do usuário.
