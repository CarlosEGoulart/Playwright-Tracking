# Plano 008 — Mapeamento e integração dos demais armadores

## Pré-requisitos e dependências

- Spec 003 aprovada (rótulos de armador e dados de exemplo da TSW).
- Spec 004 aprovada (roteiro de Codegen Hapag-Lloyd como referência).

## Arquivos/componentes esperados

- Tabela de mapeamento armador → portal → chave de consulta (no `spec.md` ou anexo).
- Scripts parametrizados por armador (baseados no roteiro 004), ex.: `scripts/msc_track.py`, `scripts/one_track.py`, `scripts/cosco_track.py`, `scripts/maersk_track.py` — nomes a confirmar em implementação.
- Comprovantes de execução headless por armador.

## Etapas e tarefas

### Etapa 1 — Mapear rótulos de armador da TSW

- [ ] Listar rótulos de armador distintos da TSW (spec 003) e comparar com os previstos (Hapag-Lloyd, MSC, ONE, COSCO, Maersk).
  - Verificação: lista de rótulos encontrados e variações anotadas (ex.: `MEDITERRANEA` vs MSC).

### Etapa 2 — Definir portal e chave de consulta por armador

- [ ] Para cada armador (MSC, ONE, COSCO, Maersk), identificar o portal de rastreamento e a chave de consulta aceita (booking/container/B/L).
  - Verificação: tabela de mapeamento preenchida para cada armador.
- [ ] Para Maersk, prever validação de B/L ou container como chave de consulta.
  - Verificação: escolha de chave para Maersk anotada no `spec.md`.

### Etapa 3 — Aplicar roteiro de Codegen a cada armador

- [ ] Executar Codegen (ou adaptar script da spec 004) para cada armador com amostra disponível: busca, seleção de container por coluna E quando vários, leitura dos eventos de saída.
  - Verificação: fluxo gravado/adaptado para cada armador.
- [ ] Parametrizar seletores e chave de consulta por armador (sem hardcode de dados reais).
  - Verificação: scripts aceitam booking/container/B/L como parâmetros.

### Etapa 4 — Validar em modo headless

- [ ] Executar cada fluxo em modo headless e confirmar leitura do evento de saída.
  - Verificação: execução concluída sem erro para cada armador com amostra.
- [ ] Cobrir cenários com amostras disponíveis: saída efetiva, saída prevista, booking com múltiplos containers, transbordo, ausência de resultado.
  - Verificação: cada cenário testado (ou anotado que falta amostra para algum cenário).

## Verificação final

Todos os critérios de aceite da `spec.md` estão verificados: tabela de mapeamento preenchida, rótulos comparados, chave da Maersk prevista, roteiro aplicado a cada armador, validação headless feita, cenários cobertos com amostras disponíveis, e nenhuma credencial no Git. A especificação 008 pode passar para `Validada` após aprovação do usuário.
