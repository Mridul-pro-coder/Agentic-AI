# Agentic-AI
# 🎥 YouTube Analyzer

An AI-powered YouTube analysis application that extracts meaningful insights from YouTube videos using Large Language Models (LLMs). Simply paste a YouTube video URL, and the application analyzes the transcript to generate summaries, key insights, and answers your questions about the video's content.

---

# ✨ Features

- 📺 Analyze any public YouTube video
- 📝 AI-generated video summaries
- 🎯 Key takeaways
- ❓ Ask questions about the video
- 🔍 Semantic search using RAG
- ⚡ Fast transcript processing
- 🤖 Powered by Google Gemini
- 💬 Interactive chat interface
- 📚 Context-aware responses

---

# 🛠️ Tech Stack

### Framework
- Streamlit

### Backend
- Python

### AI Framework
- Agno

### LLM
- Google Gemini

### Vector Database
- FAISS

### Embedding Model
- Google Embeddings

### Other Libraries
- youtube-transcript-api
- python-dotenv

---

# ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/youtube-analyzer.git

cd youtube-analyzer
```

---

### 2. Create a virtual environment

#### Windows

```bash
python -m venv venv

venv\Scripts\activate
```

#### macOS/Linux

```bash
python3 -m venv venv

source venv/bin/activate
```

---

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

### 4. Configure Environment Variables

Create a `.env` file in the project root.

```env
GOOGLE_API_KEY=YOUR_API_KEY
```

---

### 5. Run the application

```bash
streamlit run app.py
```

---

# 🚀 How It Works

1. Enter a YouTube video URL.
2. The transcript is extracted.
3. The transcript is converted into embeddings.
4. Embeddings are stored in a FAISS vector database.
5. Relevant context is retrieved using semantic search.
6. Gemini generates accurate, context-aware responses using Retrieval-Augmented Generation (RAG).

---

# 📦 Requirements

- Python 3.10+
- Google Gemini API Key
- Internet connection

---

# 🔮 Future Improvements

- Playlist analysis
- Channel analytics
- Multi-language support
- Export chat as PDF
- Conversation history
- Multiple LLM provider support
- Streaming AI responses
- Authentication and user accounts

---

# 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a Pull Request.

---

# 📄 License

This project is licensed under the MIT License.

---

# ⭐ Support

If you found this project helpful, consider giving it a **Star ⭐** on GitHub.
