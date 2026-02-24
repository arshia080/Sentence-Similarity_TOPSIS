# Sentence Similarity Model Evaluation using TOPSIS

## Objective
This project evaluates and ranks pre-trained **Sentence Similarity models** using the **TOPSIS (Technique for Order Preference by Similarity to Ideal Solution)** method.

The goal is to compare models based on performance, efficiency, and popularity — without training them.

---

## Models Evaluated
- all-MiniLM-L6-v2  
- all-mpnet-base-v2  
- paraphrase-MiniLM-L12-v2  
- distilbert-base-nli-stsb-mean-tokens  
- multi-qa-MiniLM-L6-cos-v1  

---

## Evaluation Criteria
- Accuracy (STS Score) → Benefit ↑  
- Downloads → Benefit ↑  
- Model Size (MB) → Cost ↓  
- Parameters (Millions) → Cost ↓  

---

## Project Structure
```
Sentence-Similarity_TOPSIS/
│
├── Sentence_Similarity_Topsis.ipynb   # Main notebook (implementation)
├── data_.csv                          # Decision matrix data
├── result.csv                         # Ranked results
└── README.md
```

---

## How to Run
1. Open `Sentence_Similarity_Topsis.ipynb`
2. Run all cells in order
3. View rankings in `result.csv`

---

## Result
According to TOPSIS ranking, out of the models evaluated, **all-MiniLM-L6-v2** achieved the highest score and is the best overall model.

---

## Tech Stack
Python, Pandas, NumPy, Matplotlib, Hugging Face API
