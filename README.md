# Multi-Agent AI Developer System

An autonomous Python software development workflow built with **LangChain** (`create_agent` and `@tool`), **Mistral AI** (`mistral-medium-latest`), and **Python `subprocess` execution**. A **Team Lead Agent** coordinates specialized **Planner**, **Coder**, and **Tester** agents wrapped as LangChain tools to break down tasks, write Python code, generate test cases, and execute code to verify results.


<img width="2816" height="1536" alt="AI_Developer_Multi_Agent Architecture Diagram" src="https://github.com/user-attachments/assets/a1623ab2-6a22-4112-bba0-65b301893c8b" />


---

## Overview

Instead of relying on a single prompt to plan, implement, and test software at once, this project separates responsibilities across four agents:

1. **Team Lead Agent:** Acts as the orchestrator using `planner_tool`, `coder_tool`, and `tester_tool` to move a user request from problem breakdown to tested code and a final summary.
2. **Planner Agent:** Operates from a software architect perspective to decompose problem statements into clear, manageable steps.
3. **Coder Agent:** Operates from a software developer perspective to write well-commented, documented Python code with attention to edge cases and error handling.
4. **Tester Agent:** Operates from a software tester perspective to design test cases covering normal and edge scenarios and execute Python code via `execute_code`.

---

## Architecture

```mermaid
flowchart TD
    User["User Request<br/>(e.g., Write a function to find a factorial of a number)"] --> TeamLead["Team Lead Agent<br/>(create_agent · mistral-medium-latest)"]

    TeamLead -->|"planner_tool(problem_statement)"| Planner["Planner Agent<br/>(Software Architect)"]
    TeamLead -->|"coder_tool(task)"| Coder["Coder Agent<br/>(Software Developer)"]
    TeamLead -->|"tester_tool(code)"| Tester["Tester Agent<br/>(Software Tester)"]

    Tester -->|"execute_code(code)"| Subprocess["Python Subprocess<br/>(sys.executable -c, timeout=30s)"]
    Subprocess -->|"stdout, stderr, returncode"| Tester

    Planner -->|"Task breakdown & plan"| TeamLead
    Coder -->|"Python code implementation"| TeamLead
    Tester -->|"Test cases & execution output"| TeamLead

    TeamLead --> Output["Final Response"]
