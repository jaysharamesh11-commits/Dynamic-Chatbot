Dynamic Knowledge Chatbot

A chatbot system designed to automatically update and expand its knowledge base using vector embeddings. The application retrieves relevant information from stored documents, periodically updates the vector database with new content from configured sources, and integrates the updated knowledge into its responses.

Features
Semantic Retrieval

The chatbot uses embeddings and a vector database (such as ChromaDB) to match user queries with the most relevant documents. Retrieved items include metadata such as relevance score and source.

Automatic Knowledge Updates

A scheduled update mechanism fetches new content from defined sources (RSS feeds, text files, APIs, or uploaded documents) and refreshes the vector database.
This process includes:

Extracting new data

Generating embeddings

Adding or updating documents

Recording update timestamps

Manual Knowledge Control

The interface includes tools for manual updates during development or testing:

Manual text entry

File uploads

Loading sample data

Viewing database statistics (documents, sources, update history)

Sentiment Analysis

User messages are analyzed for sentiment, allowing the chatbot to identify tone before generating responses. The UI displays sentiment classification results alongside retrieved knowledge.

How It Works

User enters a message in the chat interface.

The message is processed through sentiment analysis.

The text is embedded and compared with stored vector embeddings.

The system retrieves the most relevant knowledge items.

The chatbot generates a response that incorporates both retrieved data and model reasoning.

A periodic updater runs in the background to ingest new content into the database.

Architecture

Streamlit-based user interface

Vector database (ChromaDB) for document storage

Embedding model for semantic similarity

Scheduler for periodic knowledge ingestion

Retrieval-augmented generation pipeline for responses

Folder Structure
project/
│
├── app.py
├── requirements.txt
├── vector_db/
│   └── chroma/
└── README.md

Setup
Installation
pip install -r requirements.txt

Running the App
streamlit run app.py

Future Enhancements

Multi-source scheduling

Admin dashboard for knowledge moderation

Multi-language embeddings

Extended analytics for retrieval performance