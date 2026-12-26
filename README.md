# GenAI-Learning: Logging my learnings & notes

A hands-on learning log documenting what I am building and learning in Generative AI, Retrieval-Augmented Generation (RAG), and agentic LLM workflows.
Each folder captures a specific concept, experiment, or milestone as I progress from foundational pipelines to production-ready systems.

01. Basic LCEL RAG Pipeline

• What I Learned: How document chunking, dense vector embeddings, similarity search, and declarative Runnable pipes (retriever | prompt | llm | parser) connect end-to-end without legacy chain wrappers.
• Tools Used: LangChain (LCEL), Hugging Face (BAAI/bge-base-en-v1.5), FAISS, Groq (ChatGroq)

Up Next

• [x] 01. Basic LCEL RAG: Declarative retrieval pipeline with FAISS and open-source embeddings
• [ ] 02. Conversational RAG: Adding chat history and history-aware retrieval
• [ ] 03. Stateful Agents: Cyclic workflows, tool calling, and state management with LangGraph
• [ ] 04. Advanced Retrieval: Hybrid search (BM25 + dense) and cross-encoder reranking
• [ ] 05. Evaluation & API: Benchmarking with RAGAS and serving via FastAPI

Running the Notebooks

1. Clone the repo:bash
git clone https://github.com/<your-username>/GenAI-Learning.git
cd GenAI-Learning
Use code with caution.
2. Install dependencies:bash
pip install langchain-core langchain-community langchain-groq langchain-huggingface langchain-text-splitters faiss-cpu sentence-transformers
Use code with caution.
3. Add your GROQ_API_KEY as an environment variable (or in Google Colab Secrets) before running the cells.
