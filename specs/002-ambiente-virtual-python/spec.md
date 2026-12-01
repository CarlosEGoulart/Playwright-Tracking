# Especificação 002 — Ambiente virtual Python

## Objetivo

Configurar e verificar o ambiente de desenvolvimento local: sistema operacional, versão do Python, ambiente virtual, versões das dependências (openpyxl, playwright) e instalação do Chromium. Definir uma verificação de execução local. Nenhuma gravação em planilha operacional, execução de Codegen ou configuração de servidor ocorre nesta etapa.

## Contexto

O projeto usa Python para ler/gravar planilhas e Playwright para navegar nos portais de armadores. O ambiente será usado localmente durante a homologação. A máquina já possui Python 3.13.13, openpyxl 3.1.5 e o módulo playwright instalado globalmente; pandas não está instalado. Ainda é necessário criar o ambiente virtual, fixar versões das dependências e instalar o Chromium do Playwright.

## Dependências

- 001 (estrutura AGENTS e fluxo SDD) aprovada.

## Limites de escopo

- Inclui: confirmação de SO e versão do Python, criação/ativação do venv, instalação de dependências com versões fixas, instalação do navegador Chromium do Playwright, verificação de execução local (`python -c` + `playwright --version` / abertura de navegador).
- Exclui: código de automação, leitura/gravação de planilhas operacionais, Codegen, navegação em portais, migração para servidor, agendamento.

## Entradas

- Máquina local com Windows e Python instalado.
- Requisito técnico: ambiente isolado (venv) e Chromium disponível.

## Saídas

- Diretório `.venv/` (ou equivalente) no repositório, mantido fora do Git (via `.gitignore` quando houver Git).
- Arquivo `requirements.txt` com versões fixas das dependências.
- Navegador Chromium instalado via `playwright install chromium`.
- Comprovante de execução local (versão do Python, importação de openpyxl e playwright, lançamento do Chromium).

## Requisitos funcionais

1. Confirmar sistema operacional e versão do Python local.
2. Criar ambiente virtual isolado no repositório.
3. Instalar dependências (`openpyxl`, `playwright`) com versões fixas em `requirements.txt`.
4. Instalar o Chromium do Playwright no ambiente virtual.
5. Executar uma verificação local que imprima SO, versão do Python, versões das dependências e abra/feche o Chromium em modo headless.

## Regras confirmadas

- Desenvolvimento e homologação são locais.
- Dependências e versões ficam registradas em `requirements.txt` para reprodução no servidor (spec 010).

## Decisões propostas

- Usar `python -m venv .venv` no raiz do repositório.
- `requirements.txt` conter `openpyxl==3.1.5` e `playwright==<versão instalada>`.
- O Chromium do Playwright é instalado com `playwright install chromium` dentro do venv.

## Decisões confirmadas (entrevista)

- Ambiente virtual: `.venv` (convencional para desenvolvimento de sistemas).
- Versionamento: Git via GitHub; `.gitignore` convencional para Python criado na raiz, incluindo `.venv/`.

## Critérios de aceite verificáveis

- [ ] SO e versão do Python impressos na verificação local.
- [ ] Ambiente virtual criado e ativável.
- [ ] `requirements.txt` existe com versões fixas.
- [ ] `openpyxl` e `playwright` importáveis a partir do venv.
- [ ] Chromium do Playwright instalado (`playwright install chromium` concluído).
- [ ] Verificação local roda: imprime versões e abre/fecha o Chromium em modo headless sem erro.
