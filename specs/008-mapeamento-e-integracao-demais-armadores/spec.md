# Especificação 008 — Mapeamento e integração dos demais armadores

## Objetivo

Mapear rótulos de armadores e chaves de consulta dos demais portais (MSC, ONE, COSCO e Maersk), reutilizando o roteiro criado para a Hapag-Lloyd (spec 004). Para a Maersk, prever validação de B/L ou container como chave de consulta. Validar os rótulos dos armadores na TSW e quais chaves cada portal aceita.

## Contexto

Os armadores previstos são Hapag-Lloyd (piloto, spec 004), MSC, ONE, COSCO e Maersk. Na validação da TSW (spec 003), os rótulos aparecem como `HAPAG-LLOYD` e `MEDITERRANEA` (MSC); falta confirmar ONE, COSCO e Maersk e como cada nome aparece nos portais. Cada portal pode aceitar booking, container ou B/L como chave. Esta especificação estende a integração além do piloto.

## Dependências

- 003 (leitura e validação da TSW) aprovado — fornece rótulos de armador e bookings/containers de exemplo.
- 004 (fluxo Hapag-Lloyd) aprovado — roteiro de Codegen e fluxo parametrizado a ser reutilizado.

## Limites de escopo

- Inclui: mapear rótulos de armador na TSW vs nomes nos portais; definir chave de consulta por armador (booking, container, B/L); aplicar o roteiro de Codegen a MSC, ONE, COSCO e Maersk (com amostras disponíveis); prever validação de B/L ou container para Maersk.
- Exclui: atualização da TSW (spec 006), geração do Totvs.xls (spec 007), homologação completa (spec 009), migração/servidor (spec 010).

## Entradas

- Rótulos de armador distintos da TSW (spec 003).
- Bookings e containers de exemplo por armador (amostras disponíveis).
- Acesso aos portais de MSC, ONE, COSCO e Maersk (credenciais fora do Git).

## Saídas

- Tabela de mapeamento: armador (rótulo TSW) → portal → chave de consulta aceita (booking/container/B/L) → seletores/fluxo anotado.
- Fluxo parametrizado por armador (reuso do roteiro 004).
- Comprovante de validação em headless para cada armador com amostra disponível.

## Requisitos funcionais

1. Listar os rótulos de armador distintos na TSW e comparar com os previstos (Hapag-Lloyd, MSC, ONE, COSCO, Maersk), anotando variações (ex.: `MEDITERRANEA` vs MSC).
2. Para cada armador além da Hapag-Lloyd, identificar o portal de rastreamento e a chave de consulta aceita (booking, container ou B/L).
3. Para Maersk, prever validação de B/L ou container como chave de consulta.
4. Aplicar o roteiro de Codegen (spec 004) a cada armador com amostra disponível: busca, seleção de container por coluna E quando houver vários, leitura dos eventos.
5. Validar cada fluxo em modo headless.
6. Cobrir cenários com amostras disponíveis: saída efetiva, saída prevista, booking com múltiplos containers, transbordo, ausência de resultado.

## Regras confirmadas

- O booking direciona a busca; quando retornar mais de um container, usar a coluna E para selecionar o embarque correto (regra geral, reaplicada a cada armador).
- Hapag-Lloyd é o piloto; o roteiro é reutilizado nos demais armadores.

## Decisões propostas

- Reusar o script parametrizado da spec 004 como modelo, adaptando seletores e chave de consulta por armador.
- Manter credenciais e sessões de navegador fora do Git.

## Perguntas em aberto (entrevista)

- Quais são os URLs exatos dos portais de rastreamento de MSC, ONE, COSCO e Maersk?
- Cada portal exige login? Se sim, onde ficam as credenciais (não versionar)?
- Qual chave cada portal aceita prioritariamente (booking, container, B/L)?
- Para Maersk, qual chave deve ser validada primeiro (B/L ou container)?
- Há amostras de booking/container disponíveis para cada armador na TSW atual?

## Critérios de aceite verificáveis

- [ ] Tabela de mapeamento armador → portal → chave de consulta preenchida.
- [ ] Rótulos da TSW comparados com os previstos; variações anotadas.
- [ ] Para Maersk, validação de B/L ou container como chave prevista e anotada.
- [ ] Roteiro de Codegen aplicado a cada armador com amostra disponível.
- [ ] Cada fluxo validado em modo headless.
- [ ] Cenários cobertos com amostras disponíveis (saída efetiva, previsão, múltiplos containers, transbordo, ausência de resultado).
- [ ] Nenhuma credencial/sessão de navegador no Git.
