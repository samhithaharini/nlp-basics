#  NLP Basics — Regex, spaCy, Stemming & Lemmatization

A hands-on practice repository covering the foundational building blocks of Natural Language Processing (NLP). This repo includes practical implementations of Regular Expressions, spaCy pipeline usage, Stemming, and Lemmatization — the essential preprocessing techniques used in every real-world NLP project.

---

##  Topics Covered

| Topic | Description |
|---|---|
|  Regular Expressions (Regex) | Pattern matching and text extraction |
|  spaCy | Industrial-strength NLP pipeline |
|  Stemming | Rule-based word root reduction |
|  Lemmatization | Dictionary-based word normalization |

---

##  Regular Expressions (Regex)

### What is Regex?
Regular Expressions are a sequence of characters that define a **search pattern**. They operate directly on raw text strings without any language understanding — purely pattern-based matching using a formal syntax.

Regex is part of Python's built-in `re` module and requires no ML or linguistic knowledge. It treats text as a stream of characters and finds matches based on rules you define.

### Core Concepts
- **Literals** — match exact characters (`cat` matches "cat")
- **Metacharacters** — special symbols like `.` `*` `+` `?` `^` `$`
- **Character classes** — `[a-z]`, `[0-9]`, `\d`, `\w`, `\s`
- **Groups & Capturing** — `()` to extract specific parts
- **Quantifiers** — `{2,5}` to match a range of repetitions
- **Anchors** — `^` (start of line), `$` (end of line)

### Real-World Applications
- **Form validation** — validating email addresses, phone numbers, PIN codes, Aadhaar numbers
- **Data extraction** — scraping dates, prices, product codes from unstructured documents
- **Log parsing** — extracting error codes and timestamps from server logs
- **Search & Replace** — cleaning datasets by removing special characters or HTML tags
- **Tokenization** — splitting text into words/sentences using custom delimiters
- **Censorship** — detecting and masking profanity or sensitive patterns

---

##  spaCy

### What is spaCy?
spaCy is an open-source, **industrial-strength NLP library** built for production use. Unlike NLTK (which is research-oriented), spaCy is designed to be fast, accurate, and easy to integrate into real systems.

It processes text through a **pipeline of components** — each component adds linguistic annotations to the document. Under the hood, spaCy uses pre-trained statistical models and neural networks to understand language structure.

### How the spaCy Pipeline Works
```
Raw Text
   ↓
Tokenizer      → splits text into tokens (words, punctuation)
   ↓
Tagger         → assigns Part-of-Speech tags (noun, verb, adj...)
   ↓
Dependency     → finds grammatical relationships between words
Parser
   ↓
NER            → identifies Named Entities (person, place, org...)
   ↓
Doc Object     → fully annotated document you can query
```

### Key Features
- **Tokenization** — splitting text intelligently (handles contractions, punctuation)
- **POS Tagging** — labeling each word as noun, verb, adjective, etc.
- **Named Entity Recognition (NER)** — detecting names, dates, organizations, locations
- **Dependency Parsing** — understanding sentence grammar structure
- **Word Vectors** — semantic similarity between words and documents
- **Rule-based Matching** — `Matcher` and `PhraseMatcher` for pattern-based extraction

### Real-World Applications
- **Resume parsing** — extracting name, skills, education, experience automatically
- **Chatbots** — understanding user intent and extracting key entities from messages
- **News analysis** — identifying people, organizations, and places mentioned in articles
- **Medical NLP** — extracting drug names, symptoms, diagnoses from clinical notes
- **E-commerce** — extracting product names, brands, prices from customer reviews
- **Legal documents** — identifying parties, dates, and clauses in contracts

---

##  Stemming

### What is Stemming?
Stemming is a **rule-based text normalization technique** that reduces words to their root form by mechanically chopping off suffixes (and sometimes prefixes). It does NOT use a dictionary — it simply applies fixed rules regardless of whether the result is a real word.

Stemming is fast but crude. It often produces non-words (called "stems") that are not linguistically valid but are sufficient for many NLP tasks.

### How it Works
Popular algorithms: **Porter Stemmer**, **Snowball Stemmer**, **Lancaster Stemmer**

```
"running"    →  "run"
"studies"    →  "studi"       ← not a real word!
"happiness"  →  "happi"       ← not a real word!
"connects"   →  "connect"
"connected"  →  "connect"
"connection" →  "connect"
"caring"     →  "car"         ← wrong! (over-stemming)
```

### Characteristics
-  **Very fast** — no dictionary lookup, just string manipulation
-  **Language-unaware** — produces non-words frequently
-  **Available in NLTK** — `PorterStemmer`, `SnowballStemmer`
-  Can cause **over-stemming** (different words → same stem) or **under-stemming** (same word → different stems)

### Real-World Applications
- **Search engines** — matching "running shoes" query with pages containing "run", "runs", "runner"
- **Information retrieval** — expanding search coverage with minimal computation cost
- **Spam filtering** — grouping word variants to detect spam patterns
- **Document clustering** — grouping similar documents where exact word form doesn't matter
- **Large-scale text processing** — when speed is critical and perfect accuracy isn't required

---

##  Lemmatization

### What is Lemmatization?
Lemmatization is a **linguistically informed normalization technique** that reduces words to their **dictionary base form** (called the "lemma"). Unlike stemming, it uses a vocabulary and morphological analysis to ensure the result is always a real, valid word.

Lemmatization considers the **context and part-of-speech** of a word to return the correct base form.

### How it Works
```
"running"    →  "run"          (verb)
"studies"    →  "study"        (real word)
"happiness"  →  "happiness"    (already base form)
"better"     →  "good"         (adjective context)
"caring"     →  "care"         (not "car" like stemming!)
"was"        →  "be"           (verb)
"mice"       →  "mouse"        (noun)
```

### Characteristics
-  **Slower than stemming** — requires dictionary and POS context
-  **Always produces real words** — linguistically valid output
-  **Available in spaCy and NLTK** (`WordNetLemmatizer`)
-  **Context-aware** — "meeting" as noun → "meeting", as verb → "meet"

### Real-World Applications
- **Chatbots & Virtual Assistants** — understanding "I want to book a flight" and "I booked a flight" as the same intent
- **Sentiment Analysis** — accurately analyzing "the movie was better than expected" by normalizing "better" → "good"
- **Question Answering systems** — matching questions with answers despite different word forms
- **Text summarization** — reducing vocabulary size for more accurate frequency analysis
- **Machine Translation** — preprocessing source text for cleaner translation
- **Academic NLP research** — wherever linguistic accuracy matters over raw speed

---

##  Stemming vs Lemmatization — Key Differences

| Feature | Stemming | Lemmatization |
|---|---|---|
| **Approach** | Rule-based suffix chopping | Dictionary + morphological analysis |
| **Output** | May not be a real word | Always a valid dictionary word |
| **Speed** |  Very fast |  Slower |
| **Accuracy** | Lower | Higher |
| **Context-aware** | No |  Yes (uses POS) |
| **Language knowledge needed** | None | Requires vocabulary/grammar |
| **Library** | NLTK (`PorterStemmer`) | spaCy, NLTK (`WordNetLemmatizer`) |
| **Best for** | Search engines, large-scale IR | Chatbots, sentiment analysis, QA |
| **"studies" example** | "studi"  | "study"  |
| **"better" example** | "better" | "good"  |

---

##  Regex vs spaCy — Key Differences

| Feature | Regex | spaCy |
|---|---|---|
| **Approach** | Pattern matching on characters | Linguistic NLP pipeline |
| **Language understanding** |  None — purely syntactic |  Full — semantic + grammatical |
| **Speed** |  Extremely fast | Moderate (model loading) |
| **Flexibility** | High for structured patterns | High for linguistic tasks |
| **Best for** | Emails, phone numbers, codes | Entities, grammar, intent |
| **Handles ambiguity** |  No | Yes |
| **Example task** | Extract all dates from a document | Find all people mentioned in text |

---

## When to Use What?

```
Need to extract structured patterns (emails, dates, IDs)?
→ Use REGEX

Need to understand language meaning, entities, grammar?
→ Use spaCy

Need fast word normalization for search/information retrieval?
→ Use STEMMING

Need accurate word normalization for AI/ML models?
→ Use LEMMATIZATION
```

---



## 📌 Key Takeaway

> All four techniques — Regex, spaCy, Stemming, and Lemmatization — are **preprocessing tools**. In a real NLP pipeline, they are often used **together**: Regex to clean raw text, spaCy to parse it linguistically, and Lemmatization to normalize tokens before feeding them into an ML model.

---

