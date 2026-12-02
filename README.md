# Self-Hosted LLM Pull-Request Assistant: Interactive Architecture Demo

> **Simulated demo:** every model output, tool result, score and metric on the page is hard-coded and illustrative. They are **not** real model results.

This is a single-file interactive demo that accompanies the report *"Design and Evaluation of a Self-Hosted LLM Pull-Request Assistant for Code Review and Documentation Drift"*. It steps through the proposed review pipeline on a sample Python pull request:

1. **Pull request opened**: a sample diff (Python) with syntax highlighting.
2. **Context builder (RAG)**: retrieved chunks (a caller, a related test, the docstring and a style rule), each with a relevance score and its retrieval method (BM25 or embedding).
3. **Grounding tools**: mock linter, type-checker, Semgrep (an SQL-injection finding) and test-suite output.
4. **Generator** (Qwen2.5-Coder-14B + QLoRA adapter): five draft review comments (two of them weak or wrong), a suggested fix and a doc-drift flag with a drafted docstring.
5. **Critic pass**: confidence scores and an adjustable threshold (default 0.7). A package-registry check rejects a fix that imports a package that does not exist.
6. **Human reviewer gate**: inline comments labelled "AI", each with Accept / Edit / Reject. Nothing auto-merges, and each decision is logged as future QLoRA training data.

Other features:

- **Low-coverage banner:** turning off retrieval or tools shows "Low coverage: manual review required", because a missing comment is not approval.
- **Ablation panel:** switch between Base prompt, + RAG, + tools and + QLoRA + critic. The panel shows illustrative precision and seeded-defect recall for each setting, plus live counts for this PR.
- **Side panel:** a 1–2 sentence explanation of each stage.

## How to open it

There is no build step and nothing to install. Open `index.html` in any modern browser by double-clicking it. The page makes no network requests.

## Editing the data

All content lives in the `DEMO` object at the top of the `<script>` in `index.html`. This includes the diff, the retrieved chunks, tool outputs, drafts, confidence scores and ablation numbers. Edit it and refresh the page.

## Hosting (GitHub Pages)

1. Commit and push `index.html` and `README.md` to the `main` branch.
2. On GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*, then choose **Branch:** `main`, folder `/ (root)`, and click **Save**.
4. After about a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

The repository must be public to use Pages on a free GitHub account.

## Accessibility

The page is keyboard navigable, uses visible focus outlines, ARIA live regions for run status, and text colours chosen for WCAG AA contrast. Animations are shortened when the browser's reduced-motion setting is on.
