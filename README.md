# Lexicat Wordbook QA dataset

A fixed, privacy-filtered test snapshot for [Lexicat](https://github.com/Shichen-Ding/lexicat). It contains **2,235 distinct vocabulary words and phrases, 2,412 sense records and 2,536 synthetic sentence records**.

- `notebook.json`: a JSON Wordbook fixture based on the shape and scale of a real Wordbook. It keeps vocabulary, part-of-speech categories and approximate sense/sentence counts from a real-use snapshot. Definitions, saved sentences, sources and dates are synthetic test placeholders, not authentic dictionary content or personal reading history.
- `words.txt`: alphabetical list of the actual vocabulary words and phrases for dictionary lookups and manual testing.

## How to use

Use the JSON file in a disposable Lexicat profile (back up existing Wordbook data before trying an import). Do not configure your personal GitHub sync to point at this shared repository. Use the word list to test real-world lookups against Lexicat's dictionary sources. Use the structured fixture for memory, scrolling, search, layout, source handling, and regression tests; do not evaluate linguistic correctness using the placeholder definitions.

Record the application version, platform, fixture size, idle and active measurements, and exact steps. Report issues or propose changes in [Lexicat's Testing & Quality Assurance issue](https://github.com/Shichen-Ding/lexicat/issues/12) or the main application repository rather than in this dataset repository.

This repository is a reference fixture, not an active contribution target. Pull requests to it will be closed without merging.
