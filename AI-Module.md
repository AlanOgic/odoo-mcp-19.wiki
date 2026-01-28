# AI module (Enterprise)

Odoo 19 introduces a built-in AI module for intelligent agents, RAG, and LLM integration. This module is **Enterprise only**.

## Overview

The AI module enables you to:

- Create custom AI agents with specific personas
- Add knowledge sources (URLs, PDFs, documents)
- Use RAG (Retrieval-Augmented Generation) for contextual responses
- Define tools that agents can use to interact with Odoo

## Models

### ai.agent

The main agent configuration model.

| Field | Type | Description |
|-------|------|-------------|
| `name` | Char | Agent name |
| `subtitle` | Char | Short description |
| `system_prompt` | Text | System instructions |
| `llm_model` | Selection | LLM model to use |
| `response_style` | Selection | analytical / balanced / creative |
| `restrict_to_sources` | Boolean | Limit to RAG sources only |
| `topic_ids` | Many2many | Assigned topics |
| `sources_ids` | One2many | Knowledge sources |

### ai.topic

Topics define what an agent can do.

| Field | Type | Description |
|-------|------|-------------|
| `name` | Char | Topic title |
| `description` | Text | Short description |
| `instructions` | Text | Detailed instructions |
| `tool_ids` | Many2many | AI tools (server actions) |

### ai.agent.source

Knowledge sources for RAG.

| Field | Type | Description |
|-------|------|-------------|
| `name` | Char | Source name |
| `type` | Selection | `url` or `binary` |
| `status` | Selection | processing / indexed / failed |
| `url` | Char | URL (if type=url) |
| `attachment_id` | Many2one | File attachment |
| `is_active` | Boolean | Active toggle |

### ai.embedding

Embedding chunks for semantic search.

| Field | Type | Description |
|-------|------|-------------|
| `content` | Text | Text chunk |
| `embedding_vector` | Vector(1536) | pgvector embedding |
| `embedding_model` | Selection | Model used |

---

## LLM models supported

### OpenAI

| Model | Description |
|-------|-------------|
| `gpt-3.5-turbo` | GPT-3.5 Turbo |
| `gpt-4` | GPT-4 |
| `gpt-4o` | GPT-4o (default) |
| `gpt-4.1` | GPT-4.1 |
| `gpt-4.1-mini` | GPT-4.1 Mini |
| `gpt-5` | GPT-5 |
| `gpt-5-mini` | GPT-5 Mini |

**Embedding**: `text-embedding-3-small` (1536 dimensions)

### Google

| Model | Description |
|-------|-------------|
| `gemini-2.5-pro` | Gemini 2.5 Pro |
| `gemini-2.5-flash` | Gemini 2.5 Flash |

**Embedding**: `gemini-embedding-001`

---

## Response styles

| Style | Temperature | Best for |
|-------|-------------|----------|
| `analytical` | 0.2 | Factual queries, data analysis |
| `balanced` | 0.5 | General assistance |
| `creative` | 0.8 | Content generation, brainstorming |

---

## Special methods

### get_direct_response

Generate an AI response directly.

```python
execute_method("ai.agent", "get_direct_response",
    args_json='[[1]]',  # agent_id
    kwargs_json='{
        "prompt": "Summarize our Q4 sales",
        "context_message": "Focus on top customers",
        "enable_html_response": true
    }')
```

### open_agent_chat

Open a chat window with the agent.

```python
execute_method("ai.agent", "open_agent_chat",
    args_json='[[1]]')
```

### create_from_urls

Create RAG sources from URLs.

```python
execute_method("ai.agent.source", "create_from_urls",
    kwargs_json='{
        "urls": ["https://docs.example.com/api", "https://docs.example.com/guide"],
        "agent_id": 1
    }')
```

### create_from_attachments

Create sources from existing attachments.

```python
execute_method("ai.agent.source", "create_from_attachments",
    kwargs_json='{
        "attachment_ids": [10, 11, 12],
        "agent_id": 1
    }')
```

---

## RAG workflow

```
1. Create source (URL or file)
      ↓
2. Cron processes source
   - Scrapes URLs to attachments
      ↓
3. Cron generates embeddings
   - Chunks content
   - Creates vectors via LLM API
      ↓
4. Status → "indexed"
      ↓
5. Semantic search available
   - pgvector cosine similarity
```

---

## AI tools

AI tools are `ir.actions.server` records with `use_in_ai=True`.

### Default tools

- AI: Get Menu Details
- AI: Get Fields
- AI: Open Menu (List/Kanban/Pivot/Graph)
- AI: Search
- AI: Read group

### Creating custom tools

```python
execute_method("ir.actions.server", "create",
    args_json='[{
        "name": "AI: Update Task",
        "model_id": task_model_id,
        "state": "code",
        "use_in_ai": true,
        "ai_tool_description": "Update a task description",
        "code": "record.write({\"description\": content})"
    }]')
```

Define parameters in `ai_tool_schema`:
```json
[{"name": "content", "type": "string", "description": "New description"}]
```

---

## Default topics

### Natural language search

Interprets user queries to open appropriate views.

**Tools**: Get Menu Details, Get Fields, Open Menu *, Adjust Search

### Information retrieval

Searches and aggregates Odoo data.

**Tools**: Get Fields, Search, Read group

### Create leads (requires CRM)

Automated lead creation from natural language.

---

## API configuration

Set API keys via system parameters or environment variables:

| Parameter | Environment Variable |
|-----------|---------------------|
| `ai.openai_key` | `ODOO_AI_CHATGPT_TOKEN` |
| `ai.google_key` | `ODOO_AI_GEMINI_TOKEN` |

---

## Requirements

- Odoo 19 Enterprise
- PostgreSQL with `pgvector` extension
- API key for OpenAI or Google
