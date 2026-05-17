# Masgent Project Architecture

## Overview

Masgent is a materials-science-oriented Python CLI application with an optional AI chat entrypoint. Its core value is not a generic agent framework, but a domain tool layer that wraps materials simulation workflows, VASP preparation/analysis, machine-learning-potential simulations, and lightweight machine learning utilities behind interactive CLI flows and LLM tool-calling.

In one sentence:

> Masgent = CLI/AI entrypoints + workflow orchestration + materials-science tool wrappers + scientific Python ecosystem.

## High-Level Architecture

```mermaid
flowchart TB
    U[User]

    subgraph Entry["Entry Layer"]
        CLI["CLI Entry<br/>src/masgent/cli.py"]
        AI["AI Entry<br/>src/masgent/ai_mode/ai_backend.py"]
    end

    subgraph Orchestration["Orchestration Layer"]
        MENUS["Menu Definitions<br/>src/masgent/cli_mode/cli_entries.py"]
        COMMANDS["Command Dispatcher<br/>src/masgent/cli_mode/cli_run.py"]
        PROMPT["System Prompt<br/>src/masgent/ai_mode/system_prompt.txt"]
    end

    subgraph Domain["Domain Tool Layer"]
        TOOLS["Tool Functions<br/>src/masgent/utils/tools.py"]
        SCHEMAS["Input Validation<br/>src/masgent/utils/schemas.py"]
        UTILS["Common Utilities<br/>src/masgent/utils/utils.py"]
        IFACE["Interface Builder<br/>src/masgent/utils/interface_maker.py"]
        CVAE["CVAE Augmentation<br/>src/masgent/utils/ml_cvae.py"]
        MLD["ML Model Design<br/>src/masgent/utils/ml_nn_design.py"]
        MLT["ML Model Train<br/>src/masgent/utils/ml_nn_train.py"]
        RES["Built-in Resources<br/>src/masgent/res/*.pkl"]
    end

    subgraph External["External Scientific Stack"]
        PMG["pymatgen"]
        ASE["ASE"]
        MP["Materials Project API"]
        ICET["icet"]
        MLP["SevenNet / CHGNet / Orb-v3 / MatterSim"]
        SK["scikit-learn"]
        TORCH["PyTorch"]
        OPTUNA["Optuna"]
        LLM["LLM Providers"]
    end

    subgraph Runtime["Runtime Output"]
        RUNS["masgent_projects/runs_*"]
        FILES["POSCAR / INCAR / KPOINTS / POTCAR / logs / csv / png / html"]
    end

    U --> CLI
    U --> AI

    CLI --> MENUS
    MENUS --> COMMANDS
    COMMANDS --> TOOLS

    AI --> PROMPT
    AI --> TOOLS
    AI --> LLM

    TOOLS --> SCHEMAS
    TOOLS --> UTILS
    TOOLS --> IFACE
    TOOLS --> CVAE
    TOOLS --> MLD
    TOOLS --> MLT
    TOOLS --> RES

    TOOLS --> PMG
    TOOLS --> ASE
    TOOLS --> MP
    TOOLS --> ICET
    TOOLS --> MLP
    TOOLS --> SK
    TOOLS --> TORCH
    TOOLS --> OPTUNA

    COMMANDS --> RUNS
    TOOLS --> RUNS
    RUNS --> FILES
```

## Module Diagram

```mermaid
flowchart LR
    subgraph masgent["src/masgent"]
        A["__init__.py"]

        subgraph cli_mode["cli_mode"]
            B["cli.py"]
            C["cli_entries.py"]
            D["cli_run.py"]
        end

        subgraph ai_mode["ai_mode"]
            E["ai_backend.py"]
            F["system_prompt.txt"]
        end

        subgraph utils["utils"]
            G["tools.py"]
            H["schemas.py"]
            I["utils.py"]
            J["interface_maker.py"]
            K["ml_cvae.py"]
            L["ml_nn_design.py"]
            M["ml_nn_train.py"]
        end

        subgraph res["res"]
            N["pretrained *.pkl"]
        end
    end

    B --> C
    B --> D
    C --> D
    D --> G
    D --> H
    D --> I

    E --> F
    E --> G
    E --> I

    G --> H
    G --> I
    G --> J
    G --> K
    G --> L
    G --> M
    G --> N
```

## Call Graph

### CLI Path

```mermaid
sequenceDiagram
    participant User
    participant CLI as cli.py
    participant Entries as cli_entries.py
    participant Run as cli_run.py
    participant Tools as tools.py
    participant Schemas as schemas.py
    participant Utils as utils.py
    participant Ext as Scientific Libraries
    participant Files as Session Files

    User->>CLI: launch masgent
    CLI->>Utils: start_new_session()
    CLI->>Entries: show top-level menu
    User->>Entries: select feature
    Entries->>Run: run_command(code)

    Run->>Run: collect user parameters
    Run->>Schemas: validate inputs
    Run->>Tools: execute domain tool

    Tools->>Schemas: validate again
    Tools->>Utils: helper logic / script generation / plotting
    Tools->>Ext: call pymatgen / ASE / MP / MLP / sklearn / torch
    Tools->>Files: write outputs into runs directory

    Tools-->>Run: return status + paths + metrics
    Run-->>User: print result
```

### AI Path

```mermaid
sequenceDiagram
    participant User
    participant AI as ai_backend.py
    participant Prompt as system_prompt.txt
    participant LLM as LLM Provider
    participant Tools as tools.py
    participant Files as Session Files

    User->>AI: natural language request
    AI->>Prompt: load system prompt
    AI->>LLM: build pydantic_ai Agent
    AI->>LLM: register tool functions
    LLM->>Tools: choose and call tools
    Tools->>Files: read/write run artifacts
    Tools-->>LLM: structured results
    LLM-->>AI: natural language response
    AI-->>User: answer
```

## Core Modules

### Entry Layer

- `src/masgent/cli.py`
  - Main package entrypoint
  - Starts a session directory
  - Shows top-level interactive menu
  - Routes to CLI branches or AI mode

- `src/masgent/ai_mode/ai_backend.py`
  - AI chat mode entry
  - Selects LLM provider
  - Builds `pydantic_ai.Agent`
  - Registers tool functions from `tools.py`
  - Maintains conversation history and streaming output

### Orchestration Layer

- `src/masgent/cli_mode/cli_entries.py`
  - Defines menu hierarchy only
  - No heavy domain logic

- `src/masgent/cli_mode/cli_run.py`
  - Main CLI controller
  - Collects parameters
  - Validates user choices
  - Calls domain functions in `tools.py`
  - Prints results back to terminal

### Domain Tool Layer

- `src/masgent/utils/tools.py`
  - The real core of the project
  - Contains:
    - structure generation/manipulation
    - VASP input generation
    - VASP workflow preparation
    - VASP output analysis
    - MLP simulations
    - lightweight ML workflows

- `src/masgent/utils/schemas.py`
  - Pydantic-based input validation
  - Validates file existence, chemical formulas, element names, CSVs, model files, and task-specific arguments

- `src/masgent/utils/utils.py`
  - Session management
  - script generation
  - plotting helpers
  - EOS fitting
  - deformation matrices
  - structure visualization HTML generation
  - API key prompting and persistence

### Specialized Submodules

- `src/masgent/utils/interface_maker.py`
  - Surface/interface lattice matching and interface generation

- `src/masgent/utils/ml_cvae.py`
  - CVAE-based small-data augmentation

- `src/masgent/utils/ml_nn_design.py`
  - Optuna-based model architecture and hyperparameter search

- `src/masgent/utils/ml_nn_train.py`
  - Training, validation, evaluation, and artifact generation

- `src/masgent/res/*.pkl`
  - Built-in pretrained models and scalers used by alloy-specific prediction tools

## Runtime Model

Masgent is a file-workspace-driven application.

When it starts, it creates a run directory like:

```text
masgent_projects/runs_<timestamp>/
```

That directory becomes the working session root. Generated artifacts typically include:

- `POSCAR`
- `INCAR`
- `KPOINTS`
- `POTCAR`
- `submit.sh` or `RUN_ME.sh`
- `vasp_inputs/...`
- workflow directories for EOS / AIMD / NEB / convergence tests
- analysis `.csv`, `.png`, `.txt`
- AI conversation history

## Quality Assessment

Overall, the project quality is:

- **Strong as a research-oriented tool package**
- **Moderate as a maintainable software system**
- **Weak-to-moderate as an industrial-grade engineered product**

### Strengths

- Clear domain focus: materials simulation workflows
- Real implementation depth, not just a thin demo shell
- Good coverage of common materials tasks:
  - structure operations
  - VASP input preparation
  - workflow generation
  - output analysis
  - MLP simulation
  - simple ML modeling
- Good leverage of established libraries like `pymatgen`, `ASE`, `icet`, and MLP packages
- Session-based output structure is practical for researchers
- AI mode is sensibly implemented as a tool-calling wrapper rather than pretending to be a full autonomous system

### Weaknesses

- Core logic is highly concentrated in `src/masgent/utils/tools.py`
  - this creates a large maintenance surface
  - testing and refactoring are harder
- Very limited visible engineering scaffolding
  - no `tests/` directory
  - no obvious CI
  - no strong separation between service/domain/infrastructure layers
- CLI flows are tightly coupled to terminal interaction
  - harder to reuse as an API/library
- Some code reflects research-script style rather than production design
  - large functions
  - direct file IO everywhere
  - broad responsibility per module
- Quality depends heavily on third-party scientific libraries and user environment setup

### Practical Judgment

If your question is “is this project real and useful?”:

- **Yes, definitely**

If your question is “is this a polished, long-term maintainable software product?”:

- **Not yet**

If your question is “is this a credible research software/tooling project?”:

- **Yes, quite credible**

## How To Run

### 1. Environment Requirements

- Python `>=3.11, <3.14`

### 2. Install

From the project root:

```bash
pip install -U .
```

Or, if you want the published package instead of the local checkout:

```bash
pip install -U masgent
```

### 3. Start the CLI

After install:

```bash
masgent
```

This launches the interactive menu.

### 4. Optional Keys / External Setup

Depending on what you do, you may need:

- `MP_API_KEY` for Materials Project structure retrieval
- LLM provider API keys if you use AI mode with external providers
- local `POTCAR` setup for pymatgen/VASP input generation

Typical environment file:

```env
MP_API_KEY=...
OPENAI_API_KEY=...
ANTHROPIC_API_KEY=...
GOOGLE_API_KEY=...
GROK_API_KEY=...
DEEPSEEK_API_KEY=...
DASHSCOPE_API_KEY=...
```

### 5. What Happens At Runtime

On startup, Masgent creates:

```text
masgent_projects/runs_<timestamp>/
```

All generated outputs go there.

### 6. Typical First Run

Recommended path:

1. Start `masgent`
2. Enter `1. Density Functional Theory (DFT) Simulations`
3. Choose `1.1 Structure Preparation & Manipulation`
4. Try `Generate POSCAR from chemical formula`
5. Then move to `1.2 VASP Input File Preparation`

### 7. Notes About Heavy Dependencies

Some features may be expensive or environment-sensitive:

- MLP simulation packages can be heavy to install
- VASP-related tasks may require proper local scientific environment setup
- AI mode depends on external providers unless using the bundled Masgent provider

## Recommended Next Steps

If you want to keep working on this codebase seriously, the most valuable improvements would be:

1. split `tools.py` into domain-focused modules
2. add automated tests for schemas and tool functions
3. separate CLI concerns from reusable service logic
4. add CI for install/import/smoke validation
5. define clearer error-handling and artifact conventions
