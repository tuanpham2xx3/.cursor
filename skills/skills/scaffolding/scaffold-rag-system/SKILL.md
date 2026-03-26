---
name: scaffold-rag-system
description: Dựng khung hệ thống RAG (Retrieval-Augmented Generation) và knowledge base. Dùng khi cần xây dựng AI Q&A system, document search, hoặc knowledge retrieval.
---

# Scaffold RAG System

Dựng khung hệ thống RAG - knowledge retrieval cho AI agents.

## Khi nào dùng

- Cần xây dựng AI Q&A dựa trên tài liệu
- Cần tạo knowledge base cho agent
- Cần document search & retrieval
- Cần cải thiện context cho LLM bằng external knowledge
- Cần build technical documentation chatbot

## Required Inputs

- Nguồn dữ liệu (documents, database, web, etc.)
- Định dạng dữ liệu (PDF, markdown, JSON, database, etc.)
- Use case chính (Q&A, search, summarization, etc.)
- Nền tảng triển khai (vector DB: Pinecone, Chroma, pgvector, etc.)
- LLM sử dụng (Claude, GPT, etc.)

## Expected Output

Cấu trúc thư mục RAG system hoàn chỉnh:

```
rag-system/
├── SKILL.md              # Main instructions
├── config/
│   ├── embedding.md      # Embedding model config
│   ├── chunking.md       # Chunking strategy
│   └── retrieval.md      # Retrieval settings
├── ingestion/            # Data ingestion
│   ├── sources/
│   │   ├── documents/
│   │   └── database/
│   ├── pipeline.md       # Ingestion pipeline
│   └── transformers/     # Data transformers
├── vector-db/            # Vector DB config
│   ├── schema.md
│   └── queries/
├── knowledge/            # Knowledge Layer
│   ├── domain.md
│   └── quality-guidelines.md
├── verification/         # Verification Layer
│   ├── CHECKLIST.md
│   └── test-queries.md
└── evolution/            # Evolution Layer
    ├── gotchas.md
    ├── failure-cases.md
    └── CHANGELOG.md
```

## Execution Approach

### Bước 1: Xác định Data Sources

Phân tích nguồn dữ liệu:
- Structured data (database, CSV, JSON)?
- Unstructured data (PDF, docs, web)?
- Semi-structured (emails, tickets)?
- Tần suất cập nhật?

### Bước 2: Thiết kế Chunking Strategy

Quyết định chunking:
- **Chunk size**: 512-1024 tokens thường tốt
- **Chunk overlap**: 10-20% để maintain context
- **Metadata**: Thêm source, date, section, author

Mẫu chunking config trong `config/chunking.md`:

```markdown
## Chunking Strategy

### Configuration
- **Model**: text-embedding-3-small (OpenAI) / Claude compatible
- **Chunk size**: 800 tokens
- **Overlap**: 100 tokens
- **Separator**: "\n\n", "\n", " "

### Metadata to Extract
- Source file
- Section/heading
- Page number (if applicable)
- Author (if applicable)
- Date created/modified

### Special Handling
- Code blocks: Keep intact, no split
- Tables: Extract as structured data
- Images: Reference, don't embed
```

### Bước 3: Thiết kế Retrieval Strategy

Trong `config/retrieval.md`:

```markdown
## Retrieval Configuration

### Primary Strategy: Hybrid Search
- Vector similarity (semantic) + BM25 (keyword)
- Weight: 70% semantic, 30% keyword

### Top-K: 5-10 results
### Reranking: Yes (cross-encoder)

### Query Expansion
- Use LLM to expand user query with synonyms
- Include both technical and casual terms

### Filters
- Date range (if applicable)
- Source type
- Document category
```

### Bước 4: Xây dựng Ingestion Pipeline

Trong `ingestion/pipeline.md`:

```markdown
## Ingestion Pipeline

### Step 1: Source Extraction
- Parse documents (PDF, DOCX, MD, etc.)
- Extract text and metadata

### Step 2: Cleaning
- Remove noise (headers, footers, page numbers)
- Normalize whitespace
- Handle special characters

### Step 3: Transformation
- Apply chunking strategy
- Generate embeddings
- Store in vector DB

### Step 4: Verification
- Spot-check chunks
- Verify metadata
- Test retrieval
```

### Bước 5: Thiết kế Knowledge Layer

Trong `knowledge/`:
- `domain.md` - Domain context cần thiết
- `quality-guidelines.md` - Hướng dẫn về chất lượng data

### Bước 6: Verify bằng verify-agent-output

Kiểm tra RAG system:
- Retrieval accuracy?
- Context quality?
- Hallucination rate?
- Response latency?

## Popular Stack Options

### Option A: Claude + Pinecone
- Pinecone for vector DB
- Claude for generation
- LangChain or direct API

### Option B: Claude + Chroma (Local)
- Chroma for local vector DB
- Claude via API
- Streamlit for UI

### Option C: Full Open Source
- Ollama for LLM
- Chroma for vector DB
- LangChain.js for orchestration

### Option D: AWS / GCP
- Bedrock (Claude) for LLM
- Kendra or Cloud Search for retrieval
- S3 for storage

## Quality Criteria

- [ ] Chunking strategy phù hợp với data type
- [ ] Metadata đầy đủ cho filtering
- [ ] Retrieval strategy rõ ràng
- [ ] Có test queries cho verification
- [ ] Ingestion pipeline có error handling
- [ ] Có backup/restore strategy

## Edge Cases

- **Very long documents**: Chunking strategy phải handle được
- **Multilingual data**: Cân nhắc multilingual embeddings
- **Real-time updates**: Thiết kế incremental update
- **Sensitive data**: Có access control và PII handling
- **Query ambiguity**: Có fallback strategy khi retrieval fails

## References

- Xem `agent-system-design` cho nguyên tắc thiết kế
- Xem `verify-agent-output` để verify RAG system
- Xem `evolve-agent-skill` để cập nhật từ retrieval failures

## Quy uoc noi dung

- Khong dung emoji, icon trang tri, hay ky hieu kieu icon trong bat ky markdown nao.
- Checklist: PASS, FAIL, PARTIAL, NEEDS REVISION.
- Anti-pattern: tien to [BAD] hoac "Wrong:", khong dung ky hieu Unicode.
- Tat ca RAG system tao bang skill nay deu phai co quy uoc nay trong tai lieu di kem.
- Tac vu khong trivial: lap ke hoach co buoc verify; co bang chung truoc khi coi la xong.
- Chi tiet: xem `.cursor/rules/skillai-conventions.mdc` trong thu muc nay.
