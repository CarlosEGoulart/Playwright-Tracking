# Especificação 007 — Geração do Totvs.xls e EXA3035

## Objetivo

Gerar o novo `Totvs.xls` para o lote `Shipped`, com a proforma em A e as datas em D e E; para embarque porto a porto, repetir D em E conforme o modelo. O arquivo deve estar no formato Excel 97–2003 (.xls real), usando o `Totvs.xls` antigo como referência de layout. A Logística importa o arquivo manualmente pelo EXA3035.

## Contexto

Para status `Shipped` (regra 005), o automation gera um novo Totvs.xls por lote. A coluna A recebe a proforma (Invoice# / H da TSW). As colunas D e E recebem as datas de chegada (porto de descarga e destino final). O `Totvs.xls` existente na raiz é a referência de layout. A importação no Totvs via EXA3035 é feita manualmente pela Logística. O formato real deve ser Excel 97–2003 (.xls), não apenas renomeado de .xlsx.

## Dependências

- 003 (leitura da TSW) aprovado — fornece proformas e dados do lote.
- 005 (regras de status e datas) aprovado — define quando gerar o Totvs.xls e quais campos preencher.
- 002 (ambiente Python) aprovado — openpyxl lê/grava .xlsx; para .xls real (97–2003) pode ser necessária biblioteca adicional (ex.: `xlwt`) a definir na entrevista/implementação.

## Limites de escopo

- Inclui: leitura do Totvs.xls antigo como referência de layout, geração do novo Totvs.xls (.xls real 97–2003) com A=proforma, D=data porto descarga, E=data destino final (D=E para porto a porto), verificação de campos obrigatórios, validação da estrutura do arquivo gerado.
- Exclui: importação no EXA3035 (feita manualmente pela Logística), navegação em portais, atualização da TSW, definição dos campos obrigatórios (pendente de confirmação com a Logística).

## Entradas

- Linhas `Shipped` da TSW: proforma (H), porto de descarga (O), destino final (N), booking (D), container (E).
- `Totvs.xls` antigo (arquivo na raiz) como referência de layout.
- Datas de chegada obtidas da consulta aos portais (spec 004/008) ou de previsão.

## Saídas

- Novo `Totvs.xls` (formato Excel 97–2003 real) para o lote, com proforma em A e datas em D e E.
- Relatório de geração: proformas processadas, datas gravadas, casos porto a porto (D=E), dados ausentes.

## Requisitos funcionais

1. Inspecionar o layout do `Totvs.xls` antigo (colunas, cabeçalhos, formatação).
2. Gerar novo Totvs.xls em formato Excel 97–2003 real (.xls), não .xlsx renomeado.
3. Coluna A = proforma (Invoice# / H da TSW).
4. Coluna D = data de chegada ao porto de descarga (O).
5. Coluna E = data de chegada ao destino final (N); para embarque porto a porto, repetir D em E.
6. Confirmar com a Logística os campos obrigatórios para o EXA3035 (pendente de entrevista).

## Regras confirmadas

- Proforma em A vem da TSW do lote (Invoice# / H).
- Totvs.xls antigo é a referência de layout.
- Porto a porto: repetir D em E.
- Importação no EXA3035 é manual pela Logística.

## Decisões propostas

- Usar biblioteca que gere .xls real 97–2003 (ex.: `xlwt`) ou outra a definir, já que openpyxl não grava .xls nativo.
- Validar o arquivo gerado abrindo-o e conferindo colunas A, D, E.

## Perguntas em aberto (entrevista)

- Quais são os campos obrigatórios para importação no EXA3035?
- O formato .xls real 97–2003 é obrigatório ou um .xlsx seria aceito pelo EXA3035?
- Existe um modelo de Totvs.xls com todas as colunas preenchidas que sirva de referência exata?

## Critérios de aceite verificáveis

- [ ] Layout do Totvs.xls antigo inspecionado (colunas e cabeçalhos).
- [ ] Novo Totvs.xls gerado em formato Excel 97–2003 real (verificado, não .xlsx renomeado).
- [ ] Coluna A preenchida com proformas do lote.
- [ ] Coluna D preenchida com datas de chegada ao porto de descarga.
- [ ] Coluna E preenchida com datas de chegada ao destino final (D repetido em E para porto a porto).
- [ ] Relatório de geração emitido (proformas, datas, casos porto a porto, dados ausentes).
- [ ] Campos obrigatórios do EXA3035 anotados (confirmados ou pendentes com a Logística).
