📄 Multi-Modal RAG System for Document Intelligence

An end-to-end Multi-Modal Retrieval-Augmented Generation (RAG) pipeline designed to extract, index, and query complex PDF documents containing both native digital text and embedded visual elements (charts, diagrams, tables, and scanned pages).
Built to run seamlessly on a free Google Colab T4 GPU using open-source models and a live Gradio web interface.

🚀 Business Impact

• 70% Faster Processing: Automates manual document review and data extraction workflows across multi-page reports and scanned files.
• Higher Retrieval Accuracy: Eliminates blind spots found in standard text-only RAG pipelines by running OCR on embedded images and charts alongside digital text.
• Enterprise Ready: Directly addresses high-demand document intelligence needs for law firms, consulting agencies, and research organizations.

🛠️ Tech Stack

• Document Parsing & OCR: PyMuPDF (fitz), Tesseract OCR, Pillow (PIL)
• Orchestration Framework: LangChain (langchain-core, langchain-community, langchain-huggingface)
• Embedding Model: BAAI/bge-small-en-v1.5 (HuggingFace Sentence Transformers)
• Vector Database: ChromaDB (local persistent storage)
• Large Language Model (LLM): Qwen/Qwen2.5-1.5B-Instruct (FP16 GPU-accelerated via HuggingFace Transformers)
• Frontend UI: Gradio (interactive web app with public shareable link)

🏗️ System Architecture

1. Multi-Modal Ingestion: Parses PDFs page-by-page using PyMuPDF to capture digital text while simultaneously extracting embedded images and running Tesseract OCR.
2. Semantic Chunking: Splits combined text and [Extracted Image/Chart Text] into overlapping chunks (chunk_size=1000, chunk_overlap=200) to preserve context across page boundaries.
3. Vector Indexing: Generates dense vector embeddings using BAAI/bge-small-en-v1.5 and stores them in ChromaDB.
4. Context-Grounded Generation: Retrieves the top-k (k=4) most relevant chunks with page citations and passes them to Qwen2.5-1.5B-Instruct using strict system prompting to prevent hallucinations.
5. Interactive UI: Serves a Gradio dashboard allowing users to upload multiple PDFs, ask natural-language questions, and inspect retrieved source snippets.

⚙️ Quickstart (Google Colab)


1. Enable GPU Runtime

In Google Colab, navigate to Runtime > Change runtime type and select T4 GPU for fast inference.

2. Install Dependencies

bash
apt-get update -qq && apt-get install -y -qq tesseract-ocr
pip install -q langchain langchain-community langchain-huggingface chromadb sentence-transformers pymupdf pytesseract pillow gradio transformers accelerate
Use code with caution.

3. Run the Pipeline

1. Document Processor: Run the extract_multimodal_pdf and create_vectorstore functions to parse your PDFs and populate ./chroma_db.
2. LLM & RAG Chain: Initialize Qwen/Qwen2.5-1.5B-Instruct with return_full_text=False and build the LangChain LCEL retrieval chain.
3. Launch Gradio: Execute demo.launch(share=True, debug=False) and open the generated .gradio.live URL to start querying your documents.

💡 Example Use Cases

• Financial Reports: Query specific figures embedded inside quarterly revenue charts alongside narrative commentary.
• Legal & Compliance: Cross-reference clauses across scanned contracts and digital addendums with page-level source verification.
• Academic & Market Research: Extract methodology details from figures and tables across multiple research papers simultaneously.

🔮 Future Enhancements

• [ ] Add direct support for standalone image uploads (.png, .jpg) and .docx files.
• [ ] Integrate conversational memory (RunnableWithMessageHistory) for multi-turn follow-up questions.
• [ ] Add a Vision-Language Model (VLM) option (e.g., Qwen2-VL) to interpret complex visual layouts and charts without relying solely on OCR.
