# Agents with LangGraph

A modular, agent‑based framework built on **LangChain**, **LangGraph**, and **Groq** that enables you to orchestrate specialized AI agents for various development tasks such as documentation, release‑note generation, issue management, and code review.

---

## 📖 Project Overview

The project defines a **GitHub coordinator agent** that delegates work to four sub‑agents:

| Sub‑agent | Responsibility |
|-----------|----------------|
| `documentation_agent` | Write and maintain project documentation (README, API docs, etc.). |
| `release_notes_agent` | Generate comprehensive release notes from PRs, commits, and issues. |
| `issue_agent` | Search, retrieve, and comment on GitHub issues. |
| `code_review_agent` | Review pull requests, inspect changed files, and provide feedback. |

Each sub‑agent is wrapped as a LangChain tool, allowing the coordinator to invoke them via structured tool calls. The architecture is intentionally extensible – you can add new agents or replace existing ones without touching the coordinator logic.

---

## 🛠️ Installation

### Prerequisites
- Python **3.12+**
- An OpenAI‑compatible Groq API key (set in a `.env` file as `GROQ_API_KEY`).
- A GitHub personal access token with repo permissions (set as `GITHUB_TOKEN`).

### Steps
```bash
# Clone the repository
git clone https://github.com/your‑username/agents-with-langgraph.git
cd agents-with-langgraph

# Create a virtual environment (optional but recommended)
python -m venv .venv
source .venv/bin/activate   # on Windows use `.venv\Scripts\activate`

# Install dependencies
pip install -e .
```

### Environment variables
Create a `sample.env` (or `.env`) file based on the provided template:
```dotenv
GROQ_API_KEY=your-groq-api-key
GITHUB_TOKEN=your-github-token
```

---

## 🚀 Usage Examples

### Running the coordinator
```bash
python -m src.workflow.main
```
The script will start the coordinator agent. You can then issue natural‑language commands, e.g.:

- **Create documentation:**
  ```
  Create a documentation and raise a PR for it.
  ```
- **Generate release notes:**
  ```
  Generate release notes for version 1.2.0.
  ```
- **Manage an issue:**
  ```
  Find all open bugs labeled "high priority".
  ```
- **Review a PR:**
  ```
  Review the latest pull request in the repository.
  ```

Each command is automatically routed to the appropriate sub‑agent.

---

## 🤝 Contributing Guidelines

We welcome contributions! Follow these steps:

1. **Fork the repository** and clone your fork.
2. **Create a feature branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Make your changes** and ensure they adhere to the existing code style.
4. **Run tests** (if any) and linting tools.
5. **Commit** with a clear message.
6. **Push** to your fork and open a Pull Request targeting `main`.

### Code Style
- Use **black** for formatting.
- Follow **PEP 8** conventions.
- Add type hints wherever possible.

### Documentation
- Keep the README up‑to‑date.
- Add docstrings to new functions/classes.
- If you add a new agent, update the "Project Overview" table.

---

## 📄 License

This project is licensed under the **MIT License** – see the [LICENSE](LICENSE) file for details.

---

## ✨ Acknowledgements

- **LangChain** – for the powerful LLM orchestration framework.
- **LangGraph** – for state‑ful agent workflows.
- **Groq** – for fast, cost‑effective LLM inference.
- **PyGithub** – for interacting with the GitHub API.

---

*Happy hacking!*