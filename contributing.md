# Contribution Guidelines

Thanks for helping make **Awesome AMD Strix Halo** better. This list aims for one thing: a Strix Halo owner should be able to trust every line. The five principles below are how we keep it that way. Read them before opening a pull request.

This project follows the [Contributor Code of Conduct](code-of-conduct.md). By participating, you agree to its terms.

## The five principles

### 1. Explicitly about Strix Halo

The project must explicitly target the AMD Strix Halo platform (`gfx1151`) in its own README or code — unified-memory handling, HIP kernels for RDNA 3.5, XDNA 2 NPU paths, USB4 two-machine tricks — or publish results measured on a real Strix Halo machine. Generic ROCm or LLM tooling that merely runs here like any other GPU does not qualify. Rule of thumb: if the repository's own body never mentions Strix Halo, Ryzen AI Max, Radeon 8060S, or `gfx1151`, it is out.

Supporting the chip is not the same as measuring on it. A project that targets several AMD parts (RDNA 3, RDNA 4, and gfx1151, for example) qualifies when it shows results from Strix Halo hardware, not only a build flag or a dispatch entry for gfx1151.

### 2. Honest, evidence-backed descriptions

One line, in your own words, starting with what the thing *is*. Opening with a classifying modifier is fine, because it states a fact — "Prebuilt wheel…", "Read-only diagnostic CLI…", "One-command installer…". Opening with a judgment is not: "Optimized…", "Powerful…", "Complete…". The test is whether dropping the word removes a fact or only removes praise. No marketing language: any quality claim ("fast", "optimized", "comprehensive") must be backed on the spot by a number, a named technique, or a concrete capability, otherwise drop it. When you cite a number, cite the one that proves the contribution, not the most impressive-looking one. Say plainly when an engine is closed source or EULA-gated. The bar: the line should survive Hacker News without being called either hype or "so what does it actually do?".

### 3. Proof of function

Include verifiable evidence: benchmark numbers (with the memory configuration and SKU or iGPU, plus engine and ROCm versions when known, so results stay interpretable as the stack moves), working commands, or a build reproducible from source. Prefer source-reproducible projects; if an entry is binary-only (a container or wheel that cannot be rebuilt from source), say so in the description, and never link to entries hosted on unknown third-party mirrors. A results table that is still empty, or a README that says the run or the weights upload is still pending, does not count as proof yet.

### 4. Maintained

A new entry must have been active within the last 12 months, and abandoned projects are declined. The platform moves fast, and a project pinned to a stale ROCm, kernel, or vLLM version that no longer builds is not useful to an owner today. Archiving alone is not treated as abandonment: a finished project is often archived too. Once listed, a project is not removed for age alone (see [How entries leave](#how-entries-leave)).

### 5. Canonical and non-duplicate

Link to the canonical repository, not a redirect or mirror — if a project moved hosts (Codeberg to GitHub or back), link the new home. One entry per project; a near-duplicate is accepted only if it offers a meaningfully different and demonstrably better approach. When a new model lands and many repositories appear within days, each distinct approach gets one entry: how the model was made to fit (engine, offload path, quantization, number of machines) together with the numbers it produced. A second project with the same approach and similar numbers is a duplicate. Keep entries in alphabetical order within their section.

## Entry format

```markdown
- [owner/repo](https://github.com/owner/repo) - Short description ending with a period.
```

- Start the description with an uppercase letter and end it with a period.
- Do not start with "A", "An", or "The".
- Keep it to one line, free of marketing language (principle 2).
- Separate the link and the description with ` - ` (space-hyphen-space), not an em dash.
- Aim for about 16 words. Longer is fine when every added clause carries a number or a named technique; 30 words is the ceiling. Padding a line with prose is not.
- Spell the platform the way the rest of the list does: `Strix Halo`, `gfx1151`, `Ryzen AI Max+ 395`, `Radeon 8060S`, `XDNA 2`, `RDNA 3.5`, `ROCm`, `HIP`, `llama.cpp`, `vLLM`, `SGLang`, `NVIDIA`, `AMD`.
- Name the configuration behind a number when it matters: `32 GB` / `64 GB` / `128 GB`, `8050S` / `8060S`, or the SKU.
- No semicolons or em/en dashes inside the description, and at most one colon, used to introduce a list.
- Name numbers with units the same way: `tok/s` for decode and prefill rates.

A pre-push hook and CI run `.github/scripts/style-check.sh`, which enforces the mechanical parts of the above. You can run it yourself with `bash .github/scripts/style-check.sh README.md`.

## Keeping entries true

A description is a claim, and claims expire. A project that was a benchmark when it was added acquires a newer version; a number in our line gets retracted upstream; a one-line entry stops describing what the project has become. None of that shows up as a broken link, so review flagged lines regularly and rewrite the ones that no longer hold.

If you maintain a project listed here and it has moved past its description, open a pull request that updates the line. Correcting a stale entry is as welcome as adding a new one, and pointing at the evidence is enough — you do not need to argue for inclusion again.

## How entries leave

An entry is removed when one of these holds:

- The same model class now has a successor in the list, and the entry's value was only how to run the older model. Techniques outlive their test model: kernels, quantization recipes, engines, fine-tuning setups and serving images stay even when they were measured on an older checkpoint.
- The fix it carries has been merged upstream, so readers already have it, or the problem it works around no longer exists on current kernels and ROCm releases.
- Another listed project covers the same approach more completely, and this entry adds nothing the other one lacks.
- On re-reading, it no longer meets principle 1 or 3: the project has moved away from Strix Halo, or the evidence behind it was withdrawn upstream.
- The repository is unreachable on two checks several days apart. A single 404 can be a temporary suspension, so one failed check never removes an entry.
- It has become a fork or mirror of a project that is already listed.

Entries are not removed for a low star count, for age alone, for a quiet commit history in a finished guide or container, for being archived, or for modest throughput numbers. A large model on a small machine is supposed to produce small numbers. When a line has fallen behind its project, we rewrite the line instead of removing the entry.

Removal commits describe the change to the list and say nothing about the project itself.

## Self-submissions

Self-submissions are welcome and evaluated by the same five principles as any other entry. Please disclose the affiliation in your pull request description.

## Submitting a pull request

1. Fork the repo and add your entry to the most appropriate section, in alphabetical order.
2. Update the Contents table of contents if you add a new section. Add a new
   section only when at least three entries fit it; otherwise use the closest
   existing section.
3. Run `bash .github/scripts/style-check.sh README.md` locally, or enable the
   pre-push hook once with `git config core.hooksPath .githooks`.
4. Open a pull request with the template, naming the project and pointing to the
   evidence behind principles 1, 3, and 4 (the Strix-specific content, the proof
   of function, and recent activity). If you cannot open a pull request, use the
   [Suggest an entry](https://github.com/jwmoss/awesome-strix-halo/issues/new/choose)
   issue form instead.
5. One pull request per logical addition is preferred.

CI runs `awesome-lint`, the house style check, and a link check on every pull
request. The style check enforces entry format, naming canon, length, punctuation,
alphabetical order within each section, and duplicate links.

We may rewrite the description of an accepted entry to match the rest of the list, in a separate commit after the merge.

English `README.md` is canonical. `README.zh-CN.md` is a community translation; update it when you can, but do not block a pull request on it.

By contributing, you agree that your contribution is released under [CC0 1.0](LICENSE).
