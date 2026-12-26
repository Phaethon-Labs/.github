# Phaethon Labs

Phaethon Labs builds **Colossus**, a family of language models for reasoning and software
engineering.

| Model | Role | Status |
|---|---|---|
| **Orion** | Fast and lightweight | 0.1 finished, not public yet |
| **Atlas** | Balanced and versatile | Planned |
| **Hyperion** | Advanced reasoning and engineering | Planned |
| **Prometheus** | Experimental frontier intelligence | Planned |

## Orion 0.1

Orion has 4 billion parameters and thinks before he answers. He is fine-tuned from open weights.
Compared with the weights he started from, he is:

- **better at math:** 92.8 against 86.2 on MATH-500
- **about the same** at science, general knowledge and short programming tasks
- **worse at hard programming problems:** 34.9 against 41.7 on LiveCodeBench
- **shorter:** he uses 13% fewer tokens

## Cedalion

Cedalion is a coding agent for the terminal, built for Orion. He reads your project, proposes edits
and runs commands in a sandbox, and by default you approve each change.

In the myth, Cedalion stood on the blinded Orion's shoulders and guided him to the sun.
