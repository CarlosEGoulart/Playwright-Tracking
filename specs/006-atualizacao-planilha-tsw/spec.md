# Especificação 006 — Atualização da planilha TSW

## Objetivo

Atualizar exclusivamente as células previstas da coluna I (Actual Ship Date) da TSW com a data de saída efetiva confirmada no portal (Hapag-Lloyd no piloto), trabalhando sempre sobre cópia da planilha durante o desenvolvimento. Preservar o valor atual da célula quando o portal apresentar somente previsão de saída.

## Contexto

Esta especificação executa a regra de `In Container` definida na spec 005 sobre a planilha. A gravação ocorre apenas sobre cópia em ambiente de desenvolvimento; nunca sobre a `Planilha TSW.xlsx` operacional sem aprovação explícita. O lançamento da data no sistema continua manual.

## Dependências

- 003 (leitura e validação da TSW) aprovado.
- 004 (fluxo Hapag-Lloyd) aprovado — fornece a data de saída efetiva.
- 005 (regras de status e datas) aprovado — define quando preencher vs preservar.

## Limites de escopo

- Inclui: leitura da cópia da TSW, consulta ao portal por booking/container, decisão preencher/preservar com base na regra 005, gravação da coluna I somente na cópia, simulação de gravação antes de qualquer alteração real.
- Exclui: gravação na planilha operacional (sem aprovação), consulta a armadores além de Hapag-Lloyd (spec 008), geração do Totvs.xls (spec 007), Shipped (spec 005/007).

## Entradas

- Cópia da `Planilha TSW.xlsx` em diretório de desenvolvimento.
- Booking (D) e container (E) de cada linha `In Container`.
- Evento de saída efetiva lido no portal (spec 004).
- Valor atual da coluna I de cada linha.

## Saídas

- Cópia da TSW com coluna I atualizada apenas nas células previstas (saída efetiva confirmada).
- Relatório de alterações: proforma/booking, valor antigo de I, valor novo de I, ou "preservado" (somente previsão).
- Nenhuma alteração na `Planilha TSW.xlsx` operacional.

## Requisitos funcionais

1. Percorrer as linhas `In Container` da cópia da TSW.
2. Para cada uma, consultar o portal (Hapag-Lloyd) por booking + container (coluna E quando vários).
3. Aplicar regra 005: saída efetiva confirmada → gravar a data na coluna I da cópia; somente previsão → preservar o valor atual de I.
4. Gravar exclusivamente as células previstas da coluna I; não alterar outras colunas nem outras linhas.
5. Gerar relatório de alterações (o que mudou e o que foi preservado).

## Regras confirmadas

- Gravação somente sobre cópia durante o desenvolvimento.
- Coluna I preenchida apenas com saída efetiva confirmada; previsão sozinha preserva o valor atual.
- Lançamento no sistema continua manual.

## Decisões propostas

- Usar `openpyxl` para leitura e gravação da cópia (mantendo formatação quando possível).
- Diretório de cópias de trabalho separado do arquivo operacional.

## Perguntas em aberto (entrevista)

- O destino final da atualização da coluna I é a cópia local ou a planilha operacional da Logística?
- Quem valida e aprova a gravação na planilha operacional (se for o caso)?
- Há necessidade de backup versionado da TSW antes de gravações?

## Critérios de aceite verificáveis

- [ ] Script lê a cópia da TSW e identifica linhas `In Container`.
- [ ] Consulta ao portal feita por booking e container (coluna E para seleção quando vários).
- [ ] Regra preencher/preservar aplicada corretamente (saída efetiva grava I; previsão preserva).
- [ ] Apenas as células previstas da coluna I são alteradas na cópia; nenhuma outra célula/linha modificada.
- [ ] Relatório de alterações gerado (proforma/booking, I antigo, I novo ou preservado).
- [ ] A `Planilha TSW.xlsx` operacional permanece inalterada.
