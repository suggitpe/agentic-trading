# Initial Concept
Build a high-reliability trading suggestion bot with 100% test coverage.

# Product Guide

## 1. Vision

**Title:** Test-Driven Agentic Trading Suggestions (Pi 5 Optimized)

**Goal:** Build a high-reliability trading suggestion bot with 100% test coverage, optimized to run on a Raspberry Pi 5.

## 2. Project Specifications

### 2.1. Reliability
To ensure high reliability, the system will use a 'Validator' agent. This agent's purpose is to verify that the outputs from the 'Technical Analyst' and 'Sentiment Analyst' agents are logically sound before any alert is triggered via Telegram.

### 2.2. Development Pattern
The project will follow the Conductor pattern, emphasizing a structured workflow: Plan -> Spec -> Test -> Implement.

## 3. Constraints

-   **Mandatory Testing:** Every tool, agent, and logic gate must have a corresponding Pytest file located in the `/tests` directory.
-   **Mocking:** All external API calls, specifically for financial data (e.g., yfinance) and messaging (e.g., Telegram), must be mocked using `unittest.mock`. This ensures that tests can run offline and produce consistent results, which is critical for development on the Raspberry Pi.
