# Documentação da API MegaRAG

Referência completa da API para integrar o MegaRAG com seu painel de administração ou aplicações externas.

**URL Base:** `https://seu-dominio.com` (ou `http://localhost:3000` para desenvolvimento local)

---

## Índice

1. [Autenticação](#autenticação)
2. [Endpoints Públicos](#endpoints-públicos)
3. [API Admin](#api-admin)
4. [API V1 (Autenticação por API Key)](#api-v1-autenticação-por-api-key)
5. [Formato de Resposta](#formato-de-resposta)
6. [Códigos de Erro](#códigos-de-erro)
7. [Limites de Taxa](#limites-de-taxa)
8. [Exemplos de Código](#exemplos-de-código)

---

## Autenticação

O MegaRAG usa dois métodos de autenticação:

### 1. Sessão Admin (baseada em Cookie)
Para acesso ao painel de administração. O login cria um cookie seguro HTTP-only.

```bash
# Login
curl -X POST https://seu-dominio.com/api/admin/login \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@exemplo.com", "password": "sua-senha"}' \
  -c cookies.txt

# Usar sessão para requisições subsequentes
curl https://seu-dominio.com/api/admin/organizations \
  -b cookies.txt
```

### 2. API Key (Bearer Token)
Para acesso programático à API V1.

```bash
curl https://seu-dominio.com/api/v1/documents \
  -H "Authorization: Bearer mr_live_xxxxxxxxxxxxxxxxxxxx"
```

---

## Endpoints Públicos

### Verificação de Saúde

Verifica o status do sistema e a saúde dos serviços.

```http
GET /api/health
```

**Resposta:**
```json
{
  "status": "healthy",
  "version": "1.0.0",
  "timestamp": "2025-12-21T01:00:00.000Z",
  "services": {
    "api": { "status": "healthy" },
    "database": { "status": "healthy", "latency_ms": 12 },
    "storage": { "status": "healthy", "latency_ms": 45 },
    "docling": { "status": "healthy", "latency_ms": 8 }
  },
  "uptime_seconds": 86400
}
```

**Exemplo cURL:**
```bash
curl https://seu-dominio.com/api/health
```

---

## API Admin

Todos os endpoints admin requerem autenticação de sessão (baseada em cookie).

### Autenticação

#### Login

```http
POST /api/admin/login
```

**Corpo da Requisição:**
```json
{
  "email": "admin@exemplo.com",
  "password": "sua-senha"
}
```

**Resposta:**
```json
{
  "success": true,
  "data": {
    "message": "Login realizado com sucesso",
    "user": {
      "id": "uuid",
      "org_id": "uuid",
      "role": "owner"
    }
  }
}
```

**Exemplo cURL:**
```bash
curl -X POST https://seu-dominio.com/api/admin/login \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@exemplo.com", "password": "segredo"}' \
  -c cookies.txt
```

#### Logout

```http
POST /api/admin/logout
```

**Exemplo cURL:**
```bash
curl -X POST https://seu-dominio.com/api/admin/logout -b cookies.txt
```

#### Verificar Sessão

```http
GET /api/admin/session
```

**Resposta:**
```json
{
  "success": true,
  "data": {
    "authenticated": true,
    "user": {
      "id": "uuid",
      "email": "admin@exemplo.com",
      "role": "owner",
      "org_id": "uuid",
      "org_name": "Minha Organização"
    }
  }
}
```

---

### Gerenciamento de Organização

#### Obter Organização

```http
GET /api/admin/organizations
```

**Resposta:**
```json
{
  "success": true,
  "data": {
    "organizations": [{
      "id": "uuid",
      "name": "Minha Organização",
      "slug": "minha-org",
      "has_gemini_key": true,
      "settings": {},
      "created_at": "2025-12-20T10:00:00Z"
    }]
  }
}
```

#### Criar Organização

```http
POST /api/admin/organizations
```

**Corpo da Requisição:**
```json
{
  "name": "Nova Organização",
  "slug": "nova-org",
  "admin_email": "admin@novaorg.com",
  "admin_password": "senha-segura",
  "gemini_api_key": "chave-gemini-opcional"
}
```

#### Atualizar Organização

```http
PATCH /api/admin/organizations/{orgId}
```

**Corpo da Requisição:**
```json
{
  "name": "Nome Atualizado",
  "gemini_api_key": "nova-chave-api",
  "settings": {
    "max_file_size_mb": 200
  }
}
```

---

### Estatísticas do Dashboard

```http
GET /api/admin/organizations/{orgId}/stats
```

**Resposta:**
```json
{
  "success": true,
  "data": {
    "documents": {
      "total": 150,
      "completed": 145,
      "processing": 3,
      "pending": 1,
      "failed": 1
    },
    "chunks": 12500,
    "entities": 3200,
    "relations": 8500,
    "chat_sessions": 45,
    "api_keys": 3,
    "usage": {
      "api_requests": 15000,
      "llm_calls": 2500,
      "embeddings": 8000,
      "storage_bytes": 524288000
    },
    "recent_documents": [
      {
        "id": "uuid",
        "file_name": "relatorio.pdf",
        "file_type": "application/pdf",
        "status": "completed",
        "created_at": "2025-12-21T00:30:00Z"
      }
    ],
    "entity_types": [
      { "type": "PERSON", "count": 850 },
      { "type": "ORGANIZATION", "count": 620 },
      { "type": "LOCATION", "count": 480 }
    ]
  }
}
```

**Exemplo cURL:**
```bash
curl https://seu-dominio.com/api/admin/organizations/{orgId}/stats \
  -b cookies.txt
```

---

### Estatísticas de Uso

```http
GET /api/admin/organizations/{orgId}/usage
```

**Parâmetros de Query:**
| Parâmetro | Tipo | Padrão | Descrição |
|-----------|------|--------|-----------|
| period | string | month | `month`, `week`, ou `custom` |
| start_date | string | - | Data ISO para período personalizado |
| end_date | string | - | Data ISO para período personalizado |

**Exemplos cURL:**
```bash
# Uso do mês atual
curl "https://seu-dominio.com/api/admin/organizations/{orgId}/usage" \
  -b cookies.txt

# Últimos 7 dias
curl "https://seu-dominio.com/api/admin/organizations/{orgId}/usage?period=week" \
  -b cookies.txt

# Período personalizado
curl "https://seu-dominio.com/api/admin/organizations/{orgId}/usage?period=custom&start_date=2025-12-01&end_date=2025-12-21" \
  -b cookies.txt
```

---

### Gerenciamento de API Keys

#### Listar API Keys

```http
GET /api/admin/organizations/{orgId}/api-keys
```

**Resposta:**
```json
{
  "success": true,
  "data": {
    "api_keys": [
      {
        "id": "uuid",
        "key_prefix": "mr_live_abc",
        "name": "API Key de Produção",
        "scopes": ["read", "write"],
        "last_used_at": "2025-12-21T00:45:00Z",
        "expires_at": null,
        "created_at": "2025-12-01T10:00:00Z",
        "is_active": true
      }
    ]
  }
}
```

#### Criar API Key

```http
POST /api/admin/organizations/{orgId}/api-keys
```

**Corpo da Requisição:**
```json
{
  "name": "Nova API Key",
  "scopes": ["read", "write"],
  "expires_in_days": 90
}
```

**Resposta:**
```json
{
  "success": true,
  "data": {
    "api_key": {
      "id": "uuid",
      "key": "mr_live_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
      "key_prefix": "mr_live_xxx",
      "name": "Nova API Key",
      "scopes": ["read", "write"],
      "expires_at": "2025-03-21T00:00:00Z"
    },
    "message": "API key criada. Armazene esta chave com segurança - ela não será mostrada novamente."
  }
}
```

**Exemplo cURL:**
```bash
curl -X POST https://seu-dominio.com/api/admin/organizations/{orgId}/api-keys \
  -H "Content-Type: application/json" \
  -d '{"name": "Minha API Key", "scopes": ["read", "write"]}' \
  -b cookies.txt
```

#### Deletar API Key

```http
DELETE /api/admin/organizations/{orgId}/api-keys/{keyId}
```

---

### Gerenciamento de Entidades

#### Listar Entidades

```http
GET /api/admin/organizations/{orgId}/entities
```

**Parâmetros de Query:**
| Parâmetro | Tipo | Padrão | Descrição |
|-----------|------|--------|-----------|
| page | number | 1 | Número da página |
| limit | number | 50 | Itens por página (máx 100) |
| type | string | - | Filtrar por tipo de entidade |
| search | string | - | Buscar por nome |

**Resposta:**
```json
{
  "success": true,
  "data": {
    "entities": [
      {
        "id": "uuid",
        "name": "João Silva",
        "entity_type": "PERSON",
        "description": "CEO da Acme Corp",
        "embedding": null,
        "source_chunk_ids": ["chunk-1", "chunk-2"],
        "workspace": "org-id",
        "created_at": "2025-12-20T15:00:00Z"
      }
    ],
    "available_types": ["PERSON", "ORGANIZATION", "LOCATION", "EVENT", "CONCEPT"],
    "pagination": {
      "page": 1,
      "limit": 50,
      "total": 3200,
      "total_pages": 64
    }
  }
}
```

**Exemplos cURL:**
```bash
# Listar todas as entidades
curl "https://seu-dominio.com/api/admin/organizations/{orgId}/entities" \
  -b cookies.txt

# Filtrar por tipo
curl "https://seu-dominio.com/api/admin/organizations/{orgId}/entities?type=PERSON" \
  -b cookies.txt

# Buscar por nome
curl "https://seu-dominio.com/api/admin/organizations/{orgId}/entities?search=João" \
  -b cookies.txt
```

#### Deletar Entidades em Massa

```http
DELETE /api/admin/organizations/{orgId}/entities
```

**Corpo da Requisição:**
```json
{
  "entity_ids": ["uuid-1", "uuid-2", "uuid-3"]
}
```

---

### Gerenciamento de Relações

#### Listar Relações

```http
GET /api/admin/organizations/{orgId}/relations
```

**Parâmetros de Query:**
| Parâmetro | Tipo | Padrão | Descrição |
|-----------|------|--------|-----------|
| page | number | 1 | Número da página |
| limit | number | 50 | Itens por página (máx 100) |
| type | string | - | Filtrar por tipo de relação |
| search | string | - | Buscar origem/destino/descrição |

**Resposta:**
```json
{
  "success": true,
  "data": {
    "relations": [
      {
        "id": "uuid",
        "source_entity": "João Silva",
        "target_entity": "Acme Corp",
        "relation_type": "TRABALHA_EM",
        "description": "João Silva é o CEO da Acme Corp",
        "source_chunk_ids": ["chunk-1"],
        "workspace": "org-id",
        "created_at": "2025-12-20T15:00:00Z"
      }
    ],
    "available_types": ["TRABALHA_EM", "LOCALIZADO_EM", "PARTE_DE", "RELACIONADO_A"],
    "pagination": {
      "page": 1,
      "limit": 50,
      "total": 8500,
      "total_pages": 170
    }
  }
}
```

#### Deletar Relações em Massa

```http
DELETE /api/admin/organizations/{orgId}/relations
```

**Corpo da Requisição:**
```json
{
  "relation_ids": ["uuid-1", "uuid-2"]
}
```

---

### Grafo de Conhecimento

Obtém dados de visualização do grafo (nós e arestas).

```http
GET /api/admin/organizations/{orgId}/knowledge-graph
```

**Parâmetros de Query:**
| Parâmetro | Tipo | Padrão | Descrição |
|-----------|------|--------|-----------|
| limit | number | 100 | Máx de nós a retornar (máx 500) |
| entity_type | string | - | Filtrar por tipo de entidade |
| center | string | - | ID da entidade para centralizar o grafo |

**Resposta:**
```json
{
  "success": true,
  "data": {
    "nodes": [
      {
        "id": "uuid-1",
        "name": "João Silva",
        "type": "PERSON",
        "description": "CEO"
      },
      {
        "id": "uuid-2",
        "name": "Acme Corp",
        "type": "ORGANIZATION",
        "description": "Empresa de tecnologia"
      }
    ],
    "edges": [
      {
        "id": "rel-uuid",
        "source": "uuid-1",
        "target": "uuid-2",
        "type": "TRABALHA_EM",
        "description": "CEO de"
      }
    ],
    "available_entity_types": ["PERSON", "ORGANIZATION", "LOCATION"],
    "meta": {
      "node_count": 100,
      "edge_count": 250,
      "limit_applied": 100
    }
  }
}
```

**Exemplos cURL:**
```bash
# Grafo completo (limitado)
curl "https://seu-dominio.com/api/admin/organizations/{orgId}/knowledge-graph" \
  -b cookies.txt

# Centralizar em entidade específica
curl "https://seu-dominio.com/api/admin/organizations/{orgId}/knowledge-graph?center=entity-uuid" \
  -b cookies.txt

# Filtrar por tipo de entidade
curl "https://seu-dominio.com/api/admin/organizations/{orgId}/knowledge-graph?entity_type=PERSON&limit=50" \
  -b cookies.txt
```

---

## API V1 (Autenticação por API Key)

Endpoints de API de produção para acesso programático. Todos os endpoints requerem autenticação por API key.

### Documentos

#### Upload de Documento

```http
POST /api/v1/documents
Content-Type: multipart/form-data
Authorization: Bearer {api_key}
```

**Dados do Form:**
| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| file | File | Sim | Arquivo do documento para upload |

**Tipos de Arquivo Suportados:**
- Documentos: PDF, DOCX, PPTX, XLSX
- Texto: TXT, MD
- Imagens: JPG, PNG, GIF, WebP
- Vídeo: MP4, WebM, MOV
- Áudio: MP3, WAV, OGG, FLAC, M4A, AAC

**Tamanho Máximo do Arquivo:** 100MB (configurável)

**Resposta:**
```json
{
  "success": true,
  "data": {
    "document_id": "uuid",
    "file_name": "relatorio.pdf",
    "file_type": "application/pdf",
    "file_size": 1048576,
    "status": "pending",
    "message": "Documento enviado e processamento iniciado"
  },
  "meta": {
    "request_id": "uuid"
  }
}
```

**Exemplo cURL:**
```bash
curl -X POST https://seu-dominio.com/api/v1/documents \
  -H "Authorization: Bearer mr_live_xxxx" \
  -F "file=@/caminho/para/documento.pdf"
```

#### Listar Documentos

```http
GET /api/v1/documents
Authorization: Bearer {api_key}
```

**Parâmetros de Query:**
| Parâmetro | Tipo | Padrão | Descrição |
|-----------|------|--------|-----------|
| page | number | 1 | Número da página |
| limit | number | 50 | Itens por página (máx 100) |
| status | string | - | Filtrar por status |

**Resposta:**
```json
{
  "success": true,
  "data": {
    "documents": [
      {
        "id": "uuid",
        "file_name": "relatorio.pdf",
        "file_type": "application/pdf",
        "file_size": 1048576,
        "status": "completed",
        "metadata": {},
        "created_at": "2025-12-20T10:00:00Z",
        "updated_at": "2025-12-20T10:05:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 50,
      "total": 150,
      "total_pages": 3
    }
  }
}
```

**Exemplo cURL:**
```bash
curl "https://seu-dominio.com/api/v1/documents?status=completed" \
  -H "Authorization: Bearer mr_live_xxxx"
```

#### Obter Documento

```http
GET /api/v1/documents/{id}
Authorization: Bearer {api_key}
```

**Resposta:**
```json
{
  "success": true,
  "data": {
    "document": {
      "id": "uuid",
      "file_name": "relatorio.pdf",
      "file_type": "application/pdf",
      "file_size": 1048576,
      "status": "completed",
      "metadata": {},
      "stats": {
        "chunks_count": 45,
        "entities_count": 12
      },
      "created_at": "2025-12-20T10:00:00Z"
    }
  }
}
```

#### Deletar Documento

```http
DELETE /api/v1/documents/{id}
Authorization: Bearer {api_key}
```

**Resposta:**
```json
{
  "success": true,
  "data": {
    "deleted": true,
    "document_id": "uuid"
  }
}
```

---

### Query RAG

Executa uma query RAG contra sua coleção de documentos.

```http
POST /api/v1/query
Authorization: Bearer {api_key}
Content-Type: application/json
```

**Corpo da Requisição:**
```json
{
  "query": "Quais são os principais geradores de receita mencionados nos relatórios?",
  "mode": "mix",
  "top_k": 10,
  "system_prompt": "Você é um assistente de análise financeira.",
  "model": "gemini-2.5-flash"
}
```

**Parâmetros:**
| Campo | Tipo | Obrigatório | Padrão | Descrição |
|-------|------|-------------|--------|-----------|
| query | string | Sim | - | A pergunta a ser respondida |
| mode | string | Não | mix | Modo de query (veja abaixo) |
| top_k | number | Não | 10 | Número de resultados (1-50) |
| system_prompt | string | Não | - | Prompt de sistema personalizado |
| model | string | Não | gemini-2.5-flash | Modelo LLM a usar |

**Modos de Query:**
| Modo | Descrição |
|------|-----------|
| naive | Busca vetorial apenas em chunks |
| local | Busca entidades, obtém chunks relacionados |
| global | Busca relações, percorre grafo de conhecimento |
| hybrid | Combina local + global |
| mix | Híbrido completo (chunks + entidades + relações) - **recomendado** |

**Resposta:**
```json
{
  "success": true,
  "data": {
    "response": "Com base nos documentos, os principais geradores de receita são...",
    "sources": [
      {
        "document_id": "uuid",
        "document_name": "Relatório Q4.pdf",
        "chunk_id": "chunk-uuid",
        "content": "A receita aumentou 25% impulsionada por...",
        "score": 0.92
      }
    ],
    "entities": [
      {
        "name": "Q4 2024",
        "type": "DATE",
        "relevance": 0.95
      }
    ],
    "mode_used": "mix"
  },
  "meta": {
    "request_id": "uuid",
    "usage": {
      "input_tokens": 1250,
      "output_tokens": 450
    }
  }
}
```

**Exemplo cURL:**
```bash
curl -X POST https://seu-dominio.com/api/v1/query \
  -H "Authorization: Bearer mr_live_xxxx" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "Quais são as principais descobertas?",
    "mode": "mix",
    "top_k": 5
  }'
```

---

### Sessões de Chat

#### Criar Sessão de Chat

```http
POST /api/v1/chat
Authorization: Bearer {api_key}
Content-Type: application/json
```

**Corpo da Requisição:**
```json
{
  "title": "Chat de Análise Financeira",
  "system_prompt": "Você é um analista financeiro prestativo.",
  "model": "gemini-2.5-flash"
}
```

**Resposta:**
```json
{
  "success": true,
  "data": {
    "session_id": "uuid",
    "title": "Chat de Análise Financeira",
    "system_prompt": "Você é um analista financeiro prestativo.",
    "model": "gemini-2.5-flash"
  }
}
```

#### Listar Sessões de Chat

```http
GET /api/v1/chat
Authorization: Bearer {api_key}
```

**Parâmetros de Query:**
| Parâmetro | Tipo | Padrão | Descrição |
|-----------|------|--------|-----------|
| page | number | 1 | Número da página |
| limit | number | 20 | Itens por página (máx 50) |

#### Obter Sessão de Chat

```http
GET /api/v1/chat/{sessionId}
Authorization: Bearer {api_key}
```

#### Deletar Sessão de Chat

```http
DELETE /api/v1/chat/{sessionId}
Authorization: Bearer {api_key}
```

#### Enviar Mensagem

```http
POST /api/v1/chat/{sessionId}/messages
Authorization: Bearer {api_key}
Content-Type: application/json
```

**Corpo da Requisição:**
```json
{
  "message": "Resuma o desempenho financeiro do Q4",
  "mode": "mix",
  "top_k": 10
}
```

**Resposta:**
```json
{
  "success": true,
  "data": {
    "user_message": {
      "id": "uuid",
      "role": "user",
      "content": "Resuma o desempenho financeiro do Q4"
    },
    "assistant_message": {
      "id": "uuid",
      "role": "assistant",
      "content": "Com base nos documentos, o Q4 mostrou...",
      "sources": [...],
      "entities": [...]
    }
  }
}
```

#### Obter Mensagens

```http
GET /api/v1/chat/{sessionId}/messages
Authorization: Bearer {api_key}
```

---

## Formato de Resposta

Todas as respostas da API seguem um formato consistente:

### Resposta de Sucesso
```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "request_id": "uuid",
    "usage": { ... }
  }
}
```

### Resposta de Erro
```json
{
  "success": false,
  "error": {
    "code": "CODIGO_ERRO",
    "message": "Mensagem legível por humanos",
    "details": { ... }
  },
  "meta": {
    "request_id": "uuid"
  }
}
```

---

## Códigos de Erro

| Código | Status HTTP | Descrição |
|--------|-------------|-----------|
| INVALID_REQUEST | 400 | Parâmetros de requisição inválidos |
| UNAUTHORIZED | 401 | Autenticação ausente ou inválida |
| FORBIDDEN | 403 | Permissões insuficientes |
| NOT_FOUND | 404 | Recurso não encontrado |
| RATE_LIMIT_EXCEEDED | 429 | Muitas requisições |
| GEMINI_KEY_MISSING | 400 | Chave Gemini da organização não configurada |
| SERVER_ERROR | 500 | Erro interno do servidor |

---

## Limites de Taxa

Limites de taxa são aplicados por organização:

| Tier | Requisições API/min | Uploads/hora | Requisições Query/min |
|------|---------------------|--------------|----------------------|
| Free | 60 | 10 | 20 |
| Pro | 300 | 100 | 100 |
| Enterprise | Ilimitado | Ilimitado | Ilimitado |

Headers de limite de taxa são incluídos nas respostas:
```
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 45
X-RateLimit-Reset: 1703145600
```

---

## Exemplos de Código

### JavaScript/TypeScript

```typescript
const MEGARAG_API_KEY = 'mr_live_xxxxxxxxxxxx';
const BASE_URL = 'https://seu-dominio.com';

// Upload de documento
async function uploadDocument(file: File) {
  const formData = new FormData();
  formData.append('file', file);

  const response = await fetch(`${BASE_URL}/api/v1/documents`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${MEGARAG_API_KEY}`,
    },
    body: formData,
  });

  return response.json();
}

// Query em documentos
async function query(question: string, mode = 'mix') {
  const response = await fetch(`${BASE_URL}/api/v1/query`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${MEGARAG_API_KEY}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      query: question,
      mode,
      top_k: 10,
    }),
  });

  return response.json();
}

// Uso
const result = await query('Quais são os principais tópicos nos meus documentos?');
console.log(result.data.response);
```

### Python

```python
import requests

MEGARAG_API_KEY = 'mr_live_xxxxxxxxxxxx'
BASE_URL = 'https://seu-dominio.com'

headers = {
    'Authorization': f'Bearer {MEGARAG_API_KEY}',
}

# Upload de documento
def upload_document(file_path: str):
    with open(file_path, 'rb') as f:
        files = {'file': f}
        response = requests.post(
            f'{BASE_URL}/api/v1/documents',
            headers=headers,
            files=files
        )
    return response.json()

# Query em documentos
def query(question: str, mode: str = 'mix'):
    response = requests.post(
        f'{BASE_URL}/api/v1/query',
        headers={**headers, 'Content-Type': 'application/json'},
        json={
            'query': question,
            'mode': mode,
            'top_k': 10
        }
    )
    return response.json()

# Uso
result = query('Quais são os principais tópicos nos meus documentos?')
print(result['data']['response'])
```

### Referência Rápida cURL

```bash
# Definir sua API key
export MEGARAG_API_KEY="mr_live_xxxxxxxxxxxx"
export MEGARAG_URL="https://seu-dominio.com"

# Upload de documento
curl -X POST "$MEGARAG_URL/api/v1/documents" \
  -H "Authorization: Bearer $MEGARAG_API_KEY" \
  -F "file=@documento.pdf"

# Listar documentos
curl "$MEGARAG_URL/api/v1/documents" \
  -H "Authorization: Bearer $MEGARAG_API_KEY"

# Query
curl -X POST "$MEGARAG_URL/api/v1/query" \
  -H "Authorization: Bearer $MEGARAG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Resuma os documentos", "mode": "mix"}'

# Criar sessão de chat
curl -X POST "$MEGARAG_URL/api/v1/chat" \
  -H "Authorization: Bearer $MEGARAG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"title": "Meu Chat"}'

# Enviar mensagem
curl -X POST "$MEGARAG_URL/api/v1/chat/{session_id}/messages" \
  -H "Authorization: Bearer $MEGARAG_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"message": "Olá, o que você pode me dizer sobre os documentos?"}'
```

---

## Guia de Integração do Painel Admin

### Passo 1: Criar Organização & Obter API Key

```bash
# 1. Criar organização (endpoint público)
curl -X POST https://seu-dominio.com/api/admin/organizations \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Minha Empresa",
    "slug": "minha-empresa",
    "admin_email": "admin@minhaempresa.com",
    "admin_password": "senha-segura",
    "gemini_api_key": "sua-chave-gemini"
  }'

# 2. Login para obter sessão
curl -X POST https://seu-dominio.com/api/admin/login \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@minhaempresa.com", "password": "senha-segura"}' \
  -c cookies.txt

# 3. Criar API key para acesso programático
curl -X POST "https://seu-dominio.com/api/admin/organizations/{orgId}/api-keys" \
  -H "Content-Type: application/json" \
  -d '{"name": "Chave de Produção", "scopes": ["read", "write"]}' \
  -b cookies.txt
```

### Passo 2: Busca de Dados do Dashboard

```javascript
// Buscar todos os dados do dashboard
async function fetchDashboard(orgId: string) {
  const [stats, usage, recentDocs] = await Promise.all([
    fetch(`/api/admin/organizations/${orgId}/stats`).then(r => r.json()),
    fetch(`/api/admin/organizations/${orgId}/usage`).then(r => r.json()),
    fetch(`/api/v1/documents?limit=10`).then(r => r.json()),
  ]);

  return {
    stats: stats.data,
    usage: usage.data,
    recentDocs: recentDocs.data.documents,
  };
}
```

### Passo 3: Visualização do Grafo de Conhecimento

```javascript
// Buscar dados do grafo para D3.js / vis.js / cytoscape
async function fetchKnowledgeGraph(orgId: string, options = {}) {
  const params = new URLSearchParams({
    limit: options.limit || 100,
    ...(options.entityType && { entity_type: options.entityType }),
    ...(options.centerEntity && { center: options.centerEntity }),
  });

  const response = await fetch(
    `/api/admin/organizations/${orgId}/knowledge-graph?${params}`
  );
  const { data } = await response.json();

  // Transformar para biblioteca de visualização
  return {
    nodes: data.nodes.map(n => ({
      id: n.id,
      label: n.name,
      group: n.type,
      title: n.description,
    })),
    edges: data.edges.map(e => ({
      from: e.source,
      to: e.target,
      label: e.type,
      title: e.description,
    })),
  };
}
```

---

## Webhooks (Em Breve)

Configure webhooks para receber notificações em tempo real:

- `document.uploaded` - Upload de documento iniciado
- `document.processed` - Processamento de documento concluído
- `document.failed` - Processamento de documento falhou
- `query.completed` - Query concluída
- `usage.threshold` - Limite de uso atingido

---

## Suporte

- **Documentação:** https://seu-dominio.com/docs
- **Status da API:** https://seu-dominio.com/api/health
- **Email de Suporte:** suporte@seu-dominio.com
