# Hi, I'm Kenny

**AI / ML engineer · LLM systems & applied ML** · Tangerang, Indonesia

I build machine learning and LLM systems, from the training loop to the server that keeps them running. I'm a computer science student at Universitas Multimedia Nusantara, and I like the unglamorous parts of ML: cleaning the data, fighting the training run, and getting a model to behave on a real server instead of a demo notebook.

Open to AI and ML engineer roles, internships, and research collaborations.

[Portfolio](https://kennyvws-dev.vercel.app) · [LinkedIn](https://www.linkedin.com/in/kenny-sembiring-5a5623309/) · [X](https://x.com/kenny_sembiring)

## Featured projects

| Project | What it does | Stack |
| --- | --- | --- |
| [Semi-Supervised PPE Detection](https://github.com/KennyUMN/ppe-compliance-ssl-yolov9) | Finds missing helmets and vests on construction sites, trained with hand labels on only 20% of the images. Pseudo-labeling lifts mAP@50 from 0.493 to 0.621 on the same labels (repo ablation, best epoch). Team course project. | YOLOv9, PyTorch, OpenCV |
| [FinRAG-ID](https://github.com/KennyUMN/finrag-id) | Cited answers from Indonesian annual reports and prospectuses. Sastrawi BM25 + BGE-M3 hybrid retrieval over Qdrant, local-first with Ollama, evaluated with RAGAS. | LlamaIndex, Qdrant, Ollama, Docker Compose |
| [LeadAttnResNet](https://github.com/KennyUMN/lead-attn-ecg) | A 163k-parameter 12-lead ECG classifier that shows which leads it read together. 0.9721 macro-AUROC on the PTB-XL strat_fold 10 test set. | PyTorch, self-attention |
| [memory-core](https://github.com/KennyUMN/memory-core) | One long-term memory shared by every AI coding agent I use, over MCP or REST. SQLite FTS5 and dense embeddings fused by reciprocal rank fusion. | Python, FastAPI, MCP |
| [PharmaGNN](https://github.com/KennyUMN/molecular-gnn-ddi) | Predicts drug-drug interactions from molecular graphs (GATv2 with cross-drug attention), then adjusts the risk to the patient. Team course project, in progress. | PyTorch, RDKit, ONNX Runtime |
| [Pickup](https://github.com/KennyUMN/Pickup) | Move a coding-agent chat to another agent when the first one hits its limit. A fork of Universal Resume by Ali Sharjeel; my part is the native session copies and cross-agent sync fixes. | Python, TypeScript |

## Toolbox

- **Languages:** Python, TypeScript, C++, SQL, Bash
- **ML / deep learning:** PyTorch, YOLOv9, scikit-learn, OpenCV, Pandas, NumPy
- **LLM / applied AI:** Hugging Face, LangChain, LlamaIndex, Ollama, MCP, FastAPI, RAGAS
- **Infra / MLOps:** Docker, Linux, GitHub Actions, Weights & Biases, PostgreSQL, Qdrant
