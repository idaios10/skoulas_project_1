# Skoulas Project 1

## Overview
Skoulas Project 1 is an AI-powered Question-Answering (QA) system that leverages OpenAI's language models and vector databases to answer questions based on the content of provided text files. The system uses advanced prompt engineering, document chunking, and vector search to provide accurate, context-based answers.

## Features
- Loads and processes multiple text files from a specified directory
- Splits documents into manageable chunks for efficient retrieval
- Embeds document chunks using OpenAI embeddings
- Stores and retrieves document vectors using ChromaDB
- Interactive command-line interface for asking questions
- Persona-based prompt templates for creative and context-aware responses
- Logging for monitoring and debugging

## Project Structure
```
├── chroma_db/                # Vector database storage
├── config/                   # Logger and other configuration files
├── data/                     # Example text files for QA
├── docker/                   # Docker configuration files
├── logs/                     # Log files
├── src/
│   └── skoulas_project1/
│       ├── app.py            # Main application logic
│       ├── logger_setup.py   # Logger setup
│       └── __init__.py
├── tests/                    # Unit tests
├── README.md                 # Project documentation
├── pyproject.toml            # Poetry project configuration
├── poetry.lock               # Poetry lock file
└── ...
```

## Setup Instructions
1. **Clone the repository**
2. **Install dependencies** (recommended: use Poetry)
   ```sh
   poetry install
   ```
3. **Set up environment variables**
   - Create a `.env` file in the project root with your OpenAI API key and endpoint:
     ```env
     OPENAI_API_KEY=your-api-key-here
     OPENAI_ENDPOINT=http://localhost:4000/
     ```
4. **Prepare your data**
   - Place your `.txt` files in the `data/` directory or specify another directory in the code.
5. **Run the application**
   ```sh
   poetry run python src/skoulas_project1/app.py
   ```

## Usage
- When prompted, enter your question about the content of the loaded text files.
- Type `exit` to quit the application.
- The system will only answer based on the provided context. If the answer is not found, it will state so explicitly.

## Testing
- Unit tests are located in the `tests/` directory.
- Run tests with:
  ```sh
  poetry run pytest
  ```

## Logging
- Logs are written to `logs/rag-system.log`.
- Logger configuration can be adjusted in `config/logger_config.toml`.

## Dependencies
- Python 3.10+
- [LangChain](https://python.langchain.com/)
- [ChromaDB](https://www.trychroma.com/)
- [OpenAI API](https://platform.openai.com/)
- [Poetry](https://python-poetry.org/)
- [python-dotenv](https://pypi.org/project/python-dotenv/)

## License
This project is for educational purposes.

## Author
Skoulas
