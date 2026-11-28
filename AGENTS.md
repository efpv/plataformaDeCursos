# AGENTS.md — Instruções Locais (Plataforma de Cursos)

> Contexto específico do repositório **Plataforma de Cursos**. Leia este documento juntamente com as regras globais do workspace em [`../../AGENTS.md`](file:///C:/Users/Erick/OneDrive/Documentos/ai-workspace/AGENTS.md).

---

## 1. Governança e Comunicação Global

Este projeto segue integralmente as regras do workspace central:
- **Comunicação**: Modo **`caveman ultra`** e **Execução Silenciosa** obrigatórios conforme definido no [`../../AGENTS.md`](file:///C:/Users/Erick/OneDrive/Documentos/ai-workspace/AGENTS.md).
- **Pre-flight**: Verifique `git status --short --branch` antes de qualquer alteração.
- **Convenções**: [`../../rules/backend-python.md`](file:///C:/Users/Erick/OneDrive/Documentos/ai-workspace/rules/backend-python.md) e [`../../rules/general.md`](file:///C:/Users/Erick/OneDrive/Documentos/ai-workspace/rules/general.md).

---

## 2. Visão Geral da Arquitetura & Domínio

Plataforma educacional offline e portátil para organização de videoaulas e materiais (PDFs):
- **Domínio**: Estrutura hierárquica automática de Séries -> Módulos -> Aulas.
- **Backend/Servidor**: Servidor local leve em Python (suporta Python 3.6+), gerador automático de catálogo e rastreamento local de progresso.
- **Portabilidade**: Sem caminhos absolutos; funciona localmente em qualquer sistema operacional (Windows, macOS, Linux).

---

## 3. Comandos Úteis

```bash
# Execução no Windows
start.bat

# Execução manual
python -m http.server 8080
```
