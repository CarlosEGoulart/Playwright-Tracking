# Plano 003 — Leitura e validação da TSW

## Pré-requisitos e dependências

- Spec 002 aprovada (venv com openpyxl instalado).
- Cópia da `Planilha TSW.xlsx` disponível em diretório de desenvolvimento (não o operacional).

## Arquivos/componentes esperados

- Cópia da TSW em diretório de desenvolvimento.
- Script de leitura/validação (ex.: `scripts/validar_tsw.py`) — nome a confirmar em implementação.
- Relatório de validação (saída de console ou arquivo de texto).

## Etapas e tarefas

### Etapa 1 — Preparar cópia da TSW

- [ ] Copiar `Planilha TSW.xlsx` para diretório de desenvolvimento/temporário.
  - Verificação: cópia existe e o arquivo operacional original não foi modificado.

### Etapa 2 — Ler e validar cabeçalhos

- [ ] Abrir a cópia com `openpyxl` e ler a linha 1.
  - Verificação: impressão dos cabeçalhos encontrados.
- [ ] Confirmar presença das colunas A (Status), D (Booking), E (Container), G (Ship Owner), H (Invoice#), I (Actual Ship Date), N (Place Delivery), O (Port Discharge).
  - Verificação: relatório indica cada coluna esperada como encontrada ou ausente.

### Etapa 3 — Listar status e extrair identificadores

- [ ] Listar valores distintos da coluna Status (A) com contagem de ocorrências.
  - Verificação: saída mostra cada status distinto e suas quantidades.
- [ ] Extrair Booking (D), Container (E), Ship Owner (G), Invoice# (H) de todas as linhas de dados.
  - Verificação: relatório lista ao menos uma linha completa com esses campos.

### Etapa 4 — Detectar dados ausentes/inválidos

- [ ] Reportar linhas com Booking, Container ou Invoice# vazios ou inválidos.
  - Verificação: relatório lista os números de linha com problemas ou informa que não há nenhum.

### Etapa 5 — Levantar armadores distintos

- [ ] Listar valores distintos da coluna Ship Owner (G).
  - Verificação: saída mostra os rótulos de armador encontrados.
- [ ] Comparar com os previstos (Hapag-Lloyd, MSC, ONE, COSCO, Maersk) e anotar variações de rótulo (ex.: `MEDITERRANEA` vs MSC).
  - Verificação: relatório indica variações encontradas.

## Verificação final

Todos os critérios de aceite da `spec.md` estão verificados: cabeçalhos conferidos, status listados, identificadores extraídos, dados ausentes reportados, armadores levantados, e nenhuma gravação no operacional. A especificação 003 pode passar para `Validada` após aprovação do usuário.
