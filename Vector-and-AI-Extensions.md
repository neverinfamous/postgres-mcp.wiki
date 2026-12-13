# Vector and AI Extensions

postgres-mcp provides comprehensive support for AI/ML workloads through **pgvector** (16 tools) and **pgcrypto** (9 tools).

---

## pgvector (16 Tools)

pgvector enables vector similarity search for AI/ML applications including semantic search, recommendation systems, and RAG (Retrieval Augmented Generation).

### Installation

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

### Tools

| Tool                         | Description                                    |
| ---------------------------- | ---------------------------------------------- |
| `pg_vector_create_extension` | Enable pgvector extension                      |
| `pg_vector_add_column`       | Add a vector column to a table                 |
| `pg_vector_insert`           | Insert vector embeddings                       |
| `pg_vector_batch_insert`     | Efficiently insert multiple vectors            |
| `pg_vector_search`           | Similarity search with cosine/L2/inner product |
| `pg_vector_create_index`     | Create IVFFlat or HNSW index                   |
| `pg_vector_distance`         | Calculate distance between two vectors         |
| `pg_vector_normalize`        | Normalize a vector to unit length              |
| `pg_vector_aggregate`        | Calculate average vector                       |
| `pg_vector_cluster`          | K-means clustering on vectors                  |
| `pg_vector_index_optimize`   | Recommend optimal index parameters             |
| `pg_hybrid_search`           | Combined vector + full-text search             |
| `pg_vector_performance`      | Analyze vector search performance              |
| `pg_vector_dimension_reduce` | Reduce vector dimensions                       |
| `pg_vector_embed`            | Generate text embeddings (demo)                |
| `pg_vector_validate`         | Validate vector dimensions                     |

### Index Types

| Type        | Best For                      | Trade-offs                      |
| ----------- | ----------------------------- | ------------------------------- |
| **IVFFlat** | Large datasets, batch updates | Faster build, requires training |
| **HNSW**    | Real-time search, high recall | Slower build, better accuracy   |

### Example: Create Vector Table

```sql
-- Create table with 1536-dimension vectors (OpenAI embeddings)
CREATE TABLE documents (
  id SERIAL PRIMARY KEY,
  content TEXT,
  embedding vector(1536)
);

-- Create HNSW index for fast search
CREATE INDEX ON documents
USING hnsw (embedding vector_cosine_ops);
```

### Example: Similarity Search

```sql
-- Find 10 most similar documents
SELECT id, content,
       embedding <=> '[0.1, 0.2, ...]' AS distance
FROM documents
ORDER BY embedding <=> '[0.1, 0.2, ...]'
LIMIT 10;
```

### Distance Operators

| Operator | Function        | Use Case              |
| -------- | --------------- | --------------------- |
| `<->`    | L2 distance     | General purpose       |
| `<=>`    | Cosine distance | Normalized vectors    |
| `<#>`    | Inner product   | Maximum inner product |

---

## pgcrypto (9 Tools)

pgcrypto provides cryptographic functions for hashing, encryption, and UUID generation.

### Installation

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
```

### Tools

| Tool                           | Description                                   |
| ------------------------------ | --------------------------------------------- |
| `pg_pgcrypto_create_extension` | Enable pgcrypto extension                     |
| `pg_pgcrypto_hash`             | Generate cryptographic hashes (SHA-256, etc.) |
| `pg_pgcrypto_hmac`             | Generate HMAC signatures                      |
| `pg_pgcrypto_encrypt`          | Encrypt data with AES/3DES                    |
| `pg_pgcrypto_decrypt`          | Decrypt encrypted data                        |
| `pg_pgcrypto_gen_random_uuid`  | Generate UUIDv4                               |
| `pg_pgcrypto_gen_random_bytes` | Generate random bytes                         |
| `pg_pgcrypto_gen_salt`         | Generate salt for password hashing            |
| `pg_pgcrypto_crypt`            | Password hashing with bcrypt/scrypt           |

### Example: Password Hashing

```sql
-- Hash password with bcrypt
SELECT crypt('my_password', gen_salt('bf', 10));

-- Verify password
SELECT (crypt('my_password', stored_hash) = stored_hash) AS valid;
```

### Example: Data Encryption

```sql
-- Encrypt sensitive data
SELECT encrypt('secret data', 'encryption_key', 'aes');

-- Decrypt data
SELECT decrypt(encrypted_column, 'encryption_key', 'aes');
```

### Supported Algorithms

| Category       | Algorithms                            |
| -------------- | ------------------------------------- |
| **Hashing**    | MD5, SHA-1, SHA-256, SHA-384, SHA-512 |
| **Encryption** | AES, 3DES, Blowfish                   |
| **Password**   | bcrypt, scrypt, crypt                 |

---

## Tool Filtering for AI Workloads

### Curated Meta-Groups (Includes `core` + `codemode`)

```bash
# AI & semantic search: core, vector, text, codemode (54 tools)
--tool-filter ai-vector

# AI & semantic search + pgcrypto (63 tools)
--tool-filter ai-vector,+pgcrypto

# Security & crypto administration: core, security, roles, pgcrypto, codemode (55 tools)
--tool-filter dba-secure

# All extension groups + codemode (62 tools)
--tool-filter extensions
```

### Raw Extension Groups

Raw group whitelists do not auto-inject `codemode`; append `,codemode` if `pg_execute_code` is needed:

```bash
# Both extensions (25 tools; add ,codemode for 26)
--tool-filter vector,pgcrypto

# pgvector only (16 tools; add ,codemode for 17)
--tool-filter vector
```

---

## Related Resources

| Resource      | URI                 | Description                                |
| ------------- | ------------------- | ------------------------------------------ |
| Vector Status | `postgres://vector` | pgvector columns, indexes, recommendations |
| Crypto Status | `postgres://crypto` | pgcrypto availability, security tips       |

---

## Related Prompts

| Prompt              | Description                   |
| ------------------- | ----------------------------- |
| `pg_setup_pgvector` | Complete pgvector setup guide |
| `pg_setup_pgcrypto` | Complete pgcrypto setup guide |

---

## Related

- **[Extension-Overview](Extension-Overview)** - All supported extensions
- **[Tool-Filtering](Tool-Filtering)** - Filter configuration
