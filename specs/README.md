# Índice de Especificações — SDD Tracking Millpar

Este arquivo é o índice do diretório `specs/`. Para cada especificação informe: objetivo, dependências, links para `spec.md` e `plan.md` e estado.

Estados possíveis: **Rascunho**, **Em refinamento**, **Aprovada**, **Em implementação**, **Validada**.
Registre como `Validada` somente uma especificação com critérios de aceite verificados.

Nesta entrega inicial todas as especificações estão em **Rascunho** (aguardando entrevista e aprovação).

| # | Especificação | Objetivo | Dependências | spec.md | plan.md | Estado |
|---|---------------|----------|--------------|---------|---------|--------|
| 001 | [estrutura-AGENTS](./001-estrutura-AGENTS/) | Revisar e validar a estrutura SDD criada nesta etapa (AGENTS.md, .agents/, specs/) | — | [spec.md](./001-estrutura-AGENTS/spec.md) | [plan.md](./001-estrutura-AGENTS/plan.md) | Validada |
| 002 | [ambiente-virtual-python](./002-ambiente-virtual-python/) | Configurar e verificar o ambiente local: SO, Python, venv, dependências, Chromium | 001 | [spec.md](./002-ambiente-virtual-python/spec.md) | [plan.md](./002-ambiente-virtual-python/plan.md) | Rascunho |
| 003 | [leitura-e-validacao-tsw](./003-leitura-e-validacao-tsw/) | Ler e validar cabeçalhos, status e identificadores da Planilha TSW (cópias, sem gravação) | 002 | [spec.md](./003-leitura-e-validacao-tsw/spec.md) | [plan.md](./003-leitura-e-validacao-tsw/plan.md) | Rascunho |
| 004 | [playwright-codegen-hapag-lloyd](./004-playwright-codegen-hapag-lloyd/) | Gravar sessão gráfica da Hapag-Lloyd (busca, seleção de container, leitura de eventos) e validar em headless | 002 | [spec.md](./004-playwright-codegen-hapag-lloyd/spec.md) | [plan.md](./004-playwright-codegen-hapag-lloyd/plan.md) | Rascunho |
| 005 | [regras-de-status-e-datas](./005-regras-de-status-e-datas/) | Definir regras de In Container e Shipped: saída efetiva vs previsão, coluna I, novo Totvs.xls | 003 | [spec.md](./005-regras-de-status-e-datas/spec.md) | [plan.md](./005-regras-de-status-e-datas/plan.md) | Rascunho |
| 006 | [atualizacao-planilha-tsw](./006-atualizacao-planilha-tsw/) | Atualizar exclusivamente as células previstas da coluna I da TSW (cópia) | 003, 005 | [spec.md](./006-atualizacao-planilha-tsw/spec.md) | [plan.md](./006-atualizacao-planilha-tsw/plan.md) | Rascunho |
| 007 | [geracao-totvs-xls-e-exa3035](./007-geracao-totvs-xls-e-exa3035/) | Gerar Totvs.xls (Excel 97–2003) para o lote com proforma em A e datas em D e E; layout referência do Totvs.xls antigo | 003, 005 | [spec.md](./007-geracao-totvs-xls-e-exa3035/spec.md) | [plan.md](./007-geracao-totvs-xls-e-exa3035/plan.md) | Rascunho |
| 008 | [mapeamento-e-integracao-demais-armadores](./008-mapeamento-e-integracao-demais-armadores/) | Mapear rótulos e chaves de consulta de MSC, ONE, COSCO e Maersk (B/L ou container) | 004 | [spec.md](./008-mapeamento-e-integracao-demais-armadores/spec.md) | [plan.md](./008-mapeamento-e-integracao-demais-armadores/plan.md) | Rascunho |
| 009 | [execucao-local-e-homologacao](./009-execucao-local-e-homologacao/) | Executar lote completo localmente, comparar com consulta manual, registrar resultado por proforma e testar reexecução | 006, 007 | [spec.md](./009-execucao-local-e-homologacao/spec.md) | [plan.md](./009-execucao-local-e-homologacao/plan.md) | Rascunho |
| 010 | [migracao-servidor-e-agendamento](./010-migracao-servidor-e-agendamento/) | Especificar migração para o servidor da Millpar (SO, conta, acesso, .xls sem sessão interativa, agendamento Brasília, sem sobreposição) | 009 | [spec.md](./010-migracao-servidor-e-agendamento/spec.md) | [plan.md](./010-migracao-servidor-e-agendamento/plan.md) | Rascunho |

## Pendências de entrevista (aguardando resposta)

- Origem e disponibilidade diária da TSW.
- Destino da atualização da coluna I (cópia local vs planilha operacional).
- Campos obrigatórios para importação no EXA3035.
- Tratamento de resultados parciais (saída prevista sem confirmação).
- Configuração de ambiente no servidor da Millpar.
