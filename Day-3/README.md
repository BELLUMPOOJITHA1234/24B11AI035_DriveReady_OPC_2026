# 🌱 GreenMate – Day 3
## Plant Knowledge Base and Basic RAG System

### Objective
To build a plant knowledge base and implement semantic search and a basic RAG pipeline.

### Technologies Used
- Python
- Google Colab
- Groq API
- Sentence Transformers
- Scikit-learn
- NumPy

### Implementation

**1. Plant Knowledge Base**
- Created a dataset containing six plants.
- Stored sunlight, watering, soil and maintenance information.

**2. Keyword-Based Search**
- Created a Python search function.
- Filtered plants by type and maintenance level.

**3. Semantic Search**
- Used the `all-MiniLM-L6-v2` embedding model.
- Converted plant information into numerical embeddings.
- Used cosine similarity to retrieve relevant information.

**4. RAG Implementation**
- Retrieved relevant plant information.
- Added the retrieved context to the AI prompt.
- Used Groq LLM to generate answers.

### RAG Workflow

Customer Question → Semantic Search → Retrieved Context → Groq LLM → GreenMate Answer

### Learning Outcomes
- Understood knowledge bases.
- Learned about text embeddings.
- Implemented semantic search.
- Understood cosine similarity.
- Built a basic RAG pipeline.

### Future Enhancements
- Add more plant information.
- Use a vector database.
- Connect real nursery inventory.
- Build a customer-facing chatbot interface.

### Conclusion
Successfully developed a basic RAG-based plant assistant that retrieves relevant plant information and generates helpful responses.
