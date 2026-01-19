# LangGraph Agent ReAct and Gemini with Memory postgresql

A sophisticated AI agent built with LangGraph that implements the ReAct (Reasoning and Acting) pattern, powered by Google's Gemini AI and enhanced with persistent memory storage using PostgreSQL.

## 🚀 Features

- **ReAct Pattern Implementation**: Combines reasoning and acting for intelligent decision-making
- **Gemini AI Integration**: Leverages Google's advanced language model
- **Persistent Memory**: PostgreSQL database with vector similarity search
- **Web Search Capabilities**: Integrated with Tavily for real-time information retrieval

## 🛠️ Installation

### 1. Set up the virtual environment

```bash
uv venv --python 3.11
uv init
```

### 2. Install dependencies

Option A: Using requirements.txt

```bash
# Generate requirements.txt from pyproject.toml
uv pip compile pyproject.toml -o requirements.txt

# Install dependencies from requirements.txt
uv add -r requirements.txt

```

Option B: Direct sync

```bash
uv sync
```

### 3. Run the application

```bash
# Threshold-based similarity search
uv run main.py --similarity-search-type=threshold

# Limit-based similarity search
uv run main.py --similarity-search-type=limit
```

## ⚙️ Configuration

Create a `.env` file in the root directory with the following content:

```env
# Google AI Studio API Key
GOOGLE_API_KEY=your_google_api_key

# Tavily Search API Key
TAVILY_API_KEY=your_tavily_api_key

# PostgreSQL Database Configuration
PSQL_USERNAME="your_username"
PSQL_PASSWORD="your_password"
PSQL_HOST="your_host"
PSQL_PORT="your_port"
PSQL_DATABASE="your_database"
PSQL_SSLMODE="disable"
```

## 📊 Database Setup

### 1. Create a Supabase database

[supabase](https://supabase.com/)

<p align="center">
  <img src="README-images/Supabasedb.png" alt="Step1">
</p>

### 2. Enable the pgvector extension and Create a table for chat history

```bash
-- Enable the pgvector extension to work with embedding vectors
create extension if not exists vector;

-- Create a table chat
create table chat (
  id bigserial PRIMARY KEY,
  role varchar(10),
  message text,
  embedding_vector vector(768)
);
```

<p align="center">
  <img src="README-images/sqleditorSupabase.png" alt="Step1">
</p>

## 📈 API Keys

### 1. Get API key from Google AI Studio


[aistudio.google](https://aistudio.google.com/welcome)

<p align="center">
  <img src="README-images/aistudiogoogleapikey.png" alt="Step1">
</p>

### 2. Get API key from Tavily

[tavily](https://www.tavily.com/)

<p align="center">
  <img src="README-images/tavily.png" alt="Step1">
</p>

## 💬 Usage Example

The agent maintains conversation history and can remember personal information across sessions. Try asking questions that help the agent remember your name or other personal details.

<p align="center">
  <img src="README-images/chatsupabase.png" alt="Chat History in Supabase">
</p>

### Sample Output

<p align="center">
  <img src="README-images/terminalName1.png" alt="Terminal Output Example 1">
</p>

<p align="center">
  <img src="README-images/terminalName2.png" alt="Terminal Output Example 2">
</p>

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Diego Ivan Perea Montealegre**

- GitHub: [@diegoperea20](https://github.com/diegoperea20)

---

Created by [Diego Ivan Perea Montealegre](https://github.com/diegoperea20)
