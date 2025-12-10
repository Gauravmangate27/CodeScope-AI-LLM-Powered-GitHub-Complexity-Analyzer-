# CodeScope AI – LLM-Powered GitHub Complexity Analyzer

CodeScope AI is an LLM-powered tool that automatically analyzes GitHub repositories and assigns a human-readable **complexity score** with explanations at file and module level. It uses OpenAI GPT models with LangChain to understand code structure, perform token-aware chunking, and generate actionable insights for maintainability and onboarding.[web:186][web:197]

---

## 🔍 Key Features

- **LLM-based complexity scoring**  
  - Uses a prompt-engineered rubric to rate complexity for each file/module (e.g., Low / Medium / High) based on size, structure, coupling, and code patterns.[web:182][web:199]

- **Token-aware code chunking**  
  - Splits repositories into semantically meaningful chunks (functions, classes, modules) instead of naive fixed-size splits to stay within LLM token limits while preserving context.[web:186][web:41]

- **Repository-wide summary**  
  - Generates an overall complexity report with hotspots, potential refactoring candidates, and quick insights for new contributors.

- **CLI + API support**  
  - Command-line interface to analyze any public GitHub repo URL.  
  - Optional REST API endpoint to integrate with dashboards or CI.

---

## 🧱 Architecture Overview

1. **Repository ingestion**
   - Clone the target GitHub repository locally using `git` given a repo URL.  
   - Walk the directory tree, filter relevant source files (e.g., `.py`, `.js`, `.ts`, `.cpp`), and ignore vendor/build folders.[web:196]

2. **Code parsing & chunking**
   - Parse each source file and break it into logical units (functions, classes, modules) using language-aware splitting where possible.  
   - Estimate tokens to ensure each chunk stays within the LLM context window.[web:186]

3. **Complexity analysis with LLM**
   - For each chunk, build a structured prompt containing:
     - File path and brief context.  
     - The code snippet.  
     - A scoring rubric (e.g., 1–5 or Low/Med/High) considering readability, nesting, length, coupling, and patterns.  
   - Call the LLM and capture:
     - A numeric/label complexity score.  
     - A short explanation (why it’s complex / simple, potential issues).[web:182][web:190]

4. **Aggregation & report generation**
   - Aggregate chunk-level scores into:
     - File-level complexity scores.  
     - Module / directory-level summaries.  
     - Overall repository complexity index.  
   - Generate a final markdown/JSON report with:
     - Top N most complex files.  
     - Suggested refactoring targets.  
     - High-level summary for onboarding.

5. **Output modes**
   - **CLI:** print summary to console and save detailed report as `codescope_report.json` and `codescope_report.md`.  
   - **API:** optional `/analyze` endpoint that accepts a GitHub URL and returns the generated report.

---

## 🧰 Tech Stack

- **LLM & Orchestration:** OpenAI GPT models, LangChain[web:41][web:191]  
- **Language:** Python  
- **Repo access:** Git CLI / `GitPython`  
- **CLI / API:** Click or argparse for CLI, FastAPI/Flask for API  
- **Storage (optional):** SQLite / JSON files for caching results

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10+  
- `git` installed and accessible in your PATH  
  

### Installation

