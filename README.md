# **RLHF in Notebooks 🧠**

Ce projet est né d'une question simple : comment ChatGPT apprend-il à être "utile" et non juste à prédire des tokens ?  
La réponse courte, c'est le **RLHF — Reinforcement Learning from Human Feedback**. La réponse longue, c'est ce repo.

---

## **Ce que j'ai voulu faire**

Plutôt que de lire des papers en diagonale, j'ai voulu implémenter le pipeline **RLHF from scratch**, étape par étape, dans des notebooks.  
L'objectif était concret : prendre GPT-2 et le pousser à générer uniquement des phrases à sentiment positif, en suivant exactement le même principe que celui utilisé pour aligner les grands modèles.  
Pas de magie noire. Juste trois notebooks, un dataset de critiques de films, et beaucoup de débogage.

---

## **Le principe en deux phrases**

Le RLHF ne demande pas directement aux humains "est-ce que cette réponse est bonne ?" à chaque étape d'entraînement — ce serait trop lent.  
À la place, on entraîne d'abord un **modèle de récompense** qui apprend à imiter ce jugement humain, puis on s'en sert dans une boucle de reinforcement learning.

---

## **Le raccourci utilisé**

Au lieu de recruter des annotateurs, j'ai utilisé le dataset **stanfordnlp/sst2** — des critiques de films déjà labellisées positif/négatif.  
Les labels jouent le rôle du feedback humain. C'est une simplification assumée, mais elle préserve toute la mécanique qui compte.

---

## **Les trois notebooks**

### **1‑SFT.ipynb — Supervised Fine-Tuning**
On part de GPT-2 pré-entraîné et on le fine-tune sur SST-2.  
À ce stade, le modèle apprend juste le style des critiques de films — il ne sait pas encore qu'on veut du positif.  
C'est le point de départ, le **SFT model**.

### **2‑RM Training.ipynb — Reward Model**
On ajoute une tête scalaire à GPT-2 et on l'entraîne à prédire si une phrase est positive ou négative.  
Ce modèle devient notre **"juge"** — il va scorer toutes les générations pendant l'entraînement RL.

### **3‑RLHF.ipynb — PPO**
Le cœur du projet.  
Le SFT model génère des phrases, le reward model les note, et PPO ajuste les poids pour maximiser cette récompense.  
Après quelques itérations, GPT-2 génère majoritairement des phrases positives — sans jamais avoir été entraîné dessus explicitement.

---

## **Stack**

- Python, Jupyter  
- HuggingFace Transformers + TRL  
- Dataset : stanfordnlp/sst2  
- Modèle de base : GPT-2

---

**Fait dans le cadre d'un projet personnel pour comprendre les mécanismes internes des LLMs alignés.**
