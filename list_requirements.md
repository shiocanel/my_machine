A practical, project-driven roadmap covering core LLM engineering, MLOps, backend deployment, and security.
---

## 1. Tool Calling & Structured Outputs (3-4 weeks) 
* **Core Concepts:** Pydantic schemas, JSON validation, and retries on bad output.
* **Small Build:** Extract invoice text into validated JSON.
* **Checklist:**
  - [ ] Define Pydantic schemas for target output
  - [ ] Implement JSON validation
  - [ ] Add retry logic for malformed or failed outputs
  - [ ] Build invoice text-to-JSON extractor
  - [ ] Pass test about the topic with a 90% or above score

## 2. RAG End-to-End (6-7 weeks)
* **Core Concepts:** Chunking strategies, embeddings, vector databases (`pgvector` or `Qdrant`), hybrid search (BM25 + vectors), re-ranking, and generating answers with citations.
* **Small Build:** Q&A over PDFs, comparing different chunk sizes.
* **Checklist:**
  - [ ] Implement document chunking and embedding generation
  - [ ] Set up `pgvector` or `Qdrant`
  - [ ] Implement hybrid search (BM25 + vector similarity)
  - [ ] Add a re-ranking step
  - [ ] Generate answers with inline citations
  - [ ] Build PDF Q&A app and compare chunk size performance
  - [ ] Pass test about the topic with a 90% or above score

## 3. Evaluation (4-5 weeks)
* **Core Concepts:** Golden datasets, retrieval `recall@k`, faithfulness, hallucination rate, latency, cost tracking, LLM-as-a-judge, and running evals in CI.
* **Small Build:** An evaluation harness for **#2 (RAG End-to-End)**.
* **Checklist:**
  - [ ] Build a golden dataset
  - [ ] Measure retrieval `recall@k`
  - [ ] Measure faithfulness and hallucination rate
  - [ ] Track latency and cost
  - [ ] Implement LLM-as-a-judge
  - [ ] Integrate evaluations into CI pipeline
  - [ ] Pass test about the topic with a 90% or above score

## 4. Agents (5-6 weeks)
* **Core Concepts:** ReAct loop from scratch, `LangGraph` for state management and human-in-the-loop approval steps, and guardrails (step limits, retries).
* **Small Build:** An agent with 3 tools, tested against infinite loops and made-up (hallucinated) tool calls.
* **Checklist:**
  - [ ] Write a ReAct loop from scratch
  - [ ] Refactor/build using `LangGraph` with state and human approval steps
  - [ ] Add guardrails (step limits, retries)
  - [ ] Test agent with 3 tools against infinite loops and hallucinated tool calls
  - [ ] Pass test about the topic with a 90% or above score
 
## 5. Model Context Protocol (MCP) (2-3 weeks)
* **Core Concepts:** Custom MCP server development, connecting an agent to an MCP server, and testing with MCP Inspector.
* **Small Build:** Expose a database as MCP tools.
* **Checklist:**
  - [ ] Build a custom MCP server exposing database tools
  - [ ] Test the server using MCP Inspector
  - [ ] Connect an agent to the MCP server
  - [ ] Pass test about the topic with a 90% or above score

## 6. Backend & Deployment
> *Tip: Start this alongside **#1**.*

* **Core Concepts:** `FastAPI`, `Docker`, GitHub Actions CI/CD, cloud free-tier deployment, logging, tracing, and cost tracking.
* **Checklist:**
  - [ ] Wrap services in `FastAPI`
  - [ ] Containerize with `Docker`
  - [ ] Set up GitHub Actions for CI/CD
  - [ ] Deploy to one cloud provider's free tier
  - [ ] Add logging, tracing, and cost tracking
  - [ ] Pass test about the topic with a 90% or above score

## 7. Classic ML Lifecycle (8-10 weeks)
* **Core Concepts:** Training in `PyTorch` or `scikit-learn`, experiment tracking with `MLflow`, serving behind an API, monitoring drift, retraining, and learning **SQL** properly.
* **Small Build:** Fine-tune an image classifier and track experiments.
* **Checklist:**
  - [ ] Practice and learn SQL properly
  - [ ] Train/fine-tune an image classifier in `PyTorch` or `scikit-learn`
  - [ ] Track experiments with `MLflow`
  - [ ] Serve the model behind an API
  - [ ] Set up drift monitoring and a retraining workflow
  - [ ] Pass test about the topic with a 90% or above score

## 8. Security Basics & Compliance (2-3 weeks)
* **Core Concepts:** Prompt injection testing, least-privilege tool access, and audit logging.
* **EU Jobs Bonus:** Learn the basics of the **EU AI Act** (risk classes, human oversight, documentation).
* **Checklist:**
  - [ ] Test your own agent against prompt injection
  - [ ] Apply least-privilege access to agent tools
  - [ ] Add audit logging
  - [ ] Review EU AI Act basics (risk classes, human oversight, documentation)
  - [ ] Pass test about the topic with a 90% or above score

---

## Later (Optional)
- [ ] Airflow and Spark basics
- [ ] One cloud ML platform
- [ ] Kubernetes and Terraform
- [ ] Fine-tuning with LoRA
- [ ] vLLM
- [ ] Knowledge graphs
- [ ] Pass test about the topic with a 90% or above score


I know the bassics of ml/ai.
I want to learn: [specific topic, e.g. "RAG: chunking, embeddings,
vector search, re-ranking, citations"].
I can spend about 2 hours a day, and I prefer free resources.

Search the web and make me a learning plan for this one topic.
Only include links you actually found in your search, and tell me
if you couldn't verify something.

Format, in order, as numbered blocks:
- Each block has: what to learn (specific sub-skills, not "learn X"),
  hours, and one main resource plus one backup (say if it's paid).
- Tell me which part to write from scratch before using a library.
- End with a hands-on build with measurable results (what to
  measure, how much test data).
- Add a "done when" checklist so I know when to move on.
- Add a total time estimate and when to stop if I'm running over.
- I want to write only what i got to learn, and the other stuff im going to get help by ai