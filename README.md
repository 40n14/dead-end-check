# dead-end-check

A way for an AI agent to step back and check its own approach: is this work stuck in a dead end, is the estimate of what is left wrong, is there a simpler way. A script leads the steps and checks every quote against the progress record; the model supplies facts and judgement only as far as a short practice round shows it can; the owner decides. The check changes nothing.

让 AI 停下来查一查自己干活的路子：是不是走进了死胡同，「还剩多少」是不是估错了，有没有更简单的办法。脚本带着走每一步，并拿进度记录核对每一句引文；模型的判断用到哪一步，看摸底题的结果；往哪走由你定。检查本身什么都不改。

## Two editions / 两个版本

| Folder | For | Instructions |
|---|---|---|
| [`dead-end-check/`](dead-end-check/) | capable models: facts, six dead-end patterns, a second count of what is left, ways forward, one recommendation | [English](dead-end-check/README.md) · [中文](dead-end-check/README.zh-CN.md) |
| [`dead-end-check-basic/`](dead-end-check-basic/) | small local models (KoboldCpp, llama.cpp, Ollama, LM Studio): the script asks the model short questions over its API; facts and patterns only, no recommendation | [English](dead-end-check-basic/README.md) · [中文](dead-end-check-basic/README.zh-CN.md) |

Both use the same script. Copy one folder into your agent's skills folder (for example `~/.claude/skills/`, `~/.codex/skills/`, `~/.dsh/skills/` or `~/.agents/skills/`). Python 3.8+, no packages to install.

两版用同一个脚本。把其中一个文件夹放进你那个 AI 的技能目录即可。需要 Python 3.8 以上，不用装别的东西。

DeepSeek Harness users can also install the full edition as a plugin: [dsh-dead-end-check](https://github.com/40n14/dsh-dead-end-check).

DeepSeek Harness 用户也可以把完整版当插件装：[dsh-dead-end-check](https://github.com/40n14/dsh-dead-end-check)。

## Licence

MIT — see [LICENSE](LICENSE).
