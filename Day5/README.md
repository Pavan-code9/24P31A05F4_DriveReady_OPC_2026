# Day 5 — Memory and Retrieval-Augmented Generation

This folder demonstrates how to build a retrieval-augmented bakery assistant with persistent customer preferences and session-specific conversation history.

## File

| File | Description |
|---|---|
| [`task (4).ipynb`](task%20(4).ipynb) | TF-IDF retrieval, persistent preferences, and conversational memory example. |
| [`README.txt`](README.txt) | Existing placeholder documentation file. |

## Topics Covered

- Retrieval-Augmented Generation (RAG)
- TF-IDF document indexing
- Cosine similarity for relevant-document retrieval
- Persistent customer preferences using JSON
- Session-specific conversation history
- Grounding Gemini responses in retrieved bakery facts

## Getting Started

1. Open `task (4).ipynb` in Google Colab or Jupyter Notebook.
2. Set the `GOOGLE_API_KEY` environment variable, or enter the key when prompted.
3. Run the cells sequentially.

## Dependencies

- `langchain-google-genai`
- `scikit-learn`
- Python 3

## Notes

The notebook stores customer preferences in `customer_preferences.json`. Conversation history is maintained separately for each customer ID during the session.
