# VertexAI RAG Implementation

A comprehensive implementation of Retrieval-Augmented Generation (RAG) using Google Cloud's VertexAI platform. This Jupyter notebook demonstrates how to build a RAG system that combines document retrieval with generative AI for accurate, context-aware responses.

## 🚀 Features

- **RAG Architecture**: Complete implementation of retrieval-augmented generation
- **VertexAI Integration**: Leverages Google Cloud's managed AI services
- **Document Processing**: PDF parsing and text extraction
- **Vector Embeddings**: Efficient document embedding and storage
- **Semantic Search**: Context-aware document retrieval
- **Generative Responses**: AI-powered answer generation with citations
- **Scalable Design**: Production-ready architecture

## 🛠️ Tech Stack

- **Platform**: Google Cloud VertexAI
- **Language**: Python
- **Libraries**:
  - `google-cloud-aiplatform` - VertexAI SDK
  - `google-cloud-storage` - Cloud Storage integration
  - `pypdf2` - PDF document processing
- **Services**:
  - Vertex AI Embeddings
  - Vertex AI Generative Models
  - Cloud Storage

## 📋 Prerequisites

- Google Cloud Project with billing enabled
- VertexAI API enabled
- Cloud Storage bucket
- Python 3.8+
- Jupyter Notebook or Google Colab

## 🔧 Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/keshav-077/vertexai-rag-implementation.git
cd vertexai-rag-implementation
```

### Step 2: Google Cloud Configuration

1. **Create/Select GCP Project**
```bash
gcloud config set project YOUR_PROJECT_ID
```

2. **Enable Required APIs**
```bash
gcloud services enable aiplatform.googleapis.com
gcloud services enable storage.googleapis.com
```

3. **Create Cloud Storage Bucket**
```bash
gsutil mb -l us-central1 gs://your-bucket-name
```

4. **Authenticate**
```bash
gcloud auth application-default login
```

### Step 3: Install Dependencies

```bash
pip install pypdf2
pip install google-cloud-aiplatform
pip install google-cloud-storage
pip install numpy pandas
```

### Step 4: Open the Notebook

**Local Jupyter:**
```bash
jupyter notebook "RAG+on+VertexAI.ipynb"
```

**Google Colab:**
- Upload to Google Drive
- Open with Google Colab
- Run authentication cells

## 📓 Notebook Workflow

### 1. Environment Setup
- Import required libraries
- Configure GCP project and region
- Initialize VertexAI client

### 2. Document Processing
- Load PDF documents
- Extract and clean text
- Split into manageable chunks

### 3. Embedding Generation
- Generate embeddings using VertexAI
- Store embeddings for retrieval
- Create vector index

### 4. Retrieval System
- Implement semantic search
- Query embedding generation
- Top-k document retrieval

### 5. Generation Pipeline
- Combine retrieved context
- Prompt engineering
- Generate responses with citations

### 6. End-to-End RAG
- Complete question-answering system
- Context-aware responses
- Source attribution

## 🎯 Use Cases

- **Document Q&A**: Answer questions from large document collections
- **Knowledge Base**: Build intelligent knowledge management systems
- **Research Assistant**: Help researchers find relevant information
- **Customer Support**: Provide accurate answers from documentation
- **Legal/Medical**: Domain-specific information retrieval

## 🔍 How RAG Works

1. **Indexing Phase**:
   - Documents are split into chunks
   - Each chunk is converted to embeddings
   - Embeddings are stored in a vector database

2. **Retrieval Phase**:
   - User query is converted to embedding
   - Similar document chunks are retrieved
   - Top-k most relevant chunks are selected

3. **Generation Phase**:
   - Retrieved chunks provide context
   - LLM generates response using context
   - Response includes source citations

## 📊 Architecture

```
User Query
    ↓
Query Embedding
    ↓
Vector Search → Document Chunks
    ↓
Retrieved Context
    ↓
LLM (Gemini/PaLM) → Generated Response
    ↓
Answer with Citations
```

## ⚙️ Configuration

### Embedding Model
```python
embedding_model = "textembedding-gecko@003"
```

### Generative Model
```python
generative_model = "gemini-1.0-pro"
```

### Retrieval Parameters
```python
top_k = 5  # Number of documents to retrieve
similarity_threshold = 0.7  # Minimum similarity score
```

## 💰 Cost Considerations

- **Embeddings**: ~$0.0001 per 1K characters
- **Generation**: ~$0.0005 per 1K characters
- **Storage**: Standard Cloud Storage rates

Estimated cost for 1000 queries: $1-$5

## 🚀 Deployment Options

### Cloud Functions
Deploy as serverless function for API access

### Cloud Run
Containerized deployment for scalability

### Vertex AI Endpoints
Managed endpoint for production workloads

## 📈 Performance Optimization

- **Batch Processing**: Process multiple queries together
- **Caching**: Cache frequent queries and embeddings
- **Chunking Strategy**: Optimize chunk size for your use case
- **Hybrid Search**: Combine semantic and keyword search

## 📚 Resources

- [VertexAI RAG Documentation](https://cloud.google.com/vertex-ai/docs/generative-ai/model-reference/rag)
- [Embeddings API Guide](https://cloud.google.com/vertex-ai/docs/generative-ai/embeddings/get-text-embeddings)
- [RAG Best Practices](https://cloud.google.com/vertex-ai/docs/generative-ai/learn/retrieval-augmented-generation)
- [Vector Search on VertexAI](https://cloud.google.com/vertex-ai/docs/vector-search/overview)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License.

## 👤 Author

**Keshav**
- GitHub: [@keshav-077](https://github.com/keshav-077)

## 🙏 Acknowledgments

- Google Cloud VertexAI team
- RAG research community
- Open-source contributors

## 🐛 Troubleshooting

### Common Issues

**PDF Parsing Error:**
```bash
pip install --upgrade pypdf2
```

**Authentication Failed:**
```bash
gcloud auth application-default login
```

**Quota Exceeded:**
Request quota increase in GCP Console

**Embedding Dimension Mismatch:**
Ensure consistent embedding model across indexing and retrieval

---

⭐ Star this repository if you find it helpful!
