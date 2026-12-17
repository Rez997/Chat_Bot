# Ostfalia Student Chatbot

A command-line chatbot in Python for students at Ostfalia Hochschule.
It answers simple questions, shows topic menus, runs a small trivia game,
and can learn new questions from a CSV or Excel file.
On a Raspberry Pi with a **Sense HAT**, it also uses the LED display.

## Features

- **Question answering** – exact questions plus many variants
  ("what's your name?" → "what is your name?"). Several questions in one
  line work too ("what is python? and how is the weather today?").
- **Keyword menus** – type `python`, `chatbot`, `weather`, `personal` or
  `lecture hall` to see related questions and pick one by number.
- **Trivia game** – type `trivia` for 10 multiple-choice questions about
  Ostfalia and German student life. Type `score` to see your score.
- **Knowledge management (CLI)** – add, remove, list and bulk-import
  questions. Saved questions are stored in `questions.json`.
- **Bulk import** – from CSV or XLSX with columns `Question`, `Answer1`,
  `Answer2`, … and an optional `Variations` column (separated by `;`).
  Example file: [`chatbot_knowledge.csv`](chatbot_knowledge.csv).
- **Logging** – optional log file `chatbot.log` (`--log`, `--loglevel`).
- **Sense HAT (optional)** – green check / red cross for trivia answers,
  scrolling score, and the room temperature while waiting for input.
  Without a Sense HAT, the chatbot works normally in the terminal.

## Setup

```bash
pip install -r requirements.txt
```

## Usage

Interactive chat:

```bash
python chatbot.py
```

One question from the command line:

```bash
python chatbot.py --question "what is python?"
```

Manage questions:

```bash
python chatbot.py --add --question "what is the mensa?" --answer "The university cafeteria."
python chatbot.py --remove --question "what is the mensa?" --answer "The university cafeteria."
python chatbot.py --remove --question "what is the mensa?"     # remove the whole question
python chatbot.py --list-questions
python chatbot.py --import_questions --filetype CSV --filepath chatbot_knowledge.csv
```

With logging:

```bash
python chatbot.py --log --loglevel INFO
```

## Example

```text
You: what's your name? and what is python?
10:15:02 Bot: I am the Ostfalia student chatbot.
10:15:02 Bot: Python is an easy and popular programming language.
You: trivia
10:15:10 Bot: 🎲 Trivia game activated! ...
```

## Project structure

| File | Purpose |
|------|---------|
| `chatbot.py` | The chatbot (CLI, chat loop, trivia, import, Sense HAT) |
| `chatbot_knowledge.csv` | Example knowledge file for bulk import |
| `requirements.txt` | Python packages |
