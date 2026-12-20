# BERT Embeddings for Spam Modeling and Semantic Search

768-dimensional contextual BERT representations, linear spam scoring and nearest-neighbor email retrieval.

## Approach
- Used Hugging Face bert-base-uncased via PyTorch to extract pooled embeddings.
- Trained a linear regression score on embeddings for spam vs. ham.
- Encoded queries and computed nearest-neighbor matches.

## Recorded results
- Recorded OLS training R² = 0.8597. This measures training fit, not held-out classification accuracy or retrieval precision.

## Limitations
Raw Enron messages may contain personal content; messages, row-specific vectors and raw previews are excluded. No separate labeled retrieval evaluation was provided.

## Files and reproduction
- [.gitignore](.gitignore)
- [README.md](README.md)
- [bert_embeddings.ipynb](bert_embeddings.ipynb)
- [requirements.txt](requirements.txt)

Install dependencies into an isolated Python environment:

    python -m pip install -r requirements.txt
    python -m pip install jupyterlab
    jupyter lab


Download Enron spam corpus from the repository referenced in the notebook; supply course queries.tsv locally. GPU can improve runtime.

## Provenance and disclosure
Boston University M.S. Data Science coursework. Portfolio presentation reorganized with AI assistance; original implementation and recorded analysis retained where available. Notebook-specific AI-use acknowledgments are preserved where present. Results checked against saved artifacts; notebooks not rerun end-to-end. Confirm sharing rights for coursework, course starter code, team work, and data before public distribution.

### Original course references

- https://github.com/bu-cds-dx704/dx704-project-12
- https://github.com/bu-cds-omds/dx601-examples
- https://github.com/bu-cds-omds/dx602-examples
- https://github.com/bu-cds-omds/dx603-examples
- https://github.com/bu-cds-omds/dx704-examples
