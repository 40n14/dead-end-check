---
name: dead-end-check-basic
description: Basic dead-end check, made for small and local models. Checks whether a piece of work is stuck. A script puts short questions about the progress record to the model (the goal, rounds so far, the figure for what is left, six known dead-end patterns) and writes a report with the record's own lines as evidence. No recommendation; the owner decides. Use when the user asks "are we stuck", "is this a dead end", "is there a simpler way", "换个思路", "是不是走进死胡同了", "有没有更简单的办法", and the model is a small or local one. For counting the work again and recommending a new route, use the full edition, dead-end-check.
---

# Dead-end check, basic edition

For small models. The model collects facts and answers yes/no questions. It never recommends a direction and never changes anything.

## Best way: the script asks the model

The model only has to be reachable through an OpenAI-style API on this machine. A person runs one command:

```
py "<folder of this skill>/scripts/deadend.py" run --api http://127.0.0.1:5001/v1 --model "<model name>" --topic "<what work to check>" --record "<progress record file>" --lang zh
```

Use `python3` instead of `py` on Linux and macOS. Usual addresses: KoboldCpp `http://127.0.0.1:5001/v1`, llama.cpp server `:8080/v1`, Ollama `:11434/v1`, LM Studio `:1234/v1`.

The script does an eight-question practice round on a made-up case, then asks the model about the record one question at a time, and writes `report.md`. Models that think before answering get 3000 tokens per reply, more on a retry when cut off. A record longer than about 3000 tokens is shown with its middle left out; the report says so.

## If you run the commands yourself

1. `probe --model "<your model name>"`. Answer what the script asks. When it says part 1 is finished, run `grade`.
2. Run the `start` command that `grade` prints. Add `--depth patterns --lang zh`.
3. For each step, find the answer in the record and run the answer command the script prints.
4. Run `report`. Give the user the message it prints, word for word. Then stop.

After the first command, copy every command from the script's output. Do not build commands yourself.

## Rules

1. Change nothing. Do not start, stop or change the work being checked.
2. Numbers come from the record. Count them there; do not guess.
3. Answer YES only with words copied exactly from the record.
4. NO and UNSURE are good answers. Slow but steady work is not stuck.
5. Do not open files whose names contain secrets, private, diary or .env.

## More

The full edition (`dead-end-check`) also counts the remaining work again, works out ways forward, recommends one and asks the owner one question. The six patterns are described in `reference/patterns.md`.
