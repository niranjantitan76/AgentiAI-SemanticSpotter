# Project Name : GenAI - AI Shop Assist case study

## Table of Contents
* [General Info](#general-information)
* [Architecture Description](#architecture-description)
* [Technologies Used](#technologies-used)
* [Conclusions](#conclusions)
* [Acknowledgements](#acknowledgements)

## General Information
>In the insurance domain, policy documents are often lengthy, complex, and difficult for users to navigate. Customers and
insurance professionals frequently struggle to find precise information quickly, leading to inefficiencies and potential
misunderstandings.
The goal of this project is to develop a robust generative search system that can accurately and efficiently answer questions by
extracting relevant information from a variety of insurance policy documents. The system will leverage LlamaIndex to build a
generative search application capable of understanding natural language queries, retrieving contextually relevant information, and
providing clear, concise answers.
By automating and improving the search process within insurance documents, this project aims to enhance accessibility, reduce
manual effort, and improve the overall user experience for policyholders and insurance professionals alike.

##  Architecture Description

This system leverages LlamaIndex and OpenAI models to build an intelligent, retrieval-augmented generative search engine capable of answering insurance-related queries from HDFC policy documents. The following components form the core architecture:

1. Document Ingestion

    A collection of seven HDFC Insurance policy documents is stored in a single directory. These documents serve as the foundational knowledge base for the RAG (Retrieval-Augmented Generation) pipeline.

2. Semantic Node Parsing

    Component: SemanticSplitterNodeParser and SentenseSplitter- 
    Documents are broken into semantically meaningful nodes rather than arbitrary chunks.
    This approach uses embedding-based thresholds (breakpoint_percentile_threshold=85) to ensure each node represents a coherent context segment.

3. Embedding and Indexing

    Component: VectorStoreIndex-
    Each semantic node is converted into a high-dimensional embedding using OpenAI’s text-embedding-3-small model. These embeddings are stored in a vector index (in-memory or vector DB) for efficient similarity search.

4. Query Processing and Retrieval

    Components:VectorIndexRetriever – Fetches the top-k most relevant nodes based on query–document similarity.
    SentenceTransformerRerank – Refines the ranking of retrieved results using cross-encoder/ms-marco-MiniLM-L-2-v2, ensuring the most semantically aligned content is prioritized.

5. Response Generation

    Each generated response includes document citations and semantic similarity scores.
    This transparency helps users trace the source of information and increases trust in the model’s outputs.
    Component: RetrieverQueryEngine-
    The RetrieverQueryEngine orchestrates the entire RAG process — combining retrieval, reranking, and synthesis.
    The LLM (gpt-4o-mini) then generates a precise, context-aware response by reasoning over the top-ranked document segments.

6. Caching Mechanism

    Component: diskcache
    To optimize response latency and avoid redundant processing:

7. Metadata and Transparency
    Each generated response includes document citations and semantic similarity scores.
    This transparency helps users trace the source of information and increases trust in the model’s outputs.
    Response + Metadata → Source references and confidence scores

8. Evaluation and Metrics
    Component: GPT-4 Evaluator
    The system’s performance is evaluated using LLM-based evaluation on key quality metrics:
    
    Relevancy – How closely the answer aligns with the query intent

    Faithfulness – Whether the answer accurately reflects the source documents

    Correctness – Overall factual and contextual accuracy

    Evaluation: GPT-4 → Relevancy | Faithfulness | Correctness

## Data and Technologies Used

A curated set of seven HDFC Insurance policy documents stored in a single directory, serving as the primary knowledge source for the retrieval and generation process.

**LlamaIndex:**

Used for document ingestion, node parsing, semantic indexing, and query orchestration. Offers efficient data handling via directory readers and data loaders with minimal code complexity.

**OpenAI GPT Models:**

gpt-3.5-turbo – for primary response generation.

gpt-4 – for evaluation of response quality across metrics such as relevancy, faithfulness, and correctness.

**Embedding Model:**

text-embedding-3-small (OpenAI) – used for transforming text into vector embeddings for semantic search.

**Reranking Model:**

SentenceTransformerRerank (cross-encoder/ms-marco-MiniLM-L-2-v2) – applied to re-rank retrieved documents based on semantic relevance.

**Caching Layer:**

diskcache – used for storing and reusing recent query results, improving response time and reducing redundant computations.

## Acknowledgements
- I would like to express gratitude to the UpGrad and IIITB Programme for providing me with the opportunity to implement AgenticI as part of our coursework.

## Contact
Created by [@niranjantitan]


## License
This project is open source and available without restrictions.
