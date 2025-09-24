# paper_2509_13351
https://arxiv.org/pdf/2509.13351 implemenation

# PDDL-INSTRUCT Implementation

This project implements the PDDL-INSTRUCT algorithm described in the paper "PDDL-INSTRUCT: A Logical Chain-of-Thought Approach for Instruction-Tuned LLMs in Symbolic Planning".

## Overview

PDDL-INSTRUCT combines Large Language Models (LLMs) with symbolic planning to create a neuro-symbolic system that performs logical reasoning with high precision. The system uses:
1. PDDL parser to interpret domain and problem files
2. WorldState manager for deterministic state transitions
3. LLM engine for logical chain-of-thought reasoning
4. Verification and planning components that integrate these elements

## Project Structure

```
.
├── main.py                 # Main execution script
├── requirements.txt        # Dependencies
├── tests/                  # Test files directory
│   ├── test_components.py  # Component tests
│   ├── test_unit.py        # Unit tests
│   ├── test_integration.py # Integration tests
│   ├── run_tests.py        # Test runner
│   └── TEST_MANUAL.md      # Test manual (this file)
├── README.md               # This file
├── pddl/                   # PDDL files directory
│   └── blocksworld/
│       ├── domain.pddl     # PDDL domain definition
│       └── problem.pddl    # PDDL problem definition
├── pddl_parser.py          # PDDL parsing component
├── world_state.py          # World state management component
├── llm_engine.py           # LLM integration component
└── pddl_instruct_planner.py # Main PDDL-INSTRUCT planner
```

## Installation

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Make sure you have sufficient GPU memory for the LLM (recommended: 16GB+ for zephyr-7b-beta)

## Usage

Run the planner with:
```bash
python main.py
```

The system will:
1. Parse the PDDL domain and problem files
2. Initialize the LLM engine
3. Generate a plan using the PDDL-INSTRUCT approach with self-correction

## Testing

Run all tests with:
```bash
python tests/run_tests.py
```

Or run individual test suites:
```bash
python tests/test_components.py    # Component verification
python tests/test_unit.py          # Unit tests for individual components
python tests/test_integration.py   # Integration tests
```

## Test Manual

For detailed information about testing, see [TEST_MANUAL.md](tests/TEST_MANUAL.md)

## Key Features

- **Logical Chain-of-Thought (LCoT)**: LLM generates structured reasoning for each action
- **Deterministic Validation**: Checks LLM's reasoning against formal PDDL rules
- **Self-Correction Loop**: Uses feedback to improve plan generation
- **Neuro-Symbolic Integration**: Combines probabilistic LLM reasoning with deterministic symbolic validation

## Components

### 1. PDDL Parser (`pddl_parser.py`)
Parses PDDL domain and problem files to extract predicates, actions, initial state, and goals.

### 2. WorldState Manager (`world_state.py`)
Manages the symbolic world state deterministically, applying action effects and checking preconditions.

### 3. LLM Engine (`llm_engine.py`)
Integrates with Hugging Face transformers to use instruction-tuned LLMs for reasoning.

### 4. PDDL-Instruct Planner (`pddl_instruct_planner.py`)
Main component that orchestrates the planning process with LCoT and validation.

## Sample Problem

The implementation includes a simple blocksworld problem:
- Initial state: blocks a, b, c on table, with c on a, a clear, b clear, hand empty
- Goal: have a on b, and b on c

## Requirements

- Python 3.8+
- PyTorch
- Transformers library
- PDDLpy library
