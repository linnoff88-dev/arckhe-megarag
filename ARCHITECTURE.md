# Guia de Arquitetura MegaRAG

> Um sistema abrangente de RAG (Geraçêo Aumentada por Recuperaçêo) Multimodal construído com Next.js, Supabase e Google Gemini AI.

---

## Índice

1. [Visêo Geral do Sistema](#visêo-geral-do-sistema)
2. [Arquitetura de Alto Nível](#arquitetura-de-alto-nível)
3. [Fases de Desenvolvimento](#fases-de-desenvolvimento)
4. [Stack Tecnológica](#stack-tecnológica)
5. [Fluxo de Dados](#fluxo-de-dados)
6. [Schema do Banco de Dados](#schema-do-banco-de-dados)
7. [Pipeline de Processamento](#pipeline-de-processamento)
8. [Sistema de Query RAG](#sistema-de-query-rag)
9. [Arquitetura de Componentes](#arquitetura-de-componentes)
10. [Referência da API](#referência-da-api)
11. [Deploy](#deploy)

---

## Visêo Geral do Sistema

```
╔═══════════════════════════════════════════════════════════════════════════════╗
║                              SISTEMA MEGARAG                                   ║
║                                                                                ║
║   ┌─────────────────────────────────────────────────────────────────────────┐ ║
║   │                    Plataforma RAG Multi-Modal                           │ ║
║   │                                                                          │ ║
║   │  • Upload de QUALQUER tipo de arquivo (PDF, DOCX, MP4, MP3, Imagens)   │ ║
║   │  • Extraçêo e compreensêo automática de conteúdo                        │ ║
║   │  • Grafo de Conhecimento com entidades e relacionamentos                │ ║
║   │  • 5 Modos de Query: naive, local, global, hybrid, mix                 │ ║
║   │  • Interface de chat com citações de fonte                              │ ║
║   └─────────────────────────────────────────────────────────────────────────┘ ║
╚═══════════════════════════════════════════════════════════════════════════════╝
```

---

## Arquitetura de Alto Nível

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                               CAMADA DO CLIENTE                                   │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐                   │
│  │    Dashboard    │  │   Página Chat   │  │ Explorador de   │                   │
│  │   /dashboard    │  │ /dashboard/chat │  │     Dados       │                   │
│  │                 │  │                 │  │ /dashboard/     │                   │
│  │  • UI Upload    │  │  • UI Chat      │  │    explorer     │                   │
│  │  • Lista Docs   │  │  • Seletor Modo │  │  • Entidades    │                   │
│  │  • Estatísticas │  │  • Fontes       │  │  • Relações     │                   │
│  └────────┬────────┘  └────────┬────────┘  └────────┬────────┘                   │
│           │                    │                    │                            │
└───────────┼────────────────────┼────────────────────┼────────────────────────────┘
            │                    │                    │
            ▼                    ▼                    ▼
┌──────────────────────────────────────────────────────────────────────────────────┐
│                                CAMADA DE API                                      │
│                                                                                   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │ /api/upload │  │ /api/query  │  │ /api/chat   │  │/api/documents│             │
│  │             │  │             │  │             │  │              │             │
│  │  POST       │  │  POST       │  │  GET/POST   │  │  GET/DELETE  │             │
│  │  Upload →   │  │  Query RAG  │  │  Sessões    │  │  CRUD Docs   │             │
│  │  Processa   │  │  → Resposta │  │  Mensagens  │  │  + Chunks    │             │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └──────┬───────┘             │
│         │                │                │                │                      │
└─────────┼────────────────┼────────────────┼────────────────┼──────────────────────┘
          │                │                │                │
          ▼                ▼                ▼                ▼
┌──────────────────────────────────────────────────────────────────────────────────┐
│                           CAMADA DE PROCESSAMENTO                                 │
│                                                                                   │
│  ┌────────────────────────────────────────────────────────────────────────────┐  │
│  │                        Roteador de Processamento                           │  │
│  │                     src/lib/processing/router.ts                           │  │
│  │                                                                             │  │
│  │    Tipo de Arquivo → Mapeamento de Processador                            │  │
│  │    ┌─────────────────────────────────────────────────────────────────┐    │  │
│  │    │  TXT/MD  → text-processor      │  PDF/DOCX  → document-processor │    │  │
│  │    │  Imagens → image-processor     │  MP4/WebM  → video-processor    │    │  │
│  │    │  MP3/WAV → audio-processor     │  PPTX/XLSX → document-processor │    │  │
│  │    └─────────────────────────────────────────────────────────────────┘    │  │
│  └────────────────────────────────────────────────────────────────────────────┘  │
│                                       │                                          │
│                                       ▼                                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────────────────────┐  │
│  │   Chunking  │  │  Embedding  │  │         Extraçêo de Entidades           │  │
│  │             │  │   Gerador   │  │                                          │  │
│  │ 800 tokens  │→│ text-embed  │→│  Gemini → Entidades + Relações           │  │
│  │ 100 overlap │  │   ing-004   │  │  → Dedup → Embeddings → Armazenar       │  │
│  └─────────────┘  └─────────────┘  └─────────────────────────────────────────┘  │
│                                                                                   │
└──────────────────────────────────────────────────────────────────────────────────┘
                                        │
                                        ▼
┌──────────────────────────────────────────────────────────────────────────────────┐
│                             SERVIÇOS EXTERNOS                                     │
│                                                                                   │
│  ┌──────────────────────────────┐    ┌──────────────────────────────┐           │
│  │         SUPABASE             │    │          GEMINI AI            │           │
│  │                              │    │                               │           │
│  │  ┌─────────┐  ┌─────────┐   │    │  ┌─────────────────────────┐  │           │
│  │  │PostgreSQL│  │ Storage │   │    │  │  gemini-2.0-flash       │  │           │
│  │  │+pgvector │  │ Bucket  │   │    │  │  • Geraçêo de Conteúdo  │  │           │
│  │  │         │  │         │   │    │  │  • Visêo (Imagens)       │  │           │
│  │  │• docs   │  │• arquivos│   │    │  │  • Compreensêo de Vídeo │  │           │
│  │  │• chunks │  │• imagens │   │    │  │  • Transcriçêo de Áudio │  │           │
│  │  │• entities│ │• vídeos  │   │    │  │                          │  │           │
│  │  │• relations││• áudio   │   │    │  ├─────────────────────────┤  │           │
│  │  └─────────┘  └─────────┘   │    │  │  text-embedding-004      │  │           │
│  │                              │    │  │  768 dimensões           │  │           │
│  └──────────────────────────────┘    └──────────────────────────────┘           │
│                                                                                   │
│  ┌──────────────────────────────┐                                                │
│  │     SERVIÇO DOCLING          │    Porta 8000                                  │
│  │     (Python FastAPI)         │    endpoint /parse                             │
│  │                              │    PDF/DOCX/PPTX/XLSX → conteúdo estruturado  │
│  └──────────────────────────────┘                                                │
│                                                                                   │
└──────────────────────────────────────────────────────────────────────────────────┘
```

---

## Fases de Desenvolvimento

```
═══════════════════════════════════════════════════════════════════════════════════
                        JORNADA DE DESENVOLVIMENTO MEGARAG
═══════════════════════════════════════════════════════════════════════════════════

     FASE 1                FASE 2                FASE 3                FASE 4
  ┌───────────┐          ┌───────────┐          ┌───────────┐          ┌───────────┐
  │  CONFIG   │          │  CONFIG   │          │  UPLOAD   │          │ PROCESS.  │
  │ SUPABASE  │   ──▶    │ NEXT.JS   │   ──▶    │ ARQUIVO   │   ──▶    │  TEXTO    │
  │           │          │  PROJETO  │          │   & UI    │          │ PIPELINE  │
  └───────────┘          └───────────┘          └───────────┘          └───────────┘
       │                      │                      │                      │
       ▼                      ▼                      ▼                      ▼
  • PostgreSQL           • Next.js 14           • Drag-drop           • Chunking tokens
  • extensêo pgvector    • TypeScript           • Preview arquivo     • Aware de sentença
  • Bucket storage       • Tailwind CSS         • API Upload          • Embeddings
  • Funções RPC          • shadcn/ui            • Lista docs          • Rastreio status

     FASE 5                FASE 6                FASE 7                FASE 8
  ┌───────────┐          ┌───────────┐          ┌───────────┐          ┌───────────┐
  │ PROCESS.  │          │  VÍDEO &  │          │ EXTRAÇêO  │          │  SISTEMA  │
  │ DOCUMENTO │   ──▶    │   ÁUDIO   │   ──▶    │ ENTIDADES │   ──▶    │   QUERY   │
  │(PDF/DOCX) │          │PROCESSAM. │          │   & KG    │          │    RAG    │
  └───────────┘          └───────────┘          └───────────┘          └───────────┘
       │                      │                      │                      │
       ▼                      ▼                      ▼                      ▼
  • Serviço Docling      • Gemini File API     • 8 tipos entidade     • 5 modos query
  • Extraçêo tabelas     • Análise vídeo       • Tipos de relaçêo     • Busca vetorial
  • Extraçêo imagens     • Transcriçêo áudio   • Deduplicaçêo         • Build contexto
  • Descrever conteúdo   • Chunks timestamped  • Embeddings KG        • Citações

     FASE 9                FASE 10               FASE 11
  ┌───────────┐          ┌───────────┐          ┌───────────┐
  │ INTERFACE │          │ POLIMENTO │          │  MELHORIAS │
  │   CHAT    │   ──▶    │ & DEPLOY  │   ──▶    │ (RECENTE)  │
  │           │          │           │          │            │
  └───────────┘          └───────────┘          └───────────┘
       │                      │                      │
       ▼                      ▼                      ▼
  • UI Chat              • Modo escuro          • Uploads em massa
  • Seletor de modo      • Error boundary       • Busca Cmd+K
  • Refs de fonte        • Estados loading      • Filtros docs
  • Gestêo sessêo        • Cache LLM            • Renomear chat
                         • Streaming SSE        • Desfazer delete

═══════════════════════════════════════════════════════════════════════════════════
                           TODAS AS FASES COMPLETAS ✅
═══════════════════════════════════════════════════════════════════════════════════
```

---

## Stack Tecnológica

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                              STACK TECNOLÓGICA                                    │
├──────────────────────────────────────────────────────────────────────────────────┤
│                                                                                   │
│  FRONTEND                       BACKEND                      IA/ML               │
│  ─────────                      ───────                      ─────               │
│  ┌─────────────────┐           ┌─────────────────┐          ┌──────────────────┐│
│  │ Next.js 14      │           │ Next.js API     │          │ Gemini 2.0 Flash ││
│  │ App Router      │           │ Routes          │          │ • 1M contexto    ││
│  │                 │           │                 │          │ • Vídeo nativo   ││
│  │ React 18        │           │ Supabase JS     │          │ • Áudio nativo   ││
│  │ TypeScript      │           │ Client          │          │                  ││
│  │                 │           │                 │          │ text-embedding   ││
│  │ Tailwind CSS    │           │ Docling         │          │ -004             ││
│  │ shadcn/ui       │           │ (Python/FastAPI)│          │ 768 dimensões    ││
│  └─────────────────┘           └─────────────────┘          └──────────────────┘│
│                                                                                   │
│  ARMAZENAMENTO                  BANCO DE DADOS               FERRAMENTAS         │
│  ─────────────                  ───────────────               ───────────         │
│  ┌─────────────────┐           ┌─────────────────┐          ┌──────────────────┐│
│  │ Supabase        │           │ PostgreSQL      │          │ ESLint           ││
│  │ Storage         │           │ + pgvector      │          │ Prettier         ││
│  │                 │           │                 │          │ TypeScript       ││
│  │ • bucket        │           │ Tabelas:        │          │                  ││
│  │   documents     │           │ • documents     │          │ Vercel           ││
│  │ • limite 100MB  │           │ • chunks        │          │ (deploy)         ││
│  │ • privado       │           │ • entities      │          │                  ││
│  │                 │           │ • relations     │          │ Docker           ││
│  └─────────────────┘           │ • llm_cache     │          │ (Serviço Docling)││
│                                └─────────────────┘          └──────────────────┘│
│                                                                                   │
└──────────────────────────────────────────────────────────────────────────────────┘
```

---

## Fluxo de Dados

### Fluxo de Upload & Processamento de Documentos

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                      PIPELINE DE PROCESSAMENTO DE DOCUMENTOS                     │
└─────────────────────────────────────────────────────────────────────────────────┘

   USUÁRIO             UPLOAD                   STORAGE              PROCESSAMENTO
    │                    │                        │                        │
    │  Arrasta & Solta   │                        │                        │
    │  ──────────────▶  │                        │                        │
    │   arquivo.pdf     │   Armazenar Arquivo    │                        │
    │                   │  ─────────────────────▶│                        │
    │                   │                        │   documents/uuid/      │
    │                   │                        │   arquivo.pdf          │
    │                   │   Criar Registro DB    │                        │
    │                   │  ─────────────────────▶│                        │
    │                   │                        │   status: 'pending'    │
    │                   │                        │                        │
    │                   │   Disparar Processam.  │                        │
    │                   │  ──────────────────────────────────────────────▶│
    │                   │                        │                        │
    │                   │                        │       ROTEADOR         │
    │                   │                        │    ┌─────────────┐     │
    │                   │                        │    │ Detectar    │     │
    │                   │                        │    │ Tipo e      │     │
    │                   │                        │    │ Rotear      │     │
    │                   │                        │    └──────┬──────┘     │
    │                   │                        │           │            │
    │                   │                        │           ▼            │
    │                   │                        │    ┌─────────────┐     │
    │                   │                        │    │ PROCESSADOR │     │
    │                   │                        │    │ (ver abaixo)│     │
    │                   │                        │    └──────┬──────┘     │
    │                   │                        │           │            │
    │                   │                        │           ▼            │
    │                   │                        │    ┌─────────────┐     │
    │                   │                        │    │  CHUNKING   │     │
    │                   │                        │    │ 800 tokens  │     │
    │                   │                        │    │ 100 overlap │     │
    │                   │                        │    └──────┬──────┘     │
    │                   │                        │           │            │
    │                   │                        │           ▼            │
    │                   │                        │    ┌─────────────┐     │
    │                   │                        │    │ EMBEDDINGS  │     │
    │                   │                        │    │ Gemini      │     │
    │                   │                        │    │ text-004    │     │
    │                   │                        │    └──────┬──────┘     │
    │                   │                        │           │            │
    │                   │                        │           ▼            │
    │                   │                        │    ┌─────────────┐     │
    │                   │                        │    │  ENTIDADES  │     │
    │                   │                        │    │  Extraçêo   │     │
    │                   │                        │    │ + Relações  │     │
    │                   │                        │    └──────┬──────┘     │
    │                   │                        │           │            │
    │                   │   Armazenar Chunks     │           │            │
    │                   │  ◀──────────────────────────────────            │
    │                   │                        │                        │
    │                   │   Atualizar Status     │                        │
    │                   │  ◀──────────────────────────────────            │
    │  Processamento    │                        │   status: 'processed'  │
    │  Completo         │                        │                        │
    │  ◀───────────────│                        │                        │
    │                   │                        │                        │
```

### Fluxos Específicos por Processador

```
═══════════════════════════════════════════════════════════════════════════════════
                        FLUXOS DE PROCESSAMENTO POR TIPO DE ARQUIVO
═══════════════════════════════════════════════════════════════════════════════════

ARQUIVOS DE TEXTO (TXT, MD)
───────────────────────────
    Arquivo ──▶ Ler Conteúdo ──▶ Chunking Tokens ──▶ Embeddings ──▶ Entidades ──▶ Armazenar
                                    (800/100)

DOCUMENTOS (PDF, DOCX, PPTX, XLSX)
──────────────────────────────────
    Arquivo ──▶ Serviço Docling ──▶ Extrair Conteúdo ──▶ Processamento por Tipo ──▶ Armazenar
                │
                ├── Blocos de Texto ──▶ Chunking ──▶ Embeddings
                ├── Tabelas ──▶ Gemini Descreve ──▶ Embeddings
                └── Imagens ──▶ Gemini Vision ──▶ Embeddings

IMAGENS (JPG, PNG, GIF, WebP)
─────────────────────────────
    Arquivo ──▶ Gemini Vision ──▶ Gerar Descriçêo ──▶ Embeddings ──▶ Armazenar
                                  "Descreva esta imagem
                                   para busca semântica"

VÍDEO (MP4, WebM, MOV, AVI)
───────────────────────────
    Arquivo ──▶ Upload Gemini ──▶ Aguardar Processam. ──▶ Analisar Vídeo ──▶ Armazenar
                File API            (polling)              │
                                                          ├── Chunk visêo geral
                                                          ├── Chunks momentos-chave
                                                          └── Chunks segmentos 30s

ÁUDIO (MP3, WAV, OGG, FLAC, M4A, AAC)
─────────────────────────────────────
    Arquivo ──▶ Upload Gemini ──▶ Aguardar Processam. ──▶ Transcrever ──▶ Armazenar
                File API            (polling)              │
                                                          ├── Chunk resumo
                                                          ├── Chunks por tópico
                                                          └── Chunks baseados em token

═══════════════════════════════════════════════════════════════════════════════════
```

---

## Schema do Banco de Dados

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                           SCHEMA DO BANCO DE DADOS                                │
└──────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                        documents                                 │
├─────────────────────────────────────────────────────────────────┤
│ id              VARCHAR(255)   PRIMARY KEY                      │
│ workspace       VARCHAR(255)   DEFAULT 'default'                │
│ file_name       VARCHAR(1024)  NOT NULL                         │
│ file_type       VARCHAR(50)    NOT NULL                         │
│ file_size       BIGINT                                          │
│ file_path       TEXT                                            │
│ status          VARCHAR(64)    DEFAULT 'pending'                │
│ chunks_count    INTEGER        DEFAULT 0                        │
│ error_message   TEXT                                            │
│ metadata        JSONB          DEFAULT '{}'                     │
│ created_at      TIMESTAMP      DEFAULT NOW()                    │
│ updated_at      TIMESTAMP      DEFAULT NOW()                    │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ 1:N
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                          chunks                                  │
├─────────────────────────────────────────────────────────────────┤
│ id                VARCHAR(255)   PRIMARY KEY                    │
│ workspace         VARCHAR(255)   DEFAULT 'default'              │
│ document_id       VARCHAR(255)   FK → documents(id) ON DELETE   │
│ chunk_order_index INTEGER                                       │
│ content           TEXT           NOT NULL                       │
│ content_vector    VECTOR(768)    ← pgvector                     │
│ tokens            INTEGER                                       │
│ chunk_type        VARCHAR(50)    DEFAULT 'text'                 │
│ page_idx          INTEGER                                       │
│ timestamp_start   FLOAT                                         │
│ timestamp_end     FLOAT                                         │
│ metadata          JSONB          DEFAULT '{}'                   │
│ created_at        TIMESTAMP      DEFAULT NOW()                  │
├─────────────────────────────────────────────────────────────────┤
│ ÍNDICES:                                                         │
│ • idx_chunks_document_id (document_id)                          │
│ • idx_chunks_vector HNSW (content_vector vector_cosine_ops)     │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                         entities                                 │
├─────────────────────────────────────────────────────────────────┤
│ id                VARCHAR(255)   PRIMARY KEY                    │
│ workspace         VARCHAR(255)   DEFAULT 'default'              │
│ entity_name       VARCHAR(512)   NOT NULL                       │
│ entity_type       VARCHAR(128)   PERSON, ORG, LOCATION, etc.   │
│ description       TEXT                                          │
│ content_vector    VECTOR(768)                                   │
│ source_chunk_ids  JSONB          DEFAULT '[]'                   │
│ created_at        TIMESTAMP      DEFAULT NOW()                  │
├─────────────────────────────────────────────────────────────────┤
│ ÍNDICES:                                                         │
│ • idx_entities_name (entity_name)                               │
│ • idx_entities_vector HNSW (content_vector vector_cosine_ops)   │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                         relations                                │
├─────────────────────────────────────────────────────────────────┤
│ id                VARCHAR(255)   PRIMARY KEY                    │
│ workspace         VARCHAR(255)   DEFAULT 'default'              │
│ source_entity_id  VARCHAR(512)                                  │
│ target_entity_id  VARCHAR(512)                                  │
│ relation_type     VARCHAR(256)   TRABALHA_PARA, LOCALIZADO, etc.│
│ description       TEXT                                          │
│ content_vector    VECTOR(768)                                   │
│ source_chunk_ids  JSONB          DEFAULT '[]'                   │
│ created_at        TIMESTAMP      DEFAULT NOW()                  │
├─────────────────────────────────────────────────────────────────┤
│ ÍNDICES:                                                         │
│ • idx_relations_source (source_entity_id)                       │
│ • idx_relations_target (target_entity_id)                       │
│ • idx_relations_vector HNSW (content_vector vector_cosine_ops)  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                         llm_cache                                │
├─────────────────────────────────────────────────────────────────┤
│ id              VARCHAR(255)   PRIMARY KEY                      │
│ prompt_hash     VARCHAR(64)    (SHA-256 do prompt)             │
│ response        TEXT                                            │
│ created_at      TIMESTAMP      DEFAULT NOW()                    │
├─────────────────────────────────────────────────────────────────┤
│ ÍNDICE: idx_cache_prompt_hash (prompt_hash)                     │
└─────────────────────────────────────────────────────────────────┘

═══════════════════════════════════════════════════════════════════════════════════
                              FUNÇÕES RPC
═══════════════════════════════════════════════════════════════════════════════════

search_chunks(query_embedding, match_threshold, match_count)
    → Retorna chunks com scores de similaridade via distância cosseno

search_entities(query_embedding, match_threshold, match_count)
    → Retorna entidades com scores de similaridade

search_relations(query_embedding, match_threshold, match_count)
    → Retorna relações com scores de similaridade
```

---

## Sistema de Query RAG

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                           SISTEMA DE QUERY RAG                                    │
└──────────────────────────────────────────────────────────────────────────────────┘

QUERY DO USUÁRIO: "Qual é a relaçêo entre Google e IA?"
                                    │
                                    ▼
                          ┌─────────────────┐
                          │ Gerar Embedding │
                          │    da Query     │
                          │  (768 dims)     │
                          └────────┬────────┘
                                   │
                                   ▼
                 ┌─────────────────────────────────────┐
                 │       SELECIONAR MODO DE QUERY      │
                 └─────────────────────────────────────┘
                   │       │       │       │       │
                   ▼       ▼       ▼       ▼       ▼
               ┌─────┐ ┌─────┐ ┌─────┐ ┌──────┐ ┌─────┐
               │NAIVE│ │LOCAL│ │GLOBAL││HYBRID│ │ MIX │
               └──┬──┘ └──┬──┘ └──┬──┘ └──┬───┘ └──┬──┘
                  │       │       │       │        │

═══════════════════════════════════════════════════════════════════════════════════
                           MODOS DE QUERY EXPLICADOS
═══════════════════════════════════════════════════════════════════════════════════

MODO NAIVE
──────────
    Embedding Query ──▶ search_chunks() ──▶ Top K Chunks ──▶ Contexto

    • Modo mais simples - busca vetorial pura em chunks
    • Melhor para: Busca simples de fatos, perguntas diretas


MODO LOCAL
──────────
    Embedding Query ──▶ search_entities() ──▶ IDs de Entidade
                                                   │
                                                   ▼
                        Obter source_chunk_ids das entidades correspondentes
                                                   │
                                                   ▼
                                            Chunks Relacionados ──▶ Contexto

    • Recuperaçêo centrada em entidades
    • Melhor para: "Fale sobre [Pessoa/Empresa/Local]"


MODO GLOBAL
───────────
    Embedding Query ──▶ search_relations() ──▶ Relações
                                                   │
                        ┌──────────────────────────┴──────────────────────────┐
                        ▼                                                      ▼
              source_entity_id                                      target_entity_id
                        │                                                      │
                        └──────────────────────────┬──────────────────────────┘
                                                   │
                                          Obter Entidades ──▶ Obter Chunks ──▶ Contexto

    • Travessia focada em relacionamentos
    • Melhor para: "Como X se relaciona com Y?", "O que conecta A e B?"


MODO HYBRID
───────────
    Embedding Query ──┬──▶ MODO LOCAL  ──▶ Conjunto Chunks A
                      │
                      └──▶ MODO GLOBAL ──▶ Conjunto Chunks B
                                                   │
                                          Deduplicar & Mesclar ──▶ Contexto

    • Combina local + global
    • Melhor para: Queries complexas precisando de contexto de entidade e relaçêo


MODO MIX (PADRêO)
─────────────────
    Embedding Query ──┬──▶ search_chunks()    ──▶ Chunks
                      │
                      ├──▶ search_entities()  ──▶ Entidades ──▶ Chunks Relacionados
                      │
                      └──▶ search_relations() ──▶ Relações ──▶ Chunks Conectados
                                                   │
                                          Mesclar Tudo + Deduplicar ──▶ Contexto

    • Híbrido completo: chunks + entidades + relações
    • Melhor para: Perguntas complexas requerendo contexto abrangente

═══════════════════════════════════════════════════════════════════════════════════
                            GERAÇêO DE RESPOSTA
═══════════════════════════════════════════════════════════════════════════════════

    Contexto + Query ──▶ Gemini 2.0 Flash ──▶ Resposta com citações [Fonte N]

    Prompt de Sistema:
    "Você é um assistente útil. Responda baseado no contexto fornecido.
     Cite fontes usando formato [Fonte N]. Seja conciso mas completo."

    Prompt do Usuário:
    "## Contexto
     ### Entidades: {descrições_entidades}
     ### Relações: {descrições_relações}
     ### Fontes: {conteúdos_chunks}

     ## Pergunta: {query_usuário}

     Forneça resposta com citações."
```

---

## Arquitetura de Componentes

```
═══════════════════════════════════════════════════════════════════════════════════
                           COMPONENTES FRONTEND
═══════════════════════════════════════════════════════════════════════════════════

src/components/
├── index.ts                    # Exportações barrel
│
├── DocumentUploader.tsx        # Upload drag-drop com:
│   │                           # • Suporte multi-arquivo
│   │                           # • Uploads paralelos (máx 3)
│   │                           # • Rastreio progresso XHR
│   │                           # • Funcionalidade cancelar/retry
│   │                           # • Barra resumo com stats
│   │
├── DocumentList.tsx            # Gestêo documentos com:
│   │                           # • Barra de busca
│   │                           # • Filtros de status (Todos/Pronto/Processando/Falhou)
│   │                           # • Checkboxes multi-select
│   │                           # • Delete em massa com 5s para desfazer
│   │                           # • Renomear inline
│   │
├── ChatInterface.tsx           # UI Chat com:
│   │                           # • Seletor modo query
│   │                           # • Histórico mensagens
│   │                           # • Auto-scroll
│   │                           # • Estados de loading
│   │
├── ChatMessage.tsx             # Display de mensagem com:
│   │                           # • Avatares usuário/assistente
│   │                           # • Renderizaçêo Markdown
│   │                           # • Botêo copiar (hover)
│   │                           # • Badges de fonte inline
│   │
├── ChatHistory.tsx             # Sidebar de sessões com:
│   │                           # • Lista de sessões
│   │                           # • Renomear inline (clique lápis)
│   │                           # • Botêo deletar
│   │                           # • Timestamps relativos
│   │
├── CommandPalette.tsx          # Busca global (Cmd+K):
│   │                           # • Buscar documentos
│   │                           # • Buscar entidades
│   │                           # • Navegaçêo rápida
│   │                           # • Navegaçêo por teclado
│   │
├── SourceReferences.tsx        # Painel de fontes expansível
├── DataExplorer.tsx            # Explorador entidade/relaçêo
├── ThemeProvider.tsx           # Contexto modo escuro
├── ThemeToggle.tsx             # Dropdown alternador de tema
├── ErrorBoundary.tsx           # Tratamento de erro com retry
├── DocumentListSkeleton.tsx    # Skeletons de loading
└── Logo.tsx                    # Logo da marca

═══════════════════════════════════════════════════════════════════════════════════
                           MÓDULOS BACKEND
═══════════════════════════════════════════════════════════════════════════════════

src/lib/
├── supabase/
│   ├── client.ts              # Cliente browser (chave anon)
│   └── server.ts              # Cliente servidor (service role)
│
├── gemini/
│   ├── client.ts              # Cliente Gemini AI
│   │                          # • generateContent()
│   │                          # • uploadFileToGemini()
│   │                          # • generateContentWithFile()
│   ├── embeddings.ts          # Geraçêo de embedding
│   │                          # • generateEmbedding()
│   │                          # • generateEmbeddingsBatch()
│   ├── cache.ts               # Cache de resposta LLM
│   ├── factory.ts             # Factory de cliente (multi-org)
│   └── models.ts              # Configurações de modelo
│
├── processing/
│   ├── router.ts              # Tipo arquivo → roteamento processador
│   ├── text-processor.ts      # Processamento TXT/MD
│   ├── document-processor.ts  # PDF/DOCX via Docling
│   ├── image-processor.ts     # Imagem → Gemini Vision
│   ├── video-processor.ts     # Vídeo → Gemini File API
│   └── audio-processor.ts     # Áudio → Gemini File API
│
├── rag/
│   ├── retriever.ts           # Recuperaçêo multi-modo
│   │                          # • retrieve(query, mode, workspace, topK)
│   │                          # • searchChunks/Entities/Relations
│   ├── response-generator.ts  # Contexto → Gemini → Resposta
│   └── index.ts               # Exportações do módulo
│
└── auth/
    ├── admin-auth.ts          # Gestêo sessêo admin
    ├── api-auth.ts            # Validaçêo API key
    └── context.ts             # Utilitários contexto auth
```

---

## Referência da API

```
═══════════════════════════════════════════════════════════════════════════════════
                              ENDPOINTS DA API
═══════════════════════════════════════════════════════════════════════════════════

DOCUMENTOS
──────────
POST   /api/upload              Upload arquivo, dispara processamento
       Body: FormData { file }
       Retorna: { documentId, status, message }

GET    /api/documents           Listar documentos (paginado)
       Query: ?page=1&limit=20&status=processed
       Retorna: { documents[], total, page, limit }

DELETE /api/documents           Deletar documento + chunks
       Query: ?id=doc-uuid
       Retorna: { success: true }

PATCH  /api/documents           Renomear documento
       Body: { id, file_name }
       Retorna: { success: true }

GET    /api/documents/[id]/details  Obter documento com chunks
       Retorna: { document, chunks[] }


STATUS DE PROCESSAMENTO
───────────────────────
GET    /api/status/[id]         Obter status de processamento
       Retorna: { status, chunks_count, error_message }

GET    /api/status/[id]/stream  Atualizações de status SSE
       Retorna: EventStream { status, chunks_count }


QUERY RAG
─────────
POST   /api/query               Executar query RAG
       Body: { query, mode?, workspace?, top_k? }
       Retorna: { response, sources[], entities[] }

GET    /api/query               Documentaçêo da API


CHAT
────
GET    /api/chat                Listar sessões de chat
       Query: ?limit=20
       Retorna: { sessions[] }

POST   /api/chat                Criar nova sessêo
       Body: { title?, system_prompt?, model? }
       Retorna: { id, title, ... }

GET    /api/chat/[sessionId]    Obter sessêo com mensagens
       Retorna: { session, messages[] }

PATCH  /api/chat/[sessionId]    Atualizar sessêo
       Body: { title?, system_prompt?, model? }
       Retorna: { success: true }

DELETE /api/chat/[sessionId]    Deletar sessêo
       Retorna: { success: true }

POST   /api/chat/[sessionId]/messages  Enviar mensagem
       Body: { content, role, mode? }
       Retorna: { message, response?, sources? }


BUSCA
─────
GET    /api/search              Busca global
       Query: ?q=termo+busca
       Retorna: { documents[], entities[], navigation[] }


SAÚDE
─────
GET    /api/health              Verificaçêo de saúde do sistema
       Retorna: { status: 'ok', timestamp }


API V1 (Pública, requer API key)
────────────────────────────────
Todos endpoints acima também disponíveis em /api/v1/* com auth por API key:
Header: X-API-Key: <chave>

═══════════════════════════════════════════════════════════════════════════════════
```

---

## Deploy

```
═══════════════════════════════════════════════════════════════════════════════════
                           ARQUITETURA DE DEPLOY
═══════════════════════════════════════════════════════════════════════════════════

┌───────────────────────────────────────────────────────────────────────────────┐
│                              SETUP DE PRODUÇêO                                 │
└───────────────────────────────────────────────────────────────────────────────┘

                              ┌─────────────────┐
                              │   CLOUDFLARE    │
                              │   (opcional)    │
                              │    CDN + WAF    │
                              └────────┬────────┘
                                       │
                                       ▼
┌───────────────────────────────────────────────────────────────────────────────┐
│                                VERCEL                                          │
│  ┌─────────────────────────────────────────────────────────────────────────┐  │
│  │                      Aplicaçêo Next.js                                   │  │
│  │                                                                          │  │
│  │  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐                 │  │
│  │  │   Páginas   │    │     API     │    │   Assets    │                 │  │
│  │  │  (SSR/SSG)  │    │   Routes    │    │  Estáticos  │                 │  │
│  │  │             │    │   (Edge)    │    │    (CDN)    │                 │  │
│  │  └─────────────┘    └─────────────┘    └─────────────┘                 │  │
│  │                                                                          │  │
│  │  Variáveis de Ambiente:                                                  │  │
│  │  • NEXT_PUBLIC_SUPABASE_URL                                             │  │
│  │  • NEXT_PUBLIC_SUPABASE_ANON_KEY                                        │  │
│  │  • SUPABASE_SERVICE_ROLE_KEY                                            │  │
│  │  • GOOGLE_AI_API_KEY                                                    │  │
│  │  • DOCLING_SERVICE_URL (opcional)                                       │  │
│  └─────────────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────┬────────────────────────────────────────┘
                                       │
           ┌───────────────────────────┼───────────────────────────┐
           │                           │                           │
           ▼                           ▼                           ▼
┌─────────────────────┐    ┌─────────────────────┐    ┌─────────────────────┐
│     SUPABASE        │    │     GOOGLE AI       │    │  SERVIÇO DOCLING    │
│                     │    │                     │    │  (Railway/Render)   │
│  • PostgreSQL       │    │  • Gemini Flash     │    │                     │
│  • pgvector         │    │  • API Embedding    │    │  • Python/FastAPI   │
│  • Storage          │    │  • File API         │    │  • Parsing docs     │
│  • Auth (opcional)  │    │                     │    │                     │
└─────────────────────┘    └─────────────────────┘    └─────────────────────┘


═══════════════════════════════════════════════════════════════════════════════════
                           DESENVOLVIMENTO LOCAL
═══════════════════════════════════════════════════════════════════════════════════

Terminal 1 (Next.js):
  $ cd megarag
  $ npm run dev
  → http://localhost:3000

Terminal 2 (Docling - opcional para PDF/Office):
  $ cd megarag/docling-service
  $ source venv/bin/activate
  $ uvicorn main:app --port 8000
  → http://localhost:8000

Ambiente (.env.local):
  NEXT_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
  NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
  SUPABASE_SERVICE_ROLE_KEY=eyJ...
  GOOGLE_AI_API_KEY=AI...
  DOCLING_SERVICE_URL=http://localhost:8000

═══════════════════════════════════════════════════════════════════════════════════
```

---

## Referência Rápida

```
═══════════════════════════════════════════════════════════════════════════════════
                              REFERÊNCIA RÁPIDA
═══════════════════════════════════════════════════════════════════════════════════

TIPOS DE ARQUIVO SUPORTADOS
───────────────────────────
Texto:     TXT, MD
Docs:      PDF, DOCX, PPTX, XLSX (requer Docling)
Imagens:   JPG, PNG, GIF, WebP
Vídeo:     MP4, WebM, MOV, AVI
Áudio:     MP3, WAV, OGG, FLAC, M4A, AAC


MODOS DE QUERY
──────────────
naive   → Apenas busca vetorial             (fatos simples)
local   → Busca centrada em entidade        (sobre X)
global  → Travessia de relacionamentos      (X se relaciona com Y)
hybrid  → local + global                    (balanceado)
mix     → chunks + entidades + relações     (abrangente, PADRêO)


TIPOS DE ENTIDADE
─────────────────
PERSON, ORGANIZATION, LOCATION, EVENT,
CONCEPT, TECHNOLOGY, PRODUCT, DATE


ATALHOS DE TECLADO
──────────────────
Cmd+K (Ctrl+K)  → Abrir busca global
Enter           → Enviar mensagem no chat
Shift+Enter     → Nova linha no chat
Escape          → Fechar diálogos


ESTRUTURA DO PROJETO
────────────────────
megarag/
├── src/
│   ├── app/           # Páginas & rotas API
│   ├── components/    # Componentes React
│   ├── lib/           # Lógica de negócio
│   └── types/         # Definições TypeScript
├── docling-service/   # Parser de documento Python
├── public/            # Assets estáticos
└── vercel.json        # Config de deploy

═══════════════════════════════════════════════════════════════════════════════════
```

---

*Última atualizaçêo: 22-12-2025*
*Versêo: 1.0 (Todas as 10 fases completas + melhorias)*
