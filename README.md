# MameLoshnLM

MameLoshnLM is an 8B-parameter language model for Yiddish, built by continued pretraining of Llama 3.1 8B on a curated native-Yiddish corpus combining contemporary web-native sources with an extensive collection of literary materials. To our knowledge, it is the first large generative language model adapted specifically to Yiddish. The accompanying paper has been accepted to COLM 2026.

## Model

The model is available on HuggingFace, in the [Yiddish-NLP](https://huggingface.co/Yiddish-NLP) organization:

- **[Yiddish-NLP/MameLoshnLM](https://huggingface.co/Yiddish-NLP/MameLoshnLM)**, the model weights and model card with full evaluation results

The model is released for non-commercial use under CC BY-NC 4.0 (and, as a Llama 3.1 derivative, the Llama 3.1 Community License).

## Coming soon

We will soon upload more materials to this repository and to the HuggingFace organization, including **Kashes**, the first Yiddish evaluation benchmark, spanning part-of-speech tagging, dependency parsing, lemmatization, transliteration, paraphrase detection, commonsense reasoning, question answering, named entity recognition, and machine translation.

## Citation

The citation and BibTeX will be added once the COLM 2026 camera-ready version is published.

## Acknowledgments

We are deeply grateful to the [Yiddish Book Center](https://www.yiddishbookcenter.org/), which granted us permission to train on the Yiddish Book Center's Digital Yiddish Library. This model and the accompanying research would not have been possible without their support and their decades of work digitizing and preserving Yiddish literature.
