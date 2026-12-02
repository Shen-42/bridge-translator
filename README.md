# Bridge Translator

[![Results site](https://img.shields.io/badge/results-shen--42.github.io-2ea44f)](https://shen-42.github.io/bridge-translator/)
[![Paper](https://img.shields.io/badge/paper-PDF-blue)](paper/Translating_Bridge.pdf)
[![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)

**Can a beginner read a Bridge game record?** Bridge Translator takes the shorthand players use, like `North 1NT - East Pass - South 3NT`, and explains it in plain English: who bid what, what each bid says about the hand, the final contract, and the opening lead.

**[See the results](https://shen-42.github.io/bridge-translator/)** or read [the paper](paper/Translating_Bridge.pdf).

## Why this exists

Bridge notation is short because experienced players already know what each bid implies. A beginner doesn't, so reading a game record means looking up every bid. I wanted to see whether a program could fill in that missing knowledge.

It also tests an idea from language processing: does translation get better if you first rewrite the input into a simple, structured in-between format instead of going straight from shorthand to English? Here that format is a small artificial language I designed for Bridge. On 40 real boards from BBO vugraph broadcasts, giving a local language model the artificial language instead of the raw shorthand roughly tripled how many bid meanings it explained (0.21 to 0.63 for Qwen3 4B, 0.05 to 0.31 for Qwen3 1.7B), with no loss of facts.

## What it does

- **Reads a game record** and picks out each event: every call, the final contract, and the opening lead.
- **Says what each bid means.** `1NT` becomes `OPEN(North, 1NT, balanced, 15-17_HCP)`. Bids are labelled by role (opening, response, overcall, advance, rebid), openings note third or fourth seat, and doubles are classified as takeout, negative, responsive, penalty, or lead-directing.
- **Writes English**, either from a template or by handing the artificial language to a local language model.
- **Shows where it went wrong.** Each step is separate, so a bad sentence can be traced to the step that caused it.

```text
Input:     North 1NT - East Pass - South 3NT - West Pass - North Pass - East Pass
           Contract: 3NT by North    Opening lead: West S4

Artificial language:
           OPEN(North, 1NT, balanced, 15-17_HCP)  PASS(East)  RAISE_TO_GAME(South, 3NT) ...
           CONTRACT(3NT, declarer=North)  LEAD(West, S4)

English:   North opens 1NT, showing a balanced hand with about 15-17 high-card points.
           East passes. South raises directly to 3NT, which is a game-level no-trump
           contract. ... The final contract is 3NT by North. West leads the four of
           spades to begin the play.
```

## Results

The main test set is 40 real boards from national and international team events (`data/real_test.json`). None of their auction patterns appear in the training data or in the boards used to write the rules, and they include overcalls, doubles, slams, and conventions such as Multi 2D and strong clubs.

| Approach | Facts stated | Meanings explained | Invented bids | Reading grade | chrF |
|---|---:|---:|---:|---:|---:|
| Qwen3 4B, raw shorthand | 0.90 | 0.21 | 0.00 | 7.5 | 40.5 |
| Qwen3 4B, artificial language | 0.90 | **0.63** | 0.00 | 8.1 | 41.7 |
| Qwen3 1.7B, raw shorthand | 0.82 | 0.05 | 0.07 | 5.1 | 41.8 |
| Qwen3 1.7B, artificial language | 0.80 | 0.31 | 0.00 | 5.7 | 42.4 |
| Template from artificial language | 1.00 | 0.64 | 0.00 | 3.5 | 52.1 |
| Literal baseline ("North bids 1NT.") | 0.86 | 0.03 | 0.00 | 0.5 | 36.3 |

The template states every fact, but even it explains only about two thirds of the meanings, because real pairs play conventions the rules don't know. On the 15-example synthetic test set the same pattern holds (4B: 0.17 to 0.83), though template scores there are inflated because the references follow the template wording.

*Facts*: opener, contract, declarer, lead, tricks, and auction order stated in the right role. *Meanings*: annotated meanings explained, e.g. "West's 2H is a Michaels cue-bid". *Invented bids*: calls mentioned that never happened (lower is better). *Reading grade*: Flesch–Kincaid (lower is easier). *chrF*: similarity to the reference explanation.

## Run it locally

You need Python 3.9+. The translator uses only the standard library, and no API keys are needed.

```bash
git clone https://github.com/Shen-42/bridge-translator.git
cd bridge-translator
python scripts/demo.py               # translate a sample record
```

To reproduce the scores:

```bash
pip install -r requirements.txt      # sacrebleu, for BLEU and chrF
python scripts/run_test.py           # test sets, using saved model outputs
python scripts/run_dev.py            # development sets
PYTHONPATH=src python -m unittest discover -s tests
```

The language-model outputs are saved in `reports/llm_outputs/`, so scoring works offline. To regenerate them, install [Ollama](https://ollama.com), pull `qwen3:4b-instruct` and `qwen3:1.7b`, and run `python scripts/run_test.py --llm`. Run everything from the repository root.

## Links

| | |
| --- | --- |
| Results site | https://shen-42.github.io/bridge-translator/ |
| Paper (PDF) | [paper/Translating_Bridge.pdf](paper/Translating_Bridge.pdf) |
| Paper source (LaTeX) | [paper/](paper/) |
| Datasets (synthetic and real BBO) | [data/](data/) |
| Saved outputs and score summaries | [reports/](reports/) |
| Sample input and output | [examples/](examples/) |
| Real-dataset builder | [scripts/build_real_dataset.py](scripts/build_real_dataset.py) |

## Limits

- **The real-data references were machine-drafted.** Claude wrote the 40 reference explanations and meaning annotations from the raw records before any system was run on that split. I reviewed every one, but a second Bridge player hasn't checked them yet.
- **The synthetic dataset is small and hand-built:** 90 examples across seven auction patterns.
- **Scoring is automatic.** Facts and meanings are checked by matching words, not by people. A study with Bridge players rating accuracy and beginners rating readability is still to do.
- **The bidding rules are simple Standard American.** A natural 2C, a strong 1C, and many alerted calls can only be described as "artificial". Vulnerability and scoring are ignored.
- **Only small local models were tested.** Larger models may behave differently.

## Built with

Python (standard library only for the translator), sacrebleu for BLEU and chrF, and Qwen3 run locally through Ollama. The paper is written in LaTeX with the ACL template.

## Data and credits

- Real game records from [Bridge Base Online](https://www.bridgebase.com) vugraph archives; the board IDs are listed in [data/real_sources.txt](data/real_sources.txt).
- [Qwen3](https://github.com/QwenLM/Qwen3) models by the Qwen team, Alibaba Cloud.
- Released under the [MIT License](LICENSE).
