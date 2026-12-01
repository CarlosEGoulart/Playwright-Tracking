# Plano 005 — Regras de status e datas

## Pré-requisitos e dependências

- Spec 003 aprovada (estrutura da TSW conhecida).
- Spec 004 aprovada (leitura do evento de saída no portal).

## Arquivos/componentes esperados

- Este `spec.md` com as regras documentadas.
- (Opcional) fluxograma ou tabela de decisão anexo ao repositório, a criar em implementação se o usuário aprovar.

## Etapas e tarefas

### Etapa 1 — Definir regra In Container

- [ ] Documentar: se saída efetiva confirmada → preencher coluna I com a data; se somente previsão → preservar o valor atual da célula I.
  - Verificação: regra escrita no `spec.md` com exemplo (data efetiva vs previsão).
- [ ] Definir o que considerar "saída efetiva confirmada" vs "somente previsão" com base nos eventos lidos na spec 004.
  - Verificação: critério de distinção anotado no `spec.md`.

### Etapa 2 — Definir regra Shipped

- [ ] Documentar: consultar chegada ao porto de descarga (O) e ao destino final (N).
  - Verificação: campos O e N mapeados como origem das datas.
- [ ] Documentar geração do novo Totvs.xls: proforma (H) em A; datas em D e E.
  - Verificação: mapeamento A=proforma, D=data porto descarga, E=data destino final.
- [ ] Documentar embarque porto a porto: repetir D em E.
  - Verificação: regra escrita para o caso porto a porto.

### Etapa 3 — Definir status fora de escopo e seleção de container

- [ ] Listar status fora da consulta diária: In Production, Ready At The Mill, Delivered.
  - Verificação: lista presente no `spec.md`.
- [ ] Documentar seleção do container correto quando o booking retornar vários (usar coluna E).
  - Verificação: regra escrita no `spec.md`.

### Etapa 4 — Tratamento de datas ausentes/conflitantes

- [ ] Anotar como pendente: comportamento quando data ausente ou conflitante com I já preenchido.
  - Verificação: item marcado como "pendente de confirmação com a Logística" no `spec.md`.

### Etapa 5 — Revisão com o usuário

- [ ] Apresentar as regras para aprovação explícita antes de prosseguir para a spec 006.
  - Verificação: usuário confirma as regras e os pontos pendentes.

## Verificação final

Todos os critérios de aceite da `spec.md` estão verificados: regras de In Container, Shipped, status fora de escopo, seleção por coluna E e tratamento de datas ausentes/conflitantes (marcados como pendentes). A especificação 005 pode passar para `Validada` após aprovação do usuário.
