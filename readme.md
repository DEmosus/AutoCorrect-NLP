# 📘 Spell Correction using Edit Distance & Probabilistic Language Model

## 📖 Overview

This project implements a **basic spell correction system** using:

- A corpus-based **language model**
- **Edit distance** for generating candidate words
- **Probability ranking** to select the most likely correction

The system is inspired by classical Natural Language Processing (NLP) techniques where the goal is to find the most probable correction for a misspelled word.

---

## 🎯 Objective

Given a potentially misspelled word, the system:

1. Generates possible candidate corrections using edit operations
2. Filters candidates based on a known vocabulary
3. Ranks candidates using word probabilities
4. Returns the most likely corrections

---

## 🧠 Core Idea

The correction is computed as:

$$
\hat{w} = \arg\max_{w \in C} P(w)
$$

Where:

- $( C )$ = set of candidate words
- $( P(w) )$ = probability of word $( w )$ in the corpus

---

## ⚙️ How It Works

### 1. Build Vocabulary

- Load a text corpus (`shakespeare.txt`)
- Convert text to lowercase
- Extract words using regex
- Create a **set of unique words**

---

### 2. Compute Word Frequencies

- Count occurrences of each word using `Counter`

---

### 3. Compute Word Probabilities

$$
P(w) = \frac{\text{Count}(w)}{\text{Total Words}}
$$

- Higher frequency → higher probability → more likely correction

---

### 4. Generate Candidate Words

Using **edit distance operations**:

- **Delete**: remove one character
- **Insert**: add one character
- **Replace**: substitute a character
- **Switch**: swap adjacent characters

Two levels are considered:

- **Edit distance = 1**
- **Edit distance = 2** (if no match found in distance 1)

---

### 5. Select Best Correction

Priority order:

1. Exact match
2. Words with 1 edit distance
3. Words with 2 edit distance

Then rank by probability and return top-n results.

---

## 🚀 Example

```python
get_corrections("dys", probs, vocab, 2)
```

## Output

`[('days', 0.000410), ('dye', 0.000019)]`

## 📊 Minimum Edit Distance

The project includes a dynamic programming implementation to compute the minimum number of edits required to transform one word into another.

### Recurrence Relation

$$
D[i,j] =
\min
\begin{cases}
D[i-1, j] + \text{delete} \\
D[i, j-1] + \text{insert} \\
D[i-1, j-1] + \text{replace}
\end{cases}
$$

## 📂 Project Structure

```text
├── shakespeare.txt        # Corpus dataset
├── Auto_Correct.ipynb         # Main implementation
├── README.md              # Project documentation
```

## 🧩 Applications

- Spell checking systems
- Search query correction
- Text preprocessing in NLP pipelines
- Autocomplete systems

---

## ⚠️ Limitations

- Depends heavily on the corpus (e.g., Shakespeare language bias)
- Cannot handle context (only single-word correction)
- Computational cost increases significantly for edit distance = 2

---

## ✅ Key Takeaways

- Spell correction can be framed as a probabilistic problem
- Edit distance defines the candidate space
- Word frequency drives correction accuracy
- Efficient filtering is essential for scalability
