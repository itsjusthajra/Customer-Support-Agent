# customer-support-chatbot
AI support agent trained on 27K real customer interactions, powered by Groq (Llama 3.1), LangChain, and FAISS. Deployed on Hugging Face Spaces.
Built this to explore how RAG works on structured Q&A data and how few-shot retrieval improves LLM responses in a real-world support scenario.

---

## 🔗 Live Demo

👉 [Try it on Hugging Face Spaces](https://huggingface.co/spaces/itsjusthajra/customer-support-agent)

---

## How it works

1. All 27K support interactions are embedded using `all-MiniLM-L6-v2` and stored in a FAISS index
2. When you send a message, it's matched against the index to find the most similar past cases
3. The top 4 matches are passed as context to Groq's Llama 3.1 along with the detected intent and category
4. The model generates a warm, professional response grounded in real examples

So it doesn't make things up, it reasons from actual resolved support cases.

---

## Stack

- **LangChain** : retrieval pipeline and prompt management
- **FAISS** : vector similarity search over 27K examples
- **HuggingFace Embeddings** : `all-MiniLM-L6-v2`
- **Groq (Llama 3.1 8B)** : LLM for response generation
- **Gradio** : chat UI
- **Dataset** : [Bitext 27K Customer Support](https://huggingface.co/datasets/bitext/Bitext-customer-support-llm-chatbot-training-dataset)

---

## Run locally

```bash
git clone https://github.com/itsjusthajra/Customer-Support-Agent
cd Customer-Support-Agent
pip install -r requirements.txt
```
- Get a free Groq API key at [console.groq.com](https://console.groq.com)
- Enter it in the notebook when prompted
