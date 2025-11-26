# Multi-Agent Project Using Gemini ADK

## Prerequisites

- Python 3.12+ (see `pyproject.toml` for version)
- [uv](https://docs.astral.sh/uv/) (a fast Python package and project manager)
- `.env` in project root:  
  ```
  GOOGLE_API_KEY="Your-Api-Key"
  ```

## Setup and Dependency Management (using `uv`)

1. **Install `uv` if needed:**
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```
2. **(If starting a new project)**
   ```bash
   uv init
   # Answer prompts to set up your Python project (creates pyproject.toml)
   ```
3. **Add dependencies:**
   For example, to add the Google ADK:
   ```bash
   uv add google-adk ipykernel
   # Repeat for any additional dependencies
   ```
   This will update your `pyproject.toml` and create a `uv.lock` file.
4. **Install all dependencies:**
   ```bash
   uv pip install -r pyproject.toml
   ```
   Or for a fresh environment:
   ```bash
   uv venv
   uv pip install -r pyproject.toml
   ```
5. **Check lockfile:**
   The `uv.lock` file ensures reproducible installations for all users.

## Project Structure

- **1_simple_test_agent.ipynb**: Basic single-agent use.
- **2_multi_agent_project.ipynb**: Chained/multi-agent research and summarization.
- **3_parallel_agents.ipynb**: Runs several agents in parallel, then aggregates.
- **sample-agent/**: Minimal agent code (via `adk create`).

---

## Running Example Notebooks

You can run any notebook after dependency setup:

```bash
uv pip install -r pyproject.toml  # if not already done
 1_simple_test_agent.ipynb
# or for the others:
2_multi_agent_project.ipynb
 3_parallel_agents.ipynb
```

---

## About the Agents & ADK

- **Agent**: Large Language Model powered logic unit.
- **SequentialAgent**: Executes sub-agents/tools in order.
- **ParallelAgent**: Runs sub-agents/tools in parallel.
- **AggregatorAgent**: Aggregates and synthesizes multi-agent output.
- **Specialist Agents**: Topical research (e.g., Tech, Finance, Health)

Full details are in code comments in each notebook.

---

## Using the ADK Web UI

To quickly scaffold a new agent project:

```bash
adk create sample-agent --model gemini-2.5-flash-lite --api_key $GOOGLE_API_KEY
```
This will generate starter code under `sample-agent/`.

For advanced workflows, see the relevant notebook sections on web UI integration.

---

## Version control / GitHub

Standard git workflow, e.g.:
```bash
git add .
git commit -m "Update project: correct uv, ADK, and notebook instructions"
git push -u origin master  # or main
```
---
