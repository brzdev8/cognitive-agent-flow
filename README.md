# cognitive-agent-flow

A unified framework for designing and testing complex AI agent workflows.

`cognitive-agent-flow` provides a comprehensive toolkit for engineers and data scientists to design, orchestrate, and evaluate sophisticated AI agent workflows. It unifies the entire cycle, from data ingestion and model configuration to suggestion evaluation and intricate system interaction testing.

This framework allows users to define complex agent logic using graph structures, manage metadata, control model dependencies, and establish robust communication links for querying external systems.

## ✨ Features

*   **Workflow Design & Orchestration:** Use the core prompt graph engine to design complex agent execution paths.
*   **Data & Metadata Management:** Robust handling of structured data definitions and argument definitions for pipeline configuration.
*   **Suggestion Evaluation:** An integrated system for evaluating potential agent suggestions against defined criteria.
*   **Model Configurability:** Direct management and configuration of underlying LLMs and model parameters through unified configuration files.
*   **System Interaction:** Advanced capabilities for interacting with external APIs and services (e.g., GitHub fetching, provider integration).
*   **Network Communication:** Built-in mechanisms for real-time and asynchronous communication via WebSocket ASGI protocols.
*   **Testing Suite:** Extensive unit and integration testing to ensure the fidelity and correctness of agent behaviors and pipeline steps.
*   **Visualization & Demos:** Tools for previewing outputs and visualizing the flow and results.

## 🛠 Setup and Installation

To set up the `cognitive-agent-flow` environment, follow these steps.

### Prerequisites

*   Python 3.x
*   Docker (for containerized environments)

### Installation

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/brzdev8/cognitive-agent-flow.git
    cd cognitive-agent-flow
    ```

2.  **Environment Setup (Suggested):**
    Given the structure, defining dependencies via `requirements.txt` (if present) or `package.json` will dictate the local environment setup.

3.  **Run Locally (using Docker):**
    The framework is containerized for streamlined deployment and consistent execution:
    ```bash
    docker build -t cognitive-agent-flow .
    docker run -it --rm cognitive-agent-flow
    ```

## 🧭 Getting Started

### Workflow Definition

Workflows are primarily defined using configuration files:
*   **`specification.json`**: Defines the overall structure and metadata of the agent workflow.
*   **`model_config.py`**: Manages the selection and configuration of large language models utilized in the flow.
*   **`ingestion_pipeline_configuration.py`**: Handles settings related to data ingestion endpoints and processes.

### Core Architecture

The application architecture centers around the core logic modules:
*   **`src/core/prompt_graph_engine.py`**: Handles the dynamic mapping and execution flow of the prompt graph definition.
*   **`src/core/suggestion_evaluator.py`**: Contains the logic for critically evaluating AI suggestions against business or system constraints.
*   **`src/network/github_fetcher.py`**: Utility for interacting with external systems via Git operations, facilitating system interaction.

### Testing

The project includes detailed tests to ensure full functional coverage, including interaction testing, suggestion evaluation tests, and system flow tests. Ensure all tests pass before deploying new agent modifications.