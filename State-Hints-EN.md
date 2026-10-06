# Using content, emoji and state hints

[한국어](State-Hints-KO) · [Complete English guide](https://github.com/teamswyg/laya-tools/blob/403e24256e903341987c20d3bf770f8fb9b30b80/docs/state-hints.en.md) · [Improvement issue #155](https://github.com/teamswyg/laya-tools/issues/155)

The target is cheap Riido content classification for label, emoji and work-state suggestions. Further model/reasoning-level routing is outside this target. People and agents use the same Go command and JSON.

```sh
riidolaya state-hint --text "Please cancel this work." --json
riidolaya state-hint --model ./statehint.rsh --jsonl < requests.jsonl
```

Without a model, the command uses explicitly unlearned rules. `intent` is one of eight meanings; `emoji_code` is a display suggestion. Optional `context` supplies current label candidates, state, version and events. Output remains `mode:shadow`, `mutation_executed:false`; no API write, reaction or notification occurs. A JSON `trusted:true` is not evidence of real permission or facts.

The actually supervised Go model is32,960bytes. It scored317/400 on synthetic development evaluation,85% Korean and73.5% English, but misclassified all50 completion reports as progress. The136 non-unclear predictions accepted at0.9 were all correct within this development set, not independent product or production accuracy. Warm scoring of one repeated short text took about2µs, excluding JSON, policy, startup and total memory.

The original Laya final linear's1,025 parameters were also actually fine-tuned on MPS. Frozen-prefix and reload checks passed, but correct answers remained148/400 before/after; Korean accuracy was12.5%. The4,252-byte replacement requires the full Laya backbone and is not a standalone low-memory model.

The2,400 rows are fictional variants of96 language-specific templates and48 bilingual concept pairs. They are not private user content or2,400 independent product truths. Both models remain development-only. Next work uses fresh evaluation families, completion/progress contrasts, multilingual comparisons and a trusted adapter's shadow observations.

[PR #154](https://github.com/teamswyg/laya-tools/pull/154) · [Source CI](https://github.com/teamswyg/laya-tools/actions/runs/37411487405)

Development files: [Go v0.1](https://huggingface.co/JooYoon/riidolaya-statehint-go-v0.1/tree/7364903b1ed7798cef21e896a079da3ee5f2d415) · [Laya final layer v0.1](https://huggingface.co/JooYoon/riidolaya-statehint-laya-scorer-v0.1/tree/e6a8603cd53f1340a97373675dde2fbc31e85fc0). All31 published files were downloaded completely and byte/SHA-verified. Required CI passed and the bot merged the identical source tree. Model files are kept on HF, not GitHub.
