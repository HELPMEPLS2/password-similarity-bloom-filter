# password-similarity-bloom-filter

### Password Similarity Detection with Bloom Filters

A Python project (`CSCI262`) that detects password mutations and near-duplicate passwords by decomposing 8–10 character passwords into overlapping bigrams, hashing them into 1,000-bit Bloom filter atoms, and comparing similarity scores.

## How It Works
- **Validation & Preprocessing:** Checks for 8–10 character passwords, pads boundaries with spaces, and extracts overlapping 2-character bigrams.
- **Bloom Filter Construction:** Uses SHA-256 and MD5 with double hashing (`NUM_HASHES = 20`) to set bits in 1,000-bit vectors (`BLOOM_SIZE = 1000`), combined via bitwise OR.
- **Similarity & Decision:** Computes Jaccard similarity, Dice coefficient, and cosine similarity against precomputed filters from `rockyou_subset_34.txt`, evaluating against a `0.75` threshold.

## Repository Contents
- `csci262_project_group_34.py` — Main password validation, Bloom filter, and similarity check implementation
- `rockyou_subset_34.txt` — Sample password dataset used for testing
- `CSCI_262_project_GROUP#34.docx` — Project report covering design, threshold testing, and evaluation

## Attribution
Developed as part of a team assignment (`CSCI262`); personal student IDs and contact details are removed for public sharing.
