# NLP Sentiment Analysis with DistilBERT

Project 09: Moving from Computer Vision to Natural Language Processing using Transformer architectures.

## 🚀 The Breakthrough
In this phase, I fine-tuned a **DistilBERT** model on the IMDb movie review dataset. Even with a restricted subset of 2,000 samples, the model achieved **90.4% accuracy** in just one epoch.

## 🛠️ Tech Stack
- **Model:** DistilBERT (Base Uncased)
- **Library:** Hugging Face `transformers` & `datasets`
- **Hardware:** Accelerated by **NVIDIA RTX 5060 (100W TGP)**
- **Optimization:** Fine-tuning via the `Trainer` API with `AdamW` optimizer.

## 🧠 Key Learnings
- **Tokenization:** How text is converted into numerical IDs that a GPU can process.
- **Attention Mechanism:** How Transformers "focus" on specific words (like negations) to understand context.
- **Transfer Learning:** Adapting a general-purpose language model for a specific classification task.