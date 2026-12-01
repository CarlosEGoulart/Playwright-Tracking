# Plano 002 — Ambiente virtual Python

## Pré-requisitos e dependências

- Spec 001 aprovada (estrutura do repositório definida).
- Windows com Python 3.13.x disponível.

## Arquivos/componentes esperados

- `.gitignore` (raiz, convencional para Python, inclui `.venv/`)
- `.venv/` (ambiente virtual)
- `requirements.txt` (versões fixas)

## Etapas e tarefas

### Etapa 1 — Confirmar SO e Python

- [ ] Executar comando que imprima o sistema operacional.
  - Verificação: saída mostra o nome/versão do SO (ex.: Windows 10/11).
- [ ] Executar `python --version`.
  - Verificação: imprime Python 3.13.x.

### Etapa 2 — Criar .gitignore e ambiente virtual

- [ ] Criar `.gitignore` na raiz com conteúdo convencional para Python (incluindo `.venv/`).
  - Verificação: arquivo `.gitignore` existe e lista `.venv/`.
- [ ] Criar o ambiente virtual no repositório (`python -m venv .venv`).
  - Verificação: diretório `.venv/` existe com `Scripts/activate` (Windows).
- [ ] Ativar o ambiente virtual.
  - Verificação: prompt aponta para o venv / `where python` aponta dentro de `.venv`.

### Etapa 3 — Instalar dependências com versões fixas

- [ ] Gerar/atualizar `requirements.txt` com `openpyxl` e `playwright` com versões fixas (ex.: `openpyxl==3.1.5`, `playwright==x.y.z`).
  - Verificação: `requirements.txt` existe e lista as duas dependências com `==`.
- [ ] Instalar dependências a partir do `requirements.txt` no venv (`pip install -r requirements.txt`).
  - Verificação: `pip list` mostra openpyxl e playwright com as versões fixas.

### Etapa 4 — Instalar Chromium do Playwright

- [ ] Instalar o navegador Chromium do Playwright dentro do venv (`playwright install chromium`).
  - Verificação: comando conclui sem erro; diretório de browsers do playwright contém chromium.

### Etapa 5 — Verificação de execução local

- [ ] Executar script de verificação local que imprima SO, versão do Python, versões de openpyxl e playwright, e abra/feche o Chromium em modo headless.
  - Verificação: script roda no venv, imprime todas as versões, lança e fecha o Chromium headless sem exceção.

## Verificação final

Todos os critérios de aceite da `spec.md` estão verificados: SO/Python impressos, venv criado, `requirements.txt` com versões fixas, dependências importáveis, Chromium instalado e verificação local executada com sucesso. A especificação 002 pode passar para `Validada` após aprovação do usuário.
