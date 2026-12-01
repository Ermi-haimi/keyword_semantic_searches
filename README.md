# Search Engine: Keyword, Semantic, and Hybrid Search

## Project Overview

This project implements a search engine that retrieves relevant documents from a technical document collection.

It explores three search approaches:

- **Keyword Search:** Uses TF-IDF and cosine similarity.
- **Semantic Search:** Uses Sentence Transformers to identify documents based on meaning.
- **Hybrid Search:** Combines keyword and semantic search using Reciprocal Rank Fusion (RRF) and normalized weighted score fusion.

The project also includes an evaluation process to compare the retrieval approaches.

## Project Structure

```text
semantic_search_project/
├── data/
│   └── documents.json
├── src/
│   └── semantic_search.ipynb
├── README.md
└──  requirements.txt
```

### Files and Directories

- `data/documents.json`: Contains the documents used by the search engine.
- `results/`: Stores generated evaluation results and experiment outputs, if saved.
- `semantic_search.ipynb`: Contains the implementations, experiments, and evaluation.
- `requirements.txt`: Lists the Python dependencies.
- `.gitignore`: Specifies files and directories Git should ignore.

## Libraries Used

- NumPy
- Pandas
- Scikit-learn
- Sentence Transformers

## Installation and Setup

### Prerequisites

- Python 3.10 or later
- pip
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Ermi-haimi/keyword_semantic_searches.git
cd keyword_semantic_searches
```

Replace `<repository-url>` with the actual repository URL.

### 2. Create a virtual environment

On Windows:

```powershell
python -m venv venv
```

Activate it:

```powershell
.\venv\Scripts\Activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Start Jupyter Notebook

```bash
jupyter notebook
```

Open `semantic_search.ipynb`.

## Running the Project

1. Make sure the virtual environment is activated.
2. Open `semantic_search.ipynb` in Jupyter Notebook.
3. Run the notebook cells in order.
4. Follow the notebook sections to execute the search implementations and experiments.

The Sentence Transformer model (`all-MiniLM-L6-v2`) may be downloaded automatically the first time it is used. An internet connection may be required for the initial download.

## Reproducing the Experiments

To reproduce the experiments, run the notebook from beginning to end.

The notebook includes:

- Document loading and preprocessing.
- Keyword search implementation.
- Semantic search implementation.
- Search evaluation.
- Failure investigation.
- Hybrid search implementations.
- Weighted fusion experiments.

## Notes

- Run the notebook cells in order because later sections depend on variables and functions defined earlier.
- The project uses a local JSON document collection.
- The pretrained Sentence Transformer model may need to be downloaded before the first semantic search execution.