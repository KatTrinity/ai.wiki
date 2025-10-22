## Core math & arrays

* `numpy` — n-dim arrays & linear algebra backbone
* `scipy` — scientific routines (optimize, signal, stats)
* `jax` — NumPy-on-accelerators + autodiff & JIT

## Classic ML

* `scikit-learn` — preprocessing, models, pipelines
* `xgboost` / `lightgbm` / `catboost` — gradient boosting for tabular

## Deep learning frameworks

* `torch` (PyTorch) — mainstream DL framework
* `tensorflow` / `keras` — DL framework + high-level API
* `flax` — JAX-based neural nets (Hugging Face friendly)

## LLM model hubs & training helpers

* `transformers` — model zoo (LLMs/CV/ASR) + pipelines
* `datasets` — load/stream datasets (HF Hub)
* `accelerate` — multi-GPU/TPU training launcher
* `trl` — RLHF/DPO/ORPO finetuning utilities
* `peft` — LoRA/QLoRA parameter-efficient finetuning
* `deepspeed` — large-model training optimizations
* `bitsandbytes` — 8/4-bit quantization & optimizers
* `xformers` / `flash-attn` — fast attention kernels

## Inference runtimes & optimization

* `vllm` — high-throughput LLM serving (PagedAttention)
* `llama-cpp-python` — GGUF/CPU/GPU local inference
* `auto-gptq` / `exllamav2` — GPTQ & fast inference for quantized models
* `onnx` / `onnxruntime` — portable model format + fast runtime
* `openvino` — CPU/GPU/NPU inference (Intel)
* `tensorrt` — NVIDIA inference optimizer/runtime
* `optimum` — HF optimizations across backends (ORT/Neural-Compressor/TensorRT)

## Tokenization & text processing

* `tokenizers` — fast Rust tokenizers (BPE/WordPiece/Unigram)
* `tiktoken` — OpenAI-compatible tokenization
* `sentencepiece` — Google tokenizer/trainer
* `sacremoses` — text normalization (Moses)

## Prompting, agents, orchestration (RAG-friendly)

* `langchain` — chains, tools, agents
* `llama-index` — data connectors + indexes for RAG
* `haystack` — pipelines for search/RAG/Q&A
* `guidance` — templated prompting with control flow
* `dspy` — programmatic prompting/optimization
* `instructor` / `pydantic-ai` — structured outputs to Pydantic models
* `outlines` — constrained decoding (regex/grammar)

## Vector search / ANN indexes

* `faiss-cpu` / `faiss-gpu` — Facebook ANN search
* `hnswlib` — small, fast HNSW ANN
* `annoy` — tree-based ANN (Spotify)
* `chromadb` — simple local vector DB
* `weaviate-client` / `qdrant-client` / `pymilvus` — vector DB clients
* `opensearch-py` / `elasticsearch` — hybrid BM25+vector

## Embeddings

* `sentence-transformers` — easy SOTA embedding models
* `InstructorEmbedding` — instruction-tuned embeddings
* `text-embeddings-inference` (client) — fast server for embedding models

## Evaluation & monitoring

* `evaluate` — metrics from HF (BLEU, ROUGE, etc.)
* `bert-score` / `bleurt` / `sacrebleu` / `rouge-score` — text metrics
* `perplexity` (calc scripts via `transformers`) — fluency metric
* `ragas` — RAG quality metrics
* `trulens` — eval & tracing for LLM apps
* `langfuse` — LLM telemetry & analytics client
* `evidently` — data/ML monitoring (drift, quality)
* `mlflow` / `wandb` — experiment tracking & model registry

## Data wrangling for ML

* `pandas` / `polars` — DataFrames
* `pyarrow` — Arrow/Parquet memory format
* `duckdb` — in-process analytical SQL (great for feature prep)

## Serving & apps

* `fastapi` — production APIs for inference
* `gradio` / `streamlit` — quick demo UIs
* `uvicorn` / `gunicorn` — ASGI/WSGI servers

## Multimodal (vision/audio/ASR)

* `opencv-python` / `Pillow` — image I/O & processing
* `torchvision` — CV models/transforms
* `diffusers` — diffusion models (Stable Diffusion)
* `librosa` — audio features
* `whisper` / `faster-whisper` — speech-to-text
* `huggingface_hub` — download models/datasets/artifacts

## Safety, guardrails, structured decoding

* `guardrails-ai` — schema & validation for LLM outputs
* `nemoguardrails` — RAG/policy guardrails
* `outlines` — grammar-constrained generation (listed above)
* `jsonschema` — validate structured outputs

---

### Handy “starter stacks”

* **Local LLM (CPU/GPU):** `llama-cpp-python` + `sentence-transformers` + `chromadb` + `langchain`/`llama-index`
* **Fine-tuning LoRA:** `transformers` + `peft` + `trl` + `bitsandbytes` + `accelerate` + `wandb`
* **High-throughput serving:** `vllm` + `fastapi` + `onnxruntime`/`optimum` (optional) + `langfuse`
* **RAG pipeline:** `datasets` + `faiss`/`qdrant-client` + `sentence-transformers` + `haystack`/`langchain` + `ragas`


