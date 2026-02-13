AI Business Validator (Investment Committee AI)

An AI-powered web app that evaluates startup ideas using multiple expert agents (Market, Finance, Strategy) and produces a final investment decision.

The system simulates a real investment committee discussion using a multi-agent architecture.

Features

Multi-agent analysis (parallel execution)

Market demand evaluation

Financial risk assessment

Competitive strategy analysis

Final investment verdict (GO / CAUTION / NO-GO)

Feasibility scoring (0-100)

Clean web interface

Gemini AI integration

Architecture

The app follows a Directed Diamond decision architecture:

Divergence Phase
Three AI agents analyze the idea independently:

Market Analyst

Financial Skeptic (CFO)

Strategy Expert

Convergence Phase
A Chief Investment Officer (CIO) AI combines the reports and makes a final decision.

Requirements

Python 3.9+

Gemini API Key (Google AI Studio)

Libraries:

Flask

google-generativeai

python-dotenv

gunicorn
