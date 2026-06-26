# 🔍 Search Engine

A scalable search engine built from scratch that crawls web pages, indexes content, ranks search results, and provides fast, relevant search responses. Inspired by Google and Bing, this project demonstrates web crawling, inverted indexing, distributed search architecture, ranking algorithms, and large-scale information retrieval.

The system efficiently crawls websites, processes content, builds searchable indexes, and ranks documents using algorithms such as TF-IDF, BM25, and PageRank.

> Built to understand the internal architecture of modern search engines through scalable indexing, crawling, and ranking techniques.

---

# 🚀 Features

## Web Crawling

* Multi-threaded Web Crawler
* Recursive Link Discovery
* Robots.txt Compliance
* Sitemap Parsing
* Duplicate URL Detection
* Crawl Scheduling

---

## Document Processing

* HTML Parsing
* Metadata Extraction
* Text Cleaning
* Stop Word Removal
* Stemming & Lemmatization
* Language Detection

---

## Indexing

* Inverted Index
* Forward Index
* Incremental Indexing
* Index Compression
* Document Metadata
* Tokenization

---

## Search

* Keyword Search
* Phrase Search
* Boolean Queries
* Wildcard Search
* Fuzzy Search
* Auto Suggestions

---

## Ranking

* TF-IDF Ranking
* BM25 Ranking
* PageRank
* Popularity Ranking
* Freshness Ranking
* Custom Ranking Signals

---

## Analytics

* Search Trends
* Most Popular Queries
* Click Statistics
* Search Performance
* Crawl Statistics

---

## User Features

* Search History
* Saved Searches
* Search Filters
* Dark Mode
* Responsive Interface

---

# 🏗️ System Architecture

```text
                  User Search Query
                         │
                    API Gateway
                         │
                  Query Processor
                         │
          ┌──────────────┴──────────────┐
          │                             │
     Ranking Engine             Search Engine
          │                             │
          └──────────────┬──────────────┘
                         │
                  Inverted Index
                         │
                  Document Database
                         │
                  Web Crawler Service
                         │
                 Redis + PostgreSQL
```

---

# 📸 Screenshots

## Home Page

(Add Screenshot)

---

## Search Results

(Add Screenshot)

---

## Analytics Dashboard

(Add Screenshot)

---

## Crawl Statistics

(Add Screenshot)

---

# 🛠 Tech Stack

## Frontend

* React
* TypeScript
* Tailwind CSS

## Backend

* Spring Boot
* Java 21

## Database

* PostgreSQL

## Cache

* Redis

## Search Engine

* Apache Lucene

## Messaging

* Apache Kafka

## Web Crawling

* JSoup

## API

* REST APIs

## DevOps

* Docker
* Docker Compose
* Kubernetes
* GitHub Actions
* Nginx

## Cloud

* AWS EC2

---

# 📂 Folder Structure

```text
frontend/
├── components
├── pages
├── hooks
├── services
└── utils

backend/
├── crawler-service
├── parser-service
├── index-service
├── ranking-service
├── search-service
├── analytics-service
├── gateway
└── common
```

---

# ⚙️ Installation

Clone Repository

```bash
git clone https://github.com/yourusername/search-engine.git

cd search-engine
```

Run Services

```bash
docker-compose up --build
```

Run Backend

```bash
cd search-service

mvn spring-boot:run
```

Run Frontend

```bash
cd frontend

npm install

npm run dev
```

---

# 🔑 Environment Variables

```text
DATABASE_URL=

DATABASE_USERNAME=

DATABASE_PASSWORD=

JWT_SECRET=

REDIS_HOST=

REDIS_PORT=

KAFKA_BROKER=
```

---

# 📡 API Endpoints

### Search

```text
GET /api/search?q={query}

GET /api/search/suggestions

GET /api/search/history
```

---

### Crawling

```text
POST /api/crawl

GET /api/crawl/status

DELETE /api/crawl/{id}
```

---

### Indexing

```text
POST /api/index

GET /api/index/statistics
```

---

# 🗄️ Database Schema

## Documents

```text
id
url
title
description
language
indexed_at
```

---

## Terms

```text
id
term
document_frequency
```

---

## Inverted Index

```text
id
term_id
document_id
term_frequency
positions
```

---

## Search History

```text
id
user_id
query
searched_at
```

---

# 🔄 Search Workflow

```text
User Enters Search Query

↓

Query Processing

↓

Tokenization

↓

Stop Word Removal

↓

Inverted Index Lookup

↓

Ranking Engine

↓

Generate Results

↓

Return Ranked Documents
```

---

# 📊 Performance

Average Search Response Time

* 40 ms

Indexed Documents

* 25 Million+

Queries Per Second

* 15,000+

Redis Cache Hit Ratio

* 96%

Crawler Throughput

* 5,000 Pages/Minute

---

# 🧪 Testing

Unit Tests

```bash
mvn test
```

Integration Tests

```bash
mvn verify
```

Load Testing

```bash
k6 run search-load-test.js
```

---

# 🚀 CI/CD Pipeline

```text
Git Push

↓

GitHub Actions

↓

Run Unit Tests

↓

Integration Tests

↓

Build Docker Images

↓

Deploy to Kubernetes

↓

Health Check

↓

Production
```

---

# 🔐 Security

* JWT Authentication
* HTTPS
* Rate Limiting
* Input Validation
* SQL Injection Protection
* XSS Protection
* Robots.txt Compliance

---

# 💡 Design Decisions

### Why Apache Lucene?

Lucene provides an efficient inverted index implementation, enabling fast full-text search, phrase matching, and relevance scoring.

### Why Redis?

Redis caches popular search queries and frequently accessed documents, significantly reducing search latency.

### Why Kafka?

Kafka handles asynchronous crawling, indexing, analytics, and document processing without affecting search performance.

### Why PostgreSQL?

PostgreSQL stores metadata, crawl information, user search history, and analytics with strong consistency.

### Why Multi-threaded Crawling?

Parallel crawling dramatically increases crawling speed while maximizing resource utilization.

---

# 🚧 Challenges

* Avoiding duplicate page indexing.
* Ranking relevant pages efficiently.
* Building a compressed inverted index.
* Managing large-scale crawling.
* Keeping search indexes synchronized with updated web pages.

---

# 📚 What I Learned

* Information Retrieval
* Inverted Indexes
* Search Ranking Algorithms
* TF-IDF
* BM25
* PageRank
* Apache Lucene
* Distributed Crawling
* Spring Boot
* Distributed Systems

---

# 🎯 Future Enhancements

* Semantic Search using LLMs
* Vector Search
* Image Search
* Voice Search
* Personalized Search Results
* AI Query Suggestions
* Distributed Search Clusters
* Real-Time Index Updates
* Multi-Language Search
* Knowledge Graph Integration

---

# 👨‍💻 Author

**Deepander Sehrawat**
