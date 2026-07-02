最新embedding模型排行榜：https://huggingface.co/spaces/mteb/leaderboard

**论文【2023/09】：C-Pack: Packed Resources For General Chinese Embeddings**
https://arxiv.org/html/2309.07597v5
解决痛点：早期的中文文本向量模型在通用语义检索、跨领域泛化上表现参弱。BGE v1.0 通过全套开源的“训练数据 + 训练代码 + 评测基准”刷新了 MTEB / C-MTEB 榜单。

**论文【2024/02】：M3-Embedding: Multi-Linguality, Multi-Functionality, Multi-Granularity Text Embeddings Through Self-Knowledge Distillation**
解决痛点：传统模型只能支持一种检索方式（如稠密向量），且支持的语言和文本长度有限。

**论文【2024/02】：BGE Landmark Embedding: A Chunking-Free Embedding Method For Retrieval Augmented Long-Context Large Language Models**
解决痛点：传统 RAG（检索增强生成）需要把长文档切成 300~500 字的小 Chunk（切片）。但这样会割裂上下文，导致检索到碎片。
