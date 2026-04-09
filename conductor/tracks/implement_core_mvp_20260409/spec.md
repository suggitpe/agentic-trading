# Specification: Implement Core Agentic Trading Bot MVP

This document outlines the specifications for the initial Minimum Viable Product (MVP) of the Agentic Trading Bot.

## 1. Core Goal

The primary goal of this track is to build the foundational infrastructure and core agentic logic for the trading bot. This includes setting up a test-driven environment, implementing the data analysis agents, and establishing the validation and notification pipeline.

## 2. Key Features to Implement

- **Agent Framework:** Implement a multi-agent system using CrewAI, consisting of:
    - A **Technical Analyst Agent** that processes `yfinance` data.
    - A **Sentiment Analyst Agent** that processes data from News APIs and Social Media.
    - A **Validator Agent** that reviews the outputs from the other agents before a decision is made.
- **Data Pipeline:** Basic infrastructure to fetch data from `yfinance`, News APIs, and Social Media APIs. All external calls must be mockable for testing.
- **Configuration:** A mechanism for users to configure bot parameters (securities, risk level) via a simple configuration file.
- **Notification:** A simple notification system that sends the final, validated signal to a user via a Telegram bot.
- **Testing Infrastructure:** A complete Pytest setup with mocking for all external services, enforcing the 75% coverage rule.

## 3. Acceptance Criteria

- All agents (Technical, Sentiment, Validator) must be implemented and have corresponding unit tests.
- The end-to-end flow must be demonstrable: data fetching -> analysis -> validation -> notification.
- All code must pass linting and formatting checks.
- All tests must pass, and code coverage must meet or exceed 75%.
- The application must be able to run on a Raspberry Pi 5.
