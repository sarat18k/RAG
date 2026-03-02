
  # Medical Chatbot - RAG Application

A Retrieval-Augmented Generation (RAG) chatbot application designed to answer medical questions by leveraging a vector database of medical documents. Built with LangChain, FAISS, and Streamlit.

## Features

-  **PDF Document Processing**: Loads and processes medical PDFs from a local directory
-  **Vector Embeddings**: Uses HuggingFace embeddings to convert documents into searchable vectors
-  **FAISS Vector Store**: Efficient similarity search using Facebook's FAISS library
-  **Multiple LLM Support**: Integrates with both Groq and HuggingFace language models
-  **Interactive Chat UI**: Streamlit-based web interface for real-time conversations
-  **Context-Aware Responses**: Retrieves relevant documents for accurate, grounded answers

## Architecture

The application follows a typical RAG pipeline:

1. **Document Loading** (\create_memory_for_llm.py\): Extracts text from PDFs
2. **Text Chunking**: Splits documents into manageable chunks with overlap
3. **Embedding Generation**: Converts chunks into vector embeddings
4. **Vector Storage**: Stores embeddings in FAISS for fast retrieval
5. **Chat Interface** (\medibot.py\): Retrieves relevant context and generates responses with an LLM

## Project Structure

\\\
medical-chatbot/
 medibot.py                      # Main Streamlit chatbot application
 create_memory_for_llm.py        # PDF processing and vectorstore creation
 connect_memory_with_llm.py      # Helper functions for LLM connection
 requirements.txt                # Python dependencies
 data/                           # Directory for medical PDF documents
 vectorstore/db_faiss/          # FAISS vectorstore (generated after processing)
     index.faiss                # FAISS index file
\\\

## Installation

### Prerequisites

- Python 3.9+
- pip or Pipenv package manager

### Setup with pip

\\\ash
# Clone the repository
git clone <repository-url>
cd medical-chatbot

# Create a virtual environment (optional but recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
\\\

### Setup with Pipenv

\\\ash
# Install Pipenv if not already installed
pip install pipenv

# Install dependencies
pipenv install langchain langchain_community langchain_huggingface faiss-cpu pypdf
pipenv install huggingface_hub
pipenv install streamlit
pipenv install groq

# Activate the environment
pipenv shell
\\\

## Configuration

### Environment Variables

Create a \.env\ file in the project root with the following variables:

\\\ash
# For HuggingFace models
HUGGINGFACE_API_TOKEN=your_hf_token_here

# For Groq API (alternative LLM)
GROQ_API_KEY=your_groq_api_key
\\\

### Data Setup

1. Place your medical PDF documents in the \data/\ directory
2. Run the document processing script to create the vectorstore:

\\\ash
python create_memory_for_llm.py
\\\

This will:
- Load all PDFs from \data/\ directory
- Split them into chunks (500 chars with 50-char overlap)
- Generate embeddings using \sentence-transformers/all-MiniLM-L6-v2\
- Save the FAISS vectorstore to \ectorstore/db_faiss/\

## Usage

Once the vectorstore is created, launch the chatbot:

\\\ash
streamlit run medibot.py
\\\

The application will open in your default browser at \http://localhost:8501\. Start asking medical questions and the chatbot will retrieve relevant documents and provide informed answers.

## Key Dependencies

| Package | Purpose |
|---------|---------|
| \langchain\ | LLM orchestration framework |
| \langchain-community\ | Additional LangChain integrations |
| \langchain-huggingface\ | HuggingFace embedding & LLM support |
| \aiss-cpu\ | Vector similarity search library |
| \pypdf\ | PDF document loading |
| \streamlit\ | Web UI framework |
| \langchain-groq\ | Groq LLM integration |

## How It Works

### Vector Store Creation Flow

\\\
PDFs  PyPDFLoader  Text Chunks  HuggingFace Embeddings  FAISS Index
\\\

### Query Processing Flow

\\\
User Question  Embedding  FAISS Retrieval  Context Assembly  LLM Inference  Response
\\\

## Customization

### Change Embedding Model

Edit \create_memory_for_llm.py\ or \medibot.py\:

\\\python
embedding_model = HuggingFaceEmbeddings(model_name="your-model-name")
\\\

### Change LLM Model

Edit \medibot.py\:

\\\python
# Using Groq (fast inference)
llm = ChatGroq(model="mixtral-8x7b-32768", temperature=0.5)

# Or using HuggingFace Endpoint
llm = HuggingFaceEndpoint(repo_id="mistralai/Mistral-7B-Instruct-v0.2")
\\\

### Adjust Chunking Strategy

Edit \create_memory_for_llm.py\:

\\\python
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,      # Increase for longer context
    chunk_overlap=100     # Increase for more continuity
)
\\\

## Performance Tips

- **First Run**: Initial embedding generation may take several minutes depending on PDF size
- **Memory**: FAISS vectorstore size depends on document volume; typically modest for medical datasets
- **Speed**: Groq API offers faster inference compared to HuggingFace free tier

## Troubleshooting

**Issue**: \Embedding model not found\
- Solution: Ensure you have internet connection to download the HuggingFace model on first run

**Issue**: \FAISS index not found\
- Solution: Run \python create_memory_for_llm.py\ to generate the vectorstore

**Issue**: Poor response quality
- Solutions:
  - Add more relevant medical documents to \data/\
  - Adjust chunk size and overlap in \create_memory_for_llm.py\
  - Change the LLM model in \medibot.py\

## Future Enhancements

- [ ] Support for multiple document formats (DOCX, TXT, HTML)
- [ ] Document metadata filtering
- [ ] Multi-turn conversation memory
- [ ] User authentication and chat history
- [ ] Citation tracking for source documents
- [ ] Fine-tuned embeddings for medical terminology
- [ ] API endpoint deployment

## License

This project is open source and available under the MIT License.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Support

For issues, questions, or suggestions, please open an issue in the repository.

---

**Note**: This chatbot is a demonstration tool. For actual medical advice, please consult qualified healthcare professionals.





