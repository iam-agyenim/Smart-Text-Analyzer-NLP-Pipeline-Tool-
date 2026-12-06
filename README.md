# Smart Text Analyzer

A small command-line NLP exercise: type a paragraph, and `text_processor.py`
lowercases it, removes punctuation and stopwords, tokenises it with NLTK and
stems the words with the Porter stemmer.

**Status: unfinished, and it does not run yet** (see Known problems). The
work was done on 1 July 2026 in four small pull requests (stopwords, README,
corrections, then tokenising and stemming).

`TODO(you):` say what this was for (course, practice) and whether you plan
to finish it.

## What is in the repo

```
Text-Analyzer/
  main.py            downloads NLTK data, reads a paragraph, prints the result
  text_processor.py  process_text(): the cleaning steps
```

(The repo also contains a committed `venv/` folder and a `__pycache__`
file, which should not be in git.)

## What `process_text` is meant to return

| Key | Meant to be |
|---|---|
| `Cleaned text` | lowercase, only letters and spaces (`re.sub(r"[^a-z\s]", "", text)`) |
| `Filtered text` | the text without NLTK English stopwords |
| `Token` | NLTK word tokens |
| `Stemmed words` | Porter stems of the words |

## Run it

```bash
cd Text-Analyzer
python3 -m venv .venv && source .venv/bin/activate
pip install nltk
python main.py
```

## Known problems

Found by reading the code:

1. **Import typo:** `from nltk.tokenize import word_tonkenize` should be
   `word_tokenize`. Python raises an `ImportError` as soon as
   `process_text` is called, so nothing after it runs.
2. **`token = print(...)`:** `print` returns `None`, so `Token` is always
   `None`.
3. **Stopwords are removed from the original text**, not from
   `cleaned_text`, so punctuation is still attached ("world." is not
   matched as "world").
4. **Stemming loops over characters:** `for word in stopped_words` walks
   through a string one letter at a time, and `stem` keeps only the last
   one, so `Stemmed words` is a single letter.

## Planned

- Regex extraction of emails, numbers and URLs
- Lemmatisation (WordNet) next to stemming
- A `requirements.txt`

`TODO(you):` if you used AI coding assistants on this, add the line "Built with help from AI coding assistants."
