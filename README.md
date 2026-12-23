# Telegram bot for questions about PDFs

[Read in Russian](README_RU.md)

The bot answers questions about PDFs in a Google Drive folder. I built the indexing and chat flows in n8n. When a document changes, the workflow replaces its old passages so a search won't return both versions.

[Video demo](https://disk.yandex.ru/d/DRrmFknX04wiBA) | [Workflow export](RAG_workflow.json) | [Screenshot of the original n8n workflow](image.png)

## Keeping the index current

1. A Schedule Trigger starts a scan of the Google Drive folder. `Loop Over Items` processes one file at a time.
2. The workflow compares the file's ID and revision hash with `Document_manager` in Supabase. A switch separates new, changed and unchanged files.
3. For a new file, it creates a tracking record. For a changed file, it deletes the previous chunks from `documents_qwen` and updates the hash. Unchanged files skip indexing.
4. Google Drive supplies the PDF. `Extract from File` reads the text, and a recursive character splitter divides it into passages.
5. The default data loader and embedding model prepare the passages for the Supabase vector store.

## Answering a question

A Telegram message starts the second flow. The bot posts a temporary reply while the agent looks up the three closest passages. When the answer is ready, the bot edits that same message.

The prompt tells the agent to call the search tool before every answer, use only the retrieved text and say when the documents don't provide an answer.

| Setting | Value |
| --- | --- |
| Chat model via OpenRouter | `minimax/minimax-m2.5` |
| Embeddings | `qwen/qwen3-embedding-8b` |
| Vector store | Supabase, `documents_qwen` |
| Document registry | `Document_manager` |
| Retrieval mode | `retrieve-as-tool` |
| Passages per query | `topK = 3` |

## Try it in n8n

Import `RAG_workflow.json` into n8n. Connect your Telegram, Google Drive, Supabase, chat and embedding accounts. Check the folder ID, table names and model IDs before running the indexing flow. Once the first PDF is indexed, send the bot a question about it.

## Possible extensions

I would track retrieval hits and answer quality, then add document metadata filters for separate folders or collections. The model and indexing settings could move into environment variables. A manual reindex action would make it easier to test one changed document.
