# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Planned
- Multi-user support with isolated collections
- Additional paper sources (Semantic Scholar, PubMed)
- Paper summarization feature
- Citation export (BibTeX)
- Conversation memory for follow-up questions

---

## [1.0.0] - 2025-01-22

### Added
- Initial release of arXiv Research Bot
- `/research <topic>` - Search and store arXiv papers
- `/ask <question>` - Query papers using RAG
- `/list` - View stored papers in library
- `/clear` - Reset the paper library
- `/help` - Display available commands
- arXiv API integration for paper search
- PDF download and text extraction
- Text chunking for better embeddings
- OpenAI text-embedding-3-small for vector embeddings
- Qdrant vector database for storage and retrieval
- GPT-4o-mini for answer generation with citations
- Telegram bot interface

### Technical Details
- n8n workflow-based architecture
- Cosine similarity search with top-5 results
- 1500-character chunks with 100-character overlap
- Maximum 8 chunks per paper
- Maximum 5 papers per search

---

## Version History

| Version | Date | Description |
|---------|------|-------------|
| 1.0.0 | 2025-01-22 | Initial release |

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to propose changes.
