# AI Engineer projects: what to build, in order

Made on 17 December 2026 from all the AI notes in `D:\check\later`. Finance projects are in the other file, `2_Finance_Build_Plan.md`.

## The answer in one table

| Order | Project | What it proves | Time* |
|---|---|---|---|
| **1. Start here** | **Call Search**: ask questions over sample support calls (small RAG) | RAG, embeddings, pgvector, LangChain, FastAPI, evaluation | 3 weeks |
| **2. Next** | **Knowledge Assistant**: the same app grows to PDFs, users, permissions, screens | Production RAG | 4 weeks |
| **3. Next** | **Operations Agent**: an agent that reads a database and asks before it acts | LangGraph, tools, MCP, human approval | 5 weeks |
| **4. Last** | **Fraud Detection**: a real ML model on transactions | Machine learning, not only LLMs | 5 weeks |

*At about 2 hours a day. These are estimates, not promises.

**Start applying for jobs after project 1.** Do not wait for all four.

## Why this order

- Project 1 is the biggest gap in your resume. RAG is asked in most AI interviews, and you only have "familiar with" today.
- Project 2 uses the same code, so nothing is thrown away.
- Project 3 needs a database with real-looking data. Your finance project gives you that.
- Project 4 is a different skill (classic ML), so it comes when the LLM side is strong.

## What I left out, and why

| Idea in your notes | Decision |
|---|---|
| Contact Center Intelligence | Skip. Likho already shows speech, summaries and scores |
| Text-to-SQL Data Analyst | Put inside project 3 as one tool |
| AI Code Review Agent | Optional, after project 4. Running unknown code safely is a big job by itself |
| Healthcare, insurance, compliance, underwriting | Skip. They are the same RAG idea with other documents |
| Model gateway, workflow builder, e-commerce ranking, fine-tuning lab, cybersecurity | Later, only if a job asks for it |
| Qdrant, Kafka, Celery, Kubernetes in every project | Not at the start. pgvector and one simple worker are enough |

## Rules for all projects

1. **Only made-up or public data.** Never use Atiya calls, names, code or screenshots. Not even "cleaned" ones.
2. Build on your own GitHub account, in your own time.
3. One project at a time. One step = one or more commits.
4. You must be able to explain every file. If AI writes code, read it and change it yourself.
5. Publish only real measurements. If recall is 70%, write 70%.
6. A skill moves from "familiar with" to your main skills **after** its project is on GitHub.

## Your computer

| Fact | What it means |
|---|---|
| 16 GB RAM, and the Likho containers are running | Stop the Likho containers while you work on these projects |
| No useful GPU | Local Qwen 7B works but is slow. Use it for final answers; use few questions while testing |
| C: has about 17 GB free, D: has about 380 GB | Keep projects on D:. Check where Ollama saves models before downloading more |
| `python` is not on the PATH | Install Python 3.12 (or use `uv`) in step 1 |

---

# Project 1. Call Search (small RAG)

**Problem:** A support manager has hundreds of call transcripts and wants to ask "Which customers complained about late delivery?" and see the exact lines.

**Stack:** Python, FastAPI, PostgreSQL + pgvector, LangChain, Ollama (Qwen 2.5 and an embedding model), Docker Compose, pytest.

```
PREPARE:  sample calls ─► split by speaker turns ─► embedding ─► PostgreSQL + pgvector
ANSWER:   question ─► embedding ─► vector + keyword search ─► top 5 ─► Qwen ─► answer + call id + lines
```

**Tables:** `calls` (id, agent, campaign, date, language) · `chunks` (id, call_id, start, end, text, embedding, model) · `questions` (test questions with the right call)

| Step | Build | Finished when |
|---|---|---|
| 1 | Repo, Python 3.12, FastAPI `/health`, PostgreSQL + pgvector in Docker Compose | One command starts everything |
| 2 | 60 to 100 made-up calls in Hindi, Hinglish and English, as JSON. Mix delivery, refund, price, product questions | A person can read them and they feel real |
| 3 | Write **30 test questions** with the right call for each. Add 5 with no answer in the data | File `eval/questions.json` is ready. Do this **before** search |
| 4 | Split calls into chunks (3 to 6 speaker turns), create embeddings, save them | All chunks have a vector; running it twice makes no copies |
| 5 | `POST /search`: vector search only. Measure recall@5 | You have your first real number |
| 6 | Add keyword search and join both lists (RRF). Measure again | A table shows vector only against hybrid |
| 7 | `POST /ask`: prompt with the chunks, answer with call id and line. "I do not know" when the score is low | The 5 no-answer questions are refused |
| 8 | Write the flow with LangChain in one place; keep your own version to compare | You can say what LangChain saved and what it hid |
| 9 | Tests, README with diagram, results and limits, a 2-minute video | A stranger can run it from the README |

**Embedding model:** start with a multilingual one, for example `bge-m3` on Ollama, because the calls are Hindi and English. Try one more and keep the better number.

**Interview questions you can then answer from experience**
- How did you choose the chunk size?
- What did hybrid search improve?
- How do you know the search is good?
- What happens when the answer is not in the data?

**Skills that move to your main list:** RAG, embeddings, pgvector, LangChain, FastAPI, RAG evaluation.

**Resume line (fill the numbers after you measure):** "Built a RAG search over sample Hindi and English support calls with FastAPI, pgvector, LangChain and Ollama; hybrid search raised recall@5 from __ to __ on 30 test questions."

---

# Project 2. Knowledge Assistant (production RAG)

**Problem:** Employees search many documents and get old or wrong answers. Some files are secret.

**Same repo as project 1**, new version. Do not start from zero.

**Adds:** login and roles, PDF and DOCX, a background worker, a reranker, streaming answers, a React screen, tracing.

```
file ─► API ─► job table ─► worker: read ─► split ─► embed ─► pgvector (with company + role)
user ─► login ─► rewrite question ─► hybrid search + RIGHTS FILTER ─► rerank ─► LLM ─► check sources ─► stream
```

**New tables:** `companies`, `users`, `documents`, `document_versions`, `jobs`, `conversations`, `messages`, `feedback`, `eval_runs`

| Step | Build | Finished when |
|---|---|---|
| 1 | Login (JWT), companies, roles | A user sees only their own company |
| 2 | Upload files; a worker reads, splits and embeds them; status on screen | Killing the worker in the middle loses nothing |
| 3 | Rights filter **inside** the search query | A test proves a normal user never gets an HR file, also by a trick question |
| 4 | Document versions: new file replaces the old one in search | The old text is never used in an answer |
| 5 | Reranker on the top 20 | Recall and time measured before and after |
| 6 | Answer with sources; code checks that each source is one that was found | A made-up source is removed |
| 7 | React chat: streaming, sources, thumbs up and down | Works on mobile too |
| 8 | Tracing (Langfuse or LangSmith), tokens and time per question | You can open one question and see each step |
| 9 | Prompt injection test: a file that says "ignore your rules" | It causes no harm; the test is in CI |
| 10 | GitHub Actions: tests and a small evaluation. Deploy a demo | A public link or a clear video |

**Interview questions:** How do you stop a user from seeing a secret file? How do you update documents? Is the fault in search or in the model? How do you measure quality after release?

**Skills that move:** LangSmith or Langfuse (the one you used), reranking, streaming, RAG security.

---

# Project 3. Operations Agent (LangGraph + MCP)

**Problem:** A manager asks: "Why did refunds go up last week? Prepare refunds for the failed orders." The agent reads the data, explains it, and **waits for approval** before any action.

**Data:** the demo database of your finance project (made-up payments). If finance is not ready, use a small sample shop database.

**Stack:** LangGraph, one MCP server in Python, FastAPI, PostgreSQL for saved state, React for approvals.

```
request ─► plan ─► choose tool ─┬─ read data (SQL, SELECT only)
             ▲                  ├─ search documents (project 2)
             └── check result ◄─┴─ propose action ─► PERSON APPROVES ─► run once ─► audit log
```

**Tables:** `runs`, `steps`, `approvals`, `actions` (with an idempotency key), `audit_log`

| Step | Build | Finished when |
|---|---|---|
| 1 | Tool loop **without** a framework, with 2 tools and a step limit | You can explain every line of the loop |
| 2 | The same flow in LangGraph: state, nodes, edges | Both give the same result on 5 tasks |
| 3 | SQL tool: read-only user, only SELECT, chosen tables, row limit, timeout | `DROP`, `UPDATE` and other tables are refused in tests |
| 4 | Save state in PostgreSQL | Stop the app in the middle; it continues |
| 5 | Approval step with `interrupt`, and a screen to approve or reject | Nothing runs without a "yes" from a person with the right role |
| 6 | Idempotency key for each action | Approving twice does it once |
| 7 | Move the tools into an MCP server | Another MCP app can use the same tools |
| 8 | Limits: steps, time, tokens. Stop on the same call twice | A test with a broken tool ends cleanly |
| 9 | 20 test tasks: right tool, right result, steps, time | A results table in the README |
| 10 | **Only if needed:** split into a data agent and a report agent | You can show it is better than one agent, or say why you kept one |

**Interview questions:** Agent or workflow? How do you stop a loop? What if step 3 fails after step 2 worked? How do you give an agent safe access?

**Skills that move:** LangGraph, AI agents, function calling, MCP.

---

# Project 4. Fraud Detection (machine learning)

**Problem:** Find risky transactions without blocking too many good customers.

**Data:** a public simulated set with readable columns, for example PaySim on Kaggle. Read its licence first. Do not use real customer data.

**Stack:** pandas, scikit-learn, XGBoost, SHAP, MLflow, FastAPI. Kafka only in the last step.

```
transactions ─► features (amount, speed, new receiver, hour) ─► model ─► score 0-100 ─► allow / review / block
                                                                                          └► analyst answer ─► next training
```

| Step | Build | Finished when |
|---|---|---|
| 1 | Look at the data: how many frauds, when, which type | One page of findings with charts |
| 2 | Split by **time**, not by chance | No future data in training |
| 3 | Simple rules as the first result to beat | Precision and recall written down |
| 4 | Logistic Regression, then Random Forest, then XGBoost | One table, same test data |
| 5 | Check for leakage: a column that gives away the answer | You can say which columns you removed and why |
| 6 | Choose the limit by cost: a missed fraud against a blocked customer | PR curve and the chosen point, with a reason |
| 7 | Explain one decision with SHAP | An analyst can read why it was marked |
| 8 | `POST /score` API, model saved with a version in MLflow | Time per request is measured |
| 9 | Connect it to the finance platform as a risk check | A risky demo payment goes to review |
| 10 | Optional: Kafka events and drift checks | Only if you want streaming on your resume |

**Interview questions:** Why is 99% accuracy bad here? Precision or recall? How did you avoid leakage? What if the pattern changes?

**Skills that move:** scikit-learn, XGBoost, model evaluation, MLflow.

---

# Finished means (the same for every project)

- [ ] README: problem, diagram, how to run, results, limits
- [ ] One command starts it
- [ ] Tests run in GitHub Actions
- [ ] A results table with real numbers
- [ ] No secrets and no company data in Git history
- [ ] A 2 to 3 minute video
- [ ] You can explain it in 90 seconds and draw it without looking
- [ ] New resume line and new questions added to `INTERVIEW-PREP`

# Both plans together (one project at a time)

| Order | Build | From |
|---|---|---|
| 1 | Call Search (small RAG) | AI 1 |
| 2 | Knowledge Assistant | AI 2 |
| 3 | Wallet and Ledger | Finance 1 |
| 4 | Payment Gateway | Finance 2 |
| 5 | Operations Agent (uses the payment data) | AI 3 |
| 6 | Settlement and Payout | Finance 3 |
| 7 | Reconciliation and Release | Finance 4 |
| 8 | Fraud Detection (joins both) | AI 4 |

If an AI job is your only goal, do AI 1, 2, 3 and 4 and leave finance for later.

# Your first day

1. Make the folder `D:\projects\knowledge-assistant` and a GitHub repo with the same name.
2. Install Python 3.12.
3. Start PostgreSQL with pgvector in Docker.
4. Make `/health` return OK.
5. Write 5 sample calls by hand. Commit.
