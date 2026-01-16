# ML Laterals Spider – Task Repository

### NLP – Dialogue Classification (Task 02)

**Objective:**  
Build a **Transformer-based multi-task model** to classify **dialogue acts** and **emotions** from the **DailyDialog dataset**.

#### Features
- Custom Transformer architecture built from scratch
- Multi-task learning (simultaneous act & emotion classification)
- Vocabulary management with special tokens
- Class imbalance handling using weighted loss
- Learning rate scheduling with warmup

#### Model Architecture
- Embedding Dimension: 256  
- Transformer Layers: 2  
- Attention Heads: 4  
- Vocabulary Size: 10,000 tokens  

#### Results
- Training F1 (Act): 67.53%
- Training F1 (Emotion): 69.36%
- Validation F1 (Act): 49.66%
- Validation F1 (Emotion): 27.42%

#### Technologies
PyTorch, Pandas, NumPy, Matplotlib

---
## Running the Projects

#### NLP Task
```bash
Google Colab notebook NLP/ML_Task02.ipynb
```
