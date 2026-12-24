# Auto-Learning Chatbot

A private, single-owner AI chatbot with persistent memory using Pinecone for episodic memory and Neo4j for semantic knowledge storage. It is not a multi-user service.

## Features

* Dual memory system for conversations and factual knowledge
* Automatic fact extraction and storage
* Intelligent query routing
* Contradiction detection and fact updates
* Confidence-based fact validation
* Emotional and temporary-state filtering
* Fact prioritization
* Complete update and revision history

## Architecture

```text
User Input
    ↓
Groq LLM
    ↓
Memory Classification
    ↓
┌─────────────────────┬─────────────────────┐
│ Pinecone            │ Neo4j               │
│ Episodic Memory     │ Semantic Memory     │
│                     │                     │
│ Conversations       │ Facts               │
│ Previous Context    │ Relationships       │
│ Interaction History │ Priority and History│
└─────────────────────┴─────────────────────┘
```

## Tech Stack

* **LLM:** Groq with Llama 3.3 70B
* **Embeddings:** Sentence Transformers
* **Vector Database:** Pinecone
* **Graph Database:** Neo4j
* **Framework:** LangChain
* **Interface:** Streamlit

## Setup

### Install dependencies

```bash
pip install -r requirements.txt
```

### Configure secrets

Create `.streamlit/secrets.toml`:

```toml
CHAT_ACCESS_PASSWORD = "replace-with-a-long-random-password"
GROQ_API_KEY = "your_groq_key"
PINECONE_API_KEY = "your_pinecone_key"

NEO4J_URI = "neo4j+s://your-database-url"
NEO4J_USERNAME = "neo4j"
NEO4J_PASSWORD = "your_password"
```

Use a strong random access password (at least 24 characters). Keep the app and its memory databases private, use HTTPS for remote access, and do not enter credentials or sensitive information in chat. Conversations are transmitted to the model and can be stored in the database.

### Run the application

```bash
streamlit run app.py
```

## How It Works

### Memory Types

* **Episodic Memory:** Stores conversations, context, and interaction history
* **Semantic Memory:** Stores structured facts and relationships
* **Combined Retrieval:** Uses both memory systems when required

### Fact Extraction

```text
Input:
"My name is Alex and I live in New York."

Extracted facts:
User → HAS_NAME → Alex
User → LIVES_IN → New York
```

These facts are stored in Neo4j as graph relationships.

### Query Routing

```text
"What is my name?"        → Neo4j
"What did we discuss?"    → Pinecone
"Tell me about myself."   → Pinecone + Neo4j
```

### Contradiction Handling

```text
Existing fact:
User → LIVES_IN → New York

New input:
"I moved to Los Angeles."

Result:
- Archives the previous fact
- Stores the updated location
- Maintains the change history
```

## Deployment

The application can be deployed on Streamlit Cloud for private, owner-only use:

1. Push the project to GitHub.
2. Import the repository into Streamlit Cloud.
3. Add the required secrets.
4. Deploy the application.

## Use Cases

* Personal AI assistant experiments
* Context-aware chatbots
* Long-term memory research

## License

Licensed under the MIT License.
