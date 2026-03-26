# 🤖 Agentic-SDLC-Orchestrator
### *Sistemática de Engenharia Assistida por IA com Gestão de Fila e Persistência de Estado*

O **Agentic-SDLC-Orchestrator** é um framework de automação do ciclo de vida de desenvolvimento de software (SDLC) desenvolvido inteiramente no **n8n**. Ele atua como um maestro entre o sistema de gestão de demandas (**Gitea**) e modelos de linguagem locais (**Ollama**), automatizando as etapas de refino funcional e design técnico de forma assíncrona e inteligente.

---

## 🏗️ Arquitetura do Ecossistema

O sistema é composto por quatro fluxos de trabalho (Workflows) principais que se comunicam através de uma **Data Table** centralizada de estados:

### 1. 📥 Ingestion & Scope Guard (Webhook)
O "porteiro" do sistema. Escuta eventos de labels no Gitea e realiza o filtro de escopo.
- **Ação:** Identifica labels como `funcional` ou `tecnica`.
- **Persistência:** Realiza o *Upsert* na Data Table de controle, registrando `issue_number`, `repo_name`, `status` e marcando `processado: false`.

### 2. ⏳ FIFO Batch Scheduler (Cron Job)
O "operário da madrugada". Garante que o processamento pesado de IA ocorra em janelas de baixa carga (Ex: 20:00h às 08:00h).
- **Fila:** Recupera registros pendentes (`processado: false`) ordenados por data `udatedAt`(First-In, First-Out).
- **Kill Switch:** Implementa uma trava de horário para liberar recursos de CPU após o expediente comercial.
- **Distribuição:** Encaminha a demanda para o agente correspondente ao `status` atual via nó *Switch*.

### 3. 📝 Functional Discovery Agent (Phi 3.5)
O agente focado em **Negócio (Product Owner)**.
- **Contexto:** Analisa o `README.md` do projeto e a descrição da Issue.
- **Entrega:** Gera o **Refino Funcional** no Gitea (Regras de Negócio e Critérios de Aceite).
- **Evolução:** Ao finalizar, marca a etapa como concluída e promove a Issue para a label `tecnica`.

### 4. 🛠️ Technical Architect Agent (Qwen/Llama Coder)
O agente focado em **Construção (Software Architect)**.
- **Contexto:** Mapeia arquivos, consulta a `Arquitetura.md` e lê o código-fonte via API.
- **Inteligência:** Capaz de projetar modificações em arquivos existentes ou sugerir a criação de novos módulos (`NOVO:arquivo.py`).
- **Entrega:** Gera a **Escrita Técnica (Spec)** consolidada e move o card para `TODO`.

---

## 🛠️ Stack Tecnológica

- **Orquestrador:** [n8n](https://n8n.io) (Self-hosted)
- **IA Engine:** [Ollama](https://ollama.com) (Phi 3.5 para Funcional | Qwen 2.5 Coder para Técnica)
- **Versionamento & Kanban:** [Gitea](https://gitea.com)
- **Persistência de Fila:** n8n Data Tables
- **Infraestrutura:** Docker / Home Lab

---

## 🚀 Diferenciais de Engenharia

- **Resource Management:** Processamento sequencial (Batch Size: 1) para viabilizar LLMs em hardware local.
- **Event-Driven:** O sistema reage a mudanças de estado no Kanban, simulando o fluxo de trabalho de uma equipe ágil real.
- **Soberania e Privacidade:** Processamento 100% local, garantindo que o código-fonte e as estratégias de negócio nunca saiam da infraestrutura privada.
- **Observabilidade:** Log detalhado de `createdAt` e `updatedAt` para cálculo de métricas de produtividade (Lead Time).

---

## 💡 Como Utilizar

1. **Setup de Tabela:** Crie uma Data Table no n8n chamada `fila_processamento_ia` com as colunas: `issue_number`, `repo_name`, `status`, `processado`, `createdAt` e `updatedAt`.
2. **Importação:** Importe os JSONs dos 4 Workflows.
3. **Labels:** Configure no seu Gitea as labels `funcional` e `tecnica`.
4. **Acionamento:** Mova uma Issue para a label `funcional` e acompanhe a evolução automática até o status `TODO`.

---
*Desenvolvido para transformar o Home Lab em uma usina de Engenharia de Dados e Software.*
