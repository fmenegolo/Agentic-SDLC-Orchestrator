# 🏛️ Arquitetura do Sistema: Agentic-SDLC-Orchestrator

## 1. Visão Geral
O **Agentic-SDLC-Orchestrator** é uma infraestrutura de **Engenharia de Software Assistida por IA (Agentic Workflow)**. O sistema foi projetado para operar em hardware local (**Home Lab**) utilizando modelos de linguagem (LLMs) via **Ollama**. A arquitetura foca na eficiência de recursos, utilizando um modelo de processamento assíncrono baseado em filas (**FIFO**) e janelas de carga controladas.

## 2. Fluxo de Dados (Data Journey)

1.  **Ingestão (Webhook Gateway):** Eventos de `label` e `issue` no Gitea são capturados em tempo real. O sistema atua como um "filtro de escopo", aceitando apenas demandas etiquetadas como `funcional` ou `tecnica`.
2.  **Persistência de Fila (Data Table):** Os metadados da demanda (ID da Issue, Nome do Repo) são inseridos em uma tabela centralizada do n8n com o status `processado: false`.
3.  **Orquestração Batch (Scheduler):** Um gatilho temporal (**Cron**) inicia o processamento sequencial (Batch Size: 1) durante a madrugada, garantindo que a CPU esteja livre durante o horário comercial.
4.  **Agentes Especializados:** O sistema alterna entre modelos semânticos (**Phi 3.5**) para análise de requisitos e modelos lógicos (**Qwen/Llama Coder**) para design técnico.

## 3. Componentes do Ecossistema (Workflows)

### 📥 ASO-01-Ingestion-Gateway
*   **Papel:** Filtro de Entrada e Cadastro.
*   **Responsabilidade:** Receber Webhooks do Gitea, validar o escopo da label e realizar o **Upsert** na Data Table de controle, garantindo a idempotência (evitando duplicidade).

### ⏳ ASO-02-FIFO-Job-Scheduler
*   **Papel:** Gestor de Fila e Proteção de Recursos.
*   **Responsabilidade:** Recuperar itens pendentes da tabela por ordem de chegada (First-In, First-Out). Implementa um **Kill Switch** (Disjuntor) que encerra o processamento às 08:00 AM para liberar o hardware para o expediente do usuário.

### 📝 ASO-03-Agent-Requirement-Discovery
*   **Modelo Sugerido:** Phi 3.5 (Analista de Negócio).
*   **Input:** README do repositório alvo + Descrição da Issue.
*   **Output:** **Refino Funcional** (User Story, Regras de Negócio e Critérios de Aceite) postado como comentário no Gitea.
*   **Transição:** Altera a label da Issue para `tecnica` e atualiza o estado na fila para processamento posterior.

### 🛠️ ASO-04-Agent-Technical-Design
*   **Modelo Sugerido:** Qwen 2.5 Coder (Arquiteto de Software).
*   **Input:** Arquitetura.md do alvo + Código-fonte + Refino Funcional da etapa anterior.
*   **Lógica:** Executa um loop de mapeamento de arquivos e leitura de conteúdo via API. Identifica a necessidade de modificações ou criação de novos módulos (`NOVO:arquivo.py`).
*   **Output:** **Technical Spec (Estória Técnica)** consolidada e promoção da Issue para o status `TODO` (Pronto para Dev).

## 4. Padrões de Implementação (Guidelines)
- **Persistência Obrigatória:** Todos os fluxos devem atualizar a coluna `updatedAt` e marcar `processado: true` ao finalizar, evitando loops infinitos.
- **Context Injection:** Documentos de contexto (README/Arquitetura) devem ser injetados no início do prompt para garantir a ancoragem do modelo local.
- **Error Resilience:** Em caso de falha na IA, o sistema deve registrar o log e manter a linha como `false` para reprocessamento manual ou automático na noite seguinte.

---
*Documentação gerada para suporte à auto-sustentabilidade do projeto Agentic-SDLC-Orchestrator.*
