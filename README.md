Week 4 – Production GenAI Platform

Education AI Assistant

Project Overview

The Education AI Assistant is a Generative AI-based application designed to help students understand educational topics, ask questions, and learn from uploaded study materials.

The project uses Retrieval-Augmented Generation (RAG) to provide answers based on educational documents.

Objectives

- Build an AI-powered educational assistant.
- Generate answers using Google Gemini.
- Retrieve relevant information from PDF documents.
- Support conversational interactions.
- Provide image-based educational assistance.
- Develop API endpoints using FastAPI.
- Monitor token usage and application activity.

Technologies Used

- Python
- Google Gemini API
- LangChain
- ChromaDB
- Hugging Face Embeddings
- FastAPI
- Gradio
- Google Colab

Key Features

1. PDF-based Question Answering
2. Retrieval-Augmented Generation (RAG)
3. Conversational Memory
4. Image Analysis Support
5. Streaming AI Responses
6. Basic Safety Guardrails
7. Usage Analytics Dashboard
8. API Documentation

Project Structure

Week-4-Production-GenAI-Education-Assistant/
│
├── main.py
├── image_support.py
├── guardrails.py
├── analytics.py
├── requirements.txt
├── Procfile
├── README.md
└── .gitignore

Installation

pip install -r requirements.txt

API Configuration

Set your "GEMINI_API_KEY" as an environment variable before running the application. Never upload API keys to GitHub.

Run Application

uvicorn main:app --reload

API Documentation

After starting the server, visit:
"http://127.0.0.1:8000/docs"

Project Status

Development in progress. Integration, testing, and cloud deployment are pending.

Author

B.Tech – Information Technology
Week 4 Internship Major Project
