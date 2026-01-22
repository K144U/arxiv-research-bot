# API Documentation

This document describes the external APIs used by the arXiv Research Bot.

## Table of Contents

- [arXiv API](#arxiv-api)
- [OpenAI API](#openai-api)
- [Qdrant API](#qdrant-api)
- [Telegram Bot API](#telegram-bot-api)

---

## arXiv API

The bot uses the arXiv API to search for academic papers.

### Endpoint

```
GET http://export.arxiv.org/api/query
```

### Parameters Used

| Parameter | Value | Description |
|-----------|-------|-------------|
| `search_query` | `all:{topic}` | Search across all fields |
| `start` | `0` | Start index |
| `max_results` | `5` | Maximum papers to return |
| `sortBy` | `relevance` | Sort by relevance |

### Example Request

```
http://export.arxiv.org/api/query?search_query=all:quantum+computing&start=0&max_results=5&sortBy=relevance
```

### Response Format

XML format containing paper entries with:
- `<id>` - arXiv identifier
- `<title>` - Paper title
- `<summary>` - Abstract
- `<author>` - Author information
- `<link>` - PDF and abstract links

### Rate Limits

- Recommended: 1 request per 3 seconds
- Burst: Up to 3 requests per second

### Documentation

- [arXiv API Manual](https://arxiv.org/help/api/)

---

## OpenAI API

Used for generating embeddings and answering questions.

### Embeddings Endpoint

```
POST https://api.openai.com/v1/embeddings
```

#### Request Body

```json
{
  "input": "text to embed",
  "model": "text-embedding-3-small"
}
```

#### Response

```json
{
  "data": [
    {
      "embedding": [0.001, -0.002, ...],
      "index": 0
    }
  ],
  "model": "text-embedding-3-small",
  "usage": {
    "prompt_tokens": 5,
    "total_tokens": 5
  }
}
```

### Chat Completions Endpoint

```
POST https://api.openai.com/v1/chat/completions
```

#### Request Body

```json
{
  "model": "gpt-4o-mini",
  "temperature": 0.3,
  "max_tokens": 1000,
  "messages": [
    {
      "role": "system",
      "content": "You are a research assistant..."
    },
    {
      "role": "user",
      "content": "Question: ... Context: ..."
    }
  ]
}
```

### Models Used

| Purpose | Model | Dimensions |
|---------|-------|------------|
| Embeddings | text-embedding-3-small | 1536 |
| Chat | gpt-4o-mini | N/A |

### Rate Limits

Varies by tier. See [OpenAI Rate Limits](https://platform.openai.com/docs/guides/rate-limits).

### Documentation

- [OpenAI API Reference](https://platform.openai.com/docs/api-reference)

---

## Qdrant API

Vector database for storing and searching paper embeddings.

### Store Points

```
PUT /collections/{collection}/points
```

#### Request Body

```json
{
  "points": [
    {
      "id": 12345,
      "vector": [0.001, -0.002, ...],
      "payload": {
        "text": "chunk text",
        "paperId": "2301.12345",
        "paperTitle": "Paper Title",
        "paperUrl": "https://arxiv.org/abs/2301.12345",
        "chunkIndex": 0
      }
    }
  ]
}
```

### Search Points

```
POST /collections/{collection}/points/search
```

#### Request Body

```json
{
  "vector": [0.001, -0.002, ...],
  "limit": 5,
  "with_payload": true
}
```

#### Response

```json
{
  "result": [
    {
      "id": 12345,
      "score": 0.95,
      "payload": {
        "text": "relevant chunk",
        "paperId": "2301.12345",
        "paperTitle": "Paper Title"
      }
    }
  ]
}
```

### Scroll Points

```
POST /collections/{collection}/points/scroll
```

Used for listing all points in the collection.

### Create/Delete Collection

```
PUT /collections/{collection}
DELETE /collections/{collection}
```

### Collection Configuration

```json
{
  "vectors": {
    "size": 1536,
    "distance": "Cosine"
  }
}
```

### Documentation

- [Qdrant API Reference](https://qdrant.tech/documentation/concepts/points/)

---

## Telegram Bot API

Interface for receiving commands and sending responses.

### Webhook (via n8n)

The Telegram Trigger node in n8n handles webhook setup automatically.

### Send Message

```
POST https://api.telegram.org/bot{token}/sendMessage
```

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `chat_id` | Integer | Unique chat identifier |
| `text` | String | Message text (max 4096 chars) |
| `parse_mode` | String | Optional: Markdown, HTML |

### Message Object

Received messages contain:

```json
{
  "message": {
    "message_id": 123,
    "from": {
      "id": 12345,
      "first_name": "User"
    },
    "chat": {
      "id": 12345,
      "type": "private"
    },
    "text": "/research quantum computing"
  }
}
```

### Commands Supported

| Command | Pattern | Description |
|---------|---------|-------------|
| `/research` | `/research <topic>` | Search and store papers |
| `/ask` | `/ask <question>` | Query stored papers |
| `/list` | `/list` | Show stored papers |
| `/clear` | `/clear` | Delete all papers |
| `/help` | `/help` or `/start` | Show help message |

### Documentation

- [Telegram Bot API](https://core.telegram.org/bots/api)

---

## Error Handling

### Common Error Responses

| Service | Error | Handling |
|---------|-------|----------|
| arXiv | Empty results | "No papers found" message |
| OpenAI | Rate limit | Retry with backoff |
| Qdrant | Connection error | Error message to user |
| Telegram | Send failure | Log and retry |

### HTTP Status Codes

| Code | Meaning | Action |
|------|---------|--------|
| 200 | Success | Continue |
| 400 | Bad Request | Check input |
| 401 | Unauthorized | Check API key |
| 429 | Rate Limited | Wait and retry |
| 500 | Server Error | Retry later |

---

## Data Flow

```
User Message
    │
    ▼
Telegram API ──► n8n Workflow
    │
    ├──► arXiv API (search)
    │        │
    │        ▼
    │    PDF Download
    │        │
    │        ▼
    ├──► OpenAI API (embeddings)
    │        │
    │        ▼
    └──► Qdrant API (storage/search)
             │
             ▼
         OpenAI API (generation)
             │
             ▼
         Telegram API (response)
```
