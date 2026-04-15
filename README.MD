# 🧹 Ling-Coder-SFT-English-Clean

**The first cleaned, English-only version of InclusionAI's Ling-Coder-SFT — the largest open-source coding instruction dataset (5.1M samples).**

[![HuggingFace](https://img.shields.io/badge/🤗%20HuggingFace-Download%20Dataset-yellow)](https://huggingface.co/datasets/MnemicAI/Ling-Coder-SFT-English-Clean)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Dataset Size](https://img.shields.io/badge/Rows-4.53M-green)]()
[![Languages](https://img.shields.io/badge/Languages-293-orange)]()

---

## 🚨 The Problem

[InclusionAI/Ling-Coder-SFT](https://huggingface.co/datasets/inclusionAI/Ling-Coder-SFT) is one of the best open-source coding instruction datasets — 5.1M instruction-response pairs across 293 programming languages.

**But 11.44% of it contains Chinese/CJK characters.**

If you're training an English-only coding model, those 585,600 Chinese samples silently contaminate your training data as well as can degrade the model quality.

## 📊 Results

| Metric | Original | Cleaned |
|--------|----------|---------|
| Total rows | 5,119,470 | **4,533,870** |
| Chinese/CJK removed | 585,600 (11.44%) | **0** |
| Programming languages | 293 | 293 |
| License | Apache 2.0 | Apache 2.0 |

## ⚡ Quick Start

```python
from datasets import load_dataset

# Load the full cleaned dataset
ds = load_dataset("MnemicAI/Ling-Coder-SFT-English-Clean")

# Or load just one language (same UX as The Stack v2)
python_ds = load_dataset("MnemicAI/Ling-Coder-SFT-English-Clean", data_dir="python")
rust_ds = load_dataset("MnemicAI/Ling-Coder-SFT-English-Clean", data_dir="rust")
java_ds = load_dataset("MnemicAI/Ling-Coder-SFT-English-Clean", data_dir="java")
```

## 📁 Per-Language Structure

The dataset is split into folders by programming language — download only what you need:

| Language | Rows | % |
|----------|-----:|---|
| Python | 3,156,935 | 69.6% |
| JavaScript | 116,446 | 2.6% |
| C# | 109,671 | 2.4% |
| C++ | 87,574 | 1.9% |
| Java | 82,112 | 1.8% |
| Go | 73,501 | 1.6% |
| Swift | 68,301 | 1.5% |
| Rust | 64,011 | 1.4% |
| TypeScript | 62,461 | 1.4% |
| PHP | 56,389 | 1.2% |
| *...and 283 more* | | |

## 🔬 How We Did It

Our filtering uses a **zero-regex, C-level** approach that processes 5.1M rows in ~15 minutes on a free Google Colab:

```python
# Pre-built frozenset of 20,992 CJK codepoints
CJK = frozenset(chr(c) for c in range(0x4E00, 0x9FFF + 1))

def has_chinese(text):
    """C-level set intersection — no Python loops, no regex."""
    return not CJK.isdisjoint(str(text))
```

Every message in every row is scanned. If **any** message contains CJK characters, the entire row is removed. Zero false positives on English code.

## 🎯 Use Cases

- **Fine-tune English-only code models** (SFT stage)
- **Build coding assistants** without Chinese contamination
- **Language-specific training** — grab just the folder you need
- **Research** on code generation and instruction following

## 📖 Origin Story

This dataset was created by [MnemicAI](https://huggingface.co/MnemicAI) while building our COCM-COT training pipeline. We were building a multi-language coding instruction dataset with stratified topic sampling when we discovered the Chinese contamination issue.

Since we were already scanning all 5.1M rows, we figured — why not clean the whole thing and share it? Nobody had done it before.

## 📥 Download

👉 **[Download from HuggingFace](https://huggingface.co/datasets/MnemicAI/Ling-Coder-SFT-English-Clean)**

## 📄 License

This dataset is a filtered derivative of [inclusionAI/Ling-Coder-SFT](https://huggingface.co/datasets/inclusionAI/Ling-Coder-SFT), licensed under [Apache License 2.0](https://opensource.org/licenses/Apache-2.0).

**Changes:** Removed 585,600 rows containing Chinese/CJK characters. Split into per-language subdirectories. No other modifications.

---

**Built by [MnemicAI](https://huggingface.co/MnemicAI)** · If this saved you time, give it a ⭐
