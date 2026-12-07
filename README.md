# TaskBot – AI-Powered Task Management Assistant

TaskBot is an AI-powered task management chatbot built using Python, LangChain, LangGraph, Groq LLM, SQLite, and Streamlit. It allows users to manage their daily tasks through natural language conversations without manually writing SQL queries.

## Features

- AI-powered conversational task management.
- Create new tasks with titles and descriptions.
- View and retrieve existing tasks.
- Update task status (Pending, In Progress, Completed).
- Delete tasks using task ID or title.
- SQLite database integration for persistent storage.
- LangChain SQL Database Toolkit for database operations.
- LangGraph InMemorySaver for conversation state management.
- Interactive chat interface using Streamlit.

## Tech Stack

- **Language:** Python
- **LLM:** GPT-OSS-20B via Groq
- **Framework:** LangChain
- **Agent Framework:** LangGraph
- **Database:** SQLite
- **UI:** Streamlit
- **Environment Management:** python-dotenv

## Project Architecture

```text
User
  |
  v
Streamlit Chat Interface
  |
  v
LangChain AI Agent
  |
  v
Groq LLM (GPT-OSS-20B)
  |
  v
SQL Database Toolkit
  |
  v
SQLite Database
  |
  v
Tasks Table
```

## Project Structure

```text
TaskBot/
│
├── app.py
├── my_tasks.db
├── .env
├── .gitignore
├── requirements.txt
└── README.md
```

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/TaskBot.git
cd TaskBot
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Mac/Linux:**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory and add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key
```

Get your API key from [Groq Console](https://console.groq.com/).

### 5. Run the Application

```bash
streamlit run app.py
```

The application will open in your default web browser.

## Example Prompts

Interact with TaskBot using natural language:

| Prompt | Operation |
|---|---|
| Add a task to complete my DSA assignment | CREATE |
| Show me all my tasks | READ |
| Show pending tasks | READ |
| Mark task 2 as completed | UPDATE |
| Change task 1 status to in progress | UPDATE |
| Delete task 3 | DELETE |

## Database Schema

**Table Name:** `tasks`

| Column | Data Type | Description |
|---|---|---|
| id | INTEGER | Primary key, auto-increment |
| title | TEXT | Task title |
| description | TEXT | Task description |
| status | TEXT | Task status |
| created_at | TIMESTAMP | Task creation timestamp |

### Task Status

- `pending` – Task has not been started.
- `in_progress` – Task is currently being worked on.
- `completed` – Task has been completed.

## Key Components

**1. LangChain Agent**

Uses `create_agent()` to create an AI agent capable of understanding user instructions and interacting with database tools.

**2. Groq LLM**

Uses GPT-OSS-20B through Groq for natural language understanding and intelligent task execution.

**3. SQL Database Toolkit**

Provides tools for inspecting the database schema, executing SQL queries, and managing tasks.

**4. SQLite Database**

Stores task information locally in `my_tasks.db`.

**5. LangGraph Memory**

Uses `InMemorySaver` to maintain agent conversation state through a configurable thread ID.

**6. Streamlit UI**

Provides an interactive chatbot interface using Streamlit chat components.

## Future Enhancements

- Add task deadlines and reminders.
- Implement task priority levels.
- Add user authentication.
- Build a task analytics dashboard.
- Implement task search and filtering.
- Add persistent conversation history.
- Deploy the application online.

## Security

- Store API keys securely using environment variables.
- Never upload `.env` files to GitHub.
- Validate SQL queries before execution.
- Restrict destructive database operations in production.

## Author

**Anand Chapke**

GitHub: https://github.com/anand749

---

**Built with Python, LangChain, LangGraph, Groq, SQLite, and Streamlit.**
