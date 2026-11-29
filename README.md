# Final project

This repository contains the final project for the IBM Skills Network course: **Build & Deploy AI Applications with Python & Flask**.

## Project Overview

This project implements an **Emotion Detection** application using the Watson NLP Embedded AI library. It analyzes a piece of text and returns the dominant emotion along with scores for anger, disgust, fear, joy, and sadness.

## Features

- Emotion detection powered by Watson NLP Embedded AI
- Flask web server for browser-based deployment
- REST endpoint for emotion analysis
- Blank-input error handling (HTTP 400)
- Unit testing with Python `unittest`
- Static code analysis with PyLint (10/10 score)

## Repository Structure

```
oaqjp-final-project-emb-ai/
├── EmotionDetection/
│   ├── __init__.py
│   └── emotion_detection.py
├── templates/
│   └── index.html
├── server.py
├── test_emotion_detection.py
└── README.md
```

## Setup

```bash
git clone https://github.com/<your-username>/oaqjp-final-project-emb-ai.git
cd oaqjp-final-project-emb-ai
pip install flask requests
python server.py
```

Then open `http://localhost:5000` in your browser.

## Unit Tests

```bash
python -m unittest test_emotion_detection.py
```

## Static Code Analysis

```bash
pylint server.py
```

## License

MIT License