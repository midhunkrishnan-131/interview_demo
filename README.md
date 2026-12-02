# Day 1 Interview Demo

A foundational Python project setup demonstration illustrating virtual environment isolation, dependency pinning, `.gitignore` hygiene, and clean initial Git workflow.

## Contents

```text
day1-interview-demo/
├── .gitignore            # Excludes machine-specific venv/ and cache files
├── requirements.txt      # Pinned dependencies (requests==2.32.5, rich==14.1.0)
├── setup_commands.txt    # PowerShell commands for venv setup & path checks
├── interview_answer.txt  # Concise interview explanation of venv & Git workflow
└── README.md             # Project setup notes
```

## Setup (Windows PowerShell)

```powershell
cd day1-interview-demo
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Verify environment isolation by comparing `where python` and `python -m pip --version` before and after activating `venv`.

See [`day1-interview-demo/setup_commands.txt`](day1-interview-demo/setup_commands.txt) and [`day1-interview-demo/interview_answer.txt`](day1-interview-demo/interview_answer.txt) for details.
