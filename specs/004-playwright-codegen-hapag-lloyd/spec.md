# Especificação 004 — Playwright Codegen Hapag-Lloyd

## Objetivo

Gravar uma sessão gráfica (Codegen) do portal da Hapag-Lloyd para registrar o fluxo de busca por booking, seleção do container correto e leitura dos eventos de saída. Usar o código gerado como referência, parametrizar identificadores e revisar seletores e esperas. Validar o mesmo fluxo em modo headless.

## Contexto

A Hapag-Lloyd é o armador piloto. O booking direciona a busca. Quando o portal retornar mais de um container, a seleção deve usar a identificação da coluna E (Container) da TSW. É preciso capturar os eventos de saída do navio no porto de origem para distinguir saída efetiva (coluna I) de mera previsão. O roteiro criado aqui será reutilizado na spec 008 para os demais armadores.

## Dependências

- 002 (ambiente virtual Python com Playwright e Chromium) aprovado.
- 003 (leitura e validação da TSW) aprovado — para dispor de bookings/containers de exemplo.

## Limites de escopo

- Inclui: sessão gráfica Codegen na Hapag-Lloyd; gravação de busca por booking; seleção de container por coluna E; leitura dos eventos de saída; revisão de seletores e esperas; execução do fluxo gerado em modo headless.
- Exclui: integração com leitura/gravação de planilhas (specs 003/006), navegação em outros armadores (spec 008), atualização da coluna I, geração do Totvs.xls.

## Entradas

- Booking e container de exemplo obtidos da validação da TSW (spec 003), usados sobre cópia/dados de teste.
- Acesso ao portal da Hapag-Lloyd (credenciais, se necessário, mantidas fora do Git).

## Saídas

- Código gerado pelo Codegen (arquivo `.py`) usado como referência.
- Versão parametrizada do fluxo (seletores, esperas, booking/container como parâmetros).
- Comprovante de execução bem-sucedida em modo headless, capturando evento de saída (efetiva ou previsão).

## Requisitos funcionais

1. Executar `playwright codegen` contra o portal da Hapag-Lloyd em sessão gráfica.
2. Registrar o fluxo: login (se exigido), busca por booking, abertura do detalhe, seleção do container pela coluna E quando houver vários, leitura dos eventos de saída no porto de origem.
3. Parametrizar identificadores (booking, container, seletores) para não hardcodear valores.
4. Revisar seletores e esperas (aguardar carregamento de tabela de eventos) para evitar flakiness.
5. Executar o fluxo parametrizado em modo headless e confirmar leitura do evento de saída.
6. Cobrir, com amostras disponíveis, os cenários: saída efetiva, saída prevista, booking com múltiplos containers, transbordo e ausência de resultado (conforme definido na spec 005; aqui apenas planejar/mapear os seletores para esses casos).

## Regras confirmadas

- O booking direciona a busca.
- Quando retornar mais de um container, usar a coluna E para selecionar o embarque correto.
- Hapag-Lloyd é o piloto; o roteiro será reutilizado nos demais armadores (spec 008).

## Decisões propostas

- Usar `playwright codegen` para gerar o esqueleto e, depois, refatorar manualmente para um script parametrizado e headless.
- Manter credenciais de portal fora do Git (variáveis de ambiente ou arquivo de segredos não versionado).

## Perguntas em aberto (entrevista)

- Qual é a URL exata do portal de rastreamento da Hapag-Lloyd a ser usado?
- O portal exige login/cadastro? Se sim, onde ficam as credenciais (não versionar)?
- O portal retorna saída efetiva e previsão em campos distintos? Quais rótulos usa?

## Critérios de aceite verificáveis

- [ ] Sessão Codegen executada e código gerado salvo como referência.
- [ ] Fluxo parametrizado (booking e container como parâmetros, sem hardcode de dados reais).
- [ ] Seletores e esperas revisados para carregamento da tabela de eventos.
- [ ] Execução em modo headless concluída com leitura do evento de saída do porto de origem.
- [ ] Nenhuma credencial ou sessão de navegador gravada no Git.
