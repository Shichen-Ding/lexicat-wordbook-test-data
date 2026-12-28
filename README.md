# Lexicat Wordbook QA dataset

**For forking and testing only.** This is a standalone, fixed snapshot of my real Lexicat Wordbook, shared to help contributors test on realistic data. It contains **2,242 distinct words and phrases, 2,420 sense records and 2,540 saved sentence records**. It does not sync with my private notebook.

- `notebook.json`: the real Wordbook snapshot, including saved definitions, sentences, source labels and dates.
- `recent-lookups.json`: the current recent-lookup history snapshot.
- `words.txt`: an alphabetical vocabulary list for manual dictionary tests.

## How to use

1. Fork this repository into your own GitHub account. Use a disposable Lexicat test profile or back up your existing Wordbook first.
2. Test with your fork or import the notebook JSON as appropriate for your Lexicat version. Never point your real personal sync at this shared repository.
3. Use the data for dictionary lookups, Wordbook scale and source handling, search, scrolling, performance, calendar/history, and other regression tests. Record the application version, OS, workload and reproduction steps.

The data reflects a real learner's collection and may contain imperfect definitions or examples; use dictionary sources for authoritative linguistic checks.

## Contributions

Please do **not** submit PRs to this dataset repository. All incoming and reopened pull requests are automatically closed without merging. If you want to modify the test data, use your own fork. Report issues and make app changes in the [Lexicat main repository](https://github.com/Shichen-Ding/lexicat), especially the [Testing & Quality Assurance issue](https://github.com/Shichen-Ding/lexicat/issues/12).
