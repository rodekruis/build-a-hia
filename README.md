# Build-a-HIA

A [Helpful Information App](https://github.com/rodekruis/helpful-information) (HIA) is a public website where a Red Cross or Red Crescent National Society tells people affected by a crisis which humanitarian services it offers and how to reach them. Its content lives in a Google Sheet with categories, sub-categories, offers (services) and questions with answers.

Filling that sheet by hand from guidelines, documents and web pages can take days. **Build-a-HIA** creates a draft with AI: staff upload the material they already have, and the app proposes a structure and writes the content, citing a source passage for every fact. Staff review and correct everything before they download a workbook to copy into their HIA sheet. Nothing is published automatically.

## How it works

1. **Context**: describe the crisis, target group, locations and the output language. Generation and source-age checks automatically use today's date; there is no reference-date input. Select scanned-text languages when adding sources, not in context.
2. **Sources**: upload PDFs, Word, Excel or image files, or add single web pages. Each source is converted to text in the background, with OCR for scanned pages.
3. **Structure**: the AI proposes categories and sub-categories from the sources. Staff rename, move, merge or remove them, or ask the AI to revise, then approve. Merge applies immediately to the selected target, keeping its name and combining descriptions, linked passages and any sub-categories; there is no preview or confirmation step.
4. **Content**: the AI writes the offers and questions for each sub-category in one request, assessing programme applicability and relevant contacts in the same draft. Facts must cite a source passage; unsupported or inapplicable information is left blank and reported as a gap. Deterministic checks validate citations and literal contact values before staff review. The same page lists every sub-category with one status, from `Not generated` to `Approved`, and all gaps. Staff open each sub-category, check it against the cited evidence, edit it if necessary and approve it; the next sub-category that needs review is then opened. Edits are saved automatically. Gaps (missing, conflicting or outdated information, failed sources) show a description and suggested action, including any relevant contact.
5. **Download**: `hia.xlsx` in the HIA template layout, ready to copy into the HIA sheet, and `review-internal.xlsx` with gaps, evidence and sources for internal follow-up.

Work happens in a temporary, anonymous session: there are no accounts, and all documents and drafts are deleted after 2 hours of inactivity or 24 hours at the latest.

```mermaid
flowchart LR
    user([Staff]) --> web[Web app<br>Flask]
    web -- sources, drafts, session state --> storage[(Azure Storage<br>tables, blobs, queues)]
    storage -- convert queue --> convert[hia-convert job<br>Docling]
    storage -- generate queue --> generate[hia-generate job]
    generate --> model[Azure AI Foundry<br>language model]
    cleanup[hia-cleanup job<br>hourly] --> storage
```

The web app only handles pages and quick actions. Slow work runs in Azure Container Apps Jobs started by queue messages: `hia-convert` turns sources into text with [Docling](https://github.com/docling-project/docling), and `hia-generate` sends one structure proposal or one sub-category at a time to a language model on Azure AI Foundry. Each content-generation job uses one AI call, with programme applicability, contact conflicts and explicitly shared programme contacts handled in that same draft. Deterministic checks then validate citations and literal contact values; they do not independently establish programme applicability. Staff review the content and its gaps before approval. Every request contains the full text of all approved sources, so no search index or vector database is needed. A scheduled job deletes expired sessions.

## Requirements

The app is a Flask app with a `src/` layout, an application factory and blueprints; `uv` manages dependencies. See the [Flask best-practices guide](https://github.com/rodekruis/python-knowledge-base/tree/main/flask) for project conventions.

- Python 3.12 or newer
- [uv](https://docs.astral.sh/uv/)

## Local development

```powershell
uv sync
Copy-Item example.env .env
```

Set `SECRET_KEY` in `.env` to the output of:

```powershell
uv run python -c "import secrets; print(secrets.token_hex(32))"
```

On OneDrive folders, set `$env:UV_LINK_MODE = "copy"` before `uv` commands to avoid hardlink errors.

Start the development server:

```powershell
uv run python -m flask run --reload
```

In two more terminals, run the workers so queued sources are converted and AI requests are processed:

```powershell
uv run --env-file .env python -m build_a_hia.worker convert --loop
uv run --env-file .env python -m build_a_hia.worker generate --loop
```

The generate worker needs `FOUNDRY_ENDPOINT` and `FOUNDRY_DEPLOYMENT` (a deployment that supports structured outputs). Locally it uses `FOUNDRY_API_KEY`, or your `az login` account when the key is empty.

The app is available at http://127.0.0.1:5000. The health endpoint is `/health`. With `HIA_STORAGE_BACKEND=local`, sessions, files and queue messages are stored in `.hia-storage/` (git-ignored). The first conversion downloads Docling models; run `uv run python -m build_a_hia.worker prefetch-models` to download them up front.

### Scanned documents and OCR

Choose **Language of source** when uploading files or adding a web page or document link. Type or select a language from the suggestions; the field accepts the language name or its code. This is the source's recognition language, not the HIA output language; OCR does not translate. Web pages are not OCR'd, so the language is ignored for them and hidden in their source details; it still matters for links to scanned PDFs and images. There is no separate source-language field in context. The suggestions cover the 59 language tags reported by the installed RapidOCR version, plus its Arabic script recognizer. Each source uses one recognizer; mixed-language documents should use their main scanned language and need careful review.

PDF pages with no readable text or fewer than 30 estimated readable-text tokens are retried with full-page OCR. Image placeholders and Markdown formatting do not count as readable text. Images use OCR immediately. If OCR produces less text than native extraction, the native text is retained. The threshold is a warning heuristic, not a guarantee of completeness or recognition accuracy; token estimates use UTF-8 bytes and vary across scripts.

Sources with sparse text, unreadable pages, incomplete OCR or partial conversion show **Converted with warnings**. Review their converted-text preview before approving them. Their limitations become **Conversion problem** gaps in review and in `review-internal.xlsx`. Sources without any readable text fail and provide no citable passages. Sources with warnings remain usable; failed sources follow the existing explicit approval rules.

For failed or cancelled sources, save a different scanned-text language on the source details page before retrying. Cancel an active conversion before changing its language. Successful conversion deletes the original bytes, so converted sources, including older placeholder-only results, must be removed and added again to reconvert.

### Web-page FAQs

Static HTML conversion includes collapsed FAQ answers already present in the page: inline `display:none`, `visibility:hidden`/`collapse`, zero opacity, `hidden` and `aria-hidden` markers are removed from conversion input. Nested description-list accordion wrappers are flattened so questions and answers remain together. Scripts, templates, navigation and stylesheets are excluded; no JavaScript is executed, pages are not rendered, and external or local assets are not fetched. Content loaded only by JavaScript still requires uploading a complete document or saved PDF.

Images on web pages are not downloaded or OCR'd. OCR of every content image mostly read decorative photos and inserted noise into source text ([#30](https://github.com/rodekruis/build-a-hia/issues/30)), so text that exists only inside an image (for example a table of amounts) is not captured. The sources page warns about this; add important images by their address as separate sources (PNG, JPEG and other supported image formats are OCR'd) or upload copies. A page whose main content contains only images fails with a message asking for the images to be added directly, instead of falling back to unrelated page text. Logos, icons and explicitly decorative images are ignored.

A page with at least three headings, fewer than 30 estimated body-text tokens, and less than one quarter as much body text as heading text shows **Converted with warnings**. This conservative heuristic flags heading-only FAQs without rejecting usable text; it is not a completeness guarantee. Check the converted preview against the original page. The warning is also included as a conversion gap in review and the internal workbook. Re-add previously converted FAQ sources to recover their answers.

Web-image OCR warnings saved by older conversions are ignored when sources are loaded, so refreshing the page clears them without re-adding sources. OCR text already inserted into those sources remains until they are removed and added again. Other conversion warnings and standalone document/image warnings are retained.

## Background jobs

`python -m build_a_hia.worker` has four commands:

| Command | Purpose | Azure Container Apps Job |
| --- | --- | --- |
| `convert` | Receives one queue message, fetches/converts that source with Docling, deletes the message and exits | Event-driven, `azure-queue` scale rule on `HIA_CONVERT_QUEUE` |
| `generate` | Receives one queue message, runs a structure proposal or one sub-category's content generation, deletes the message and exits | Event-driven, `azure-queue` scale rule on `HIA_GENERATE_QUEUE` |
| `cleanup` | Deletes expired sessions plus orphaned table rows and blobs | Scheduled |
| `prefetch-models` | Downloads Docling models | Runs during `docker build` |

Set `HIA_JOB_VISIBILITY_SECONDS` higher than each job's replica timeout, so a running job keeps its message. Messages received more than `HIA_MAX_JOB_ATTEMPTS` times mark the work as failed. `HIA_MAX_SESSION_MODEL_TOKENS` caps AI usage per session; requests that would exceed it are refused before they are sent.

## Review and download

Each sub-category's content is edited and approved on its own page. Offers and questions appear in separate bordered boxes, with their fields editable inline alongside source evidence and reviewer-edit markers. Changes save automatically after a short pause in typing or when leaving a field; there is no separate Save button. Save status and errors appear beside the editor. Edits withdraw approval, and regenerating discards edits. Empty sub-categories need a keep or leave-out decision.

Top-level questions have an **Add a sub-question** control with the parent already selected. Sub-questions are indented with a left-hand accent line and have a **Remove sub-question** button; only top-level questions can add sub-questions. Parent links are fixed during editing, with no **Follow-up to** selector. Offers and top-level questions retain their own remove buttons.

The review list keeps sub-categories in their original structure order, including those already approved. Approving returns to the top of the list while any sub-category still needs review. Only the final approval (including a keep/drop decision for empty content) jumps to the download action at the bottom.

Gaps (model issues, empty sub-categories, failed or limited sources) show their description followed by a read-only suggested action. There are no action-editing, status or contact controls; previously saved actions and contacts remain visible. Default suggestions are application-defined by issue type, not LLM-generated; missing or conflicting information refers reviewers to the program team. Gaps do not block downloads and are included in the internal review workbook, not the publishable HIA workbook.

When nothing blocks export, **Download** creates a snapshot with two files:

- `hia.xlsx`: content in the HIA template layout, to copy into the real HIA Google Sheet.
- `review-internal.xlsx`: gaps, evidence and sources. Internal only; never share or publish it.

The template is pinned in `src/build_a_hia/hia_template/` and checked by SHA-256, sheet names and headers on every export. Demo rows (including the Hidden scaffolding rows), hyperlinks and comments are removed. Generated content starts on row 2, directly below the headers, with visibility set to `Show` in Categories, Sub-Categories, Offers and Q&As. Generated IDs still start at 2 for compatibility; no demo row with ID 1 is retained.

Review everything for public disclosure before copying it into a fresh HIA template. In Categories, Sub-Categories, Offers and Q&As, copy rows 2 and below into the same rows using **Paste special > Values only**. On the Referral Page, copy only the filled values in column B: text direction, language and last-updated timestamp. Nothing is published automatically. Create new downloads after edits to get an updated snapshot.

Text values are stored as literal strings, so they are not evaluated as formulas when the file is opened. Text that Google Sheets would run as a formula when pasted (starting with `=`, or `+`/`-` before a letter) blocks the export until it is edited. To change the template, add a new pinned file and update `TEMPLATE_VERSION`, the checksum and `CONTRACT` in `services/workbook.py`.

## Checks

```powershell
uv run python -m pytest --cov=build_a_hia --cov-report=term-missing
uv run ruff check .
uv run ruff format --check .
uv run ty check
```

Tests that run real Docling conversions are excluded by default. Run them with `uv run python -m pytest -m docling`.

The integration suite includes synthetic image-only English and Arabic PDFs and a blank-page regression. The Arabic fixture uses an installed Arial or DejaVu Sans font and is skipped if neither is available; no third-party PDF downloads are needed. Production verification should also run conversions with prefetched models and no network access.

Ruff also enforces Google-style docstrings (`D`) and Bandit security rules (`S`) for application code.

## Production

Set `SECRET_KEY`, `HIA_STORAGE_BACKEND=azure` and `AZURE_STORAGE_ACCOUNT_NAME` as environment variables. The web app and jobs authenticate to Azure Storage with managed identity, so leave `AZURE_STORAGE_ACCOUNT_KEY` and `FOUNDRY_API_KEY` empty in Azure; they are only a fallback for local runs. Run the WSGI app with Gunicorn:

```sh
gunicorn wsgi:app --bind 0.0.0.0:8000 --workers 2 --timeout 120
```

The Docker image uses Python 3.14 because the locked ONNX Runtime does not provide Python 3.15 wheels. It serves the web app by default; jobs override the command with `/app/.venv/bin/hia-worker convert`, `generate` or `cleanup` (the same as `python -m build_a_hia.worker`). The generate job's managed identity needs the `Cognitive Services OpenAI User` role on the Foundry resource.

To deploy to Azure Container Apps, fill in the settings at the top of [infra/deploy.cmd](infra/deploy.cmd) and run it from cmd after `az login`. It builds the image in Azure Container Registry, creates or updates one managed identity with its roles, the web app, the queue-triggered `hia-convert` and `hia-generate` jobs and the hourly `hia-cleanup` job. Run it again to deploy a new version, or pass an existing image tag to skip the build. Restrict access to the web app (Container Apps authentication or IP restrictions) before sharing its address.

### CI/CD

- [ci.yml](.github/workflows/ci.yml) runs the checks on every push and pull request.
- [deploy-prod.yml](.github/workflows/deploy-prod.yml) runs on every push to `main` (or manually): it builds the image, pushes it to the container registry, points the three jobs and then the web app at it, and checks `/health`. It only updates images; `infra/deploy.cmd` creates the resources and changes settings.
  Only one production workflow runs at a time. A new run can replace a pending run, but it does not interrupt an active deployment.

## AI Disclaimer

Parts of the code in this repository were written and reviewed with the assistance of AI tools, including large language models (LLMs). All AI-generated code has been reviewed by human contributors before being merged. The humans involved take responsibility for the correctness and quality of the code. If you have questions or concerns, please contact the maintainers.