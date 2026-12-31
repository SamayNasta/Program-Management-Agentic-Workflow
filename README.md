# AI-Powered Agentic Workflow for Project Management

A reusable library of LLM agents and a multi-agent workflow that turns a product specification into user stories, product features, and engineering tasks. The pilot use case is an "Email Router" product for a fictional company, InnovateNext Solutions, whose technical project managers need a consistent, scalable way to convert product ideas into development plans.

## Overview

The project has two parts:

1. **Phase 1: Agentic toolkit.** A Python package (`workflow_agents`) with seven agent classes, each with its own test script.
2. **Phase 2: Project management workflow.** A script (`agentic_workflow.py`) that combines several of those agents to produce a complete project plan from `Product-Spec-Email-Router.txt`.

## Phase 1: The agent library

All agents live in `starter/phase_1/workflow_agents/base_agents.py`.

| Agent | Purpose |
|---|---|
| `DirectPromptAgent` | Sends a prompt straight to the LLM with no added context |
| `AugmentedPromptAgent` | Responds in the voice of a given persona |
| `KnowledgeAugmentedPromptAgent` | Answers using a persona plus a supplied knowledge base, rather than the model's general knowledge |
| `RAGKnowledgePromptAgent` | Chunks a document, embeds the chunks, and retrieves the most similar chunk for a prompt (retrieval-augmented generation) |
| `EvaluationAgent` | Checks a worker agent's answer against criteria and sends corrective feedback until the answer passes or a maximum number of iterations is reached |
| `RoutingAgent` | Compares a prompt to agent descriptions using embeddings and routes it to the best-matching agent |
| `ActionPlanningAgent` | Breaks a high-level goal into an ordered list of steps |

Each agent has a standalone test script in `starter/phase_1/`, such as `direct_prompt_agent.py` and `routing_agent.py`.

## Phase 2: The workflow

`starter/phase_2/agentic_workflow.py` runs the following pipeline:

1. The **ActionPlanningAgent** splits the request ("What would the full project plan be for this product?") into steps.
2. The **RoutingAgent** sends each step to the right team.
3. Each team pairs a worker with an evaluator:

| Team | Worker (`KnowledgeAugmentedPromptAgent`) | Evaluator (`EvaluationAgent`) checks that... |
|---|---|---|
| Product Manager | Writes user stories from the product spec | Stories follow "As a [user], I want [action] so that [benefit]" |
| Program Manager | Groups stories into product features | Features include name, description, key functionality, and user benefit |
| Development Engineer | Defines engineering tasks | Tasks include ID, title, related story, description, acceptance criteria, estimated effort, and dependencies |

4. The workflow prints the final plan: user stories, product features, and engineering tasks.

`agentic_workflow_output.txt` contains the output of a full run.

## Repository structure

```
project_overview.md               Project brief
requirements.txt                  Python dependencies
starter/
  phase_1/                        Agent library and per-agent test scripts
    workflow_agents/base_agents.py
  phase_2/                        Workflow script, product spec, and sample output
    agentic_workflow.py
    Product-Spec-Email-Router.txt
    agentic_workflow_output.txt
    workflow_agents/base_agents.py
```

## Running the project

1. Install the dependencies:
   ```
   pip install -r requirements.txt
   ```
2. Create a `.env` file in the folder you run from, containing:
   ```
   OPENAI_API_KEY=your-key-here
   ```
   `.env` files are listed in `.gitignore` and are not part of this repository.
3. Run an agent test or the full workflow:
   ```
   cd starter/phase_1
   python direct_prompt_agent.py

   cd ../phase_2
   python agentic_workflow.py
   ```

## Tech stack

Python, OpenAI API (chat completions and embeddings), pandas, python-dotenv
