# SynthID-Text watermarking, hands-on

Companion code for the article *A Watermark Made of Choices: The Invisible Signature Every LLM Can Carry*. [https://medium.com/p/6bbfa4f40c0d](https://medium.com/p/6bbfa4f40c0d)

The notebooks reproduce, on free hardware, the text watermarking scheme published by
Google DeepMind and adopted (in a variant) by Anthropic for Claude:

> Dathathri et al., *Scalable watermarking for identifying large language model outputs*,
> Nature 634, 818-823 (2024). Open access: https://doi.org/10.1038/s41586-024-08025-4

## The two notebooks

| Notebook | What it covers | Needs |
|---|---|---|
| [`synthid_text_watermarking_simple.ipynb`](synthid_text_watermarking_simple.ipynb) | The mechanism from scratch (seeds, g-values, tournament sampling) in pure Python on a toy vocabulary, then the real thing: watermarked and unwatermarked Gemma completions generated live and scored against human writing, up to the true-positive rate at a 1% false-positive rate. **This is the notebook the article refers to.** | Part 1 runs anywhere. Part 2 needs a free Colab T4 GPU and a free Hugging Face account (gated Gemma weights). |
| [`synthid_text_watermarking_full.ipynb`](synthid_text_watermarking_full.ipynb) | The full pipeline: live generation with the official `transformers` implementation, mean g-value detector with masking, TPR @ 1% FPR, ROC/AUC, detectability vs text length, deletion/substitution attacks, temperature sweep. | A free Colab T4 GPU (~16 GB) and a Hugging Face account. |

Start with the simple one. Move to the full one when you want to generate your own
completions and stress-test the watermark.

## Quick start

Open either notebook in Google Colab (badge links work once this repo is public):

- Simple: `https://colab.research.google.com/github/YOUR-USERNAME/YOUR-REPO/blob/main/synthid_text_watermarking_simple.ipynb`
- Full: `https://colab.research.google.com/github/YOUR-USERNAME/YOUR-REPO/blob/main/synthid_text_watermarking_full.ipynb`

For the Gemma weights: accept the licence once at
https://huggingface.co/google/gemma-2-2b-it (the default model; `google/gemma-7b-it` if you
switch to the paper's model), create a read token at
https://huggingface.co/settings/tokens, and store it as `HF_TOKEN` in Colab's secret manager.

## Repository layout

```
├── synthid_text_watermarking_simple.ipynb   # concepts, then generation + human comparison
└── synthid_text_watermarking_full.ipynb     # extended experiments (length, attacks, entropy)
```

Both notebooks are self-contained. Generated outputs are deliberately not committed to this
repository; anything you save under `data/` stays local and git-ignored.

## A note on the keys

The watermark keys in these notebooks are published, which means they are demo keys: anyone
can detect (or spoof) text watermarked with them. If you watermark your own deployment,
generate your own key list and treat it like a private key.

## References

- Paper: https://doi.org/10.1038/s41586-024-08025-4
- Official reference implementation: https://github.com/google-deepmind/synthid-text
- Hugging Face `transformers` docs (`SynthIDTextWatermarkingConfig`): https://huggingface.co/docs/transformers/internal/generation_utils
- Anthropic, *How Claude's text watermark works* (14 Aug 2026): https://www.anthropic.com/news/claude-text-watermark

If you use SynthID-Text in academic work, DeepMind asks that you cite the paper:

```bibtex
@article{Dathathri2024,
    author  = {Dathathri, Sumanth and See, Abigail and others},
    title   = {Scalable watermarking for identifying large language model outputs},
    journal = {Nature},
    year    = {2024},
    doi     = {10.1038/s41586-024-08025-4}
}
```

## License and third-party notices

The code in this repository (both notebooks) is released under the MIT License, see
[LICENSE](LICENSE). The MIT grant covers this repository's own code only, not the
third-party components below, each of which stays under its own terms:

- **SynthID-Text** is research by Google DeepMind. This repo contains no code from the
  [reference implementation](https://github.com/google-deepmind/synthid-text) (Apache 2.0);
  it calls the implementation that ships inside Hugging Face
  [`transformers`](https://github.com/huggingface/transformers) (Apache 2.0) through its
  public API.
- **Gemma** (`google/gemma-2-2b-it` by default, `google/gemma-7b-it` as an option) is used
  by the notebooks at runtime, under the
  [Gemma Terms of Use](https://ai.google.dev/gemma/terms) and the
  [Gemma Prohibited Use Policy](https://ai.google.dev/gemma/prohibited_use_policy) you
  accept on Hugging Face. Per those terms, Google claims no rights in the outputs you
  generate. This repository redistributes neither Gemma weights nor model outputs.
- **WikiText-2** (CC BY-SA 3.0, from Wikipedia) is downloaded at runtime by the notebooks
  and is not redistributed in this repository.

This is an independent educational project. It is not affiliated with, sponsored by, or
endorsed by Google, Google DeepMind, Hugging Face, or Anthropic. Gemma, SynthID, Claude,
and other names are trademarks of their respective owners and are used here only to refer
to those products and research.
