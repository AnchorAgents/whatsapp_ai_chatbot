# 🤖 WhatsApp AI Chatbot (RAG + Llama 3)

Este projeto é um **Chatbot inteligente para WhatsApp** que utiliza a técnica de **RAG (Retrieval-Augmented Generation)** para responder perguntas com base em uma base de conhecimento personalizada (PDFs). O sistema é alimentado pelo modelo **Llama 3.1 (via Groq API)** para geração de respostas ráidas e utiliza o **Waha** para integração com o WhatsApp.

![Status](https://img.shields.io/badge/status-active-success)
![Python](https://img.shields.io/badge/python-3.11-blue)
![LangChain](https://img.shields.io/badge/LangChain-0.3-green)
![Docker](https://img.shields.io/badge/Docker-Compose-blue)

## ✨ Funcionalidades

* **🧠 RAG (Geração Aumentada por Recuperação):** O bot "lê" documentos PDF (ex: manuais, cursos), armazena o conhecimento em um banco vetorial (ChromaDB) e usa isso para responder dúvidas específicas.
* **⚡ Llama 3.1 & Groq:** Utiliza a API da Groq para inferência do modelo Llama 3, garantindo respostas rápidas.
* **💬 Integração WhatsApp:** Utiliza o serviço **Waha (WhatsApp HTTP API)** para enviar e receber mensagens como um usuário real.
* **📝 Memória de Conversa:** O bot mantém o contexto das últimas mensagens para um diálogo natural.
* **🐳 Arquitetura em Containers:** API, Banco Vetorial e Cliente WhatsApp orquestrados via Docker Compose.

## 🛠️ Stack Tecnológico

* **Backend:** Python, Flask
* **IA & NLP:** LangChain, HuggingFace Embeddings, ChromaDB
* **LLM:** Llama 3.1-70b-versatile (via Groq Cloud)
* **WhatsApp API:** Waha (WhatsApp HTTP API)
* **Infraestrutura:** Docker, Docker Compose

## 📋 Pré-requisitos

* Docker e Docker Compose
* Conta e API Key na [Groq Cloud](https://console.groq.com/)
* Token da [HuggingFace](https://huggingface.co/) (para gerar embeddings)

## 🚀 Instalação e Uso

1.  **Clone o repositório:**
    ```bash
    git clone [https://github.com/kairoscybersec/whatsapp-ai-chatbot.git](https://github.com/kairoscybersec/whatsapp-ai-chatbot.git)
    cd whatsapp-ai-chatbot
    ```

2.  **Configure as Variáveis de Ambiente:**
    Crie um arquivo `.env` na raiz baseado no exemplo:
    ```bash
    cp .env.example .env
    ```
    Preencha as chaves:
    ```env
    GROQ_API_KEY='sua_chave_groq'
    HUGGINGFACE_API_KEY='sua_chave_huggingface'
    ```

3.  **Prepare sua Base de Conhecimento:**
    * Coloque seu arquivo PDF em `rag/data/`.
    * Você precisará rodar o script de ingestão para popular o banco vetorial (ChromaDB). Isso pode ser feito localmente ou dentro do container da API após o build.

4.  **Suba os Containers:**
    ```bash
    docker-compose up --build
    ```

5.  **Conecte o WhatsApp:**
    * Acesse o painel do Waha (geralmente em `http://localhost:3000/dashboard`).
    * Escaneie o QR Code com o seu WhatsApp para vincular a sessão.

6.  **Teste:**
    Envie uma mensagem para o número conectado. O bot processará a mensagem, consultará a base de dados vetorial e responderá usando o Llama 3.

## 📂 Estrutura do Projeto

* **app.py:** Ponto de entrada da API Flask (Webhook).
* **bot/ai_bot.py:** Lógica do agente de IA (LangChain, Prompt Engineering e Histórico).
* **rag/rag.py:** Script para processar PDFs e criar embeddings no ChromaDB.
* **services/waha.py:** Cliente para comunicação com a API do WhatsApp.
* **docker-compose.yml:** Orquestração dos serviços (API + Waha).

## 🤝 Contribuição

Sinta-se à vontade para abrir issues e pull requests para melhorias no RAG ou novas integrações.

## 📄 Licença

Este projeto está sob a licença MIT.
