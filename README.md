# Self-Hosted LLM Pull-Request Assistant: Interactive Demo

> **Simulated demo:** all model outputs, tool results, scores and metrics are hard-coded and illustrative. They are **not** real model results.

This demo walks through the architecture proposed in the report *"Design and Evaluation of a Self-Hosted LLM Pull-Request Assistant for Code Review and Documentation Drift"*, using a sample Python pull request that adds a `status` filter to a database query.

## The pipeline

Click **Run review** to animate the six stages:

1. **Pull request opened:** the PR diff, with syntax highlighting.
2. **Context builder (RAG):** a retrieved caller, related test, docstring and style rule, each with a relevance score labelled BM25 or embedding.
3. **Grounding tools:** linter, type-checker, Semgrep and test-suite output. Semgrep flags an SQL injection from a string-formatted query.
4. **Generator** (Qwen2.5-Coder-14B + QLoRA adapter): five draft comments (two weak or wrong), a suggested fix, and a doc-drift flag with a drafted docstring update, because a new parameter was added without updating the docstring.
5. **Critic pass:** drops drafts below an adjustable confidence threshold (default 0.7). A package-registry check rejects a fix that imports a non-existent package.
6. **Human reviewer gate:** surviving comments appear inline, labelled "AI", with Accept, Edit and Reject buttons. Nothing auto-merges, and each decision is logged as future QLoRA training data.

## Things to try

- **Turn off retrieval or tools** to see the "Low coverage: manual review required" banner, because fewer comments do not mean the code is safe.
- **Move the threshold slider** to change which drafts survive.
- **Switch ablation settings** (Base prompt / + RAG / + tools / + QLoRA + critic) to compare comments and illustrative precision and seeded-defect recall.
- **Read the side panel** for a short explanation of each stage.

## Opening the demo

Open `index.html` in any modern browser. It is one file of plain HTML, CSS and JavaScript, with no build step, dependencies or network calls.

## Editing the content

All data is in the `DEMO` object at the top of the `<script>` in `index.html`. Edit it and refresh the page.

## Accessibility

Keyboard navigable, with visible focus outlines and good contrast, and laid out for laptop and mobile. Animations are shortened when reduced motion is on.
