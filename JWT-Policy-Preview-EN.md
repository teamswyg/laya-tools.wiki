# JWT policy validation and cache comparison

![Go](https://img.shields.io/badge/Go-1.27.1-blue) ![Scope](https://img.shields.io/badge/scope-development_validation-orange)

[한국어](JWT-Policy-Preview-KO) · [PR151](https://github.com/teamswyg/laya-tools/pull/151) · [CI](https://github.com/teamswyg/laya-tools/actions/runs/37241687919) · [Hugging Face](https://huggingface.co/datasets/JooYoon/riidolaya-shortclaim-next60-development/tree/a327841c1ec0a36b3b1ba3254f3c7c4495b91a0a/followups/jwt151-ddb6ed6)

## Why this experiment?

A tiny hint that improves candidate order is useful only when the work it saves exceeds its own cost. We first checked predefined outcomes against actual program behavior and measured verification costs. This is a development experiment using fictional session tokens.

## Verified so far

Four requests × five fixture positions × eight policies produced one acquisition of160 original Go JWT ParseWithClaims calls. There are13 distinct tokens. One policy per request matched all five expectations. Across32 request/candidate combinations,4 matched(T),28 mismatched(F),0 were unknown(U). Token acceptance100/rejection60 is a separate count.

| Fictional request | Matching policy |
|---|---|
| Lantern | alpha or beta: WithAudience |
| Harbor | both alpha and beta: WithAllAudiences |
| Moss | expiration required: WithExpirationRequired |
| Cove | two-second time leeway: WithLeeway |

On Mac M4 Pro / Go1.27.1 / GOMAXPROCS=1, peak OS RSS was11.94MiB, main work9.607ms, and process startup through pipe cleanup598.010ms. GOMAXPROCS controls Go scheduler execution slots, not OS thread count. The difference between these timings does not isolate pure startup.

## Try the saved check

In the repository with Go1.27.1, compare the first saved output with original expectations:

~~~sh
go run ./experiments/short-claim/next-cohort-jwt-audit/replay
~~~

This calls no new original JWT API/model/Fit. Agents can consume the same structured JSON and preserve T/F/U. Re-running actual JWT and reading saved results are separate operations. See the [English README](https://github.com/teamswyg/laya-tools/blob/ddb6ed6ab1c578fda8457a4f22ddd0648809dd3c/experiments/short-claim/next-cohort-jwt-audit/README.en.md) for complete sources, inputs, failure scope and licenses.

## Next comparison and training criteria

We plan to compare repeated authentication/decoding against authenticated claims reuse scoped to identical token, public key, algorithm, decoder and source. Final policy decisions are never cached; every candidate receives fresh validation. First,160 comparison pairs must match acceptance and normalized error semantics; then48 operational records compare fixed/manual order with/without caching.160 pairs does not mean160 API calls. Lookup, copying, setup and ranking costs are included. Retrieval controls need their own frozen conditions.

These four exposed requests belong to one JWT lineage frozen as development_validation. They do not establish independent2,400-task evaluation, general performance, Laya/GPU inference, agent token savings or new training. No new training rows were admitted; previous failed models remain inactive. The next model experiment depends on demonstrated remaining benefit in total verification work.

## Public scope and provenance

Linux/macOS, secrets and quality CI passed; the bot merged the identical source tree. All20 new Hub files were fully read back, preserving834 prior files and10 tags. No new model binaries were released.

[Pinned upstream](https://github.com/teamswyg/laya-tools/blob/ddb6ed6ab1c578fda8457a4f22ddd0648809dd3c/experiments/short-claim/next-cohort-jwt-audit/UPSTREAM-SOURCE.v1.json) retains full MIT/original copyright notices. Owned observation code, fixtures and docs use Apache-2.0. Tokens and public keys are fictional generated fixtures, with no live credentials/private paths. Full applicable SDK notices are in [TOOLCHAIN-NOTICES](https://github.com/teamswyg/laya-tools/blob/ddb6ed6ab1c578fda8457a4f22ddd0648809dd3c/experiments/short-claim/next-cohort-jwt-audit/TOOLCHAIN-NOTICES.v1.json). Model training/distribution rights require separate review.
