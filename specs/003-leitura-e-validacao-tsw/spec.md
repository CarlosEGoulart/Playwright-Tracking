# Especificação 003 — Leitura e validação da TSW

## Objetivo

Ler e validar os cabeçalhos, status e identificadores da Planilha TSW (colunas A, D, E, G, H, I, N, O), usando apenas cópias da planilha e sem qualquer gravação na planilha operacional. Prever uma simulação com cópia antes de qualquer gravação posterior.

## Contexto

A entrada é a `Planilha TSW.xlsx`. Cabeçalhos confirmados na inspeção inicial: A=Status, D=Booking, E=Container, G=Ship Owner, H=Invoice#, I=Actual Ship Date, N=Place Delivery, O=Port Discharge. A planilha contém 38 linhas (1 cabeçalho + 37 dados) na aba "Sheet 1". Os armadores aparecem com rótulos como `HAPAG-LLOYD`, `MEDITERRANEA` (MSC), etc. Status `In Container` aparece nas primeiras linhas. Esta especificação valida a leitura antes de qualquer processo de atualização.

## Dependências

- 002 (ambiente virtual Python) aprovado e funcional.

## Limites de escopo

- Inclui: leitura da TSW (cópia), validação de cabeçalhos, listagem de status distintos, extração de Booking/Container/Ship Owner/Invoice#, detecção de células vazias ou inválidas.
- Exclui: gravação na `Planilha TSW.xlsx` operacional, navegação em portais, atualização da coluna I, geração do Totvs.xls.

## Entradas

- Cópia de `Planilha TSW.xlsx` (nunca o arquivo operacional diretamente).
- Colunas esperadas: A (Status), D (Booking), E (Container), G (Ship Owner), H (Invoice#), I (Actual Ship Date), N (Place Delivery), O (Port Discharge).

## Saídas

- Relatório de validação da cópia: cabeçalhos encontrados vs esperados, status distintos, contagem de linhas, identificadores ausentes ou inválidos.
- Lista de bookings/containers para uso nas specs seguintes (004, 005, 006).

## Requisitos funcionais

1. Abrir uma cópia da TSW e ler o cabeçalho da linha 1.
2. Confirmar que as colunas A, D, E, G, H, I, N, O existem e correspondem aos nomes esperados.
3. Listar os valores distintos da coluna Status (A).
4. Extrair Booking (D), Container (E), Ship Owner (G), Invoice# (H) de cada linha de dados.
5. Detectar e reportar linhas com Booking, Container ou Invoice# vazios/inválidos.
6. Listar os armadores distintos (coluna G) e comparar com os previstos (Hapag-Lloyd, MSC, ONE, COSCO, Maersk), anotando variações de rótulo.

## Regras confirmadas

- Leitura somente sobre cópia da planilha; nenhuma gravação na operacional nesta especificação.
- O booking direciona a busca; quando retornar mais de um container, usar a coluna E para selecionar o embarque correto (regra a ser aplicada em specs posteriores, apenas anotada aqui).

## Decisões propostas

- Usar `openpyxl` para leitura (já instalado localmente).
- Trabalhar sempre sobre cópia situada em diretório temporário/de desenvolvimento, fora do Git.

## Perguntas em aberto (entrevista)

- Qual é a origem e disponibilidade diária da TSW (caminho de rede, e-mail, download manual)?
- A coluna I (Actual Ship Date) deve ser atualizada na cópia local ou na planilha operacional da Logística?
- Há abas múltiplas na TSW ou apenas "Sheet 1"?

## Critérios de aceite verificáveis

- [ ] Cabeçalhos da cópia conferidos contra os esperados (A, D, E, G, H, I, N, O).
- [ ] Status distintos listados (ex.: In Container, Shipped, outros).
- [ ] Booking, Container, Ship Owner e Invoice# extraídos de cada linha de dados.
- [ ] Linhas com identificadores ausentes/inválidos reportadas.
- [ ] Armadores distintos listados e comparados com os previstos; variações de rótulo anotadas.
- [ ] Nenhuma gravação realizada na `Planilha TSW.xlsx` operacional.
