# AI Software Engineering Agent

An autonomous AI software engineering agent that converts natural language application requirements into complete software projects.

The system uses multiple AI agents to plan, architect, and implement applications automatically. Given a user prompt, the agent analyzes requirements, creates an engineering plan, generates implementation tasks, and writes the required project files using AI-powered coding agents.

---

# Features

- Natural language to application generation
- Multi-agent AI workflow
- Automatic project planning
- Automatic software architecture design
- AI-powered code generation
- File creation and modification through tools
- Existing file analysis before writing code
- Safe project file handling
- Automatic README generation
- Support for multiple generated applications
- LangSmith debugging and tracing support

---

# System Architecture

The project follows a multi-agent software development architecture.

The workflow:

    User Prompt
        |
        v
    Planner Agent
        |
        v
    Architect Agent
        |
        v
    Coder Agent
        |
        v
    Generated Application



---

# AI Agents

## 1. Planner Agent

### Purpose

The Planner Agent converts the user's application idea into a structured software development plan.

### Input

Example:
    Build a colourful modern todo application


### Output

The planner generates:

- Application name
- Application description
- Technology stack
- Required features
- Required files

Example:
    Colourful Todo App

    Technology:
    HTML, CSS, JavaScript

    Files:

    index.html
    style.css
    script.js
    README.md



## Technologies Used

- **Python**  
  Main programming language used to build the AI agent system and backend workflow.

- **LangChain**  
  Framework used for connecting LLMs, managing prompts, structured outputs, and tool integration.

- **LangGraph**  
  Used to create and manage the multi-agent workflow with planner, architect, and coder agents.

- **LangGraph ReAct Agent**  
  Used to create an autonomous coding agent that can reason and use tools like reading and writing files.

- **Groq**  
  LLM inference platform used with the `llama-3.3-70b-versatile` model for fast AI responses.

- **Pydantic**  
  Used for defining structured schemas and validating communication between different agents.

- **LangSmith**  
  Used for tracing, debugging, and monitoring LangGraph agent executions.

- **python-dotenv**  
  Used for loading environment variables such as API keys securely.

- **Argparse**  
  Used for creating command-line arguments to control application execution.

- **Custom LangChain Tools**  
  Includes file management tools like `read_file`, `write_file`, `list_files`, and `get_current_directory` for agent interaction with the project files.

- **Subprocess**  
  Used for executing system commands and supporting project build/run operations.

- **JSON / File System Handling**  
  Used for managing generated project files, configurations, and application structure.





---

# Installation

Clone the repository:

```bash
git clone <repository-url>

pip install -r requirements.txt

.env
GROQ_API_KEY=your_key

LANGCHAIN_API_KEY=your_key

LANGCHAIN_TRACING_V2=true

Start the application:
    python main.py