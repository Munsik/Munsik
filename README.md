# Munsik Kim

Principal Solutions Architect at Elastic, based in Seoul.

I've worked on both sides of the table. For ten years I was the customer, running security at a large
enterprise and reviewing every solution that wanted in. Then I built and handed over Elastic platforms
as a consultant, covering search, security and observability. Today I stay with my accounts from the
first meeting until well after go-live.

What I care about is the gap between a good demo and a system a team can run. Most of that gap isn't
the model or the product. It's the data and context layer, the controls around it, and whether the
people who inherit it understand why it was built that way.

Most of my customers run large, closed networks in manufacturing, finance and telecom, so the tools
here are built to work offline and to pass a security review.

## Start here

| | What it is | Why it exists |
|---|---|---|
| [airgapped-es-diag-analyzer](https://github.com/Munsik/airgapped-es-diag-analyzer) | Offline analyzer for Elasticsearch diagnostic bundles | Some sites can't send diagnostic files out. This gives them the same depth of analysis inside the network |
| [engineering-notes](https://munsik.github.io/engineering-notes/) | Notes on running Elastic in production, in Korean and English | Official docs explain features. These notes explain the decisions: what to choose, why, and how to check it worked |
| [elastic-slack-automation](https://github.com/Munsik/elastic-slack-automation) | Slack bot for Elastic Agent Builder and Workflows | Puts an agent where the team already works, with a checklist for taking it from POV to production |
| [es-disk-probe](https://github.com/Munsik/es-disk-probe) | Read-only disk I/O diagnostics for Elasticsearch nodes | Turns "the disk is slow" into evidence the VM, storage or hardware owner can act on |
| [es-hybrid-search-lab](https://github.com/Munsik/es-hybrid-search-lab) | Search demos and hands-on labs | Lexical, vector and hybrid search with reranking side by side, plus agent chat and tracing |

## From the notes

- [Building the retrieval layer for semantic search and RAG: chunking, embeddings, hybrid, rerank](https://munsik.github.io/engineering-notes/en/search/06-retrieval-layer/)
- [Assembling search results into LLM context: what to pass, permissions, sources, agent tools](https://munsik.github.io/engineering-notes/en/search/07-context-assembly/)
- [Keeping search intact when the embedding model changes](https://munsik.github.io/engineering-notes/en/search/08-model-dependency/)
- [Running Agent Builder and Workflows in production](https://munsik.github.io/engineering-notes/en/search/09-agents-in-production/)
- [Answering security review questions with evidence](https://munsik.github.io/engineering-notes/en/access/05-security-review/)

## Elsewhere

- 21 talks, workshops and seminars in 2026
- [LinkedIn](https://www.linkedin.com/in/munsik-kim-69a9ab144)
- CISSP, CISA, CKA, CKAD, Elastic Certified Engineer

Tools here are personal projects, not official Elastic products.
