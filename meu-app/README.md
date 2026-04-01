## 🚀 Objective
This project defines a "Hard" DevOps/Software Engineering task for the Terminal Bench 2.0 framework. The goal is to create an environment where an AI agent interacts with the terminal to debug and resolve a `Segmentation Fault` occurring in a Python application

## 🛠️  Environment Setup (for running the task framework)

To run and validate this task, you will need:
- Docker installed and running.
- **UV Python Package Manager:**
  ```bash
  curl -LsSf https://astral.sh/uv/install.sh | sh
  ```
- **Python Virtual Environment:**
  ```bash
  uv venv --python 3.12
  source .venv/bin/activate
  ```
- **Harbor CLI:**
  ```bash
  uv tool install harbor
  ```
- **Groq API Key:** Create an account at `console.groq.com` and configure `GROQ_API_KEY` in your environment. This is used by the AI agent to test your task.

## Warning: Before execute program please enter api key grok in .env into variable GROQ_API_KEY=""


## 📝 Task Structure

This repository follows the Terminal Bench 2.0 task structure:

```cd meu-app```

```
meu-app/
├── task.toml           # Global task configurations (Python version, etc.)
├── instruction.md      # The prompt/instruction for the AI agent (the "Support Ticket")
├── environment/        # The Docker environment where the error occurs
│   ├── Dockerfile      # Configures the OS and intentionally breaks the lib
│   ├── app.py          # The Python code that triggers the SegFault
│   └── requirements.txt # Requirements
│   
│   
├── solution/           # The "Golden Solution"
│   └── solve.sh        # A script written by a human that perfectly fixes the problem
└── tests/              # The validation logic
    ├── test_outputs.py # Pytest script to validate if worker.py runs successfully
    └── test.sh         # (Framework internal script, do not modify)
```


## 📤 Submission Flow

1.  **Validate via Oracle:**
    ```bash
    harbor run -p "./meu-app" -a oracle
    ```
    This command tests the human solution (`solve.sh`) against the provided tests (`test_outputs.py`). It should pass.


2.  **Validate via AI:**
    ```bash
    harbor run -p "./meu-app" -m groq/moonshotai/kimi-k2-instruct-0905 -k 10
    ```
    This runs the task with the specified AI model for 10 attempts.

