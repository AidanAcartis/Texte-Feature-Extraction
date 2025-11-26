# ✅ 2. Explorations de données à faire (EDA)

Même si c’est un dataset texte, on peut faire **beaucoup d’analyses utiles** avant de commencer.

Voici les explorations les plus importantes.

---

# 🔍 **EDA 1 — Nombre de documents par catégorie**

Objectif : vérifier s’il y a un déséquilibre (imbalance).

```python
import numpy as np
import matplotlib.pyplot as plt

# Compter le nombre d'articles par catégorie
counts = np.bincount(labels)

plt.figure(figsize=(12,6))
plt.bar(label_names, counts)
plt.xticks(rotation=90)
plt.title("Nombre de documents par catégorie")
plt.show()
```

📌 *Intérêt : savoir si certaines classes sont sur-représentées.*

---

# 🔍 **EDA 2 — Longueur des textes (nombre de mots)**

Objectif : voir si certains textes sont trop courts ou trop longs.

```python
lengths = [len(t.split()) for t in texts]

plt.hist(lengths, bins=50)
plt.title("Distribution des longueurs de documents")
plt.xlabel("Nombre de mots")
plt.ylabel("Fréquence")
plt.show()
```

📌 Utile pour détecter les outliers (textes vides, extrêmement longs…).

---

# 🔍 **EDA 3 — Visualiser des exemples**

Toujours lire quelques textes !

```python
for i in range(3):
    print("==== CATÉGORIE :", label_names[labels[i]], "====")
    print(texts[i][:500], "...\n")
```

📌 *Permet de comprendre la nature des données, ce qui est essentiel avant tout NLP.*

---

# 🔍 **EDA 4 — Checker les mots les plus fréquents (Bag-of-Words brut)**

Pour comprendre le vocabulaire dominant.

```python
from sklearn.feature_extraction.text import CountVectorizer

vectorizer = CountVectorizer(stop_words='english')
X_bow = vectorizer.fit_transform(texts)

# Fréquence totale des mots
sum_words = X_bow.sum(axis=0).A1
vocab = vectorizer.get_feature_names_out()

# Top 20 mots
top_indices = sum_words.argsort()[-20:][::-1]
for i in top_indices:
    print(vocab[i], ":", sum_words[i])
```

📌 *Utile pour repérer du bruit (ex : mots inutiles, spam, bruit technique).*

---

# 🔍 **EDA 5 — Distribution TF-IDF**

Pour vérifier comment la pondération change la représentation.

```python
from sklearn.feature_extraction.text import TfidfVectorizer

tfidf = TfidfVectorizer(stop_words='english')
X_tfidf = tfidf.fit_transform(texts)

print("Forme TF-IDF :", X_tfidf.shape)
print("Densité :", X_tfidf.nnz / (X_tfidf.shape[0] * X_tfidf.shape[1]))
```

📌 *TF-IDF donne des matrices très creuses (sparse) → normal en NLP.*

---

# 🔍 **EDA 6 — Visualisation 2D via PCA ou t-SNE**

Pour voir si les catégories se séparent naturellement.

**ATTENTION** : avant de faire une PCA/TSNE, réduire le vocabulaire :

```python
from sklearn.decomposition import TruncatedSVD
from sklearn.manifold import TSNE

svd = TruncatedSVD(n_components=50)
X_reduced = svd.fit_transform(X_tfidf)

X_2d = TSNE(n_components=2).fit_transform(X_reduced)

plt.scatter(X_2d[:,0], X_2d[:,1], c=labels, cmap='tab20')
plt.title("TSNE of 20 Newsgroups")
plt.show()
```

📌 *Très utile pour voir la structure du dataset.*

---

# 🎯 Résumé : ce que TU dois absolument faire en EDA (recommandé)

✔ Charger dataset
✔ Compter documents par catégorie
✔ Vérifier longueur des textes
✔ Visualiser quelques exemples
✔ Voir top mots BOW
✔ Visualiser TF-IDF shape/densité
✔ (Optionnel) Visualisation 2D TSNE/PCA

---
