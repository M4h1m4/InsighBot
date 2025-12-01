<p align="center">
  <img src="LOGO.png" width="200"/>
</p>


🎯 InsightBot: Multi-Agent Research Assistant



A sequential AI agent system built with Google ADK & Gemini 2.5

---------------------------------------------------------------------------------------------------------------------------------------------------------------
📌 Overview

InsightBot is a lightweight, multi-agent pipeline designed to automate topic research, summarization, and quality evaluation using Google ADK and Gemini 2.5.

The system mirrors the way humans gather information:

Research using real-world evidence

Summarize concisely

Review for clarity and correctness

InsightBot demonstrates agent orchestration, tool-calling, session state, context engineering, and LLM-based evaluation.

This project was created as part of the Google x Kaggle 5-Day AI Agents Intensive.
-----------------------------------------------------------------------------------------------------------------------------------------------------------------
🧩 Why This Project? (Problem Motivation)

Traditional research is slow, scattered, and often subjective.
Single-LLM answers can summarize, but they lack:

Evidence grounding

Multi-step reasoning

Internal quality checks

InsightBot addresses this gap by using multiple specialized agents that collaborate to produce factual, structured, and evaluated insights.

------------------------------------------------------------------------------------------------------------------------------------------------------------------

🤖 System Architecture

InsightBot uses three LLM-powered agents orchestrated in a sequence:

🔍 1. ResearchAgent

Uses Google ADK’s built-in google_search tool

Retrieves 2–4 key facts, statistics, or quotes

Stores structured findings in session state under research_findings

📝 2. SummarizerAgent

Reads {research_findings}

Produces a concise 3–5 bullet summary

Stores output under summary_bullets

📊 3. ReviewerAgent

Acts as an LLM-Judge

Scores coverage & clarity (1–5)

Provides 2–3 suggestions

Stores evaluation under review_notes

🧵 Workflow

All agents are coordinated using a SequentialAgent
→ Research → Summarize → Review.

📦 State Management

Uses InMemorySessionService

Shared state flows automatically via output_key fields.


-----------------------------------------------------------------------------------------------------------------------------------------------------------------
🛠️ Tech Stack

Google ADK (Agents Development Kit)

Gemini 2.5 Flash-Lite

Python 3.x

Kaggle Notebook environment

Google Search built-in tool

SequentialAgent orchestration

--------------------------------------------------------------------------------------------------------------------------------------------------------------------
🚀 Features

✔ Multi-agent collaboration

✔ Built-in tool calling (google_search)

✔ Structured outputs & deterministic workflows

✔ Session-based state management

✔ Automatic sharing of research → summary → review

✔ Lightweight observability (event logging)

✔ Clean and reproducible notebook environment


----------------------------------------------------------------------------------------------------------------------------------------------------------------------
🌟 Key Learnings (from the AI Agents Intensive)

Multi-agent architecture

Tool-based reasoning

Sessions, memory, and context engineering

LLM evaluation frameworks

Building reproducible agent workflows

Taking agents from prototype → production
