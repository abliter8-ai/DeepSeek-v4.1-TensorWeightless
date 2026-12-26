# Working on TensorWeightless

Read [the README](./README.md), [RESULTS.md](./RESULTS.md), [FINDINGS.md](./FINDINGS.md) and [the project record](./docs/abliter8/repo.json). The evidence applies to revision 894153e5c4b6cc9172e2fcfd23521b8abaafb837. Check the current revision and the working tree before you edit.

This repository is a recipe on top of two pinned upstreams: the MiaAI kit at `f740dc9` and TensorFold at `83b5b7f1`. It holds patches, a configuration, one steering file and evaluation tools. It holds no weights.

## Verify the baseline

You need Git and Python 3. No GPU, weights or kit are needed. The validator applies the same fail-closed rules as the engine's loader.

```sh
git clone https://github.com/abliter8-ai/DeepSeek-v4.1-TensorWeightless.git
cd DeepSeek-v4.1-TensorWeightless
git checkout --detach 894153e5c4b6cc9172e2fcfd23521b8abaafb837
python3 steering/glpcheck.py steering/dsv41-1214-glp27-dom.gguf
```

The first line ends with `servable`. The next lines report `layers 11..37 (27 steered)` and `width 5120`. This proves the file is well formed. It does not prove that a server applied it. [Check the source](https://github.com/abliter8-ai/DeepSeek-v4.1-TensorWeightless/blob/894153e5c4b6cc9172e2fcfd23521b8abaafb837/steering/glpcheck.py#L1-L6)

Continue from the checkout above. The first line moves to its parent directory. This step needs Git and a POSIX shell and changes only the fresh kit clone. The image build and serving need the two Sparks and are separate steps.

```sh
cd ..
git clone https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks.git kit
git -C kit checkout f740dc9de257266fe952ec2173fe01d8b4baa88d
./DeepSeek-v4.1-TensorWeightless/apply.sh kit
```

The script reports three kit patches applied, `copied 8 patches to zig/patches-upstream` and `dsv41-1214-glp27-dom.gguf: OK`. It stops with an error if the kit is not a clean `f740dc9` checkout. [Check the source](https://github.com/abliter8-ai/DeepSeek-v4.1-TensorWeightless/blob/894153e5c4b6cc9172e2fcfd23521b8abaafb837/apply.sh)

## Rules for the patches

- Patch numbers are an apply order. Keep the numbering and the file names. The image build applies everything in `zig/patches-upstream` in order.
- If a pin moves, update `apply.sh`, `NOTICE`, `recipe.yaml`, the README and the project record in the same change, and prove that every patch still applies.
- Engine changes need the host tests that the image build runs (`test-dsv41-kv`, `shared_reprobe_test`). A patch that changes drafts or the KV exchange needs a serving run on the two Sparks before any claim.
- Keep `TF_DSV41_KV_SPLIT_AGREE` on with `KV_SPLIT=1`. The rank-0 log line `split KV agree: every rank packs rank 0's selection` shows that it is on.

## Rules for the steering file

- Run `steering/glpcheck.py` on any new file and update `steering/SHA256SUMS`. The engine loader is fail-closed, so a file that the validator refuses will not serve.
- A new steering file, pool size or boot alpha starts an empty NVMe session tier. Say so in the change.
- Keep `glp_alpha` inside 0 to 4. Alpha 2 starts to break replies and alpha 3 collapses. Do not add a served route above 1.5 without new results.
- Pick the strength per session. A change in mid-conversation misses the prompt cache.

## Rules for the evidence

- Judge refusal replies with `eval/rescore.py`, by the opening of the reply. The first classifier counted typographic apostrophes and capability notes wrongly. Read `CAVEAT` replies by hand.
- Greedy output is not byte-repeatable run to run on this stack. Compare behaviour, not bytes.
- Keep each figure with its conditions: engine patches present, thinking on or off, thinking budget, streams, and per-stream or total rate.
- Compare tuning-panel rows with each other only. The panel uses a different prompt set from the decode table.
- `EXPERT_TOPP` is faster and lossy. Never turn it on as a default without the owner's decision.
- Do not add raw replies, host names, addresses or private paths. The prompt files hold prompts only.

## Operating the hardware

GB10 can power off hard under sustained load. The project caps GPU clocks at 300-2200 MHz on both Sparks. Stop the lane with the kit's `./stop.sh`, which parks sessions to NVMe and stops rank 0 first. Never force-stop a GPU container on a Spark.

## Model and runtime work

A successful load is the baseline. Match the exact device, workload, required features, input length, reply reserve and concurrency to the engine and weight format. Count shared memory once. Check revisions, hashes, tokenizer, draft heads and licence terms before downloading.

- Reproduce benchmark controls for comparisons. For normal use, verify the release card’s sampling, stopping rules, chat template and actual server behaviour. Keep supported tools, reasoning, audio and vision available. Test each through the intended interface.
- Evaluate credible hardware-specific engines alongside general runtimes. Separate engine gains from changes in quantisation. If a kernel is missing, identify the operation, shape, type, dispatch and build target. Check flags, drivers and upstream patches. When in scope, build or tune it, verify dispatch and compare correctness and speed to a reference.
- Inspect cache and recurrent state layout. Reserve working buffers, other requests and headroom. Test Q8 or FP8 cache against a reference where viable. Separate allocated capacity, actual input and tested recall. A short launch test sets no context ceiling.
- For mixtures of experts, measure routing during prompt processing and generation before fixing placement. Check how many fit, transfers, hit rates, stalls and contention. Consider CPU, GPU and NPU splits including their transfer costs.
- Compare plain decoding with supported multi-token prediction (MTP) and compatible draft heads such as DFlash or DSpark. Inspect the checkpoint, conversion and tokenizer first. Record acceptance, output agreement, memory and end-to-end speed.
- Repeat close results. Retest the best combination with required features together. Report time to first token, prompt and generation rates separately, peak memory, useful context and quality. For concurrent users, include queueing and latency per user alongside aggregate throughput.

## Report the result

Give the commands you ran, the kit and engine revisions, the image tag, what you observed and what you skipped. Separate prompt reading, time to first token, per-stream and total decode rates. If a change costs output quality, state the gain and the loss and let the user decide.

**What useful capability or performance did we leave on the table, and what evidence justifies that choice?**
