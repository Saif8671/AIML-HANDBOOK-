# AIML-HANDBOOK-

Follow the steps in order. Each step lists what to cover, and ends with a small thing to build so the learning sticks.

## Step 1: Fundamentals (Python, SQL, Pandas, NumPy)

**Python**

- [ ]  Core syntax: variables, data types, operators, input and output
- [ ]  Control flow: if/else, for and while loops, comprehensions
- [ ]  Data structures: lists, tuples, sets, dictionaries, and when to use each
- [ ]  Functions: arguments, return values, lambda, *args and **kwargs
- [ ]  Object-oriented programming: classes, inheritance, dunder methods
- [ ]  Error handling: try/except, custom exceptions
- [ ]  File handling: text, CSV, JSON
- [ ]  Modules and packages, virtual environments, pip
- [ ]  Intermediate: decorators, generators, context managers, type hints
- [ ]  Async basics (async/await), since FastAPI and agent tools use it
- [ ]  Writing tests with pytest, and logging instead of print

**SQL**

- [ ]  SELECT, WHERE, ORDER BY, LIMIT, DISTINCT
- [ ]  Aggregations: GROUP BY, HAVING, COUNT, SUM, AVG
- [ ]  Joins: inner, left, right, full, self join
- [ ]  Subqueries and CTEs
- [ ]  Window functions: ROW_NUMBER, RANK, LAG, LEAD, running totals
- [ ]  Creating tables, constraints, primary and foreign keys, indexes
- [ ]  Basic query optimization and reading an EXPLAIN plan
- [ ]  Practice on PostgreSQL since you already use it with Supabase

**NumPy**

- [ ]  Arrays, shapes, dtypes, indexing and slicing
- [ ]  Broadcasting and vectorized operations
- [ ]  Reshaping, stacking, splitting
- [ ]  Linear algebra basics: dot product, matrix multiplication, transpose
- [ ]  Random numbers and seeds

**Pandas**

- [ ]  Series and DataFrame, reading CSV, Excel, JSON, SQL
- [ ]  Selecting with loc and iloc, filtering
- [ ]  Handling missing values and duplicates
- [ ]  groupby, merge, join, concat, pivot tables
- [ ]  apply, map, string and datetime methods
- [ ]  Basic plotting with Matplotlib and Seaborn

**Math you need alongside**

- [ ]  Statistics: mean, median, variance, standard deviation, distributions, correlation, hypothesis testing
- [ ]  Probability: conditional probability, Bayes theorem
- [ ]  Linear algebra: vectors, matrices, eigenvalues (intuition is enough)
- [ ]  Calculus: derivatives and gradients (intuition for gradient descent)

**Build:** a data cleaning and analysis notebook on a messy real dataset, with 10 SQL queries answering questions about it.

## Step 2: Core Machine Learning (Scikit-learn)

**Concepts**

- [ ]  Supervised vs unsupervised vs reinforcement learning
- [ ]  Train, validation, and test split; cross-validation
- [ ]  Overfitting, underfitting, bias-variance tradeoff
- [ ]  Regularization: L1 and L2
- [ ]  Data leakage and how to avoid it

**Data preparation**

- [ ]  Handling missing values, outliers
- [ ]  Encoding categorical variables: one-hot, ordinal, target encoding
- [ ]  Scaling: standardization, min-max
- [ ]  Feature engineering and feature selection
- [ ]  Handling imbalanced data: class weights, SMOTE
- [ ]  Scikit-learn Pipelines and ColumnTransformer

**Algorithms**

- [ ]  Linear and logistic regression
- [ ]  k-Nearest Neighbors, Naive Bayes, SVM
- [ ]  Decision trees, Random Forest
- [ ]  Gradient boosting: XGBoost, LightGBM
- [ ]  Clustering: k-means, DBSCAN, hierarchical
- [ ]  Dimensionality reduction: PCA, t-SNE
- [ ]  Anomaly detection basics

**Evaluation**

- [ ]  Regression: MAE, MSE, RMSE, R-squared
- [ ]  Classification: accuracy, precision, recall, F1, ROC-AUC, confusion matrix, PR curve
- [ ]  Choosing the right metric for the problem
- [ ]  Hyperparameter tuning: GridSearchCV, RandomizedSearchCV, Optuna
- [ ]  Explainability: feature importance, SHAP

**Build:** redo your house price model properly with a pipeline, cross-validation, tuning, and a short write-up of which metric you chose and why.

## Step 3: Deep Learning (PyTorch, then TensorFlow)

**Foundations**

- [ ]  Neurons, layers, activation functions (ReLU, sigmoid, softmax, GELU)
- [ ]  Forward pass, loss functions, backpropagation, gradient descent
- [ ]  Optimizers: SGD, Adam, AdamW; learning rate schedules
- [ ]  Batch size, epochs, batch normalization, dropout, weight decay
- [ ]  Initialization, vanishing and exploding gradients

**PyTorch**

- [ ]  Tensors, autograd, GPU use
- [ ]  nn.Module, Dataset and DataLoader
- [ ]  Writing a full training loop with validation
- [ ]  Saving and loading models, checkpoints
- [ ]  Mixed precision and basic debugging

**Architectures**

- [ ]  Feed-forward networks
- [ ]  CNNs: convolution, pooling, ResNet idea, transfer learning
- [ ]  RNNs, LSTM, GRU for sequences (you used LSTM in VitalSense-AI)
- [ ]  Attention and the Transformer architecture (understand this well, it leads into LLMs)
- [ ]  Autoencoders at a basic level

**TensorFlow and Keras**

- [ ]  Keras Sequential and Functional API
- [ ]  Training, callbacks, saving models
- [ ]  Map each PyTorch idea to its Keras equivalent; do not try to master both at the same depth

**Experiment hygiene**

- [ ]  Tracking experiments with TensorBoard or Weights and Biases
- [ ]  Reproducibility with seeds and config files

**Build:** an image classifier using transfer learning, and a small LSTM for a time series, both with tracked experiments.

## Step 4: NLP, Hugging Face, and Embeddings

**Classical NLP**

- [ ]  Tokenization, stemming, lemmatization, stop words
- [ ]  Bag of words, TF-IDF
- [ ]  BM25 (you already used this in candidate ranking, so understand why it works)

**Representations**

- [ ]  Word embeddings: Word2Vec, GloVe idea
- [ ]  Contextual embeddings from Transformers
- [ ]  Sentence embeddings: sentence-transformers, SBERT
- [ ]  Similarity measures: cosine similarity, dot product, Euclidean distance

**Hugging Face**

- [ ]  Transformers library: pipelines, tokenizers, models, AutoModel classes
- [ ]  Datasets library and the Hub
- [ ]  Fine-tuning for classification and NER
- [ ]  Evaluation of NLP tasks: accuracy, F1, BLEU, ROUGE
- [ ]  Cross-encoders vs bi-encoders and why re-ranking helps

**Tasks to know**

- [ ]  Text classification, named entity recognition, summarization, question answering, semantic similarity

**Build:** a semantic search over a few thousand documents using sentence embeddings, compared against a BM25 baseline.

## Step 5: LLMs and Prompt Engineering

**How LLMs work (conceptual)**

- [ ]  Tokens, context window, next-token prediction
- [ ]  Pretraining, instruction tuning, RLHF at a high level
- [ ]  Temperature, top-p, max tokens, stop sequences
- [ ]  Hallucination: why it happens and how to reduce it

**Using LLM APIs**

- [ ]  Calling APIs from Python (Claude, Gemini, OpenAI)
- [ ]  System prompts, roles, multi-turn messages
- [ ]  Streaming responses, rate limits, retries, cost and token tracking
- [ ]  Structured output: JSON mode, schemas, Pydantic validation
- [ ]  Function calling and tool use

**Prompt engineering**

- [ ]  Clear instructions, few-shot examples, chain of thought
- [ ]  Output format control, delimiters, role setup
- [ ]  Prompt templates and versioning
- [ ]  Testing prompts against a set of examples

**Evaluation and safety**

- [ ]  Building a small eval set and scoring outputs
- [ ]  LLM-as-judge and its limits
- [ ]  Guardrails: input validation, output checks, prompt injection awareness
- [ ]  Hallucination checks (your Trust Guard AI work fits here)

**Fine-tuning (awareness level)**

- [ ]  When to fine-tune vs use RAG vs just prompt better
- [ ]  LoRA and PEFT basics with Hugging Face

**Build:** a small tool that extracts structured data from messy text using an LLM, with schema validation and a 30-example eval set.

## Step 6: RAG, Vector Databases, and Retrieval

**The RAG pipeline**

- [ ]  Document loading: PDF, web, CSV, databases
- [ ]  Chunking strategies: fixed size, overlap, by section, semantic chunking
- [ ]  Embedding the chunks and choosing an embedding model
- [ ]  Storing in a vector database
- [ ]  Retrieval, building the prompt with context, generation with citations

**Vector databases**

- [ ]  pgvector (you already use it), FAISS, Chroma, Pinecone
- [ ]  Indexes: flat, IVF, HNSW and the speed vs accuracy tradeoff
- [ ]  Metadata filtering
- [ ]  Updating and deleting documents

**Better retrieval**

- [ ]  Hybrid search: BM25 plus vectors
- [ ]  Re-ranking with cross-encoders
- [ ]  Query rewriting and multi-query retrieval
- [ ]  Handling structured data: text-to-SQL, mixing SQL results with documents

**Evaluating RAG**

- [ ]  Retrieval metrics: recall at k, precision at k, MRR
- [ ]  Answer quality: faithfulness, relevance, groundedness
- [ ]  Tools such as RAGAS, or your own eval set
- [ ]  Debugging: bad chunking vs bad retrieval vs bad prompt

**Build:** a RAG app over your own college notes or a company-style document set, with hybrid search, re-ranking, citations, and a measured retrieval score.

## Step 7: AI Agents and Multi-Agent Systems

**Agent fundamentals**

- [ ]  What an agent is: LLM plus tools plus memory plus a loop
- [ ]  The ReAct pattern, plan and execute, reflection
- [ ]  Tool design: clear names, schemas, error messages
- [ ]  Memory: short-term (conversation), long-term (vector store or database)
- [ ]  Knowing when not to use an agent

**Frameworks**

- [ ]  LangChain: chains, tools, retrievers, agents
- [ ]  LangGraph: state, nodes, edges, conditional routing, checkpoints, human-in-the-loop
- [ ]  LlamaIndex: data connectors, indexes, query engines
- [ ]  Model Context Protocol (MCP): building and using tool servers

**Multi-agent systems**

- [ ]  Supervisor and worker patterns
- [ ]  Passing state and evidence between agents (like your warehouse chain)
- [ ]  Parallel vs sequential agents
- [ ]  Failure handling: retries, timeouts, fallbacks, loop limits

**Reliability and observability**

- [ ]  Tracing with LangSmith or similar
- [ ]  Logging every tool call and decision
- [ ]  Audit trails and human override (you built this in the Recovery Manager)
- [ ]  Evaluating agents on task success, not only on output text
- [ ]  Cost and latency control

**Build:** a two or three agent workflow with LangGraph that retrieves data, reasons over it, and takes an action, with full tracing.

## Step 8: Engineering, Deployment, and Cloud

**Git and collaboration**

- [ ]  Branching, pull requests, merge conflicts, rebasing
- [ ]  Clean commit messages, README writing
- [ ]  GitHub Actions for tests and linting

**Backend with FastAPI**

- [ ]  Routes, request and response models with Pydantic
- [ ]  Dependency injection, authentication (JWT)
- [ ]  Background tasks, async endpoints
- [ ]  Database access with SQLAlchemy and migrations with Alembic
- [ ]  Serving an ML model or RAG pipeline behind an API
- [ ]  API testing and documentation

**Docker**

- [ ]  Images, containers, Dockerfile, layers and caching
- [ ]  docker-compose with an API and a database
- [ ]  Environment variables and secrets
- [ ]  Keeping images small

**Cloud (AWS preferred)**

- [ ]  Core services: EC2, S3, IAM, Lambda
- [ ]  RDS for databases; basics of SageMaker and Bedrock
- [ ]  Deploying a Docker container (ECS or a simple EC2 setup)
- [ ]  Costs and billing alerts so you do not get surprised
- [ ]  Awareness of GCP and Azure equivalents

**MLOps basics**

- [ ]  Experiment tracking with MLflow
- [ ]  Model versioning and a simple model registry idea
- [ ]  Monitoring: latency, errors, data drift, output quality
- [ ]  CI/CD for an ML service

**Data engineering awareness (the Apple JD mentions this)**

- [ ]  Batch vs streaming pipelines
- [ ]  Airflow for scheduling, Kafka concept for streams, Spark concept for large data
- [ ]  Data warehouses: Snowflake or Redshift basics, and dimensional modeling

**Frontend for AI apps**

- [ ]  Streamlit for quick internal tools
- [ ]  React or Next.js for full products (you already know these)

**Build:** take your RAG app from Step 6, wrap it in FastAPI, containerize with Docker, deploy it on AWS, and add basic logging and monitoring.

## Final Step: Capstone Project

Combine everything into one end-to-end product, for example a document intelligence assistant for a business domain such as retail, finance, or operations:

- [ ]  Data ingestion and cleaning pipeline
- [ ]  Hybrid RAG with re-ranking
- [ ]  A multi-agent workflow using LangGraph that retrieves, reasons, and acts
- [ ]  FastAPI backend, a React or Streamlit front end
- [ ]  Docker, AWS deployment, tracing, and an evaluation report with real measured numbers
- [ ]  A clear README with architecture diagram and a short demo video

This single project covers almost every requirement in the Apple job description.

## How to Use This Roadmap

- Spend most time on Steps 6 and 7, since those match what employers ask for most.
- Do not wait to finish a step before building. Build the small project at the end of each one.
- Keep a GitHub repo for every build, with a proper README.
- Only add a skill to your resume once you have used it in a project you can explain in an interview.
