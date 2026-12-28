# Document Enhancer MVP

A source-grounded desktop-procedure rewrite tool. Convert one Markdown or DOCX procedure and a required Markdown template into a detailed, traceable draft and owner-facing analysis.

- Original source evidence is distinct from template requirements.
- Missing/conflicting information remains visible.
- A deterministic fake provider exercises the workflow without an LLM or credentials.
- Optional two-stage review lets an owner resolve source gaps before producing a final rewrite.

## Try the bundled fixture

Requires Python 3.12 and [uv](https://docs.astral.sh/uv/).

```bash
uv sync --locked
uv run docenhance run \
  --source tests/fixtures/messy_desktop_procedure.docx \
  --template templates/desktop_procedure.md \
  --output-dir runs/example --provider fake
```

Expected artifacts: `draft.md`, `draft.docx`, `analysis.md`, `analysis.docx`, and `mapping.json`. The fake provider checks the output contracts and evidence accounting, not real Gemini quality.

## Optional review workflow

Run `docenhance stage1` with the same source and template to create an editable question file and process diagram. When all answers are filled, `docenhance stage2` reads the question file and writes final artifacts into a separate directory. The full [two-stage example](docs/user-and-developer-guide.md#optional-two-stage-workflow) explains the protected identifiers, digests and structure contract.

## Scope and privacy

Only desktop procedures are in scope. For live Gemini use, set a local API key and select the provider explicitly. Do not commit secrets, real source documents, or output bundles containing confidential content. Live model calls may transfer document content to the provider and incur costs.

## Documentation

- [Full guide](docs/user-and-developer-guide.md) — templates, stages, batch, stress campaigns, verification.
- [Progress](PROGRESS.md).
- [Contributing](CONTRIBUTING.md) and [security](SECURITY.md).

The [document-enhancer-pwt](https://github.com/gustavorubim/document-enhancer-pwt) repository has a broader governed authoring and retrieval design. These are separate projects, not interchangeable installations.

No standalone repository license is currently declared; confirm reuse rights with the maintainer.
