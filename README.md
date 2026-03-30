# Build a RAG API with FastAPI

**Project Link:** [View Project](http://learn.nextwork.org/projects/ai-devops-api)

**Author:** Pranjali  
**Email:** learn.pranjalinaik@gmail.com

---

## Introducing Today's Project!

In this project, I'm going to use RAG, FastAPI, ChromaDB and Ollama to build an AI Assistant. These tools will help me in grounding AI's answers, which are context-aware. I'm interested in this because in the last project, I was able to run an AI model locally and also give it a persona. However, the major issue I encountered was its inability to generate accurate answers to personal questions. I want to continue exploring solutions to this problem.

### Key tools and concepts

The key tools I used include Ollama, AI model qwen2.5:0.5b, FastAPI, Swagger UI, nomic-embed-text, ChromaDB.  Key concepts I learnt include -
- Perform RAG (Retrieval-Augmented Generation) both manually and with code.
- Create a personal knowledge base using ChromaDB and vector embeddings.
- Build a REST API with FastAPI that implements a full RAG pipeline.
- Use nomic-embed-text for semantic search and qwen2.5:0.5b for AI response generation.
- Extend the API into a multi-user AI directory with dynamic document ingestion.

### Challenges and wins

This project took me approximately 4-5 hours. The most challenging part was understanding and executing the concept of multi tenancy.

---

## Performing RAG Manually

In this step, I'm going to perform a manual RAG demo. Then I will set up the development environment with dependencies for the Python project.  RAG stands for Retrieval Augmented Generation.

![Image](http://learn.nextwork.org/thankful_white_lucky_bicho_papao/uploads/ai-devops-api_v3j7x5b9)

### Understanding the three parts of RAG

I performed RAG manually by giving AI information about myself in the prompt. The three parts are Retrieval, where I found out relevant information, i.e., my personal info, then augmentation, in which I added that information to the prompt, and finally generation, the AI used the given information to generate an answer which was contextually accurate.

### Comparing the two AI models

The key difference I noticed is that nomic-embed-text is not used for chatting. It is used for semantic searches. This model converts text into numerical representations called embeddings. Whereas qwen2.5:0.5b is an AI model that allows you to ask questions, and then it generates responses.

---

## Building a Personal Knowledge Base

In this step, I'm going to create a personal profile document. We will then write a Python script which will generate Embeddings. Embeddings are when text, images or other data is represented numerically.

![Image](http://learn.nextwork.org/thankful_white_lucky_bicho_papao/uploads/ai-devops-api_g3h7m2r5)

### Creating the profile document

I included information about what I am learning, what I love and like, what I am interested in, what my experience is in, and fun facts about me. Since AI wasn't trained on my personal information, now we can add this to the RAG pipeline, which will give AI access. AI can use this information to generate grounded answers about me.

### How semantic search finds relevant chunks

When I ask a question, the question is converted into vectors, then ChromaDB finds chunks that are closest in similarity to those chunks. This is called Semantic search. Instead of just matching keywords, it finds content with the closest meaning. 

---

## Creating the RAG API with FastAPI

In this step, I'm going to build an API that accepts questions about me and returns an AI-generated answer. I'll test this API using Swagger UI.

![Image](http://learn.nextwork.org/thankful_white_lucky_bicho_papao/uploads/ai-devops-api_j5m1r8t2)

### How the /ask endpoint works

When a question comes in, my endpoint /ask firstly retrieves the 2 most relevant chunks from ChromaDB. Then it augments the prompt by combining the chunks with the question asked. Finally, it generates a grounded answer using qwen2.5:0.5b. The response also contains the context used to verify AI's accuracy.

### Testing with Swagger UI

I tested my API by asking a question "What is my name?". The AI answered accurately with what it knows from the profile information document. It did not hallucinate or make assumptions. The context used was- 
"context_used": [
    "My name is Pranjali.\nI'm currently learning about AI, and DevOps.",
    "For fun, I enjoy reading mystery books.\nA fun fact about me is e.g., I can whistle loudly and I love pottery painting." ]

---

## Extending to a Multi-User AI Directory

In this project extension, I'm adding multi-user support because in the real world, RAG systems almost always serve multiple users or data sources. This helps in dynamic document ingestion, metadata filtering in vector databases, and basic multi-tenancy patterns. Multi-tenancy means customers (tenants) share a single instance of the software application and database. Even though they share, their data and configuration remain separate and invisible from other tenants.

![Image](http://learn.nextwork.org/thankful_white_lucky_bicho_papao/uploads/ai-devops-api_d5g9k3n7)

### Adding the POST /documents endpoint

In this project extension, I added a POST endpoint that accepts JSON data with fields user_name and content.  The endpoint chunks the submitted profile and attaches the user's name as metadata on each chunk. This user_name metadata is the key to the whole multi-user system. Metadata filtering allows searching through multiple tenants.

![Image](http://learn.nextwork.org/thankful_white_lucky_bicho_papao/uploads/ai-devops-api_r8t2w6y1)

### Verifying multi-user filtering

In this project extension, I tested multi-user queries by providing "Jordan" in the user field /ask endpoint. The filter works because the context used was from the data submitted for Jordan's profile document.

---

## Wrapping Up

I did this project today to learn how to use RAG and other tools to create an API that can be used as a multi-user personal AI directory.  Another skill I want to learn is adding authentication for users to access the AI directory.

---

---
