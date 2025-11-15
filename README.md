# Sathwika Mummidi
# 700776842

# NLP Text Processing Scripts

This repository contains two Python scripts demonstrating fundamental Natural Language Processing (NLP) techniques.

---

## Prerequisites

### Required Libraries
```bash
pip install nltk spacy
```

### Download Required Resources
```bash
# For NLTK
python -m nltk.downloader punkt stopwords averaged_perceptron_tagger wordnet

# For spaCy
python -m spacy download en_core_web_sm
```

---

## Script 1: Text Preprocessing Pipeline

**File:** `text_preprocessing.py`

### Description
Demonstrates a complete text preprocessing pipeline using NLTK including tokenization, stopword removal, lemmatization, and POS tagging.

### Features
1. **Tokenization** - Splits text into individual words
2. **Stopword Removal** - Filters out common words (the, is, in, etc.)
3. **Lemmatization** - Converts words to their base/dictionary form
4. **POS Tagging** - Identifies parts of speech (nouns, verbs, etc.)
5. **Filtering** - Retains only nouns and verbs

### Input
```
"John enjoys playing football while Mary loves reading books in the library."
```

### Output
```
Result: ['John', 'enjoy', 'play', 'football', 'Mary', 'love', 'reading', 'book', 'library']
```

### Usage
```bash
python text_preprocessing.py
```

---

## Script 2: Named Entity Recognition & Pronoun Ambiguity Detection

**File:** `ner_ambiguity.py`

### Description
Uses spaCy to perform Named Entity Recognition and detect potential pronoun ambiguities in text.

### Features
1. **Named Entity Recognition (NER)** - Identifies and classifies entities (persons, organizations, locations, products)
2. **Pronoun Ambiguity Detection** - Warns when ambiguous pronouns are found

### Input
```
"Chris met Alex at Apple headquarters in California. He told him about the new iPhone launch."
```

### Output
```
Chris - PERSON
Alex - PERSON
Apple - ORG
California - GPE
iPhone - PRODUCT
Warning: Possible pronoun ambiguity detected!
```

### Entity Types
- **PERSON** - People's names
- **ORG** - Organizations/companies
- **GPE** - Geopolitical entities (countries, cities, states)
- **PRODUCT** - Product names

### Usage
```bash
python ner_ambiguity.py
```

---

## Key NLP Concepts Demonstrated

| Concept | Script | Description |
|---------|--------|-------------|
| Tokenization | 1 | Breaking text into words |
| Stopword Removal | 1 | Removing non-essential words |
| Lemmatization | 1 | Converting to root form |
| POS Tagging | 1 | Identifying word types |
| Named Entity Recognition | 2 | Identifying entities in text |
| Ambiguity Detection | 2 | Finding unclear pronoun references |

---

## Quick Start

```bash
# Clone or download the scripts

# Install dependencies
pip install nltk spacy
python -m nltk.downloader punkt stopwords averaged_perceptron_tagger wordnet
python -m spacy download en_core_web_sm

# Run Script 1
python text_preprocessing.py

# Run Script 2
python ner_ambiguity.py
```

---

## Libraries Used

- **NLTK** (Natural Language Toolkit) - Comprehensive NLP library
- **spaCy** - Industrial-strength NLP library with pre-trained models

---

## Learning Objectives

These scripts demonstrate:
- Fundamental NLP preprocessing techniques
- Text cleaning and normalization
- Entity extraction from unstructured text
- Identification of language ambiguities
- Practical application of NLP pipelines

---

## References

Based on concepts from Introduction to NLP course covering:
- Lexical Analysis
- Syntactic Analysis
- Semantic Analysis
- Named Entity Tagging
- Challenges in NLP (Ambiguity)

---

## Notes

- Script 1 requires first-time download of NLTK data
- Script 2 requires spaCy language model (~12MB)
- Both scripts use English language resources
- Pronoun ambiguity detection checks for: "he", "she", "they"

---

## Potential Extensions

1. Add sentiment analysis
2. Implement dependency parsing
3. Add co-reference resolution
4. Support multiple languages
5. Create interactive web interface
