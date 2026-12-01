# Plano 004 — Playwright Codegen Hapag-Lloyd

## Pré-requisitos e dependências

- Spec 002 aprovada (venv com playwright + Chromium).
- Spec 003 aprovada (dados de booking/container de exemplo da TSW).

## Arquivos/componentes esperados

- Código gerado pelo Codegen (arquivo `.py` de referência).
- Script parametrizado do fluxo Hapag-Lloyd (ex.: `scripts/hapaglloyd_track.py`) — a criar em implementação.
- Registro de seletores e esperas usados.

## Etapas e tarefas

### Etapa 1 — Preparar dados de exemplo

- [ ] Selecionar um booking e container da validação da TSW (spec 003) para usar no Codegen.
  - Verificação: booking e container identificados e anotados (dados de teste, não credenciais).

### Etapa 2 — Gravar sessão gráfica com Codegen

- [ ] Executar `playwright codegen` contra o portal da Hapag-Lloyd.
  - Verificação: janela do navegador abre e o Codegen grava as interações.
- [ ] Realizar login (se exigido) usando credenciais não versionadas.
  - Verificação: acesso ao portal conseguido (ou anotado que login não é exigido).
- [ ] Buscar pelo booking, abrir o detalhe e selecionar o container pela coluna E quando houver vários.
  - Verificação: gravação contém essas interações.
- [ ] Ler os eventos de saída no porto de origem.
  - Verificação: gravação captura a visualização dos eventos de saída.

### Etapa 3 — Parametrizar e revisar seletores/espera

- [ ] Converter o código gerado em script parametrizado (booking e container como parâmetros).
  - Verificação: script aceita booking/container por argumento ou variável; sem hardcode de dados reais.
- [ ] Revisar seletores dos elementos de busca, resultado e tabela de eventos.
  - Verificação: seletores mapeados e anotados no script.
- [ ] Adicionar esperas explícitas para carregamento da tabela de eventos.
  - Verificação: script usa `wait_for_selector`/`wait_for_timeout` ou equivalente nos pontos de carregamento.

### Etapa 4 — Validar em modo headless

- [ ] Executar o script parametrizado em modo headless (`--headless` ou `headless: true`).
  - Verificação: execução concluída sem erro e imprime o evento de saída lido.
- [ ] Confirmar se o evento lido é saída efetiva ou previsão (anotar para a spec 005).
  - Verificação: saída do script classifica o tipo de evento encontrado.

## Verificação final

Todos os critérios de aceite da `spec.md` estão verificados: Codegen executado, fluxo parametrizado, seletores/espera revisados, execução headless bem-sucedida com leitura do evento de saída, e nenhuma credencial/sessão no Git. A especificação 004 pode passar para `Validada` após aprovação do usuário.
