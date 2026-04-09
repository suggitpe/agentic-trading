# Implementation Plan: Implement Core Agentic Trading Bot MVP

## Phase 1: Environment & Mocking Infrastructure

- [ ] Task: Set up the Python 3.12 project structure with `src` and `tests` directories.
- [ ] Task: Initialize `requirements.txt` with `pytest`, `crewai`, `python-telegram-bot`, `yfinance`, and other necessary libraries.
- [ ] Task: Create the main configuration file structure (`config.yaml` or similar).
- [ ] Task: Implement a secure mechanism for managing API keys (e.g., using environment variables or a .env file).
- [ ] Task: Write the core mocking infrastructure in `tests/mocks/`.
    - [ ] Sub-task: Create a mock for the `yfinance` API that can return predictable market data.
    - [ ] Sub-task: Create a mock for the News API that can return sample news articles.
    - [ ] Sub-task: Create a mock for the Social Media API.
    - [ ] Sub-task: Create a mock for the `python-telegram-bot` API to capture outgoing messages.
- [ ] Task: Write initial tests for the mocking infrastructure to ensure they behave as expected.
- [ ] Task: Conductor - User Manual Verification 'Phase 1: Environment & Mocking Infrastructure' (Protocol in workflow.md)

## Phase 2: Test-First Agent Logic

- [ ] Task: Write failing unit tests for the Technical Analyst Agent (`tests/test_technical_analyst.py`).
    - [ ] Sub-task: Test that the agent can be initialized.
    - [ ] Sub-task: Test that the agent correctly processes mock `yfinance` data.
    - [ ] Sub-task: Test that the agent produces a technical score or recommendation.
- [ ] Task: Implement the `TechnicalAnalyst` Agent to make the tests pass.
- [ ] Task: Write failing unit tests for the Sentiment Analyst Agent (`tests/test_sentiment_analyst.py`).
    - [ ] Sub-task: Test that the agent can be initialized.
    - [ ] Sub-task: Test that the agent correctly processes mock news and social media data.
    - [ ] Sub-task: Test that the agent produces a sentiment score.
- [ ] Task: Implement the `SentimentAnalyst` Agent to make the tests pass.
- [ ] Task: Write failing unit tests for the Validator Agent (`tests/test_validator_agent.py`).
    - [ ] Sub-task: Test that the agent can be initialized.
    - [ ] Sub-task: Test that the agent can accept inputs from the other two agents.
    - [ ] Sub-task: Test the validation logic (e.g., it approves logical signals and rejects illogical ones).
- [ ] Task: Implement the `Validator` Agent to make the tests pass.
- [ ] Task: Conductor - User Manual Verification 'Phase 2: Test-First Agent Logic' (Protocol in workflow.md)

## Phase 3: Core Application & Integration

- [ ] Task: Write failing integration tests for the main application workflow (`tests/test_app_flow.py`).
    - [ ] Sub-task: Test the end-to-end flow from data input to agent processing and validation.
- [ ] Task: Implement the main application orchestration logic that ties the agents together.
- [ ] Task: Write failing tests for the Telegram notification component.
- [ ] Task: Implement the Telegram notification component, using the mock to capture outputs.
- [ ] Task: Write failing tests for the configuration loading mechanism.
- [ ] Task: Implement the configuration loading mechanism.
- [ ] Task: Perform end-to-end testing on the Raspberry Pi 5 to check for performance bottlenecks.
- [ ] Task: Conductor - User Manual Verification 'Phase 3: Core Application & Integration' (Protocol in workflow.md)
