# Especificação 005 — Regras de status e datas

## Objetivo

Definir as regras de negócio para In Container e Shipped: distinção entre saída efetiva e previsão de saída, preenchimento da coluna I (Actual Ship Date) da TSW, comportamento quando o portal apresenta somente previsão (preservar valor atual), e geração do novo Totvs.xls para Shipped (proforma em A, datas em D e E; repetir D em E para embarque porto a porto). Status In Production, Ready At The Mill e Delivered ficam fora da consulta diária prevista.

## Contexto

Regras alinhadas com a Logística:
- In Container: localizar saída efetiva do navio no porto de origem. Quando confirmada, preencher coluna I da TSW. Se o portal apresentar somente previsão de saída, preservar o valor atual da célula. Lançamento no sistema continua manual.
- Shipped: consultar previsões de chegada ao porto de descarga e ao destino final. Gerar novo Totvs.xls para o lote, com proforma em A e datas em D e E. Para embarque porto a porto, repetir D em E conforme o modelo. A Logística importa manualmente pelo EXA3035.
- In Production, Ready At The Mill e Delivered: fora da consulta diária prevista.
- O booking direciona a busca; quando retornar mais de um container, usar a coluna E para selecionar o embarque correto.

## Dependências

- 003 (leitura e validação da TSW) aprovado.
- 004 (fluxo Hapag-Lloyd) aprovado — fornece a leitura do evento de saída usada por estas regras.

## Limites de escopo

- Inclui: definição lógica das regras, mapeamento de colunas, tratamento de datas ausentes/conflitantes, distinção efetiva vs previsão.
- Exclui: implementação do código de atualização (spec 006), navegação em portais (spec 004/008), geração do arquivo .xls (spec 007), importação no EXA3035 (spec 007/009).

## Entradas

- Evento de saída lido no portal (spec 004): tipo (efetiva/previsão) e data.
- Linha da TSW: status (A), booking (D), container (E), invoice# (H), coluna I atual.
- Dados de chegada (para Shipped): previsão de chegada ao porto de descarga (O) e ao destino final (N).

## Saídas

- Documento de decisão de regras (este spec.md) com: quando preencher I, quando preservar, quando gerar Totvs.xls, quais campos preencher (A, D, E).
- Regras de tratamento de datas ausentes ou conflitantes (pendentes de confirmação com a Logística — veja perguntas em aberto).

## Requisitos funcionais

1. Para status `In Container`: se saída efetiva confirmada → preencher coluna I com essa data; se somente previsão → preservar valor atual da célula I.
2. Para status `Shipped`: consultar chegada ao porto de descarga (O) e destino final (N); gerar novo Totvs.xls com proforma (H) em A e datas em D e E.
3. Para embarque porto a porto: repetir D em E no Totvs.xls conforme o modelo.
4. Para status `In Production`, `Ready At The Mill` e `Delivered`: não consultar no fluxo diário.
5. Quando o booking retornar vários containers: selecionar o embarque pelo container da coluna E.
6. Tratar datas ausentes ou conflitantes (regra pendente de confirmação com a Logística).

## Regras confirmadas

- In Container: preencher I apenas com saída efetiva confirmada; preservar I se houver somente previsão.
- Shipped: gerar novo Totvs.xls (proforma em A; datas em D e E; D repetido em E para porto a porto).
- In Production / Ready At The Mill / Delivered: fora da consulta diária prevista.
- Lançamento da data no sistema (Totvs) continua manual; o automation só gera o arquivo.

## Decisões propostas

- Coluna A do novo Totvs.xls = Invoice# (H) da TSW, que corresponde à Proforma Millpar no Totvs.xls.
- Coluna D do novo Totvs.xls = data de chegada ao porto de descarga (O); coluna E = data de chegada ao destino final (N); para porto a porto, D=E.

## Perguntas em aberto (entrevista)

- O que fazer quando a data de saída efetiva conflita com o valor já preenchido em I?
- Como tratar datas ausentes (sem resultado no portal) antes de publicar a saída?
- Quais são os campos obrigatórios para importação no EXA3035 (proforma, datas, outros)?
- Confirmação de que In Production / Ready At The Mill / Delivered permanecem fora do escopo diário.

## Critérios de aceite verificáveis

- [ ] Regras documentadas para In Container (preencher I vs preservar I).
- [ ] Regras documentadas para Shipped (gerar Totvs.xls com A/D/E; D repetido em E para porto a porto).
- [ ] Status fora de escopo listados (In Production, Ready At The Mill, Delivered).
- [ ] Regras de seleção de container por coluna E quando houver vários.
- [ ] Tratamento de datas ausentes/conflitantes anotado como pendente de confirmação com a Logística.
