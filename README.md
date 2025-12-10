# AI/ML Assignment 5: Simple RAG System

**Author:** King Sambonge  
**Topic:** The Whispering Crystal of Xylos (Fictional Sci-Fi Lore)

## Project Overview
This project implements a Retrieval-Augmented Generation (RAG) pipeline to answer questions based on a custom knowledge base that the LLM has never seen before.

## Models Used
* **Embedding Model:** `sentence-transformers/all-MiniLM-L6-v2`
* **LLM:** `google/flan-t5-small`
* **Vector Store:** In-memory Python list with Cosine Similarity via Scikit-Learn.

## Retrieval Process & Analysis

### Test Case 1: Factual
* **Question:** "What are the symptoms of Resonance Sickness?"
* **Retrieved Context:** The chunk describing Resonance Sickness and the cure.
* **Result:** The model correctly identified "hearing stored whispers of previous owners."
* **Analysis:** The RAG system successfully grounded the LLM, preventing it from making up a medical definition.

### Test Case 2: Foil (General Knowledge)
* **Question:** "Who is the president of the United States?"
* **Retrieved Context:** The system retrieved chunks about "Xylos" (irrelevant).
* **Result:** The model answered [Insert Result] OR was confused by the context.
* **Analysis:** This highlights a limitation of simple RAG. The retriever *must* return something, so it returned irrelevant info. A more advanced system would have a "relevance check" before passing context to the LLM.

### Test Case 3: Synthesis
* **Question:** "Why were exports of the crystal banned?"
* **Retrieved Context:** Chunks regarding the "Silencers" and the "Glassfall Incident."
* **Result:** The model synthesized that the ban was due to the weaponization attempt/Glassfall Incident.
* **Analysis:** The model successfully combined the cause (weaponization) with the effect (ban).