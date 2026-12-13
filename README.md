# NLP Chatbot: DialoGPT + RAG

A conversational chatbot built with Hugging Face Transformers.

## What it does
- Chats with the user using `microsoft/DialoGPT-medium` and keeps the conversation history.
- Loads the Blended Skill Talk dataset and cleans the text with regex.
- Builds a simple retrieval system (TF-IDF + cosine similarity) that finds the closest message to the question.
- Feeds the retrieved answer to DialoGPT to generate a final reply.

## Tech
Python, PyTorch, Hugging Face Transformers and Datasets, scikit-learn

## How to run
1. Open `chatbot.ipynb` in Google Colab or Jupyter.
2. Run the cells in order. Type `exit` to stop the chat.
3. Enter your Hugging Face token when asked (never commit it to the repo).
