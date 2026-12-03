# Python Documentation AI Assistant

An AI-powered, retrieval-augmented chatbot built using Google Colab. It retrieves relevant information from selected pages of the official Python documentation and uses a language model to generate beginner-friendly answers with source links.

## Project Overview

This project demonstrates a simple Retrieval-Augmented Generation (RAG) workflow:

1. Downloads selected pages from the official Python documentation.
2. Extracts and cleans the documentation text.
3. Splits the text into smaller chunks and saves them as `python_docs_data.json`.
4. Converts the chunks into embeddings using Sentence Transformers.
5. Finds relevant documentation chunks using semantic search.
6. Sends the retrieved information to an instruction-tuned language model to generate an answer.
7. Displays the documentation pages used as sources.

## Features

- Retrieves information from official Python documentation.
- Semantic search using `sentence-transformers/all-MiniLM-L6-v2`.
- Answer generation using `Qwen/Qwen2.5-1.5B-Instruct`.
- Displays source documentation links with answers.
- Interactive question-and-answer system.
- Supports GPU acceleration when available.

## Technologies Used

- Python
- Google Colab
- Requests
- BeautifulSoup
- Sentence Transformers
- Hugging Face Transformers
- PyTorch
- Qwen2.5-1.5B-Instruct

## Documentation Sources

The project retrieves selected pages from the official Python documentation:

- [Python Tutorial](https://docs.python.org/3/tutorial/index.html)
- [Control Flow](https://docs.python.org/3/tutorial/controlflow.html)
- [Data Structures](https://docs.python.org/3/tutorial/datastructures.html)
- [Modules](https://docs.python.org/3/tutorial/modules.html)
- [Errors and Exceptions](https://docs.python.org/3/tutorial/errors.html)
- [Input and Output](https://docs.python.org/3/tutorial/inputoutput.html)
- [Built-in Functions](https://docs.python.org/3/library/functions.html)
- [Built-in Types](https://docs.python.org/3/library/stdtypes.html)
- [Math Module](https://docs.python.org/3/library/math.html)
- [JSON Module](https://docs.python.org/3/library/json.html)
- [Compound Statements](https://docs.python.org/3/reference/compound_stmts.html)

## How to Run

### Using Google Colab

1. Open `PYTHON_DOCUMENTATION.ipynb` in Google Colab.
2. Select Runtime → Change runtime type.
3. Choose T4 GPU if available.
4. Run all notebook cells in order.
5. Wait for the documentation and AI models to load.
6. Ask
