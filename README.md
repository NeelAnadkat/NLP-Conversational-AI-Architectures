# Intelligent Chatbot: Seq2Seq vs. Transformers

## 🤖 Project Overview
Built and benchmarked three distinct neural architectures for Natural Language Processing (NLP) to determine the most effective model for conversational fluency and context retention.

## 📈 Benchmarking Results
| Model Architecture | BLEU Score | Perplexity |
| :--- | :---: | :---: |
| **Transformer (Winner)** | **0.72** | **21.4** |
| Seq2Seq + Beam Search | 0.59 | 32.8 |
| Seq2Seq + Attention | 0.46 | 45.2 |

## 🛠️ Key Features
- **Data Pipeline:** Custom-built dataset of 300+ conversation pairs with Unicode normalization and tokenization.
- **Advanced Decoding:** Implemented Beam Search to improve response variety.
- **Modern AI:** Developed a Transformer model using Self-Attention and Positional Encoding.
- **Evaluation:** Quantitative analysis using BLEU and Perplexity metrics.
