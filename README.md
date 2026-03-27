# RunyaNER

RunyaNER is a Named Entity Recognition (NER) dataset for Runyankore, a Bantu language spoken in Uganda. The dataset is designed to support research on low-resource NLP and cross-lingual transfer.

## Overview

RunyaNER contains approximately:
- **30,000 sentences**
- **237,000 tokens**

The dataset is annotated using the BIO tagging scheme with the following entity types:
- **PER** (Person)
- **ORG** (Organisation)
- **LOC** (Location)
- **DATE** (Date)

## Data Construction

The dataset was created using a semi-automated annotation pipeline. Initial annotations were generated using multilingual NER models and then manually verified and corrected by a native Runyankore speaker to ensure quality and consistency with established annotation guidelines.

## Format

The dataset is provided in CoNLL-style format, with one token and one label per line:



Sentences are separated by blank lines.

## Usage

RunyaNER can be used for:
- Named Entity Recognition (NER)
- Cross-lingual transfer learning
- Low-resource NLP benchmarking
- Multilingual model evaluation

## Notes

- The dataset follows standard NER annotation conventions consistent with prior multilingual NER benchmarks.
- Some variability may exist due to linguistic and orthographic characteristics of Runyankore.

## Availability

This repository is provided for anonymous review. A permanent public release will be made available upon acceptance.

## License

To be specified upon public release.