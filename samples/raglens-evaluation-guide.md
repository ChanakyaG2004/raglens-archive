# RAGLens Evaluation Guide

RAGLens is designed to make retrieval-augmented generation systems easier to inspect, measure, and improve. The platform does not only return an answer. It also records the retrieval evidence, the prompt sent to the model, the generated response, and evaluation scores for each run.

The observability layer helps developers debug why a RAG answer succeeded or failed. If the answer is wrong, the trace can show whether the retriever selected weak chunks, whether the prompt missed important context, or whether the model ignored the retrieved evidence.

RAGLens evaluates answers using four practical MVP scores: faithfulness, context relevance, citation support, and hallucination risk. Faithfulness estimates whether the answer is supported by the retrieved context. Context relevance estimates whether the retrieved chunks match the user question. Citation support checks whether the answer includes citations pointing back to retrieved sources. Hallucination risk is higher when the answer appears less grounded in the retrieved text.

Evaluation runs let a developer test multiple questions against the same document collection. Each run stores per-question results, average scores, retrieval hit rate, latency, and failed examples. This makes it easier to compare changes such as different chunk sizes, different top-k retrieval values, or different generation models.

The main value of RAGLens is that it turns a RAG application from a black box into a debuggable system. Instead of only seeing the final answer, a developer can inspect the full path from uploaded document to chunking, embeddings, vector search, prompt construction, model response, citations, and saved trace.

