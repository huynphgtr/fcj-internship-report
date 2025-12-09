---
title: "Week 8 Worklog"
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

## Week 8: RAG Core Deployment (AI Core Integration)

### Week 8 Objectives:

  * Successfully integrate Amazon Bedrock to perform both Embedding and LLM generation tasks.
  * Establish the RAG (Retrieval-Augmented Generation) pipeline using Pinecone/NeonDB as the Vector Store.
  * Develop the `ChatbotAPI` to manage the synchronous conversational flow.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Source |
| :--- | :--- | :--- | :--- | :--- |
| 2 | **TOPIC: AMAZON BEDROCK & EMBEDDING** <br><br>- **Theoretical Understanding:** <br>  + Bedrock concepts (Foundation Models, Anthropic Claude, Titan). <br>  + Text Embedding process and its role in RAG. <br><br>- **Implementation (Lab):** <br>  + Create IAM Role for Bedrock access. <br>  + Develop a utility Lambda to convert raw text into a vector using the Titan Embedding model. | 27/10/2025 | 27/10/2025 | |
| 3 | **TOPIC: VECTOR STORE SETUP (Pinecone/NeonDB)** <br><br>- **Theoretical Understanding:** <br>  + Vector Database role in similarity search. <br>  + Populating the Vector Store with RAG knowledge chunks. <br><br>- **Implementation (Lab):** <br>  + Set up a **Pinecone Index** (or enable `pgvector` on NeonDB). <br>  + Write a script to take initial knowledge documents (from S3) and store their vectors and metadata in the database. | 28/10/2025 | 28/10/2025 | |
| 4 | **TOPIC: CHATBOTAPI & RAG PIPELINE (Sync Flow)** <br><br>- **Theoretical Understanding:** <br>  + The 3-stage RAG flow: Retrieval (Vector Search), Context Augmentation, Generation (LLM Call). <br><br>- **Implementation (Lab):** <br>  + Develop `ChatbotAPI` handler. **Implement the Retrieval step:** take user prompt, convert to vector, search Pinecone/NeonDB for relevant context. | 29/10/2025 | 29/10/2025 | |
| 5 | **TOPIC: GENERATION & RESPONSE** <br><br>- **Theoretical Understanding:** <br>  + Prompt Engineering: Structuring the System Prompt (Context + Instructions) for LLMs. <br>  + Handling LLM output parsing and response streaming strategy. <br><br>- **Implementation (Lab):** <br>  + **Implement the Generation step:** Construct the final prompt and call Bedrock (Claude) to generate the answer. <br>  + Verify response quality and grounding based on the retrieved context. | 30/10/2025 | 30/10/2025 | |
| 6 | **WEEKLY REVIEW & RESOURCE CLEANUP** <br><br>- **Review:** Test end-to-end RAG flow latency. Review Bedrock access policies. <br>- **Cleanup:** <br>  + Delete unnecessary Pinecone indexes or vector test data. <br>  + Ensure S3 RAG buckets are properly secured. | 31/10/2025 | 31/10/2025 | |

### Week 8 Achievements:

  * **RAG Core Functional:** Successfully deployed the 3-stage RAG pipeline, converting user text to vector, retrieving contextual data from Pinecone/NeonDB, and generating grounded responses via Bedrock.
  * **Bedrock Integration:** Achieved successful API calls to both the Titan Embedding model and the Claude LLM, demonstrating foundational AI competence.
  * **Vector Store Setup:** Established the database schema for storing and querying vector embeddings alongside metadata (using Pinecone or `pgvector`), crucial for contextual retrieval.

### LESSONS LEARNED

  * **LLM Latency Management:** Calls to Bedrock can introduce significant latency; the API Gateway 29-second limit is a hard constraint, requiring careful optimization (increased Lambda memory) and asynchronous design for heavy tasks.
  * **Prompt Engineering is Key:** The quality of the RAG output is directly proportional to the effectiveness of the **System Prompt** used to combine the retrieved context and the user query.

-----

