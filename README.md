# ProofLab Marketplace

This repository is the index for books available in ProofLab. Open **Marketplace** in the app to browse books and their prerequisites, then use the book switcher to return to an installed book.

The app reads [catalog.json](catalog.json) from this repository’s default branch without a GitHub account. Each entry points at an immutable commit containing a book manifest and a TOML deck. Dependencies are named by catalog ID. A release can inherit definitions, shipped Lean-checked rules, and exercises you have finished from any number of prerequisite books.

## Add a book

1. Write and verify a book using the [authoring toolkit](https://github.com/mateusdcc/prooflab-book-authoring).
2. Publish a GitHub commit containing the book's `book.json` and the deck named in its manifest.
3. Add the manifest ID, GitHub repository, and full commit SHA to `catalog.json`. Include every prerequisite in the catalog.
4. Verify that the app can open the new edition and its entire prerequisite graph.

Use a new commit when revising a book. Keep IDs stable for the book and the exercises readers can resume. Scope definitions and theorem names so they remain unique across every prerequisite path.
