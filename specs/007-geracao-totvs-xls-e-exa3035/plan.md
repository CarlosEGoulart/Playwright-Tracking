# Plano 007 — Geração do Totvs.xls e EXA3035

## Pré-requisitos e dependências

- Spec 002 aprovada (ambiente Python).
- Spec 003 aprovada (dados do lote Shipped da TSW).
- Spec 005 aprovada (regras de quando gerar o Totvs.xls e quais campos preencher).
- Arquivo `Totvs.xls` antigo na raiz como referência de layout.

## Arquivos/componentes esperados

- Script de inspeção do layout do Totvs.xls antigo.
- Script de geração do novo Totvs.xls (ex.: `scripts/gerar_totvs.py`) — a criar em implementação.
- Novo `Totvs.xls` gerado (formato 97–2003 real) em diretório de desenvolvimento.
- Relatório de geração.

## Etapas e tarefas

### Etapa 1 — Inspecionar layout do Totvs.xls antigo

- [ ] Abrir o `Totvs.xls` antigo e listar colunas, cabeçalhos e formatação relevantes.
  - Verificação: relatório de layout anotado (quais colunas existem, onde vão proforma e datas).
- [ ] Identificar a posição das colunas A, D, E no layout de referência.
  - Verificação: posições de A, D, E confirmadas no arquivo antigo.

### Etapa 2 — Definir biblioteca para .xls real 97–2003

- [ ] Escolher biblioteca capaz de gerar .xls 97–2003 real (ex.: `xlwt`) e adicionar ao `requirements.txt` (spec 002).
  - Verificação: biblioteca listada em `requirements.txt` e instalável no venv.

### Etapa 3 — Gerar novo Totvs.xls

- [ ] Ler as linhas `Shipped` da cópia da TSW (proforma H, porto descarga O, destino final N).
  - Verificação: lista de proformas e datas extraídas.
- [ ] Gerar novo Totvs.xls com proforma em A, data porto descarga em D, data destino final em E.
  - Verificação: arquivo gerado com colunas A, D, E preenchidas.
- [ ] Para embarque porto a porto, repetir D em E.
  - Verificação: casos porto a porto têm D=E no arquivo gerado.

### Etapa 4 — Verificar formato e campos obrigatórios

- [ ] Confirmar que o arquivo gerado é Excel 97–2003 real (não .xlsx renomeado).
  - Verificação: abertura do arquivo ou leitura de cabeçalho binário confirma formato .xls.
- [ ] Confirmar campos obrigatórios para EXA3035 com a Logística (pendente de entrevista — anotar no spec).
  - Verificação: campo obrigatório listado como confirmado ou pendente.

### Etapa 5 — Relatório de geração

- [ ] Emitir relatório: proformas processadas, datas gravadas em D/E, casos porto a porto, dados ausentes.
  - Verificação: relatório gerado e coerente com o arquivo.

## Verificação final

Todos os critérios de aceite da `spec.md` estão verificados: layout inspecionado, .xls real 97–2003 gerado, A/D/E preenchidos corretamente (D=E para porto a porto), formato confirmado, relatório emitido e campos obrigatórios do EXA3035 anotados. A especificação 007 pode passar para `Validada` após aprovação do usuário.
