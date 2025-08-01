<div align="center">
  <img src="https://img.shields.io/badge/NOVA-AI%20Assistant-purple?style=for-the-badge&logo=openai&logoColor=white" alt="NOVA AI Assistant Badge">
  <img src="https://img.shields.io/github/stars/surensuren1209/NOVA_AI_ChatBot?style=for-the-badge&color=yellow" alt="GitHub stars">
  <img src="https://img.shields.io/badge/NOVA%20AI-green?style=for-the-badge" alt="NOVA AI Badge">
  <br />
  
# 🚀 NOVA AI Assistant

An advanced, multi-modal AI assistant with an agentic architecture, ready to help you with tasks, reminders, and contextual conversations.
</div>

---

### ✨ Features

| Category | Icon | Description |
| :--- | :---: | :--- |
| **Conversational AI** | 💬 | Chat with NOVA using natural language, powered by Google Gemini and Groq Llama3. |
| **Task Management** | ✅ | Add, list, and update tasks with priorities and due dates. |
| **Reminders** | ⏰ | Set and receive timely reminders and alerts. |
| **Contextual Memory** | 🧠 | Uses a vector database (FAISS) to remember previous conversations for a personalized experience. |
| **Web Interface** | 🌐 | A modern, interactive web UI with full text and voice input support. |
| **Voice Mode** | 🔊 | Wake-word detection ("NOVA") for hands-free, continuous listening. |
| **Agentic Reasoning** | 🤖 | Leveraging LangChain agents to intelligently handle complex tasks. |
| **Network Tools** | 🛡️ | Integrates with an ESP32 Marauder for network analysis and testing. |



NOVA is built on a modular, agentic architecture that combines powerful language models with specialized tools and a persistent knowledge base:

- **LLM Backbone:** `Google Gemini` and `Groq Llama3` models drive the core natural language understanding.
- **LangChain Agents:** Acts as the brain, deciding which tools to use for tasks like managing tasks, setting reminders, or running network scans.
- **Vector Database (FAISS):** Embeds and stores conversation history for quick, semantic context retrieval.
- **Persistent Knowledge Base:** Stores user data like preferences, conversations, and tasks to provide continuity across sessions.
- **Web & Voice Interface:** A `Flask` backend with a `HTML/JS` frontend enables interaction via browser or voice.
- **Background Services:** Handles reminders and other scheduled tasks in the background, ensuring they are always active.

---

### 📦 Requirements

* **Python 3.x** 🐍
* API keys for **[Google Gemini](https://aistudio.google.com/apikey)** and **[Groq](https://console.groq.com/keys)**
* (Optional) An **ESP32 Marauder** device for advanced network tools.

---

### 🚀 Setup

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/surensuren1209/NOVA_AI_ChatBot.git](https://github.com/surensuren1209/NOVA_AI_ChatBot.git)
    cd NOVA_AI_ChatBot
    ```

2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Set your API keys:**
    Get your keys from the links above and set them as environment variables.

    **Windows:**
    ```bash
    set GEMINI_API_KEY=your_gemini_api_key
    set GROQ_API_KEY=your_groq_api_key
    ```
    **macOS/Linux:**
    ```bash
    export GEMINI_API_KEY=your_gemini_api_key
    export GROQ_API_KEY=your_groq_api_key
    ```
    > ⚠️ **Important:** Do not hardcode your keys in the code. Use environment variables for security.

---

### ▶️ Run the Backend

You can run NOVA in two different modes.

#### **Standalone Mode (Voice/Text CLI)**
```bash
python nova.py
