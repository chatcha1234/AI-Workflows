# AI Workflows & Automation Hub 🤖🚀

A professional collection of autonomous AI workflows, multi-agent systems, and business automation pipelines. This repository serves as a technical showcase for production-grade automation using **n8n**, **LLMs**, and **Vector Databases**.

---

## 🏗️ Featured Workflow: Napala Multimodal AI Assistant (n8n)

This is a production-ready **Multimodal RAG (Retrieval-Augmented Generation)** system designed for a hardware business. It handles complex customer inquiries through LINE Messenger with deep contextual understanding.

![Workflow Architecture](./assets/workflow-n8n.png)

### 🌟 Key Features

- **Multimodal Intelligence**: Processes **Text**, **Audio (Voice-to-Text)**, and **Images (Vision)** using Google Gemini 2.0 Flash.
- **Contextual RAG**: Retrieves verified product and store data from **Pinecone Vector Database** to eliminate hallucinations.
- **Persistent Memory**: Implements a Buffer Window Memory to maintain conversation context across multiple turns.
- **Hardware Specialist Persona**: Fine-tuned system prompts to act as a professional staff member of "Napala Hardware".
- **Dynamic Routing**: Automatic switching between message types (Text/Image/Audio) for optimized processing.

### 🛠️ Tech Stack

- **Orchestration**: n8n
- **LLM**: Google Gemini 2.0 / 1.5 Flash
- **Vector DB**: Pinecone
- **Storage/Source**: Google Drive (Clinical/Product PDFs)
- **Interface**: LINE Messaging API

---

## 📦 How to Use

1. **Import**: Download the `napala-multimodal-chatbot.json` file.
2. **n8n**: Go to your n8n instance and select **Import from File**.
3. **Configure**:
   - Add your **Google Gemini API Key**.
   - Add your **Pinecone API Key** and Index Name.
   - Setup your **LINE Messaging API** credentials.
4. **Deploy**: Set the webhook URL in your LINE Developers Console.

---

## 📜 Repository Structure

- `napala-multimodal-chatbot.json`: The core n8n workflow file.
- `assets/`: Architectural diagrams and screenshots.

---

_Developed by **Chatchawan**, specializing in AI Workflow Engineering and Software Automation._
