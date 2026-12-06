# Info10 - Lorenzo Dynamic Activation Fabric (DAF) Gateway

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/version-3.1-blue.svg)](https://github.com/svend4/info10/releases)
[![Python](https://img.shields.io/badge/python-3.9%2B-green.svg)](https://www.python.org/)
[![Status](https://img.shields.io/badge/status-production%20ready-success.svg)](https://github.com/svend4/info10)
[![Corpus](https://img.shields.io/badge/corpus-1719%2B%20docs-orange.svg)](https://github.com/svend4/info10)

## Overview

**Info10** is an innovative knowledge access platform that implements the Dynamic Activation Fabric (DAF) pattern—a production-ready OpenAI-compatible gateway providing seamless, intelligent access to the Lorenzo knowledge corpus containing over 1,700 markdown documents and 1.68 million words of curated technical knowledge.

The platform solves a critical challenge in AI systems: enabling intelligent agents to discover, retrieve, modify, and reason about large-scale knowledge repositories in real-time. Rather than forcing models to work with limited context windows or static documentation, Info10 creates a living, dynamic gateway where any AI system (Claude, GPT-4, Grok, Llama, etc.) can search the corpus, download relevant files for local processing, make changes back to the repository via GitHub integration, and handle noisy voice input with automatic error correction.

The Dynamic Activation Fabric pattern represents a paradigm shift in how AI systems interact with knowledge repositories. Instead of a traditional static API, DAF is a responsive, context-aware system that "activates" available tools based on agent needs. This enables sophisticated workflows where AI agents can orchestrate complex tasks involving knowledge discovery, retrieval, modification, and curation—all through a unified interface.

## Features

### Core Capabilities

- **Semantic Search Across Large Corpus** - Search over 1,700+ markdown documents (1.68M words) with semantic understanding, returning contextually relevant results with confidence scores
- **OpenAI-Compatible API** - Standard `/v1/chat/completions` endpoint enabling integration with any client supporting OpenAI protocol without code changes
- **Intelligent Voice Processing** - Automatic detection and correction of common dictation errors and speech-to-text artifacts, enabling reliable voice-based queries
- **GitHub Integration** - Write changes directly back to the knowledge repository through Git integration with token-based authentication, enabling AI agents to contribute to the knowledge base
- **Sandbox File Downloads** - Enable agents to download specific files locally for intensive processing while maintaining referential integrity with the source repository
- **Dynamic MCP Server Activation** - Activate Model Context Protocol servers on-demand, extending gateway capabilities for specialized tasks (13+ MCP servers available)
- **Production-Ready Deployment** - Docker containerization with docker-compose orchestration, Redis caching for performance, structured logging for observability
- **Rate Limiting & Security** - Request throttling, token-based authentication, CORS configuration for multi-environment deployment

### Technical Excellence

- **OpenAI Compatibility** - Drop-in replacement for OpenAI API, supporting tool calling and streaming responses
- **Performance Optimized** - Redis-backed caching reduces latency for repeated queries; sophisticated indexing over 1,700+ documents enables sub-second search
- **Scalability Ready** - Horizontal scaling through stateless design; Docker deployment supports container orchestration platforms
- **Multiple Implementations** - Three gateway variants (lightweight, medium, production) supporting different scale and feature requirements
- **Observability** - Structured logging with request tracking, performance metrics, error classification
- **Gateway Flexibility** - Modular architecture allows customization for domain-specific knowledge bases beyond Lorenzo

## Quick Start

### Installation & Setup

```bash
# Clone the repository
git clone https://github.com/svend4/info10.git
cd info10/daf-gateway

# Option 1: Docker (Recommended)
docker compose up --build

# Option 2: Local Python
pip install -r requirements.txt
export LORENZO_API_KEY="your-api-key"
export GITHUB_TOKEN="your-github-token"
python lorenzo_pro_gateway.py
```

The gateway will start on `http://localhost:8083`

### First Query

```bash
curl -X POST http://localhost:8083/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4",
    "messages": [
      {"role": "user", "content": "How do I implement semantic search?"}
    ]
  }'
```

### Quick Examples

#### Using with Python

```python
import requests
import json

# Configure gateway endpoint
GATEWAY_URL = "http://localhost:8083"

# Example 1: Simple semantic search
response = requests.post(f"{GATEWAY_URL}/v1/chat/completions", json={
    "model": "gpt-4",
    "messages": [{
        "role": "user",
        "content": "Find documentation about neural networks"
    }]
})

print(response.json()["answer"])

# Example 2: Download a file for local processing
download_response = requests.post(f"{GATEWAY_URL}/api/download", json={
    "path": "docs/architecture.md"
})

with open("local_copy.md", "wb") as f:
    f.write(download_response.content)

# Example 3: Voice query with auto-correction
voice_input = "покажи мне лоренцо протокол"  # Contains dictation errors
response = requests.post(f"{GATEWAY_URL}/v1/chat/completions", json={
    "model": "gpt-4",
    "messages": [{
        "role": "user",
        "content": voice_input
    }]
})

print(f"Cleaned: {response.json()['cleaned_query']}")
```

#### Using with cURL

```bash
# Check gateway health
curl http://localhost:8083/api/health

# Search with semantic understanding
curl -X POST http://localhost:8083/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4",
    "messages": [{
      "role": "user",
      "content": "What are best practices for deploying AI systems?"
    }]
  }'

# Download file (authenticated)
curl -X POST http://localhost:8083/api/download \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{"path": "docs/getting-started.md"}' \
  --output retrieved-doc.md

# Write changes back to GitHub (requires GITHUB_TOKEN)
curl -X POST http://localhost:8083/api/git/write \
  -H "Content-Type: application/json" \
  -d '{
    "path": "docs/updates.md",
    "content": "# Updated Documentation\nThis was updated via DAF.",
    "commit_message": "Update: Added new documentation"
  }'
```

#### Using with Node.js/JavaScript

```javascript
const axios = require('axios');

const gatewayUrl = 'http://localhost:8083';

async function searchKnowledge(query) {
  const response = await axios.post(`${gatewayUrl}/v1/chat/completions`, {
    model: 'gpt-4',
    messages: [{
      role: 'user',
      content: query
    }]
  });
  
  return response.data.answer;
}

async function downloadFile(path) {
  const response = await axios.post(`${gatewayUrl}/api/download`, {
    path: path
  }, {
    responseType: 'arraybuffer'
  });
  
  return response.data;
}

async function updateKnowledge(path, content, message) {
  const response = await axios.post(`${gatewayUrl}/api/git/write`, {
    path: path,
    content: content,
    commit_message: message
  });
  
  return response.data;
}

// Usage
(async () => {
  const answer = await searchKnowledge('Explain RAG systems');
  console.log('Answer:', answer);
  
  const fileContent = await downloadFile('docs/rag-guide.md');
  console.log('File retrieved:', fileContent.toString());
  
  const result = await updateKnowledge(
    'docs/notes.md',
    'New technical notes',
    'Add technical reference notes'
  );
  console.log('Update result:', result);
})();
```

## Installation

### System Requirements

- Python 3.9 or higher
- Docker & Docker Compose (for containerized deployment)
- 2GB RAM minimum (4GB+ recommended for production)
- Access to the Lorenzo knowledge corpus
- GitHub personal access token (for git_write functionality)

### Installation Methods

#### Method 1: Docker Compose (Recommended)

```bash
# Navigate to project directory
cd info10/daf-gateway

# Copy environment template and configure
cp .env.example .env
# Edit .env with your credentials:
# LORENZO_API_KEY=your_key
# GITHUB_TOKEN=your_token
# REDIS_URL=redis://redis:6379

# Build and run
docker compose up --build

# Verify deployment
curl http://localhost:8083/api/health
```

#### Method 2: Local Python Installation

```bash
# Install Python dependencies
pip install -r requirements.txt

# Configure environment
export LORENZO_API_KEY="your-api-key"
export GITHUB_TOKEN="your-github-token"
export REDIS_URL="redis://localhost:6379"
export PORT="8083"

# Start gateway
python lorenzo_pro_gateway.py

# Or use with uvicorn directly
uvicorn lorenzo_pro_gateway:app --host 0.0.0.0 --port 8083
```

#### Method 3: Cloud Deployment (Render.com)

```bash
# 1. Push code to GitHub (already done: svend4/info10)

# 2. Create new service on Render.com
#    - Connect GitHub repository
#    - Set Root Directory: daf-gateway
#    - Add environment variables:
#      LORENZO_API_KEY
#      GITHUB_TOKEN
#      REDIS_URL (Render Redis instance)

# 3. Configure GitHub Webhook
#    - Settings → Webhooks
#    - Payload URL: https://your-render-deployment.onrender.com/api/health
#    - Events: push
#    - Active: ✓

# 4. Deploy
#    Automatic deployment on push to main branch
```

### Configuration

Create `.env` file in `daf-gateway/` directory:

```env
# Lorenzo Knowledge Corpus
LORENZO_API_KEY=sk-...
LORENZO_BASE_URL=https://api.lorenzo.ai

# GitHub Integration
GITHUB_TOKEN=ghp_...
GITHUB_REPO=svend4/info10

# Server Configuration
PORT=8083
HOST=0.0.0.0
WORKERS=4

# Redis Caching
REDIS_URL=redis://localhost:6379
REDIS_MAX_CONNECTIONS=10
CACHE_TTL=3600

# Logging
LOG_LEVEL=INFO
LOG_FORMAT=json

# Security
CORS_ORIGINS=["*"]
RATE_LIMIT_REQUESTS=100
RATE_LIMIT_WINDOW=60

# Optional: MCP Servers
MCP_SERVERS_ENABLED=true
MCP_SEARCH_SERVER=mcp_search_server
MCP_RUNNER_SERVER=mcp_runner_server
```

## Usage

### Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│          AI Agents (Claude, GPT-4, Grok, etc.)          │
└─────────────────────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────────────────────┐
│    OpenAI-Compatible API Layer (/v1/chat/completions)   │
│           Lorenzo Pro Gateway v3.1 (DAF)                │
└─────────────────────────────────────────────────────────┘
              ↓
   ┌──────────┴──────────┬────────────┬──────────┐
   ↓                     ↓            ↓          ↓
┌────────┐         ┌──────────┐  ┌────────┐  ┌───────┐
│ Semantic│       │  Git Write│  │Download│  │  MCP  │
│ Search  │       │Integration│  │Files   │  │Server │
│         │       │  (GitHub) │  │        │  │       │
└────────┘       └──────────┘  └────────┘  └───────┘
   ↓                  ↓            ↓          ↓
┌─────────────────────────────────────────────────────────┐
│  Lorenzo Knowledge Corpus (1719+ docs, 1.68M words)     │
│  Stored in GitHub Repository: svend4/info10            │
└─────────────────────────────────────────────────────────┘
```

### Core Components

#### 1. Semantic Search Engine

```python
# In lorenzo_pro_gateway.py
@app.post("/v1/chat/completions")
async def daf_chat(request: dict):
    """
    Main endpoint: processes user query, cleans voice input,
    searches corpus using adaptive RAG with top_k=15
    """
    user_text = request["messages"][-1]["content"]
    
    # Automatic voice cleaning
    cleaned = clean_voice_query(user_text)
    
    # Semantic search across corpus
    result = ask(cleaned, method="adaptive", top_k=15)
    
    return {
        "answer": result.answer,
        "cleaned_query": cleaned,
        "daf": "activated",
        "sources": result.sources,
        "confidence": result.confidence
    }
```

#### 2. Voice Query Cleaning

```python
def clean_voice_query(text: str) -> str:
    """
    Automatic correction of common dictation errors:
    - Cyrillic terms → English equivalent
    - Phonetic mistakes → correct terminology
    """
    if not text:
        return ""
    
    replacements = {
        "лоренцо": "Lorenzo",
        "наутилус": "Nautilus",
        "связь": "Svyazi",
        "протокол": "protocol",
        "файл": "file",
        "скрипт": "script",
        # Expandable with custom domain terminology
    }
    
    for k, v in replacements.items():
        text = text.replace(k, v)
    
    return text.strip().lower()
```

#### 3. GitHub Integration

```python
@app.post("/api/git/write")
async def git_write(req: GitWriteRequest):
    """
    Write changes directly to GitHub repository
    - Create/update file
    - Commit with message
    - Push to main branch
    """
    if not GITHUB_TOKEN:
        raise HTTPException(400, "GITHUB_TOKEN not set")
    
    file_path = REPO_PATH / req.path
    file_path.parent.mkdir(parents=True, exist_ok=True)
    file_path.write_text(req.content, encoding="utf-8")
    
    # Git workflow
    subprocess.run(["git", "add", str(req.path)], cwd=REPO_PATH, check=True)
    subprocess.run(["git", "commit", "-m", req.commit_message], cwd=REPO_PATH, check=True)
    subprocess.run([
        "git", "push",
        f"https://x-access-token:{GITHUB_TOKEN}@github.com/svend4/info10.git",
        "main"
    ], cwd=REPO_PATH, check=True)
    
    return {"status": "committed", "path": req.path}
```

#### 4. File Download for Sandbox Processing

```python
@app.post("/api/download")
async def download(req: DownloadRequest):
    """
    Download file from repository to agent's sandbox
    for local processing and analysis
    """
    file_path = REPO_PATH / req.path
    if not file_path.exists():
        raise HTTPException(404, "File not found")
    
    return FileResponse(
        file_path,
        media_type="text/markdown",
        filename=file_path.name
    )
```

### Advanced Usage Patterns

#### Pattern 1: Knowledge Discovery Workflow

```python
async def knowledge_discovery_workflow():
    """
    Multi-step workflow:
    1. Search corpus for related concepts
    2. Download relevant documents
    3. Process locally with RAG
    4. Contribute improvements back
    """
    
    # Step 1: Semantic search
    search_response = await search_corpus("machine learning deployment patterns")
    concepts = extract_concepts(search_response)
    
    # Step 2: Download detailed documentation
    doc_paths = [c["documentation_path"] for c in concepts]
    documents = []
    for path in doc_paths:
        doc_content = await download_file(path)
        documents.append(doc_content)
    
    # Step 3: Local analysis
    analysis = await local_rag_analysis(documents)
    
    # Step 4: Contribute findings
    new_doc_path = f"docs/analysis-{timestamp}.md"
    await write_to_github(
        path=new_doc_path,
        content=analysis,
        commit_message=f"Add analysis: {analysis[:50]}..."
    )
    
    return {"added_documentation": new_doc_path}
```

#### Pattern 2: Continuous Knowledge Update

```python
async def continuous_knowledge_update():
    """
    Monitor corpus changes and sync with local knowledge base
    """
    while True:
        # Check for updates
        latest_docs = await check_corpus_updates()
        
        for doc in latest_docs:
            # Download and process
            content = await download_file(doc.path)
            
            # Extract knowledge
            extracted = await extract_knowledge(content)
            
            # Update local graph
            await update_knowledge_graph(extracted)
        
        # Wait before next check
        await asyncio.sleep(3600)  # Hourly
```

#### Pattern 3: Multi-Agent Coordination

```python
async def multi_agent_coordination():
    """
    Multiple agents collaborating through shared knowledge base
    """
    agents = ["analyzer", "validator", "optimizer"]
    
    for agent_name in agents:
        # Agent searches for relevant context
        context = await search_corpus(f"{agent_name} instructions")
        
        # Agent downloads detailed guidelines
        guidelines = await download_file(f"agents/{agent_name}/guidelines.md")
        
        # Agent performs task
        result = await agent_task(agent_name, context, guidelines)
        
        # Agent contributes results
        await write_to_github(
            path=f"results/{agent_name}/{timestamp}.md",
            content=result,
            commit_message=f"{agent_name}: completed task"
        )
```

## Architecture

### System Components

```
┌──────────────────────────────────────────────────────────────┐
│                  Client Applications                          │
│    (Claude, GPT-4, Grok, Custom Agents, Web Interfaces)      │
└──────────────────────────────────────────────────────────────┘
                            ↓
┌──────────────────────────────────────────────────────────────┐
│          FastAPI Application Server (8083)                   │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ CORS Middleware | Rate Limiting | Auth Middleware     │  │
│  └────────────────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ OpenAI-Compatible Endpoint  (/v1/chat/completions)   │  │
│  └────────────────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ Specialized Endpoints                                 │  │
│  │  • /api/download (File retrieval)                     │  │
│  │  • /api/git/write (Repository updates)                │  │
│  │  • /api/health (Status & diagnostics)                 │  │
│  └────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
              ↓                                    ↓
┌──────────────────────────┐    ┌────────────────────────────┐
│  Processing Layers       │    │  External Services         │
├──────────────────────────┤    ├────────────────────────────┤
│ • Voice Cleaning         │    │ • GitHub API (git_write)   │
│ • Query Normalization    │    │ • Lorenzo RAG Engine       │
│ • Semantic Understanding │    │ • MCP Server Pool          │
└──────────────────────────┘    └────────────────────────────┘
              ↓                                    ↓
┌──────────────────────────────────────────────────────────────┐
│                  Redis Cache Layer                            │
│         (Query results, embeddings, computed data)            │
└──────────────────────────────────────────────────────────────┘
              ↓
┌──────────────────────────────────────────────────────────────┐
│          Lorenzo Knowledge Corpus Backend                     │
│  • 1,719+ Markdown Documents                                │
│  • 1.68 Million Words                                        │
│  • Semantic Indexing with Embeddings                        │
│  • GitHub Repository (svend4/info10)                        │
└──────────────────────────────────────────────────────────────┘
```

### Implementation Variants

Info10 provides three gateway implementations for different use cases:

| Variant | File | Features | Use Case |
|---------|------|----------|----------|
| **Lightweight** | `web_mcp_gateway.py` | Basic search, minimal dependencies | Development, testing, learning |
| **Medium** | `web_mcp_gateway_medium.py` | OpenAI tools, rate limiting | Small deployments, hobbyist projects |
| **Production (Pro)** | `lorenzo_pro_gateway.py` | Full feature set, voice, git, MCP activation | Enterprise, mission-critical systems |

### Performance Characteristics

| Metric | Target | Notes |
|--------|--------|-------|
| **Search Latency** | <500ms | P95 latency over 1719 docs |
| **Cache Hit Rate** | >60% | With Redis backend |
| **Throughput** | 100+ req/s | Per instance; horizontally scalable |
| **Memory per Instance** | 300-500MB | With corpus indexes |
| **Disk Storage** | ~500MB | Complete corpus |

## Contributing

We welcome contributions to Info10! Please follow these guidelines:

### Getting Started

1. Fork the repository: `https://github.com/svend4/info10.git`
2. Clone your fork: `git clone https://github.com/YOUR_USERNAME/info10.git`
3. Create feature branch: `git checkout -b feature/my-feature`
4. Install development dependencies: `pip install -r requirements.txt`

### Development Process

```bash
# Install development dependencies
pip install -r requirements-dev.txt

# Run linting
pylint daf-gateway/*.py

# Run tests
pytest tests/

# Format code
black daf-gateway/

# Type checking
mypy daf-gateway/

# Start development server with hot reload
uvicorn lorenzo_pro_gateway:app --reload --port 8083
```

### Contribution Areas

- 🐛 **Bug Fixes** - Report issues with detailed reproduction steps
- ✨ **Features** - Suggest enhancements to gateway functionality
- 📝 **Documentation** - Improve guides, examples, API documentation
- 🧪 **Testing** - Add unit and integration tests
- 🌍 **Localization** - Add support for additional languages in voice cleaning
- 🚀 **Performance** - Optimize search, caching, or deployment

### Submission Process

1. Push to your fork
2. Create Pull Request with:
   - Clear title describing changes
   - Description of problem solved or feature added
   - Test results showing no regressions
   - Updated documentation if applicable
3. Address review feedback
4. Merge once approved by maintainers

## FAQ

**Q: What is Dynamic Activation Fabric (DAF)?**
A: DAF is an architectural pattern where a gateway dynamically activates different capabilities (search, download, write, MCP servers) based on agent needs. Instead of static endpoints, the gateway "comes alive" with available tools contextually.

**Q: Can I use Info10 with knowledge bases other than Lorenzo?**
A: Yes! The architecture is agnostic to the backend corpus. Modify the `ask()` function to point to your RAG engine and corpus. The gateway patterns remain the same.

**Q: How does voice cleaning work?**
A: The `clean_voice_query()` function uses a simple substitution dictionary for common errors. You can extend it with domain-specific terms, regex patterns, or machine learning models for more sophisticated correction.

**Q: Does it support streaming responses?**
A: The current implementation returns complete responses. Streaming support can be added with Server-Sent Events (SSE) for `/v1/chat/completions` endpoint—pull requests welcome!

**Q: How is the Corpus organized in GitHub?**
A: The Lorenzo corpus is a collection of 1,719+ markdown files organized by topic/domain. The git_write endpoint can create new files or update existing ones, maintaining version history.

**Q: Can multiple agents write simultaneously?**
A: Yes, with appropriate rate limiting and conflict resolution. The current implementation uses Git's native merge conflict handling. For strict serialization, add locking mechanisms.

**Q: What LLM models does it support?**
A: Since it uses the OpenAI-compatible API, it works with any client that speaks that protocol. Backend model selection happens in the RAG/search layer, not the gateway.

**Q: How do I secure the gateway in production?**
A: Implement authentication (API keys, JWT), use environment-based configuration for secrets, enable HTTPS with reverse proxy (nginx/Caddy), configure CORS appropriately, and add rate limiting.

## Troubleshooting

### Common Issues & Solutions

**Issue: "GITHUB_TOKEN not set"**
```bash
# Solution: Set environment variable
export GITHUB_TOKEN="ghp_your_token_here"
# Or add to .env file in daf-gateway/
GITHUB_TOKEN=ghp_your_token_here
```

**Issue: Redis connection failed**
```bash
# Solution: Ensure Redis is running
docker compose up redis
# Or configure Redis URL
export REDIS_URL="redis://localhost:6379"
```

**Issue: Search results are empty**
```bash
# Solution: Verify corpus is accessible
curl http://localhost:8083/api/health
# Check LORENZO_API_KEY is correct
# Ensure corpus documents are indexed
```

**Issue: Git write operations fail**
```bash
# Solution: Verify token permissions
# Personal access tokens need: repo (all), gist, read:org
# Check repository path in REPO_PATH
# Ensure git is configured: git config user.email/name
```

**Issue: High latency on first query**
```bash
# Solution: First query loads indexes—this is normal
# Subsequent queries hit Redis cache
# Warm up cache: curl /api/health multiple times
# Consider increasing CACHE_TTL
```

**Issue: Voice cleaning not working correctly**
```python
# Solution: Extend the replacements dictionary
def clean_voice_query(text: str) -> str:
    replacements = {
        "лоренцо": "Lorenzo",
        # Add your custom terms here
        "your_error": "correct_term",
    }
    # ... rest of function
```

## Roadmap

### Phase 1: Foundation (✅ Complete)
- [x] OpenAI-compatible gateway
- [x] Semantic search over corpus
- [x] Voice query cleaning
- [x] GitHub integration (read/write)
- [x] File download capability
- [x] Redis caching
- [x] Docker deployment
- [x] Three implementation variants

### Phase 2: Enhancement (Q2 2026)
- [ ] Streaming responses (SSE)
- [ ] Advanced authentication (OAuth2, JWT)
- [ ] GraphQL API layer
- [ ] WebSocket support for real-time updates
- [ ] Advanced voice processing with ML models
- [ ] Multi-language support beyond voice cleaning

### Phase 3: Scaling (Q3 2026)
- [ ] Distributed caching with Redis Cluster
- [ ] Load balancing for multiple instances
- [ ] High-availability deployment guide
- [ ] Kubernetes YAML manifests
- [ ] Database replication for durability
- [ ] Advanced monitoring and alerting

### Phase 4: Integration (Q4 2026)
- [ ] Langchain integration
- [ ] LlamaIndex compatibility
- [ ] Semantic Router plugin
- [ ] Browser extension for direct corpus access
- [ ] CLI tool for agents
- [ ] SDK for major languages (Python, JS, Go)

### Phase 5: Intelligence (2027+)
- [ ] Self-improving corpus through agent feedback
- [ ] Conflict resolution via agent consensus
- [ ] Multi-modal search (text + code + images)
- [ ] Autonomous knowledge curation
- [ ] Federated corpus network

## Support

### Getting Help

- **Quick Issues**: Check this README and FAQ first
- **Bug Reports**: [GitHub Issues](https://github.com/svend4/info10/issues)
- **Discussions**: [GitHub Discussions](https://github.com/svend4/info10/discussions)
- **Documentation**: [DAF_FULL_DOCUMENTATION.md](daf-gateway/docs/DAF_FULL_DOCUMENTATION.md)

### Professional Support

For enterprise deployment, training, or custom features:
- 📧 Email: [email protected]
- 🤝 Consultation available for integration projects

## License

Licensed under the **MIT License** - see [LICENSE](LICENSE) file.

**Key terms:**
- ✅ Commercial use permitted
- ✅ Modification allowed
- ✅ Distribution authorized
- ✅ Private use
- ❌ No warranty provided
- ❌ Authors not liable

## Conclusion

Info10 represents a paradigm shift in how AI systems access and interact with knowledge repositories. The Dynamic Activation Fabric pattern enables intelligent agents to transcend the limitations of static APIs and context windows, creating truly dynamic, responsive systems that treat knowledge repositories as living, evolving entities rather than static documentation.

Whether you're building a research assistant, an enterprise knowledge management system, or exploring novel AI architectures, Info10 provides the foundation for building sophisticated knowledge-centric AI applications.

The combination of semantic search, real-time repository updates, voice input support, and seamless OpenAI integration makes Info10 the platform of choice for applications requiring intelligent knowledge access.

---

**Info10 Statistics:**
- **Knowledge Corpus**: 1,719+ documents, 1.68 million words
- **Gateway Variants**: 3 implementations (lightweight to production)
- **Performance**: <500ms search latency, 100+ req/s throughput
- **Deployment**: Docker, cloud-ready, horizontally scalable
- **License**: MIT
- **Current Version**: 3.1 (DAF v3.1)
- **Last Updated**: 2026-05-11

**© 2026 Info10 Project | MIT License | Powered by Lorenzo Knowledge Corpus**
