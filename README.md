# GPT Language Model (From Scratch in PyTorch)

This repository contains a **from-scratch implementation** of a GPT-style language model in PyTorch.  
It does **not** use Hugging Face or other pre-built model libraries — instead, all key components (multi-head self-attention, feed-forward layers, transformer blocks, positional embeddings) are built manually for learning and experimentation.

---

## 🚀 Features

- **Custom Implementation of Transformer Blocks**:
  - Scaled Dot-Product Self-Attention (`Head` class)
  - Multi-Head Attention (`MultiHeadAttention` class)
  - Position-wise Feed Forward Networks (`FeedForward` class)
  - Residual connections and Layer Normalization (`Block` class)
- **Learnable Token & Position Embeddings**
- **Causal Masking** for autoregressive text generation
- **Text Generation** with multinomial sampling
- **No External Model Dependencies** — Pure PyTorch
- **Configurable Hyperparameters** (embedding size, number of heads, layers, block size, dropout, etc.)

---

**Credits:- Andrej Karpathy**
