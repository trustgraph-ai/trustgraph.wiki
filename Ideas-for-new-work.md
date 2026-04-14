# Ideas for new features

Some ideas for new contributors to TrustGraph.

Before starting, essential reading...

- Documentation on contributing: https://docs.trustgraph.ai/contributing/
- Please issue pull requests against the latest release branch `release/vX.Y`
- Feel free to ask for any support you need to get started

Please note when you submit a PR, you will be asked to "sign" our contributor licence by commenting on the PR.  The contributor licence is documented here: https://docs.trustgraph.ai/contributing/contributing.html#contributor-license-agreement.  In proposing a CLA we are asking you to agree to licence your change to us - you retain the ownership of the copyright of your change.

## Open issues

Good issues are labelled:
- [help wanted](https://github.com/trustgraph-ai/trustgraph/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22help%20wanted%22)
- [good first issue](https://github.com/trustgraph-ai/trustgraph/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22good%20first%20issue%22)
- [size: small](https://github.com/trustgraph-ai/trustgraph/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22size%3A%20small%22)

## NLP to SPARQL query

We have services which translate NLP questions to GraphQL queries for structured data.  There's a SPARQL query service, we could do the same thing for NLP question to SPARQL.

Areas to explore...
- Ontology aware: Use a RAG-style process to extract relevant ontology elements just as kg-extract-ontology does.  Use the found ontology elements as input to a prompt, along with the question to get the LLM to create a SPARQL query
- Ontology unaware: Use a grounding -> graph query pattern to discover information about the graph and use that to prompt for a SPARQL query

## Alternative extraction patterns

### Automated ontology derivation

Similar to the schema-free extractors (kg-extract-definitions, kg-extract-relationships).  Rather than just building a basic graph, attempt to discover schema information.

## New retrieval patterns

The current setup covers the three core patterns well:                                                                                                    
                                                                                                                                                   
  - Document-RAG — chunk-level semantic search over ingested documents                                                                                                             
  - Graph-RAG — entity extraction → graph traversal → LLM edge scoring                                                                                                             
  - Agentic — ReAct loop that orchestrates the above plus structured queries, MCP tools, etc.                                                                                      
                                                                                                                                                                                   
Here are retrieval mechanisms worth considering, roughly ordered by how much they'd complement what you already have:

### High Value                                                                                                                                                    
                                                                                                                                                                                   
  1. Hybrid/Keyword Retrieval (BM25 + vector fusion) — Your document-RAG is purely semantic (embedding similarity). Adding a sparse/keyword retrieval path (BM25 or TF-IDF) and
  fusing results (e.g. Reciprocal Rank Fusion) catches cases where exact terms matter — acronyms, error codes, product names, IDs — that embeddings notoriously fumble.            
  2. Multi-hop Document-RAG — Your graph-RAG does multi-hop traversal but document-RAG is single-shot. An iterative retrieval where the LLM reads initial chunks, identifies what's
   missing, and issues follow-up queries would handle questions that span multiple documents (e.g. "how does policy X interact with regulation Y?").                               
  3. Summary/Hierarchical Retrieval — Index documents at multiple granularities: full-document summaries, section summaries, and chunks. Query the summary layer first to identify
  relevant documents, then drill into chunks. This helps with broad questions ("what does this report conclude?") where individual chunks lack context.                            

### Medium Value — Situationally useful

  4. Temporal/Versioned Retrieval — If your knowledge base evolves over time, retrieval that is aware of document versions or timestamps could answer "what changed?" or "what was
  the policy as of date X?" questions. Your provenance graph already tracks document lineage, so the foundation is partly there.                                                   
  5. Table/Structured Data RAG — You have structured-query and row-embeddings as agent tools, but not as a standalone retrieval pathway. A dedicated table-RAG that can do
  text-to-SQL/GraphQL over ingested tabular data (with schema-aware prompting) would be a strong addition for datasets with structured content.                                    
  6. Cross-Collection/Federated Retrieval — Query across multiple collections simultaneously and merge results. Useful when a user's question touches knowledge from different
  domains or tenants. Your collection-based isolation is good for security, but a controlled federation layer could add value.                                                     

### Lower Priority
                                          
  7. Parent-Document Retrieval — When a chunk matches, return the full parent section or page rather than just the chunk. Simple to implement (your librarian already stores
  provenance from chunk → page → document) and often gives the LLM better context.                                                                                                 
  8. Hypothetical Document Embeddings (HyDE) — Instead of embedding the raw query, have the LLM generate a hypothetical answer, embed that, and search. Can improve recall for
  questions phrased very differently from the source text. Easy to add as an alternative to your extract-concepts step.                                                            
  9. Reranking Pass — After initial retrieval (any mechanism), run a cross-encoder reranker (e.g. Cohere Rerank, or a local model) before passing to the LLM. More accurate than
  cosine similarity alone, and slots in cleanly between your retrieval and synthesis phases.                      