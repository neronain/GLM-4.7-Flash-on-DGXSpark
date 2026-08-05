# GLM-4.7-Flash (MoE 30B-A3B) บน DGX Spark ด้วย SGLang

> Runs on **DGX Spark (GB10) เครื่องเดียว** · SGLang (Docker)
> Tested by **neronain** · <https://www.facebook.com/neronain.minidev>

🇹🇭 ภาษาไทย: [README.md](README.md) — the Thai README is the primary document.

---

## In 30 seconds

| | |
|---|---|
| Model | `zai-org/GLM-4.7-Flash` |
| Engine | SGLang (Docker) |
| Runtime image | `lmsysorg/sglang:latest` |
| Tested on | DGX Spark (GB10) เครื่องเดียว |
| Memory needed | ~60 GB (bf16, active 3B) |
| Features | agentic · reasoning (glm47) · tool calling (glm47) · speculative decoding (EAGLE) |

A 30B MoE with only 3B active — faster than its size suggests, and strong at agentic,
reasoning and coding work.

It uses **SGLang** rather than vLLM: RadixAttention handles repeated prompts well (agentic
workflows resend the same system prompt), and it supports EAGLE speculative decoding.

> ⚠️ **LMDS does not generate SGLang controllers yet** — the recipe is there for reference, but run
> it with docker compose as shown.

---

## Recommended: let LMDS generate it

[LMDS](https://github.com/neronain/AutoDeployDGXProject) ships **a recipe for this model**, so the
image, parser and quantisation settings described here are filled in automatically — **no LLM API
key required**.

```bash
lmds recipes zai-org/GLM-4.7-Flash          # the recipe and where it came from
lmds deploy zai-org/GLM-4.7-Flash \
  --target dgx-spark-single --no-llm --yes
```

You get a standard controller (0 errors, 0 warnings from `audit-controllers.py`) with
`download` · `verify-files` · `start` · `stop` · `status` · `logs` · `test-text` · `doctor`.

---

## Verify it actually works

```bash
curl -s http://localhost:8000/v1/models | jq .
```

With the LMDS controller: `./glm-4-7-flash-single.sh test-text`

---

## When it breaks

| Symptom | Check |
|---|---|
| `/health` never answers | Large models take minutes to load — read the log before assuming it hung |
| OOM during warm-up | Lower `--gpu-memory-utilization` by 0.05 at a time |
| `LocalEntryNotFoundError` with all files present | HF cache is in the other layout — point `HF_HUB_CACHE` at it |
| Download stalls / files missing | `verify-files`, then `download` again (it resumes) |
| Not sure whether the weights are already here | `lmds scan` |

---

## Provenance and scope

- Verified on a single DGX Spark (GB10) · SGLang latest · EAGLE speculative decoding

> **Status**: every value on this page comes from a real run on the hardware named above, not an
> estimate. Different hardware may need a different context length and `--gpu-memory-utilization`.

## See also

- [AutoDeployDGXProject](https://github.com/neronain/AutoDeployDGXProject) — generates controllers from a Hugging Face link
- [dgx-spark-all-controllers](https://github.com/neronain/dgx-spark-all-controllers) — 22 ready-to-run DGX Spark controllers
