# Medical Reporter AI Assistant

## Overview

Medical Reporter is an AI-powered medical interview assistant built with:

- LangChain
- LangGraph
- Google Gemini 2.5 Flash
- Python

The application simulates a medical consultation by collecting patient information, asking follow-up questions, and generating a structured medical report.

## Features

- Patient intake conversation
- Collects:
  - Name
  - Age
  - Gender
  - Symptoms
- Follow-up questioning
- AI-generated medical report
- Conversation memory using LangGraph
- Gemini 2.5 Flash integration

## Technologies

- LangChain
- LangGraph
- Google Generative AI (Gemini)
- Python
- Google Colab

## Installation

Install required packages:

```bash
pip install -U langchain
pip install -U langchain-google-genai
pip install -U langgraph
```

## API Key Setup

Store your Gemini API key in Google Colab Secrets:

```python
from google.colab import userdata
api_key = userdata.get("GEMINI_API_KEY")
```

## Core Workflow

1. Initialize Gemini model.
2. Create medical assistant prompt.
3. Ask patient details.
4. Collect symptoms.
5. Ask follow-up questions.
6. Generate structured medical report.
7. Maintain conversation history using memory.

## Model Configuration

```python
llm = ChatGoogleGenerativeAI(
    model="gemini-2.5-flash",
    google_api_key=userdata.get("GEMINI_API_KEY")
)
```

## Project Files

- Medical_Reporter.ipynb — Main notebook
- README.md — Documentation

## Example Use Cases

- Medical intake assistant
- Symptom collection
- Patient pre-screening
- Healthcare chatbot prototype

## Future Improvements

- PDF report generation
- Database storage
- Voice input/output
- Streamlit web interface
- Integration with hospital systems

## Disclaimer

This project is for educational and demonstration purposes only and should not be used as a substitute for professional medical advice.
