# Especificação 009 — Execução local e homologação

## Objetivo

Executar um lote completo localmente (consulta aos portais, atualização da coluna I na cópia da TSW e geração do Totvs.xls), comparar o resultado com a consulta manual e registrar o resultado por proforma, incluindo pendências. Testar a reexecução do mesmo lote.

## Contexto

Esta é a especificação de homologação local, que integra as specs anteriores (003–008). Valida que a automação produz resultados iguais à consulta manual da Logística. O registro por proforma permite rastrear o que foi atualizado, o que ficou pendente e por quê.

## Dependências

- 006 (atualização da TSW) aprovado.
- 007 (geração do Totvs.xls) aprovado.
- 008 (demais armadores) aprovado — para lotes que envolvam armadores além do piloto.

## Limites de escopo

- Inclui: execução de lote completo localmente, comparação com consulta manual, registro de resultado por proforma (incluindo pendências), teste de reexecução do mesmo lote.
- Exclui: configuração de servidor e agendamento (spec 010), importação manual no EXA3035 (feita pela Logística), gravação na planilha operacional sem aprovação.

## Entradas

- Lote de bookings/containers da TSW (cópias), abrangendo In Container e Shipped.
- Resultados da consulta manual da Logística para o mesmo lote (para comparação).

## Saídas

- Resultado da execução automatizada por proforma: coluna I atualizada (ou preservada), Totvs.xls gerado (ou não), data lida vs data manual.
- Registro de pendências por proforma (saída prevista não confirmada, ausência de resultado, divergências).
- Evidência de reexecução do mesmo lote com resultado consistente.

## Requisitos funcionais

1. Executar o fluxo completo para um lote localmente (consulta + atualização da cópia da TSW + geração do Totvs.xls).
2. Comparar cada resultado com a consulta manual da Logística (data de saída, chegada ao porto de descarga, chegada ao destino final).
3. Registrar o resultado por proforma: atualizado / preservado / pendente, com motivo.
4. Testar a reexecução do mesmo lote e confirmar consistência (não duplicar, não divergir).

## Regras confirmadas

- Homologação local antes de qualquer migração para servidor (spec 010).
- Gravação somente sobre cópia durante o desenvolvimento.

## Decisões propostas

- Usar cópias da TSW para a homologação; nunca o operacional sem aprovação.
- Registro de resultado por proforma em arquivo de texto/planilha de acompanhamento (não operacional).

## Perguntas em aberto (entrevista)

- Qual lote (quais bookings/proformas) será usado na homologação local?
- Quem fornece o resultado da consulta manual para comparação?
- Onde fica registrado o resultado por proforma durante a homologação (arquivo de acompanhamento)?

## Critérios de aceite verificáveis

- [ ] Lote completo executado localmente (consulta, atualização da cópia da TSW, geração do Totvs.xls).
- [ ] Resultado comparado com consulta manual por proforma.
- [ ] Registro por proforma emitido: atualizado / preservado / pendente com motivo.
- [ ] Reexecução do mesmo lote testada com resultado consistente.
- [ ] Pendências registradas (saída prevista não confirmada, ausência de resultado, divergências).
