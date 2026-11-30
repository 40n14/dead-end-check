# dead-end-check-basic

The basic edition of [dead-end-check](../dead-end-check), for small and local models: KoboldCpp, llama.cpp, Ollama, LM Studio, or anything else with an OpenAI-style chat API.

[中文说明](README.zh-CN.md)

## What it does

It checks whether a piece of work is stuck in a dead end. A small model cannot be trusted to judge a whole project or recommend a new route, and it will not say so. So in this edition the model does only what a script can lead it through:

1. **A practice round.** Eight questions about a made-up case with planted traps. Two of them are asked exactly the way the check asks about dead-end patterns, one to be answered yes and one no. A model that misses either is asked the four facts only.
2. **Four facts** from the progress record: the goal in the owner's words, what one round of work consists of, how many rounds so far, and the figure in use for what is left.
3. **Six yes/no questions** about known dead-end patterns: the same problem fixed one example at a time, problems met one by one, checking deeper than needed, the wrong tool, a drifting target, a "what is left" figure that counts too much.

The report shows each answer with the record's own line as evidence, says plainly what was not checked, and recommends nothing. The owner decides.

## Run it

Start your model server, then:

```
python scripts/deadend.py run --api http://127.0.0.1:5001/v1 --model "my-model" --topic "the importer rewrite" --record progress.md
```

| Server | Usual address |
|---|---|
| KoboldCpp | `http://127.0.0.1:5001/v1` |
| llama.cpp server | `http://127.0.0.1:8080/v1` |
| Ollama | `http://127.0.0.1:11434/v1` |
| LM Studio | `http://127.0.0.1:1234/v1` |

Options: `--record` can be given several times; `--depth facts` asks only the four facts; `--lang en|zh` sets the report language; `--max-tokens` sets the room for each reply (default 3000, raised on a retry when a thinking model is cut off).

A model that can run commands itself can also follow `SKILL.md` step by step instead.

## How a small model is kept from doing harm

- **The model points, the script quotes.** The record is shown with numbered lines. The model answers with a line number, and the report prints that line's own words, so evidence cannot be made up. A YES that names no real line is recorded as UNSURE.
- **One short question at a time,** with one fixed reply form. A reply that does not fit is asked again once, then recorded as "no usable reply".
- **No recommendation, at any score.** A model driven by the script goes no deeper than the six patterns.
- **The record stays on this machine.** An address that is not local is refused unless you add `--allow-remote`. An API key is passed only as the name of an environment variable (`--api-key-env`).
- **Nothing is changed.** The script writes only in `~/.dead-end-check`.

## Limits

- A record longer than about 3000 tokens is shown to the model with its middle left out. The report says how many lines.
- The model chooses the line it gives as evidence. A real line can still be the wrong one; read the report.
- Thinking models are slow: about a minute per question for a 9B model on a laptop GPU, so 12 to 25 minutes for a whole run.
- Be ready for a facts-only report. The one local model measured so far, a 9B, got the four facts right but said yes to every pattern, and the practice round now holds such a model to the facts. See `reference/calibration.md`.

## Requirements and license

Python 3.8 or newer, standard library only. MIT, see [LICENSE](LICENSE).
