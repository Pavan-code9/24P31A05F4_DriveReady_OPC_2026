# Day 6 — Bakery Order Assistant

This folder contains a LangGraph-based assistant for the Sweet Crumbs Home Bakery. The notebook uses structured intent extraction and stateful routing to handle menu enquiries and cart operations.

## File

| File | Description |
|---|---|
| [`task (5).ipynb`](task%20(5).ipynb) | Stateful bakery enquiry, cart, and checkout assistant. |
| [`README.txt`](README.txt) | Existing placeholder documentation file. |

## Features

- Gemini-powered structured intent classification
- Menu and bakery policy enquiries
- Add, view, and clear cart operations
- A 24-hour advance-notice validation rule
- Maximum quantity limits of 50 packs per item
- Order confirmation with locally persisted JSON Lines records
- In-memory conversation checkpoints
- Mermaid graph visualization

## Getting Started

1. Open `task (5).ipynb` in Google Colab or Jupyter Notebook.
2. Set the `GOOGLE_API_KEY` environment variable, or enter the key when prompted.
3. Run the cells sequentially.
4. Try commands such as:
   - `Add 2 plum cakes in 48 hours`
   - `View cart`
   - `CLEAR CART`
   - `CONFIRM ORDER`

## Dependencies

- `langgraph`
- `langchain-google-genai`
- `pydantic`
- Python 3

## Notes

Confirmed orders are written to `confirmed_orders.jsonl` in the notebook working directory. The notebook is designed as a demonstration and should not be used directly for production order processing without authentication and durable storage.
