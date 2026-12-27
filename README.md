# AI Engineer Field Guide

An interactive course on building with large language models, in one HTML file.

**Open it: https://pankajlp.github.io/ai-engineer-field-guide/**

## What's inside

- **53 lessons in 14 tracks**: Python, SQL and Git from zero, foundations, how LLMs work, LLM APIs, reasoning models, images and PDFs, RAG, LangChain and LangGraph, agents, MCP, fine-tuning, evals, production and safety
- **A plain-words introduction** to every lesson, plus common mistakes and a short recap
- **28 coding exercises** that run real Python in the browser and check your answer, with hints and solutions
- **Interactive labs and diagrams** for the ideas that are easier to see than to read
- **Quizzes with spaced review**: questions come back after 1, 3, 7 and 21 days
- **Interview practice**: 18 questions with 91 follow-ups, each answered in depth with derivations, estimates and tested code
- **A start-from-zero path** for new graduates: a 12-week plan, a first AI app built with free tools, resume and job-search advice, and 24 first-job questions
- **Four more learning paths**, a glossary and search

Progress is saved in your browser only. There are no accounts and no tracking.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Fonts, code colouring and the in-browser Python load from public CDNs, so the exercises need an internet connection the first time.

## Running the code samples

Each sample lists what to install and what it needs. Samples that call Claude need credentials:

```bash
ant auth login   # or set ANTHROPIC_API_KEY, ant CLI: https://platform.claude.com/docs/en/cli-sdks-libraries/cli/quickstart
```

Those calls cost a little money. Samples marked "No key needed" are free, and the lesson "Your first AI app, free and online" uses free models.

Model names and library APIs change quickly. The samples were last checked in December 2026.
