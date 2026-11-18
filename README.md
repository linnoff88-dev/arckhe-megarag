<div align="center">

# MegaRAG

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


<img src="https://img.shields.io/badge/Next.js-14-black?style=for-the-badge&logo=next.js" alt="Next.js" />
<img src="https://img.shields.io/badge/TypeScript-5.0-3178C6?style=for-the-badge&logo=typescript" alt="TypeScript" />
<img src="https://img.shields.io/badge/Supabase-PostgreSQL-3FCF8E?style=for-the-badge&logo=supabase" alt="Supabase" />
<img src="https://img.shields.io/badge/Gemini-2.0_Flash-4285F4?style=for-the-badge&logo=google" alt="Gemini" />

### Converse com Seus Arquivos Usando IA

FaÃ§a upload de qualquer documento, vÃ­deo ou imagem. FaÃ§a perguntas. Receba respostas com fontes.

</div>

---

## Ãndice

1. [Entendendo RAG: O Que Ã‰ Isso?](#-entendendo-rag-o-que-Ã©-isso)
2. [A Tecnologia: Como Funciona?](#-a-tecnologia-como-funciona)
3. [PrÃ©-requisitos: O Que VocÃª Precisa Antes de ComeÃ§ar](#-prÃ©-requisitos-o-que-vocÃª-precisa-antes-de-comeÃ§ar)
4. [Guia de ConfiguraÃ§Ã£o Passo a Passo](#-guia-de-configuraÃ§Ã£o-passo-a-passo)
5. [Usando a AplicaÃ§Ã£o](#-usando-a-aplicaÃ§Ã£o)
6. [Entendendo o CÃ³digo](#-entendendo-o-cÃ³digo)
7. [Guia de SoluÃ§Ã£o de Problemas](#-guia-de-soluÃ§Ã£o-de-problemas)
8. [Deploy em ProduÃ§Ã£o](#-deploy-em-produÃ§Ã£o)
9. [Recursos Adicionais](#-recursos-adicionais)

---

# ðŸ¤” Entendendo RAG: O Que Ã‰ Isso?

## O Problema Que Estamos Resolvendo

Digamos que vocÃª trabalha em uma empresa com milhares de documentos: contratos, atas de reuniÃ£o, relatÃ³rios, vÃ­deos de treinamento e mais. Um dia, alguÃ©m pergunta:

> "O que combinamos no contrato Smith sobre prazos de entrega?"

**Sem um sistema RAG**, vocÃª precisaria:
1. Lembrar em qual pasta estÃ¡ o contrato Smith
2. Abrir o documento
3. Procurar manualmente pelas pÃ¡ginas para encontrar a seÃ§Ã£o de entrega
4. Ler e entender o que encontrou
5. Formular uma resposta

Isso pode levar de 5 a 30 minutos. E se vocÃª receber 50 perguntas assim por dia?

**Com um sistema RAG como o MegaRAG**, vocÃª:
1. Digita sua pergunta
2. Recebe uma resposta em segundos, com a fonte exata destacada

## O Que Significa "RAG"?

**R**etrieval-**A**ugmented **G**eneration (GeraÃ§Ã£o Aumentada por RecuperaÃ§Ã£o)

Vamos detalhar:

- **Retrieval (RecuperaÃ§Ã£o)**: Encontrar informaÃ§Ãµes relevantes nos seus documentos
- **Augmented (Aumentada)**: O conhecimento da IA Ã© "aumentado" (aprimorado) com seus documentos especÃ­ficos
- **Generation (GeraÃ§Ã£o)**: A IA gera uma resposta em linguagem natural

## Como o RAG Funciona: Uma Analogia Simples

Pense no RAG como um bibliotecÃ¡rio muito inteligente:

```
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚                                                                                     â”‚
â”‚   IA TRADICIONAL (como ChatGPT sozinho)                                             â”‚
â”‚   â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•                                             â”‚
â”‚                                                                                     â”‚
â”‚   VocÃª: "O que estÃ¡ no contrato Smith?"                                             â”‚
â”‚   IA: "NÃ£o tenho acesso aos seus documentos. SÃ³ posso usar meu conhecimento geral." â”‚
â”‚                                                                                     â”‚
â”‚   A IA Ã© inteligente, mas ela nÃ£o leu SEUS documentos.                              â”‚
â”‚                                                                                     â”‚
â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤
â”‚                                                                                     â”‚
â”‚   SISTEMA RAG (IA + Seus Documentos)                                                â”‚
â”‚   â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•                                                â”‚
â”‚                                                                                     â”‚
â”‚   VocÃª: "O que estÃ¡ no contrato Smith?"                                             â”‚
â”‚                                                                                     â”‚
â”‚   RAG Passo 1 (RecuperaÃ§Ã£o):                                                        â”‚
â”‚   "Deixe-me buscar nos seus documentos algo sobre 'contrato Smith'..."              â”‚
â”‚   â†’ Encontrado: SeÃ§Ã£o 4.2 do smith_contrato.pdf menciona prazos de entrega          â”‚
â”‚                                                                                     â”‚
â”‚   RAG Passo 2 (GeraÃ§Ã£o Aumentada):                                                  â”‚
â”‚   "Baseado na SeÃ§Ã£o 4.2 do seu contrato Smith, o prazo de entrega Ã©..."             â”‚
â”‚                                                                                     â”‚
â”‚   Agora a IA pode responder perguntas sobre SEUS documentos especÃ­ficos!            â”‚
â”‚                                                                                     â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

## O Pipeline RAG: Passo a Passo

Aqui estÃ¡ exatamente o que acontece quando vocÃª usa o MegaRAG:

### Fase 1: Upload e Processamento de Documentos

```
Passo 1: UPLOAD
â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
VocÃª arrasta um PDF para o app.

    ðŸ“„ relatorio_trimestral.pdf
         â”‚
         â–¼
    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
    â”‚  MegaRAG        â”‚
    â”‚  recebe arquivo â”‚
    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜


Passo 2: ARMAZENAR O ARQUIVO
â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
O arquivo original Ã© salvo no Supabase Storage (como Google Drive, mas para nosso app).

    ðŸ“„ relatorio_trimestral.pdf
         â”‚
         â–¼
    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
    â”‚  Supabase Storage                â”‚
    â”‚  â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•                â”‚
    â”‚                                  â”‚
    â”‚  ðŸ“ documents/                   â”‚
    â”‚     â””â”€â”€ relatorio_trimestral.pdf â”‚
    â”‚                                  â”‚
    â”‚  (Arquivo salvo com seguranÃ§a)   â”‚
    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜


Passo 3: EXTRAIR CONTEÃšDO
â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
A IA lÃª o arquivo e extrai todo o conteÃºdo.

    Para um PDF, isso significa:
    â€¢ Todo texto de cada pÃ¡gina
    â€¢ Tabelas convertidas em texto estruturado
    â€¢ DescriÃ§Ãµes de imagens e grÃ¡ficos

    ðŸ“„ relatorio_trimestral.pdf
         â”‚
         â–¼
    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
    â”‚  Google Gemini AI              â”‚
    â”‚  â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•             â”‚
    â”‚                                â”‚
    â”‚  "Vejo que este PDF tem 15     â”‚
    â”‚   pÃ¡ginas. PÃ¡gina 1 Ã© a capa...â”‚
    â”‚   PÃ¡gina 4 tem tabela de       â”‚
    â”‚   receita..."                  â”‚
    â”‚                                â”‚
    â”‚  SAÃDA: Todo texto extraÃ­do    â”‚
    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜


Passo 4: DIVIDIR O CONTEÃšDO EM CHUNKS
â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
O texto extraÃ­do Ã© dividido em pedaÃ§os menores chamados "chunks".

    Por que chunks?
    â€¢ Modelos de IA tÃªm limites de quanto texto podem processar de uma vez
    â€¢ PedaÃ§os menores sÃ£o mais fÃ¡ceis de pesquisar
    â€¢ Recuperamos apenas os chunks RELEVANTES, nÃ£o o documento inteiro

    Texto Completo do Documento (10.000 palavras)
         â”‚
         â–¼
    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
    â”‚  Processo de Chunking                        â”‚
    â”‚  â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•                        â”‚
    â”‚                                              â”‚
    â”‚  Dividido em pedaÃ§os de ~800 palavras        â”‚
    â”‚  com sobreposiÃ§Ã£o                            â”‚
    â”‚                                              â”‚
    â”‚  Chunk 1: "RelatÃ³rio Q3 2024. Resumo         â”‚
    â”‚            Executivo: Receita cresceu 15%..."â”‚
    â”‚                                              â”‚
    â”‚  Chunk 2: "...continuaÃ§Ã£o do anterior.       â”‚
    â”‚            O mercado norte-americano..."     â”‚
    â”‚                                              â”‚
    â”‚  Chunk 3: "...despesas diminuÃ­ram devido     â”‚
    â”‚            a eficiÃªncias operacionais..."    â”‚
    â”‚                                              â”‚
    â”‚  (12 chunks no total)                        â”‚
    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜


Passo 5: CRIAR EMBEDDINGS (A MÃ¡gica)
â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
Cada chunk Ã© convertido em nÃºmeros que representam seu significado.

    O que sÃ£o embeddings?

    Computadores nÃ£o entendem significado. Para um computador, "cachorro" e "cÃ£o"
    sÃ£o sequÃªncias de caracteres completamente diferentes, mesmo significando
    a mesma coisa.

    EMBEDDINGS convertem texto em nÃºmeros que capturam o significado:

    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
    â”‚                                                                    â”‚
    â”‚  "Eu amo cachorros"    â†’ [0.21, 0.85, 0.12, 0.53, 0.77, ...]       â”‚
    â”‚                           (768 nÃºmeros)                            â”‚
    â”‚                                                                    â”‚
    â”‚  "Eu adoro filhotes"   â†’ [0.22, 0.84, 0.11, 0.55, 0.76, ...]       â”‚
    â”‚                           (768 nÃºmeros - MUITO SIMILARES!)         â”‚
    â”‚                                                                    â”‚
    â”‚  "Eu odeio vegetais"   â†’ [0.89, 0.12, 0.76, 0.23, 0.11, ...]       â”‚
    â”‚                           (768 nÃºmeros - MUITO DIFERENTES!)        â”‚
    â”‚                                                                    â”‚
    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜

    Note como "cachorros" e "filhotes" tÃªm nÃºmeros similares? Isso porque
    tÃªm significados similares! Ã‰ assim que a IA "entende" texto.

    Por que 768 nÃºmeros?
    Ã‰ o tamanho que o modelo de embedding do Google usa. Mais nÃºmeros =
    entendimento mais detalhado do significado. Pense nisso como coordenadas
    em um espaÃ§o de 768 dimensÃµes onde significados similares ficam prÃ³ximos.


Passo 6: ARMAZENAR TUDO
â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
Os chunks e seus embeddings sÃ£o salvos no banco de dados.

    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
    â”‚  Banco de Dados Supabase (PostgreSQL + pgvector)                 â”‚
    â”‚  â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•                    â”‚
    â”‚                                                                  â”‚
    â”‚  tabela documents:                                               â”‚
    â”‚  â”Œâ”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”        â”‚
    â”‚  â”‚ id  â”‚ file_name                 â”‚ status â”‚ chunks    â”‚        â”‚
    â”‚  â”œâ”€â”€â”€â”€â”€â”¼â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¼â”€â”€â”€â”€â”€â”€â”€â”€â”¼â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤        â”‚
    â”‚  â”‚ abc â”‚ relatorio_trimestral.pdf  â”‚ pronto â”‚ 12        â”‚        â”‚
    â”‚  â””â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜        â”‚
    â”‚                                                                  â”‚
    â”‚  tabela chunks:                                                  â”‚
    â”‚  â”Œâ”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”       â”‚
    â”‚  â”‚ id  â”‚ content             â”‚ content_vector            â”‚       â”‚
    â”‚  â”œâ”€â”€â”€â”€â”€â”¼â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¼â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤       â”‚
    â”‚  â”‚ 001 â”‚ "RelatÃ³rio Q3..."   â”‚ [0.21, 0.85, 0.12, ...]   â”‚       â”‚
    â”‚  â”‚ 002 â”‚ "Norte-americano..."â”‚ [0.33, 0.67, 0.45, ...]   â”‚       â”‚
    â”‚  â”‚ ... â”‚ ...                 â”‚ ...                       â”‚       â”‚
    â”‚  â””â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜       â”‚
    â”‚                                                                  â”‚
    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

### Fase 2: Fazendo Perguntas (Query)

```
Passo 7: FAZER UMA PERGUNTA
â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
VocÃª digita: "Qual foi a receita do Q3?"

    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
    â”‚                         â”‚
    â”‚  Sua Pergunta           â”‚
    â”‚  â•â•â•â•â•â•â•â•â•â•â•â•â•          â”‚
    â”‚                         â”‚
    â”‚  "Qual foi a            â”‚
    â”‚   receita do Q3?"       â”‚
    â”‚                         â”‚
    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                â”‚
                â–¼

Passo 8: CONVERTER PERGUNTA EM EMBEDDING
â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
Sua pergunta Ã© convertida no mesmo formato de 768 nÃºmeros.

    "Qual foi a receita do Q3?"
              â”‚
              â–¼
    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
    â”‚  Modelo de Embedding Google Gemini     â”‚
    â”‚  â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•    â”‚
    â”‚                                        â”‚
    â”‚  Entrada: "Qual foi a receita do Q3?"  â”‚
    â”‚  SaÃ­da: [0.19, 0.82, 0.15, 0.51, ...]  â”‚
    â”‚          (768 nÃºmeros)                 â”‚
    â”‚                                        â”‚
    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜


Passo 9: BUSCAR CHUNKS SIMILARES (Busca Vetorial)
â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
Comparamos o embedding da sua pergunta com todos os embeddings dos chunks.

    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
    â”‚  Busca por Similaridade Vetorial                                   â”‚
    â”‚  â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•                                   â”‚
    â”‚                                                                    â”‚
    â”‚  Sua pergunta:  [0.19, 0.82, 0.15, 0.51, ...]                      â”‚
    â”‚                                                                    â”‚
    â”‚  Comparar com cada chunk:                                          â”‚
    â”‚                                                                    â”‚
    â”‚  Chunk 001: [0.21, 0.85, 0.12, 0.53, ...]                          â”‚
    â”‚             Similaridade: 94% âœ… ALTA CORRESPONDÃŠNCIA!             â”‚
    â”‚             ConteÃºdo: "Receita Q3 2024 foi R$50 milhÃµes..."        â”‚
    â”‚                                                                    â”‚
    â”‚  Chunk 002: [0.33, 0.67, 0.45, 0.89, ...]                          â”‚
    â”‚             Similaridade: 67%                                      â”‚
    â”‚             ConteÃºdo: "O departamento de marketing..."             â”‚
    â”‚                                                                    â”‚
    â”‚  Chunk 003: [0.88, 0.12, 0.95, 0.11, ...]                          â”‚
    â”‚             Similaridade: 23%                                      â”‚
    â”‚             ConteÃºdo: "MÃ³veis do escritÃ³rio foram trocados..."     â”‚
    â”‚                                                                    â”‚
    â”‚  Resultado: Retornar os 5 chunks mais similares                    â”‚
    â”‚                                                                    â”‚
    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜


Passo 10: GERAR RESPOSTA
â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
A IA lÃª os chunks relevantes e escreve uma resposta.

    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
    â”‚  Google Gemini AI                                                  â”‚
    â”‚  â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•                                                   â”‚
    â”‚                                                                    â”‚
    â”‚  PROMPT ENVIADO PARA IA:                                           â”‚
    â”‚  â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•                                          â”‚
    â”‚                                                                    â”‚
    â”‚  "VocÃª Ã© um assistente Ãºtil. Responda a pergunta do usuÃ¡rio        â”‚
    â”‚   baseado APENAS nas seguintes fontes. Cite suas fontes.           â”‚
    â”‚                                                                    â”‚
    â”‚   FONTE 1: Receita Q3 2024 foi R$50 milhÃµes, representando         â”‚
    â”‚   aumento de 15% em relaÃ§Ã£o ao Q2...                               â”‚
    â”‚                                                                    â”‚
    â”‚   FONTE 2: A divisÃ£o por regiÃ£o mostra que AmÃ©rica do Norte        â”‚
    â”‚   contribuiu R$30 milhÃµes...                                       â”‚
    â”‚                                                                    â”‚
    â”‚   PERGUNTA: Qual foi a receita do Q3?"                             â”‚
    â”‚                                                                    â”‚
    â”‚  RESPOSTA DA IA:                                                   â”‚
    â”‚  â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•                                                  â”‚
    â”‚                                                                    â”‚
    â”‚  "Baseado no RelatÃ³rio Q3 2024, a receita foi R$50 milhÃµes,        â”‚
    â”‚   um aumento de 15% em relaÃ§Ã£o ao Q2 [Fonte 1]. AmÃ©rica do Norte   â”‚
    â”‚   foi o maior contribuidor com R$30 milhÃµes [Fonte 2]."            â”‚
    â”‚                                                                    â”‚
    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜


Passo 11: EXIBIR RESPOSTA COM FONTES
â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
VocÃª vÃª a resposta com referÃªncias de fonte clicÃ¡veis.

    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
    â”‚  Interface de Chat                                                 â”‚
    â”‚  â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•                                                 â”‚
    â”‚                                                                    â”‚
    â”‚  VocÃª: Qual foi a receita do Q3?                                   â”‚
    â”‚                                                                    â”‚
    â”‚  Assistente: Baseado no RelatÃ³rio Q3 2024, a receita foi           â”‚
    â”‚  R$50 milhÃµes, um aumento de 15% em relaÃ§Ã£o ao Q2 [Fonte 1].       â”‚
    â”‚  AmÃ©rica do Norte foi o maior contribuidor com R$30 milhÃµes        â”‚
    â”‚  [Fonte 2].                                                        â”‚
    â”‚                                                                    â”‚
    â”‚  Fontes:                                                           â”‚
    â”‚  â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”    â”‚
    â”‚  â”‚ [1] relatorio_trimestral.pdf (94% correspondÃªncia)         â”‚    â”‚
    â”‚  â”‚     "Receita Q3 2024 foi R$50 milhÃµes, representando..."   â”‚    â”‚
    â”‚  â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤    â”‚
    â”‚  â”‚ [2] relatorio_trimestral.pdf (89% correspondÃªncia)         â”‚    â”‚
    â”‚  â”‚     "A divisÃ£o por regiÃ£o mostra AmÃ©rica do Norte..."      â”‚    â”‚
    â”‚  â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜    â”‚
    â”‚                                                                    â”‚
    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

## O Que Torna o MegaRAG Especial?

A maioria dos sistemas RAG sÃ³ funciona com documentos de texto. O MegaRAG funciona com **tudo**:

| Tipo de Arquivo | O Que o MegaRAG Faz | Como Funciona |
|-----------------|---------------------|---------------|
| **PDF** | Extrai texto, tabelas, imagens | IA lÃª cada pÃ¡gina e descreve conteÃºdo visual |
| **Word (.docx)** | Extrai todo texto e formataÃ§Ã£o | Parser de documento extrai conteÃºdo |
| **PowerPoint (.pptx)** | Extrai conteÃºdo dos slides | Cada slide se torna texto pesquisÃ¡vel |
| **Excel (.xlsx)** | Extrai dados das cÃ©lulas | Tabelas convertidas em texto pesquisÃ¡vel |
| **Imagens** | Descreve o que estÃ¡ na imagem | IA Vision analisa: "Um grÃ¡fico de barras mostrando vendas por regiÃ£o..." |
| **VÃ­deos** | Analisa conteÃºdo do vÃ­deo ao longo do tempo | IA assiste em intervalos: "Aos 0:30, o apresentador discute..." |
| **Ãudio** | Transcreve fala para texto | IA ouve e converte fala em texto pesquisÃ¡vel |
| **Arquivos texto** | LÃª diretamente | ExtraÃ§Ã£o direta de texto |

---

# ðŸ”§ A Tecnologia: Como Funciona?

## A Stack TecnolÃ³gica

Aqui estÃ¡ cada peÃ§a de tecnologia no MegaRAG e por que a usamos:

```
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚                                                                                     â”‚
â”‚                              SEU NAVEGADOR WEB                                      â”‚
â”‚                              â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•                                      â”‚
â”‚                                                                                     â”‚
â”‚   O quÃª: Chrome, Firefox, Safari ou Edge                                            â”‚
â”‚   Por quÃª: VocÃª interage com o MegaRAG atravÃ©s de um app web                        â”‚
â”‚                                                                                     â”‚
â”‚   VocÃª vÃª:                                                                          â”‚
â”‚   â€¢ PÃ¡gina de upload de documentos                                                  â”‚
â”‚   â€¢ Interface de chat                                                               â”‚
â”‚   â€¢ Resultados de busca                                                             â”‚
â”‚                                                                                     â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                                             â”‚
                                             â”‚ RequisiÃ§Ãµes HTTP (como carregar pÃ¡gina)
                                             â”‚
                                             â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚                                                                                     â”‚
â”‚                              APLICAÃ‡ÃƒO NEXT.JS                                      â”‚
â”‚                              â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•                                      â”‚
â”‚                                                                                     â”‚
â”‚   O quÃª: Um framework React que lida com frontend e backend                         â”‚
â”‚   Por quÃª: Uma base de cÃ³digo para tudo, Ã³tima experiÃªncia de desenvolvimento       â”‚
â”‚                                                                                     â”‚
â”‚   â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”        â”‚
â”‚   â”‚       FRONTEND (React)          â”‚    â”‚       BACKEND (Rotas API)       â”‚        â”‚
â”‚   â”‚       â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•         â”‚    â”‚       â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•     â”‚        â”‚
â”‚   â”‚                                 â”‚    â”‚                                 â”‚        â”‚
â”‚   â”‚  â€¢ src/app/page.tsx            â”‚    â”‚  â€¢ src/app/api/upload/          â”‚        â”‚
â”‚   â”‚    (PÃ¡gina inicial)             â”‚    â”‚    (Gerencia uploads)           â”‚        â”‚
â”‚   â”‚                                 â”‚    â”‚                                 â”‚        â”‚
â”‚   â”‚  â€¢ src/app/dashboard/          â”‚    â”‚  â€¢ src/app/api/query/           â”‚        â”‚
â”‚   â”‚    (AplicaÃ§Ã£o principal)        â”‚    â”‚    (Gerencia perguntas)         â”‚        â”‚
â”‚   â”‚                                 â”‚    â”‚                                 â”‚        â”‚
â”‚   â”‚  â€¢ src/components/             â”‚    â”‚  â€¢ src/app/api/documents/       â”‚        â”‚
â”‚   â”‚    (Partes de UI reutilizÃ¡veis) â”‚    â”‚    (Listar, deletar docs)       â”‚        â”‚
â”‚   â”‚                                 â”‚    â”‚                                 â”‚        â”‚
â”‚   â”‚  Escrito em: TypeScript        â”‚    â”‚  Escrito em: TypeScript         â”‚        â”‚
â”‚   â”‚  EstilizaÃ§Ã£o: Tailwind CSS      â”‚    â”‚  Roda em: Servidor Node.js      â”‚        â”‚
â”‚   â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜        â”‚
â”‚                                                                                     â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
             â”‚                                                        â”‚
             â”‚ Queries do banco                                       â”‚ Chamadas API IA
             â”‚ Armazenamento de arquivos                              â”‚
             â–¼                                                        â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚                                         â”‚    â”‚                                         â”‚
â”‚            SUPABASE                     â”‚    â”‚            GOOGLE GEMINI                â”‚
â”‚            â•â•â•â•â•â•â•â•                     â”‚    â”‚            â•â•â•â•â•â•â•â•â•â•â•â•â•                â”‚
â”‚                                         â”‚    â”‚                                         â”‚
â”‚   O quÃª: "Backend as a Service"         â”‚    â”‚   O quÃª: Modelo de IA do Google         â”‚
â”‚   Por quÃª: NÃ£o precisamos gerenciar     â”‚    â”‚   Por quÃª: Melhor custo-benefÃ­cio       â”‚
â”‚   servidores                            â”‚    â”‚                                         â”‚
â”‚                                         â”‚    â”‚   Fornece:                              â”‚
â”‚   Fornece:                              â”‚    â”‚   â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”     â”‚
â”‚   â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”     â”‚    â”‚   â”‚   Entendimento de Texto      â”‚     â”‚
â”‚   â”‚   Banco PostgreSQL            â”‚     â”‚    â”‚   â”‚   â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•       â”‚     â”‚
â”‚   â”‚   â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•            â”‚     â”‚    â”‚   â”‚                               â”‚     â”‚
â”‚   â”‚                               â”‚     â”‚    â”‚   â”‚   â€¢ Ler e entender PDFs       â”‚     â”‚
â”‚   â”‚   Armazena todos os dados:    â”‚     â”‚    â”‚   â”‚   â€¢ Descrever imagens         â”‚     â”‚
â”‚   â”‚   â€¢ Metadados de documentos   â”‚     â”‚    â”‚   â”‚   â€¢ Analisar conteÃºdo vÃ­deo   â”‚     â”‚
â”‚   â”‚   â€¢ Chunks de texto           â”‚     â”‚    â”‚   â”‚   â€¢ Transcrever Ã¡udio         â”‚     â”‚
â”‚   â”‚   â€¢ Embeddings (vetores)      â”‚     â”‚    â”‚   â”‚   â€¢ Gerar respostas           â”‚     â”‚
â”‚   â”‚   â€¢ Entidades e relaÃ§Ãµes      â”‚     â”‚    â”‚   â”‚                               â”‚     â”‚
â”‚   â”‚   â€¢ HistÃ³rico de chat         â”‚     â”‚    â”‚   â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤     â”‚
â”‚   â”‚                               â”‚     â”‚    â”‚   â”‚   GeraÃ§Ã£o de Embedding        â”‚     â”‚
â”‚   â”‚   Com extensÃ£o pgvector:      â”‚     â”‚    â”‚   â”‚   â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•      â”‚     â”‚
â”‚   â”‚   â€¢ Armazena vetores 768-dim  â”‚     â”‚    â”‚   â”‚                               â”‚     â”‚
â”‚   â”‚   â€¢ Busca rÃ¡pida por similar. â”‚     â”‚    â”‚   â”‚   â€¢ Converte texto em nÃºmeros â”‚     â”‚
â”‚   â”‚                               â”‚     â”‚    â”‚   â”‚   â€¢ Vetores 768 dimensÃµes     â”‚     â”‚
â”‚   â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤     â”‚    â”‚   â”‚   â€¢ Entendimento semÃ¢ntico    â”‚     â”‚
â”‚   â”‚   Armazenamento de Arquivos   â”‚     â”‚    â”‚   â”‚                               â”‚     â”‚
â”‚   â”‚   â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•     â”‚     â”‚    â”‚   â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤     â”‚
â”‚   â”‚                               â”‚     â”‚    â”‚   â”‚   File API                    â”‚     â”‚
â”‚   â”‚   Armazena arquivos originais:â”‚     â”‚    â”‚   â”‚   â•â•â•â•â•â•â•â•                    â”‚     â”‚
â”‚   â”‚   â€¢ PDFs                      â”‚     â”‚    â”‚   â”‚                               â”‚     â”‚
â”‚   â”‚   â€¢ VÃ­deos                    â”‚     â”‚    â”‚   â”‚   â€¢ Upload arquivos grandes   â”‚     â”‚
â”‚   â”‚   â€¢ Imagens                   â”‚     â”‚    â”‚   â”‚   â€¢ Processa vÃ­deos (atÃ© 1GB) â”‚     â”‚
â”‚   â”‚   â€¢ Ãudio                     â”‚     â”‚    â”‚   â”‚   â€¢ Processa Ã¡udio            â”‚     â”‚
â”‚   â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜     â”‚    â”‚   â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜     â”‚
â”‚                                         â”‚    â”‚                                         â”‚
â”‚   Tier grÃ¡tis: 500MB banco, 1GB storage â”‚    â”‚   Tier grÃ¡tis: 15 req/min, 1M tokens/diaâ”‚
â”‚                                         â”‚    â”‚                                         â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

## Entendendo Conceitos-Chave

### O Que Ã© pgvector?

PostgreSQL (o banco de dados) Ã© Ã³timo para armazenar e buscar dados normais. Mas nÃ£o suporta nativamente busca por **similaridade**.

Por exemplo, busca normal em banco:
```sql
-- Encontra correspondÃªncia exata: sÃ³ retorna "Contrato Smith"
SELECT * FROM documents WHERE name = 'Contrato Smith';
```

Mas com embeddings, precisamos de **busca por similaridade**:
```sql
-- Encontra documentos SIMILARES a "acordo Smith"
-- Deveria retornar: "Contrato Smith", "Acordo J. Smith", "Contrato com Smith Inc."
SELECT * FROM documents
ORDER BY embedding <=> query_embedding  -- Encontra mais similares
LIMIT 5;
```

**pgvector** Ã© uma extensÃ£o que adiciona essa capacidade:

- Tipo de dado `VECTOR(768)`: Armazena vetores de 768 dimensÃµes
- Operador `<=>`: Calcula distÃ¢ncia cosseno entre vetores
- Ãndice `HNSW`: Torna busca por similaridade rÃ¡pida (sem ele, compararÃ­amos com cada linha)

### O Que Ã© HNSW?

HNSW significa "Hierarchical Navigable Small World" (Mundo Pequeno NavegÃ¡vel HierÃ¡rquico).

Sem entrar muito em detalhes tÃ©cnicos, Ã© uma forma de organizar vetores para encontrar similares rapidamente:

```
Sem HNSW (lento):
â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
Embedding da pergunta: [0.1, 0.2, 0.3, ...]

Comparar com chunk 1... 45% similar
Comparar com chunk 2... 23% similar
Comparar com chunk 3... 87% similar  â† Encontrou um bom!
Comparar com chunk 4... 12% similar
Comparar com chunk 5... 67% similar
... comparar com TODOS os 10.000 chunks (lento!)


Com HNSW (rÃ¡pido):
â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
Embedding da pergunta: [0.1, 0.2, 0.3, ...]

ComeÃ§a em ponto aleatÃ³rio, pula para vizinhos mais prÃ³ximos:
Chunk 500 (45%) â†’ Chunk 234 (67%) â†’ Chunk 891 (89%) â†’ Encontrado!

SÃ³ comparou ~50 chunks em vez de 10.000 (rÃ¡pido!)
```

### Entendendo Similaridade de Cosseno

Quando comparamos dois embeddings, usamos "similaridade de cosseno":

```
Vetor A: [0.5, 0.5]    (apontando nordeste)
Vetor B: [0.6, 0.7]    (tambÃ©m apontando nordeste-ish)
Vetor C: [-0.5, 0.5]   (apontando noroeste)

Similaridade de cosseno mede o Ã‚NGULO entre vetores:

A e B: Ã‚ngulo pequeno = ALTA similaridade (0.98)
A e C: Ã‚ngulo grande = BAIXA similaridade (0.0)

         B
        /
       /
      / Ã¢ngulo pequeno
     /
    Aâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
                  \
                   \ Ã¢ngulo grande
                    \
                     C

Isso funciona independente do "comprimento" dos vetores,
o que Ã© perfeito para comparar embeddings de texto.
```

---

# ðŸ“‹ PrÃ©-requisitos: O Que VocÃª Precisa Antes de ComeÃ§ar

Antes de poder rodar o MegaRAG, vocÃª precisa configurar algumas coisas. Esta seÃ§Ã£o guia vocÃª por cada uma.

## Software NecessÃ¡rio

### 1. Node.js (Runtime JavaScript)

**O que Ã© Node.js?**
Node.js permite que seu computador execute JavaScript fora de um navegador web. Como o MegaRAG Ã© construÃ­do com JavaScript/TypeScript, vocÃª precisa do Node.js para rodÃ¡-lo.

**Como instalar Node.js:**

<details>
<summary><strong>OpÃ§Ã£o A: Baixar do Site (Mais FÃ¡cil)</strong></summary>

1. VÃ¡ para [nodejs.org](https://nodejs.org/)
2. VocÃª verÃ¡ dois botÃµes de download:
   - **LTS (Long Term Support)** - Escolha este!
   - Current - Tem recursos mais novos mas menos estÃ¡vel
3. Clique no botÃ£o LTS para baixar
4. Execute o instalador:
   - **Windows**: DÃª duplo clique no arquivo `.msi`, clique PrÃ³ximo pelo assistente
   - **Mac**: DÃª duplo clique no arquivo `.pkg`, siga os prompts
5. Reinicie seu terminal/prompt de comando

</details>

<details>
<summary><strong>OpÃ§Ã£o B: Usando nvm (Recomendado para desenvolvedores)</strong></summary>

nvm (Node Version Manager) permite trocar facilmente entre versÃµes do Node.js.

**Mac/Linux:**
```bash
# Instalar nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# Reinicie o terminal, depois instale Node.js
nvm install 18
nvm use 18
```

**Windows:**
Baixe e instale [nvm-windows](https://github.com/coreybutler/nvm-windows/releases)

</details>

**Verificar se Node.js estÃ¡ instalado:**

Abra Terminal (Mac) ou Prompt de Comando (Windows) e execute:

```bash
node --version
```

**O que vocÃª deve ver:**
```
v18.17.0
```
(ou qualquer versÃ£o 18.x ou superior)

**Se vocÃª ver um erro:**
- "node is not recognized" - Node.js nÃ£o estÃ¡ instalado ou nÃ£o estÃ¡ no seu PATH
- Tente reiniciar seu terminal
- Se usar Windows, certifique-se de reiniciar o Prompt de Comando apÃ³s instalaÃ§Ã£o

---

### 2. Git (Controle de VersÃ£o)

**O que Ã© Git?**
Git Ã© uma ferramenta que permite baixar cÃ³digo do GitHub e rastrear alteraÃ§Ãµes no seu prÃ³prio cÃ³digo.

**Como instalar Git:**

<details>
<summary><strong>Windows</strong></summary>

1. VÃ¡ para [git-scm.com/download/windows](https://git-scm.com/download/windows)
2. O download deve comeÃ§ar automaticamente
3. Execute o instalador com configuraÃ§Ãµes padrÃ£o (continue clicando PrÃ³ximo)

</details>

<details>
<summary><strong>Mac</strong></summary>

Git vem prÃ©-instalado na maioria dos Macs. Se nÃ£o:

```bash
# Usando Homebrew (se vocÃª tiver)
brew install git

# Ou serÃ¡ solicitada instalaÃ§Ã£o do Xcode Command Line Tools
git --version
```

</details>

<details>
<summary><strong>Linux</strong></summary>

```bash
# Ubuntu/Debian
sudo apt-get install git

# Fedora
sudo dnf install git
```

</details>

**Verificar se Git estÃ¡ instalado:**

```bash
git --version
```

**O que vocÃª deve ver:**
```
git version 2.39.0
```
(ou qualquer versÃ£o 2.x)

---

## Contas NecessÃ¡rias

### 3. Conta Supabase (GrÃ¡tis)

**O que Ã© Supabase?**
Supabase Ã© um "Backend as a Service" que fornece:
- Um banco PostgreSQL (onde armazenamos todos os dados)
- Armazenamento de arquivos (onde armazenamos documentos enviados)
- GeraÃ§Ã£o automÃ¡tica de API
- ExtensÃ£o pgvector (para busca semÃ¢ntica)

**Por que Supabase?**
- Tier grÃ¡tis Ã© muito generoso (500MB banco, 1GB armazenamento)
- ServiÃ§o gerenciado (vocÃª nÃ£o precisa configurar servidores)
- Tem pgvector prÃ©-instalado
- Dashboard fÃ¡cil de usar

**Como criar uma conta Supabase:**

1. VÃ¡ para [supabase.com](https://supabase.com/)
2. Clique **"Start your project"** (canto superior direito)
3. Clique **"Sign up with GitHub"** (mais fÃ¡cil) ou use email
4. Se usar GitHub:
   - Clique "Authorize Supabase"
   - Pode ser necessÃ¡rio verificar seu email
5. VocÃª chegarÃ¡ no Dashboard do Supabase
6. **NÃ£o crie um projeto ainda** - faremos isso nos passos de configuraÃ§Ã£o

**O que vocÃª deve ver:**
O Dashboard do Supabase com um botÃ£o "New project".

---

### 4. Chave API Google AI (GrÃ¡tis)

**O que Ã© a Google AI API?**
Ã‰ como acessamos os modelos Gemini AI do Google programaticamente. Gemini Ã© a IA que:
- LÃª e entende seus documentos
- Cria embeddings (os vetores de 768 nÃºmeros)
- Gera respostas para suas perguntas

**Por que Gemini?**
- Excelente qualidade pelo preÃ§o
- Pode lidar com imagens, vÃ­deo e Ã¡udio
- Tier grÃ¡tis generoso (15 requisiÃ§Ãµes/minuto, 1 milhÃ£o tokens/dia)
- FÃ¡cil de configurar

**Como obter uma chave API Google AI:**

1. VÃ¡ para [aistudio.google.com/apikey](https://aistudio.google.com/apikey)
2. FaÃ§a login com sua conta Google (Gmail)
3. Pode aparecer uma tela de boas-vindas - clique para continuar
4. Clique **"Create API key"**
5. Clique **"Create API key in new project"** (ou selecione projeto existente)
6. **Copie a chave API imediatamente!**
   - ComeÃ§a com `AIza`
   - Tem cerca de 40 caracteres
   - Exemplo: `AIzaSyC1234567890abcdefghijklmnopqrstuvwx`
7. **Salve esta chave em lugar seguro** (app de Notas, gerenciador de senhas, etc.)
   - VocÃª nÃ£o poderÃ¡ ver novamente no dashboard do Google
   - Se perder, precisarÃ¡ criar uma nova

**O que vocÃª deve ver:**
Uma pÃ¡gina mostrando sua chave API com botÃ£o "Copy".

**Notas importantes:**
- Esta chave Ã© **secreta** - nÃ£o compartilhe publicamente nem faÃ§a commit no GitHub
- O tier grÃ¡tis tem limites, mas sÃ£o generosos para uso pessoal
- Se atingir limites de taxa, espere um minuto e tente novamente

---

## Checklist de Resumo

Antes de prosseguir, certifique-se de ter:

- [ ] **Node.js** instalado (execute `node --version` para verificar)
- [ ] **Git** instalado (execute `git --version` para verificar)
- [ ] **Conta Supabase** criada (vocÃª deve ver o dashboard)
- [ ] **Chave API Google AI** copiada e salva em lugar seguro

---

# ðŸš€ Guia de ConfiguraÃ§Ã£o Passo a Passo

Agora vamos configurar tudo. Siga estes passos na ordem.

## Passo 1: Baixar o CÃ³digo

### Passo 1.1: Abrir Seu Terminal

**O que Ã© um terminal?**
Um terminal (tambÃ©m chamado linha de comando ou prompt de comando) Ã© uma interface baseada em texto para seu computador. Em vez de clicar botÃµes, vocÃª digita comandos.

**Como abrir o terminal:**

- **Mac**: Pressione `Cmd + EspaÃ§o`, digite "Terminal", pressione Enter
- **Windows**: Pressione `Win + R`, digite "cmd", pressione Enter (ou busque "Prompt de Comando" ou "PowerShell")
- **Linux**: Pressione `Ctrl + Alt + T`

VocÃª deve ver uma janela com um cursor piscando, algo como:

```
seu-usuario@seu-computador ~ %
```

### Passo 1.2: Navegar Para Onde VocÃª Quer o Projeto

Quando vocÃª baixa cÃ³digo, ele vai para sua pasta atual. Vamos colocar em algum lugar adequado.

**OpÃ§Ã£o A: Usar seu diretÃ³rio home (mais simples)**
```bash
# Ir para seu diretÃ³rio home
cd ~
```

**OpÃ§Ã£o B: Usar uma pasta especÃ­fica**
```bash
# Exemplo: Colocar em uma pasta "Projetos"
cd ~/Projetos

# Se a pasta Projetos nÃ£o existir, crie primeiro:
mkdir -p ~/Projetos
cd ~/Projetos
```

**Como verificar onde vocÃª estÃ¡:**
```bash
pwd
```

Isso imprime seu diretÃ³rio atual. VocÃª deve ver algo como:
- Mac: `/Users/seunome` ou `/Users/seunome/Projetos`
- Windows: `C:\Users\seunome` ou `C:\Users\seunome\Projetos`

### Passo 1.3: Clonar o RepositÃ³rio

"Clonar" significa baixar uma cÃ³pia do cÃ³digo do GitHub.

```bash
git clone https://github.com/inematds/MegaRAG.git
```

**O que vocÃª deve ver:**
```
Cloning into 'MegaRAG'...
remote: Enumerating objects: 150, done.
remote: Counting objects: 100% (150/150), done.
remote: Compressing objects: 100% (100/100), done.
remote: Total 150 (delta 45), reused 140 (delta 35)
Receiving objects: 100% (150/150), 250.00 KiB | 2.50 MiB/s, done.
Resolving deltas: 100% (45/45), done.
```

**Se vocÃª ver um erro:**
- `git: command not found` - Git nÃ£o estÃ¡ instalado. Volte aos PrÃ©-requisitos.
- `Repository not found` - Verifique erros de digitaÃ§Ã£o na URL
- `Permission denied` - Pode ser necessÃ¡rio autenticar no GitHub

### Passo 1.4: Entrar na Pasta do Projeto

```bash
cd MegaRAG
```

Agora vocÃª estÃ¡ dentro da pasta do projeto. Verifique:

```bash
pwd
```

Deve mostrar: `/Users/seunome/MegaRAG` ou similar

### Passo 1.5: Instalar DependÃªncias

Projetos JavaScript usam "pacotes" (bibliotecas de cÃ³digo prÃ©-escritas) para tarefas comuns. O arquivo `package.json` lista todos os pacotes que o MegaRAG precisa. O comando `npm install` baixa todos eles.

```bash
npm install
```

**O que vocÃª deve ver:**
```
npm warn deprecated some-package@1.0.0: ...
(Alguns avisos sÃ£o normais, nÃ£o se preocupe)

added 285 packages, and audited 286 packages in 15s

72 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
```

**Se vocÃª ver erros:**
- `npm: command not found` - Node.js nÃ£o estÃ¡ instalado corretamente
- `EACCES: permission denied` - No Mac/Linux, tente: `sudo npm install`
- Erros de rede - Verifique sua conexÃ£o de internet

**O que acabou de acontecer?**
- npm leu `package.json` para ver quais pacotes precisamos
- Baixou ~285 pacotes para uma pasta chamada `node_modules`
- Esta pasta Ã© grande (~200MB) mas vocÃª nunca precisa olhar dentro

### Passo 1.6: Verificar a Estrutura do Projeto

Vamos garantir que tudo foi baixado corretamente:

```bash
ls -la
```

**O que vocÃª deve ver:**
```
drwxr-xr-x   node_modules/
drwxr-xr-x   public/
drwxr-xr-x   src/
-rw-r--r--   .env.example
-rw-r--r--   .gitignore
-rw-r--r--   next.config.mjs
-rw-r--r--   package.json
-rw-r--r--   package-lock.json
-rw-r--r--   README.md
-rw-r--r--   tsconfig.json
...
```

Se vocÃª nÃ£o vir `node_modules`, execute `npm install` novamente.

---

## Passo 2: Criar Seu Projeto Supabase

### Passo 2.1: Ir Para o Dashboard do Supabase

1. Abra seu navegador
2. VÃ¡ para [supabase.com](https://supabase.com/)
3. Clique **"Dashboard"** (canto superior direito) ou faÃ§a login

### Passo 2.2: Criar um Novo Projeto

1. Clique o grande botÃ£o **"New project"**
2. Preencha o formulÃ¡rio:
   - **Organization**: Selecione sua organizaÃ§Ã£o pessoal (ou crie uma)
   - **Name**: `megarag` (ou qualquer nome que goste)
   - **Database Password**: Clique "Generate a password"
   - **IMPORTANTE**: Copie esta senha e salve em algum lugar! VocÃª nÃ£o verÃ¡ novamente.
   - **Region**: Escolha a mais prÃ³xima de vocÃª
     - Se vocÃª estÃ¡ no Brasil: `sa-east-1`
     - Se estÃ¡ nos EUA: `us-east-1` ou `us-west-1`
     - Se estÃ¡ na Europa: `eu-west-1` ou `eu-central-1`
   - **Pricing Plan**: Tier grÃ¡tis estÃ¡ bom
3. Clique **"Create new project"**
4. **Espere 2-3 minutos** enquanto o Supabase configura seu banco

**O que vocÃª deve ver:**
Uma tela de progresso dizendo "Setting up project..." seguida do Dashboard do Projeto.

### Passo 2.3: Obter Suas Credenciais do Supabase

Uma vez que seu projeto estÃ¡ pronto:

1. Clique no Ã­cone **Settings** (engrenagem âš™ï¸) na barra lateral esquerda
2. Clique **API** em "Project Settings"
3. VocÃª verÃ¡ uma pÃ¡gina com suas credenciais

**Encontre e copie estes trÃªs valores:**

| Campo | Onde encontrar | Como parece |
|-------|----------------|-------------|
| **Project URL** | Em "Project URL" | `https://abcd1234.supabase.co` |
| **anon public** | Em "Project API keys" | `eyJhbGciOiJIUzI1...` (JWT mais curto) |
| **service_role** | Em "Project API keys" (clique "Reveal") | `eyJhbGciOiJIUzI1...` (JWT mais longo) |

**IMPORTANTE:**
- Mantenha a chave **service_role** SECRETA. Ela tem acesso total ao banco.
- A chave **anon** Ã© segura para usar no cÃ³digo do navegador (tem permissÃµes limitadas)

**Anote ou cole em um app de notas. VocÃª precisarÃ¡ em breve.**

---

## Passo 3: Configurar o Banco de Dados

Agora precisamos criar as tabelas e funÃ§Ãµes que o MegaRAG usa.

### Passo 3.1: Abrir o Editor SQL

1. No Dashboard do Supabase, clique **SQL Editor** na barra lateral esquerda
2. VocÃª verÃ¡ uma janela de query em branco
3. Ã‰ aqui que executaremos comandos SQL

### Passo 3.2: Executar Cada Comando SQL

**Como executar SQL no Supabase:**
1. Copie o cÃ³digo SQL abaixo
2. Cole no Editor SQL
3. Clique o botÃ£o verde **"Run"** (ou pressione Cmd/Ctrl + Enter)
4. Verifique a mensagem de sucesso na parte inferior
5. Repita para o prÃ³ximo bloco SQL

**Execute estes comandos SQL na ordem:**

---

#### Comando SQL 1: Habilitar ExtensÃ£o pgvector

```sql
-- â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
-- Habilitar extensÃ£o pgvector
-- â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
--
-- O que isso faz:
-- pgvector Ã© uma extensÃ£o PostgreSQL que nos permite armazenar e buscar embeddings
-- (aqueles arrays de 768 nÃºmeros que representam significado). Sem esta extensÃ£o,
-- PostgreSQL nÃ£o saberia o que fazer com dados vetoriais.
--
-- O que acontece:
-- ApÃ³s executar, PostgreSQL ganha novas capacidades:
-- â€¢ Tipo de dado VECTOR(768) - pode armazenar arrays de 768 nÃºmeros de ponto flutuante
-- â€¢ Operador <=> - pode calcular distÃ¢ncia entre dois vetores
-- â€¢ Tipo de Ã­ndice HNSW - pode criar Ã­ndices de busca por similaridade rÃ¡pidos

CREATE EXTENSION IF NOT EXISTS vector;
```

**O que vocÃª deve ver:**
```
Success. No rows returned
```

---

#### Comando SQL 2: Criar Tabela de Documentos

```sql
-- â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
-- Criar tabela documents
-- â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
--
-- O que isso faz:
-- Esta tabela armazena metadados sobre cada arquivo enviado. Pense nela como o
-- "catÃ¡logo de fichas" que rastreia quais arquivos existem e seu status de processamento.
--
-- O que cada coluna significa:
-- â€¢ id: Um identificador Ãºnico para cada documento (geramos isso)
-- â€¢ file_name: O nome original do arquivo como "relatorio_trimestral.pdf"
-- â€¢ file_type: A extensÃ£o como "pdf", "mp4", "png"
-- â€¢ file_size: O tamanho do arquivo em bytes
-- â€¢ file_path: Onde o arquivo estÃ¡ armazenado no Supabase Storage
-- â€¢ status: Onde estamos no processamento: pending â†’ processing â†’ processed â†’ (ou failed)
-- â€¢ chunks_count: Quantos chunks de texto foram criados deste documento
-- â€¢ error_message: Se o processamento falhou, o que deu errado
-- â€¢ metadata: Campo JSON flexÃ­vel para dados extras
-- â€¢ created_at/updated_at: Quando o registro foi criado/modificado

CREATE TABLE IF NOT EXISTS documents (
    id VARCHAR(255) PRIMARY KEY,
    workspace VARCHAR(255) DEFAULT 'default',
    file_name VARCHAR(1024) NOT NULL,
    file_type VARCHAR(50) NOT NULL,
    file_size BIGINT,
    file_path TEXT,
    status VARCHAR(64) DEFAULT 'pending',
    chunks_count INTEGER DEFAULT 0,
    error_message TEXT,
    metadata JSONB DEFAULT '{}'::jsonb,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Ãndices tornam queries mais rÃ¡pidas prÃ©-organizando os dados
-- Pense neles como o Ã­ndice no final de um livro
CREATE INDEX IF NOT EXISTS idx_documents_status ON documents(status);
CREATE INDEX IF NOT EXISTS idx_documents_file_type ON documents(file_type);
CREATE INDEX IF NOT EXISTS idx_documents_created_at ON documents(created_at);
```

**O que vocÃª deve ver:**
```
Success. No rows returned
```

---

#### Comando SQL 3: Criar Tabela de Chunks

```sql
-- â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
-- Criar tabela chunks
-- â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
--
-- O que isso faz:
-- Esta Ã© a tabela MAIS IMPORTANTE. Ela armazena o conteÃºdo real dos seus
-- documentos, dividido em pedaÃ§os pesquisÃ¡veis, junto com seus embeddings.
--
-- Por que "chunks"?
-- Documentos podem ser muito longos (100+ pÃ¡ginas). NÃ£o podemos pesquisar a coisa
-- toda de uma vez. Em vez disso, dividimos em pedaÃ§os menores (~800 palavras cada) e
-- pesquisamos esses. Quando vocÃª faz uma pergunta, encontramos os chunks mais
-- relevantes, nÃ£o documentos inteiros.
--
-- O que cada coluna significa:
-- â€¢ id: Identificador Ãºnico para este chunk
-- â€¢ document_id: De qual documento este chunk veio (liga Ã  tabela documents)
-- â€¢ chunk_order_index: A ordem deste chunk (1Âº, 2Âº, 3Âº pedaÃ§o do doc)
-- â€¢ content: O conteÃºdo de texto real deste chunk
-- â€¢ content_vector: O embedding - 768 nÃºmeros representando o significado
-- â€¢ tokens: Quantos tokens (aproximadamente palavras) estÃ£o neste chunk
-- â€¢ chunk_type: Que tipo de conteÃºdo: text, image, table, video_segment, audio
-- â€¢ page_idx: De qual pÃ¡gina isso veio (para PDFs)
-- â€¢ timestamp_start/end: Intervalo de tempo (para vÃ­deo/Ã¡udio)
--
-- A clÃ¡usula REFERENCES cria uma "chave estrangeira":
-- â€¢ Significa que document_id DEVE existir na tabela documents
-- â€¢ ON DELETE CASCADE significa: se deletarmos um documento, deletamos seus chunks tambÃ©m

CREATE TABLE IF NOT EXISTS chunks (
    id VARCHAR(255) PRIMARY KEY,
    workspace VARCHAR(255) DEFAULT 'default',
    document_id VARCHAR(255) REFERENCES documents(id) ON DELETE CASCADE,
    chunk_order_index INTEGER,
    content TEXT NOT NULL,
    content_vector VECTOR(768),
    tokens INTEGER,
    chunk_type VARCHAR(50) DEFAULT 'text',
    page_idx INTEGER,
    timestamp_start FLOAT,
    timestamp_end FLOAT,
    metadata JSONB DEFAULT '{}'::jsonb,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Ãndice para encontrar rapidamente todos os chunks de um documento
CREATE INDEX IF NOT EXISTS idx_chunks_document_id ON chunks(document_id);
CREATE INDEX IF NOT EXISTS idx_chunks_type ON chunks(chunk_type);

-- Ãndice HNSW para busca rÃ¡pida por similaridade vetorial
-- Esta Ã© a mÃ¡gica que torna a busca semÃ¢ntica rÃ¡pida
-- Sem ele, terÃ­amos que comparar cada chunk (lento!)
-- Com ele, podemos encontrar chunks similares em milissegundos
--
-- ParÃ¢metros:
-- â€¢ vector_cosine_ops: Usa similaridade de cosseno (mede Ã¢ngulo entre vetores)
-- â€¢ m = 16: NÃºmero de conexÃµes por nÃ³ (maior = mais preciso, mais memÃ³ria)
-- â€¢ ef_construction = 64: Qualidade de construÃ§Ã£o (maior = melhor Ã­ndice, construÃ§Ã£o mais lenta)
CREATE INDEX IF NOT EXISTS idx_chunks_vector ON chunks
USING hnsw (content_vector vector_cosine_ops) WITH (m = 16, ef_construction = 64);
```

**O que vocÃª deve ver:**
```
Success. No rows returned
```

---

#### Comando SQL 4: Criar Tabela de Entidades

```sql
-- â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
-- Criar tabela entities
-- â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
--
-- O que isso faz:
-- Esta tabela armazena "entidades" extraÃ­das dos seus documentos. Entidades sÃ£o
-- coisas notÃ¡veis como pessoas, empresas, lugares, conceitos, etc.
--
-- Por que entidades?
-- Entidades permitem busca mais inteligente. Em vez de apenas encontrar texto
-- que corresponde Ã  sua query, podemos entender SOBRE O QUE vocÃª estÃ¡ perguntando.
--
-- Exemplo:
-- Documento menciona "Tim Cook" mÃºltiplas vezes em diferentes chunks.
-- Criamos UMA entidade para "Tim Cook" com tipo "PERSON" e descriÃ§Ã£o
-- como "CEO da Apple Inc., mencionado no contexto de anÃºncios de produtos."
--
-- O que cada coluna significa:
-- â€¢ id: Identificador Ãºnico
-- â€¢ entity_name: O nome como "Tim Cook" ou "Apple Inc."
-- â€¢ entity_type: Categoria: PERSON, ORGANIZATION, LOCATION, EVENT, CONCEPT, etc.
-- â€¢ description: Contexto sobre esta entidade dos documentos
-- â€¢ content_vector: Embedding da descriÃ§Ã£o (para busca semÃ¢ntica)
-- â€¢ source_chunk_ids: Quais chunks mencionam esta entidade (array JSON)

CREATE TABLE IF NOT EXISTS entities (
    id VARCHAR(255) PRIMARY KEY,
    workspace VARCHAR(255) DEFAULT 'default',
    entity_name VARCHAR(512) NOT NULL,
    entity_type VARCHAR(128),
    description TEXT,
    content_vector VECTOR(768),
    source_chunk_ids JSONB DEFAULT '[]'::jsonb,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX IF NOT EXISTS idx_entities_name ON entities(entity_name);
CREATE INDEX IF NOT EXISTS idx_entities_type ON entities(entity_type);
CREATE INDEX IF NOT EXISTS idx_entities_vector ON entities
USING hnsw (content_vector vector_cosine_ops) WITH (m = 16, ef_construction = 64);
```

**O que vocÃª deve ver:**
```
Success. No rows returned
```

---

#### Comando SQL 5: Criar Tabela de RelaÃ§Ãµes

```sql
-- â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
-- Criar tabela relations
-- â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
--
-- O que isso faz:
-- Esta tabela armazena RELACIONAMENTOS entre entidades. Isso Ã© o que faz
-- do MegaRAG um sistema de "grafo de conhecimento".
--
-- Exemplos de relacionamentos:
-- â€¢ "Tim Cook" --[CEO_DE]--> "Apple Inc."
-- â€¢ "iPhone 15" --[FABRICADO_POR]--> "Apple Inc."
-- â€¢ "WWDC 2024" --[SEDIADO_POR]--> "Apple Inc."
--
-- Por que relacionamentos?
-- Eles permitem queries complexas que seguem conexÃµes:
-- P: "Quem lidera empresas que fazem smartphones?"
-- â†’ Encontrar entidades "smartphone"
-- â†’ Encontrar relacionamentos onde smartphones sÃ£o alvos
-- â†’ Encontrar entidades fonte com relacionamentos "CEO" ou "lidera"
-- â†’ Retornar essas pessoas
--
-- O que cada coluna significa:
-- â€¢ source_entity_id: A entidade onde o relacionamento comeÃ§a ("Tim Cook")
-- â€¢ target_entity_id: A entidade para onde o relacionamento aponta ("Apple Inc.")
-- â€¢ relation_type: O tipo de relacionamento ("CEO_DE")
-- â€¢ description: Mais contexto sobre este relacionamento
-- â€¢ content_vector: Embedding para busca semÃ¢ntica em relacionamentos

CREATE TABLE IF NOT EXISTS relations (
    id VARCHAR(255) PRIMARY KEY,
    workspace VARCHAR(255) DEFAULT 'default',
    source_entity_id VARCHAR(512),
    target_entity_id VARCHAR(512),
    relation_type VARCHAR(256),
    description TEXT,
    content_vector VECTOR(768),
    source_chunk_ids JSONB DEFAULT '[]'::jsonb,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX IF NOT EXISTS idx_relations_source ON relations(source_entity_id);
CREATE INDEX IF NOT EXISTS idx_relations_target ON relations(target_entity_id);
CREATE INDEX IF NOT EXISTS idx_relations_type ON relations(relation_type);
CREATE INDEX IF NOT EXISTS idx_relations_vector ON relations
USING hnsw (content_vector vector_cosine_ops) WITH (m = 16, ef_construction = 64);
```

**O que vocÃª deve ver:**
```
Success. No rows returned
```

---

#### Comando SQL 6: Criar Tabelas de Chat

```sql
-- â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
-- Criar tabelas de sessÃ£o de chat e mensagens
-- â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
--
-- O que isso faz:
-- Estas tabelas armazenam seu histÃ³rico de conversas para que vocÃª possa ter
-- chats de mÃºltiplos turnos e voltar a conversas anteriores.
--
-- chat_sessions: Uma linha por thread de conversa
-- chat_messages: Uma linha por mensagem (tanto perguntas do usuÃ¡rio quanto respostas da IA)

CREATE TABLE IF NOT EXISTS chat_sessions (
    id VARCHAR(255) PRIMARY KEY,
    workspace VARCHAR(255) DEFAULT 'default',
    title VARCHAR(512) DEFAULT 'Novo Chat',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS chat_messages (
    id VARCHAR(255) PRIMARY KEY,
    session_id VARCHAR(255) REFERENCES chat_sessions(id) ON DELETE CASCADE,
    role VARCHAR(50) NOT NULL,  -- 'user' ou 'assistant'
    content TEXT NOT NULL,
    sources JSONB DEFAULT '[]'::jsonb,  -- ReferÃªncias de fonte para respostas da IA
    metadata JSONB DEFAULT '{}'::jsonb,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX IF NOT EXISTS idx_chat_sessions_updated ON chat_sessions(updated_at);
CREATE INDEX IF NOT EXISTS idx_chat_messages_session ON chat_messages(session_id);
```

**O que vocÃª deve ver:**
```
Success. No rows returned
```

---

#### Comando SQL 7: Criar Tabela de Cache LLM

```sql
-- â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
-- Criar tabela de cache LLM
-- â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
--
-- O que isso faz:
-- Faz cache de respostas da IA para evitar chamar a API repetidamente para a mesma pergunta.
-- Se vocÃª perguntar "Qual foi a receita do Q3?" duas vezes, retornamos a resposta em cache
-- instantaneamente em vez de pagar por outra chamada de API.
--
-- Entradas de cache expiram apÃ³s 24 horas por padrÃ£o (configurÃ¡vel).

CREATE TABLE IF NOT EXISTS llm_cache (
    id VARCHAR(255) PRIMARY KEY,
    prompt_hash VARCHAR(64) NOT NULL,  -- Hash do prompt completo
    response TEXT NOT NULL,            -- A resposta da IA em cache
    model VARCHAR(128),                -- Qual modelo gerou isso
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP WITH TIME ZONE
);

CREATE INDEX IF NOT EXISTS idx_llm_cache_hash ON llm_cache(prompt_hash);
CREATE INDEX IF NOT EXISTS idx_llm_cache_expires ON llm_cache(expires_at);
```

**O que vocÃª deve ver:**
```
Success. No rows returned
```

---

#### Comando SQL 8: Criar FunÃ§Ãµes de Busca

```sql
-- â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
-- Criar funÃ§Ãµes de busca
-- â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
--
-- O que fazem:
-- Estas sÃ£o funÃ§Ãµes reutilizÃ¡veis que executam busca por similaridade. Em vez de
-- escrever queries SQL complexas no nosso cÃ³digo, chamamos estas funÃ§Ãµes.
--
-- Como funcionam:
-- 1. Recebem um query_embedding (sua pergunta convertida em 768 nÃºmeros)
-- 2. Encontram linhas onde o embedding Ã© similar (acima de match_threshold)
-- 3. Retornam as mais similares (atÃ© match_count)
--
-- O operador <=> calcula distÃ¢ncia de cosseno:
-- â€¢ 0 = vetores idÃªnticos
-- â€¢ 2 = vetores opostos
-- Convertemos para similaridade fazendo: 1 - distÃ¢ncia
-- EntÃ£o similaridade de 0.9 significa 90% similar

-- Buscar chunks por similaridade semÃ¢ntica
CREATE OR REPLACE FUNCTION search_chunks(
    query_embedding VECTOR(768),
    match_threshold FLOAT DEFAULT 0.3,
    match_count INT DEFAULT 10
) RETURNS TABLE (
    id VARCHAR,
    document_id VARCHAR,
    content TEXT,
    chunk_type VARCHAR,
    similarity FLOAT
) LANGUAGE plpgsql AS $$
BEGIN
    RETURN QUERY
    SELECT
        c.id,
        c.document_id,
        c.content,
        c.chunk_type,
        (1 - (c.content_vector <=> query_embedding))::FLOAT AS similarity
    FROM chunks c
    WHERE c.content_vector IS NOT NULL
      AND 1 - (c.content_vector <=> query_embedding) > match_threshold
    ORDER BY c.content_vector <=> query_embedding
    LIMIT match_count;
END;
$$;

-- Buscar entidades por similaridade semÃ¢ntica
CREATE OR REPLACE FUNCTION search_entities(
    query_embedding VECTOR(768),
    match_threshold FLOAT DEFAULT 0.3,
    match_count INT DEFAULT 20
) RETURNS TABLE (
    id VARCHAR,
    entity_name VARCHAR,
    entity_type VARCHAR,
    description TEXT,
    similarity FLOAT
) LANGUAGE plpgsql AS $$
BEGIN
    RETURN QUERY
    SELECT
        e.id,
        e.entity_name,
        e.entity_type,
        e.description,
        (1 - (e.content_vector <=> query_embedding))::FLOAT AS similarity
    FROM entities e
    WHERE e.content_vector IS NOT NULL
      AND 1 - (e.content_vector <=> query_embedding) > match_threshold
    ORDER BY e.content_vector <=> query_embedding
    LIMIT match_count;
END;
$$;

-- Buscar relaÃ§Ãµes por similaridade semÃ¢ntica
CREATE OR REPLACE FUNCTION search_relations(
    query_embedding VECTOR(768),
    match_threshold FLOAT DEFAULT 0.3,
    match_count INT DEFAULT 20
) RETURNS TABLE (
    id VARCHAR,
    source_entity_id VARCHAR,
    target_entity_id VARCHAR,
    relation_type VARCHAR,
    description TEXT,
    similarity FLOAT
) LANGUAGE plpgsql AS $$
BEGIN
    RETURN QUERY
    SELECT
        r.id,
        r.source_entity_id,
        r.target_entity_id,
        r.relation_type,
        r.description,
        (1 - (r.content_vector <=> query_embedding))::FLOAT AS similarity
    FROM relations r
    WHERE r.content_vector IS NOT NULL
      AND 1 - (r.content_vector <=> query_embedding) > match_threshold
    ORDER BY r.content_vector <=> query_embedding
    LIMIT match_count;
END;
$$;
```

**O que vocÃª deve ver:**
```
Success. No rows returned
```

---

### Passo 3.3: Verificar se as Tabelas Foram Criadas

Vamos garantir que tudo funcionou. Execute este SQL:

```sql
-- Listar todas as tabelas que acabamos de criar
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'public'
ORDER BY table_name;
```

**O que vocÃª deve ver:**
```
table_name
-----------
chat_messages
chat_sessions
chunks
documents
entities
llm_cache
relations
```

Se alguma estiver faltando, volte e execute aquele comando SQL novamente.

---

### Passo 3.4: Criar o Bucket de Armazenamento

O banco armazena texto e metadados. Mas os arquivos reais (PDFs, vÃ­deos, etc.) precisam ir para outro lugar. Supabase Storage Ã© esse lugar.

1. No Dashboard do Supabase, clique **Storage** na barra lateral esquerda
2. Clique o botÃ£o **"New bucket"**
3. Preencha o formulÃ¡rio:
   - **Name**: `documents` (exatamente assim, minÃºsculo)
   - **Public bucket**: Deixe **OFF** (queremos privado)
   - **Allowed MIME types**: Deixe vazio (permitir todos os tipos)
   - **File size limit**: `104857600` (isso Ã© 100MB em bytes)
4. Clique **"Create bucket"**

**O que vocÃª deve ver:**
Um novo bucket chamado "documents" na sua lista de armazenamento.

---

## Passo 4: Configurar VariÃ¡veis de Ambiente

Agora precisamos dizer ao MegaRAG como conectar ao Supabase e Gemini.

### Passo 4.1: Criar o Arquivo de Ambiente

Volte para seu terminal (certifique-se de estar na pasta megarag):

```bash
# Criar .env.local copiando o exemplo
cp .env.example .env.local
```

**O que isso faz:**
Cria um novo arquivo chamado `.env.local` que Ã© uma cÃ³pia de `.env.example`. A parte `.local` diz ao Git para ignorar este arquivo (para vocÃª nÃ£o commitar acidentalmente seus segredos).

### Passo 4.2: Editar o Arquivo de Ambiente

Abra `.env.local` em um editor de texto:

**Usando VS Code (recomendado):**
```bash
code .env.local
```

**Usando nano (editor de terminal):**
```bash
nano .env.local
```

**No Windows, vocÃª pode:**
```bash
notepad .env.local
```

### Passo 4.3: Preencher Seus Valores

Substitua os valores placeholder pelas suas credenciais reais:

```env
# â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
# CONFIGURAÃ‡ÃƒO SUPABASE
# â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
#
# Obtenha estes de: Dashboard Supabase â†’ Settings â†’ API
#
# Sua URL do projeto parece: https://abcdefghijkl.supabase.co
# A parte "abcdefghijkl" Ã© o ID Ãºnico do seu projeto
NEXT_PUBLIC_SUPABASE_URL=https://seu-project-id.supabase.co

# A chave "anon" Ã© segura para expor no cÃ³digo do navegador
# Ela tem permissÃµes limitadas baseadas em regras de Row Level Security
# Encontre em "Project API keys" â†’ "anon public"
NEXT_PUBLIC_SUPABASE_ANON_KEY=sua-chave-anon-aqui

# A chave "service role" Ã© SECRETA - nunca exponha publicamente!
# Ela ignora todas as regras de seguranÃ§a - use apenas no servidor
# Encontre em "Project API keys" â†’ "service_role" (clique "Reveal")
SUPABASE_SERVICE_ROLE_KEY=sua-chave-service-role-aqui

# â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
# CONFIGURAÃ‡ÃƒO GOOGLE AI
# â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
#
# Obtenha de: aistudio.google.com/apikey
# ComeÃ§a com "AIza" e tem cerca de 40 caracteres
GOOGLE_AI_API_KEY=AIzaSySuaChaveApiAqui
```

### Passo 4.4: Verificar Seu Arquivo de Ambiente

Vamos garantir que os valores estÃ£o definidos. Execute:

```bash
# Isso deve imprimir sua URL do Supabase (nÃ£o um placeholder)
grep "NEXT_PUBLIC_SUPABASE_URL" .env.local
```

**O que vocÃª deve ver:**
```
NEXT_PUBLIC_SUPABASE_URL=https://abcd1234.supabase.co
```
(Com seu ID de projeto real, nÃ£o "abcd1234")

**Erros comuns:**
- NÃ£o inclua aspas ao redor dos valores
- NÃ£o adicione espaÃ§os ao redor do sinal `=`
- Certifique-se de nÃ£o haver espaÃ§os no final
- A URL deve comeÃ§ar com `https://`

---

## Passo 5: Iniciar a AplicaÃ§Ã£o

### Passo 5.1: Executar o Servidor de Desenvolvimento

```bash
npm run dev
```

**O que vocÃª deve ver:**
```
   â–² Next.js 14.2.x
   - Local:        http://localhost:3000
   - Environments: .env.local

 âœ“ Starting...
 âœ“ Ready in 2.3s
```

**Se vocÃª ver erros:**
- `Port 3000 is in use`: Outro app estÃ¡ usando a porta 3000. Feche-o ou rode o MegaRAG em porta diferente: `npm run dev -- -p 3001`
- `Missing environment variables`: Verifique seu arquivo `.env.local`
- `Module not found`: Execute `npm install` novamente

### Passo 5.2: Abrir a AplicaÃ§Ã£o

1. Abra seu navegador web (Chrome, Firefox, Safari, Edge)
2. VÃ¡ para: **http://localhost:3000**

**O que vocÃª deve ver:**
A pÃ¡gina inicial do MegaRAG com um botÃ£o "Get Started".

3. Clique **"Get Started"** ou vÃ¡ para **http://localhost:3000/dashboard**

**O que vocÃª deve ver:**
O Dashboard com:
- Uma Ã¡rea de upload Ã  direita
- Uma lista de documentos vazia Ã  esquerda
- Um link "Chat" na barra lateral

### Passo 5.3: Verificar se Tudo Funciona

Vamos testar o fluxo completo:

1. **FaÃ§a upload de um arquivo de teste:**
   - Baixe qualquer PDF simples ou crie um arquivo de texto
   - Arraste e solte na Ã¡rea de upload
   - VocÃª deve vÃª-lo aparecer na lista de documentos com status "Processing"

2. **Espere o processamento:**
   - O status deve mudar para "Ready" (âœ“) apÃ³s 10-60 segundos
   - Se disser "Failed", verifique os logs do Supabase por erros

3. **Teste o chat:**
   - Clique **"Chat"** na barra lateral
   - Digite uma pergunta sobre seu documento
   - VocÃª deve receber uma resposta com citaÃ§Ãµes de fonte

**ParabÃ©ns! O MegaRAG estÃ¡ rodando!** ðŸŽ‰

---

# ðŸ“± Usando a AplicaÃ§Ã£o

## O Dashboard (`/dashboard`)

Esta Ã© sua base para gerenciar documentos.

### Fazendo Upload de Arquivos

**MÃ©todo 1: Arrastar e Soltar**
1. Encontre um arquivo no seu computador
2. Arraste-o para a Ã¡rea de upload
3. Solte para fazer upload

**MÃ©todo 2: Clicar para Navegar**
1. Clique na Ã¡rea de upload
2. Selecione um arquivo no diÃ¡logo
3. Clique "Abrir" para fazer upload

**MÃ©todo 3: Upload em Massa**
1. Selecione mÃºltiplos arquivos (Ctrl/Cmd + clique)
2. Arraste todos de uma vez
3. Eles serÃ£o processados em paralelo

### Entendendo Status de Documento

| Status | Ãcone | Significado |
|--------|-------|-------------|
| **Pending** | â³ | Arquivo enviado, aguardando processamento |
| **Processing** | ðŸ”„ | IA estÃ¡ lendo e dividindo o documento |
| **Ready** | âœ“ | Documento processado e pesquisÃ¡vel |
| **Failed** | âš ï¸ | Algo deu errado (passe o mouse para detalhes) |

### Gerenciando Documentos

**Deletar um documento:**
- Passe o mouse sobre um documento
- Clique no Ã­cone de lixeira (ðŸ—‘ï¸)
- VocÃª tem 5 segundos para clicar "Desfazer"

**Filtrar por status:**
- Use o dropdown para mostrar apenas documentos Ready, Processing ou Failed

**Buscar por nome:**
- Pressione `Cmd/Ctrl + K` ou clique na barra de busca
- Digite para filtrar documentos por nome

---

## A Interface de Chat (`/dashboard/chat`)

Aqui Ã© onde vocÃª faz perguntas sobre seus documentos.

### Uso BÃ¡sico

1. Digite sua pergunta na caixa de entrada
2. Pressione Enter ou clique Enviar
3. Espere a IA responder
4. As fontes aparecerÃ£o abaixo da resposta

### Modos de Query

Clique no seletor de modo para escolher como o MegaRAG busca:

| Modo | O Que Faz | Melhor Para |
|------|-----------|-------------|
| **Mix** (padrÃ£o) | Usa todos os mÃ©todos de busca | Perguntas gerais |
| **Naive** | SÃ³ busca chunks de texto | Perguntas de palavras-chave simples |
| **Local** | Busca entidades primeiro | "Quem Ã© X?" "O que Ã© Y?" |
| **Global** | Segue relacionamentos | "Como X se relaciona com Y?" |
| **Hybrid** | Combina Local + Global | Perguntas complexas |

### SessÃµes de Chat

**Iniciar novo chat:**
- Clique "New Chat" na barra lateral

**Renomear um chat:**
- Passe o mouse sobre um chat na barra lateral
- Clique no Ã­cone de lÃ¡pis (âœï¸)
- Digite um novo nome
- Pressione Enter

**Deletar um chat:**
- Passe o mouse sobre um chat
- Clique no Ã­cone de lixeira (ðŸ—‘ï¸)

**Alternar entre chats:**
- Clique em qualquer chat na barra lateral
- Seu histÃ³rico de conversa Ã© preservado

---

## O Explorador de Dados (`/dashboard/explorer`)

Mostra o que o MegaRAG "sabe" dos seus documentos.

### Abas

**Chunks:**
- Mostra todos os pedaÃ§os de texto dos seus documentos
- Clique para expandir e ver o conteÃºdo completo
- Mostra de qual documento cada chunk veio

**Entities:**
- Mostra todas as entidades extraÃ­das (pessoas, empresas, etc.)
- Mostra o tipo e descriÃ§Ã£o
- Mostra quais documentos mencionam esta entidade

**Relations:**
- Mostra relacionamentos entre entidades
- Formato: Origem â†’ [Tipo de RelaÃ§Ã£o] â†’ Destino
- Exemplo: "Tim Cook" â†’ [CEO_DE] â†’ "Apple Inc."

---

# ðŸš¨ Guia de SoluÃ§Ã£o de Problemas

## Problemas Comuns e SoluÃ§Ãµes

### Erros "Cannot find module" ao executar `npm run dev`

**O que isso significa:**
Alguns pacotes nÃ£o instalaram corretamente.

**SoluÃ§Ã£o:**
```bash
# Deletar node_modules e reinstalar
rm -rf node_modules
rm package-lock.json
npm install
```

---

### Erros "Invalid API key" do Gemini

**O que isso significa:**
Sua chave API do Google AI estÃ¡ errada, expirada ou nÃ£o definida.

**SoluÃ§Ã£o:**
1. VÃ¡ para [aistudio.google.com/apikey](https://aistudio.google.com/apikey)
2. Verifique se sua chave ainda Ã© vÃ¡lida (nÃ£o deletada)
3. Se necessÃ¡rio, crie uma nova chave
4. Atualize `GOOGLE_AI_API_KEY` em `.env.local`
5. **Reinicie o servidor dev**: Pare com `Ctrl+C`, depois execute `npm run dev` novamente

---

### Erros "relation 'documents' does not exist" ou "table does not exist"

**O que isso significa:**
As tabelas do banco nÃ£o foram criadas.

**SoluÃ§Ã£o:**
1. VÃ¡ para o Editor SQL do Supabase
2. Execute todos os comandos SQL do Passo 3 novamente
3. Certifique-se de que cada um mostra "Success"

---

### Arquivos travados em "Processing" para sempre

**O que isso significa:**
O processamento comeÃ§ou mas nÃ£o completou. Pode ser:
- Problemas de chave API
- Arquivo muito grande
- Processamento travou

**SoluÃ§Ã£o:**
1. Verifique o console do navegador (F12 â†’ Console) por erros
2. Verifique logs do Supabase (Dashboard â†’ Logs)
3. Verifique se seu `.env.local` tem valores corretos
4. Para arquivos grandes (vÃ­deos), certifique-se de que estÃ£o abaixo de 1GB
5. Tente deletar o documento e reenviar

---

### Erros "CORS" no console do navegador

**O que isso significa:**
Erro de Cross-Origin Resource Sharing. O navegador estÃ¡ bloqueando requisiÃ§Ãµes.

**SoluÃ§Ã£o:**
1. Certifique-se de que `NEXT_PUBLIC_SUPABASE_URL` corresponde exatamente Ã  URL do seu projeto
2. Inclua `https://` no inÃ­cio
3. NÃ£o inclua barra no final

---

### Buscas nÃ£o retornam resultados

**O que isso significa:**
Ou:
- Nenhum documento estÃ¡ processado
- Embeddings nÃ£o foram gerados
- A query nÃ£o corresponde a nenhum conteÃºdo

**SoluÃ§Ã£o:**
1. No Supabase, vÃ¡ para Table Editor â†’ chunks
2. Verifique se hÃ¡ linhas com `content_vector` nÃ£o nulo
3. Se vetores sÃ£o nulos, reprocesse os documentos
4. Certifique-se de que sua `GOOGLE_AI_API_KEY` Ã© vÃ¡lida

---

### "429 Too Many Requests" do Gemini

**O que isso significa:**
VocÃª atingiu o limite de taxa (15 requisiÃ§Ãµes/minuto no tier grÃ¡tis).

**SoluÃ§Ã£o:**
- Espere 1 minuto e tente novamente
- Processe menos documentos de uma vez
- FaÃ§a upgrade para tier pago se precisar mais capacidade

---

### Modo escuro nÃ£o funciona

**O que isso significa:**
O tema nÃ£o estÃ¡ sendo aplicado corretamente.

**SoluÃ§Ã£o:**
1. Limpe o cache do navegador
2. Verifique se `ThemeProvider` envolve seu app em `layout.tsx`
3. Tente clicar no alternador de tema mÃºltiplas vezes

---

## Obtendo Ajuda

Se nenhuma dessas soluÃ§Ãµes funcionar:

1. **Verifique o console por erros:**
   - Navegador: Pressione F12, clique "Console"
   - Servidor: Olhe no terminal onde `npm run dev` estÃ¡ rodando

2. **Verifique logs do Supabase:**
   - Dashboard â†’ Logs â†’ Postgres Logs

3. **Abra uma issue no GitHub:**
   - VÃ¡ para [github.com/inematds/MegaRAG/issues](https://github.com/inematds/MegaRAG/issues)
   - Inclua: mensagem de erro, passos para reproduzir, seu ambiente

---

# ðŸš€ Deploy em ProduÃ§Ã£o

## OpÃ§Ã£o 1: Vercel (Recomendado)

Vercel Ã© a empresa que faz o Next.js, entÃ£o o deploy Ã© perfeito.

### Passo a Passo:

1. **Envie seu cÃ³digo para o GitHub**
   ```bash
   git init
   git add .
   git commit -m "Commit inicial"
   git remote add origin https://github.com/seuusuario/seu-repo.git
   git push -u origin main
   ```

2. **Crie conta na Vercel**
   - VÃ¡ para [vercel.com](https://vercel.com)
   - Clique "Sign Up" â†’ "Continue with GitHub"

3. **Importe seu projeto**
   - Clique "New Project"
   - Selecione seu repositÃ³rio
   - Clique "Import"

4. **Configure variÃ¡veis de ambiente**
   - Clique "Environment Variables"
   - Adicione cada variÃ¡vel do seu `.env.local`:
     - `NEXT_PUBLIC_SUPABASE_URL`
     - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
     - `SUPABASE_SERVICE_ROLE_KEY`
     - `GOOGLE_AI_API_KEY`

5. **Deploy**
   - Clique "Deploy"
   - Espere 1-2 minutos
   - VocÃª receberÃ¡ uma URL como `https://seu-projeto.vercel.app`

### Deploy com Um Clique

Ou use este botÃ£o:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/inematds/MegaRAG)

---

## OpÃ§Ã£o 2: Outras Plataformas

MegaRAG funciona em qualquer plataforma que suporta Node.js:

### Railway
1. VÃ¡ para [railway.app](https://railway.app)
2. "New Project" â†’ "Deploy from GitHub"
3. Adicione variÃ¡veis de ambiente
4. Deploy

### Render
1. VÃ¡ para [render.com](https://render.com)
2. "New" â†’ "Web Service"
3. Conecte repo do GitHub
4. Adicione variÃ¡veis de ambiente
5. Deploy

### Self-hosted
```bash
# Build para produÃ§Ã£o
npm run build

# Iniciar servidor de produÃ§Ã£o
npm start

# Roda na porta 3000 por padrÃ£o
# Use um proxy reverso (nginx) para HTTPS
```

---

## Checklist de ProduÃ§Ã£o

Antes de ir ao ar:

- [ ] Todas as variÃ¡veis de ambiente definidas em produÃ§Ã£o
- [ ] `SUPABASE_SERVICE_ROLE_KEY` mantida secreta (nÃ£o em logs)
- [ ] Backup do banco configurado (Supabase faz isso automaticamente)
- [ ] DomÃ­nio configurado com HTTPS
- [ ] Testado com documentos reais

---

# ðŸ“š Recursos Adicionais

## DocumentaÃ§Ã£o Relacionada

- **[ARCHITECTURE.md](ARCHITECTURE.md)** - Arquitetura do sistema com diagramas
- **[API_DOCUMENTATION.md](API_DOCUMENTATION.md)** - DocumentaÃ§Ã£o completa da API

## Recursos Externos

### Conceitos de RAG
- [O que Ã© RAG?](https://www.pinecone.io/learn/retrieval-augmented-generation/) - ExplicaÃ§Ã£o excelente da Pinecone
- [Embeddings Explicados](https://www.youtube.com/watch?v=5MaWmXwxFNQ) - ExplicaÃ§Ã£o visual no YouTube

### Tecnologias Usadas
- [DocumentaÃ§Ã£o Next.js](https://nextjs.org/docs) - O framework React
- [DocumentaÃ§Ã£o Supabase](https://supabase.com/docs) - Banco de dados e armazenamento
- [Guia pgvector](https://github.com/pgvector/pgvector) - ExtensÃ£o de busca vetorial
- [DocumentaÃ§Ã£o Google AI](https://ai.google.dev/docs) - Modelos Gemini AI

### TypeScript & React
- [Manual TypeScript](https://www.typescriptlang.org/docs/) - Aprenda TypeScript
- [DocumentaÃ§Ã£o React](https://react.dev) - Aprenda React

---

## Contribuindo

Encontrou um bug? Quer adicionar uma funcionalidade?

1. FaÃ§a fork do repositÃ³rio
2. Crie uma branch: `git checkout -b minha-funcionalidade`
3. FaÃ§a suas alteraÃ§Ãµes
4. Teste localmente
5. Envie um Pull Request

---

## LicenÃ§a

LicenÃ§a MIT - Use este cÃ³digo como quiser!

---

<div align="center">

**Precisa de Ajuda?** Abra uma issue no [GitHub](https://github.com/inematds/MegaRAG/issues)

Feito com â¤ï¸ por [INEMAT](https://github.com/inematds)

</div>

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>