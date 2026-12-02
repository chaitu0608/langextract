# LangExtract in the Agent Stack

> Guide written by **Chaitanya Dhamdhere** for [Agent Stack](https://github.com/chaitu0608/agent-stack).
> Upstream project: [google/langextract](https://github.com/google/langextract) by Google · License: Apache-2.0 (see LICENSE).

**Layer:** Memory — What lets a swarm stop starting from zero: project context, user memory, structured facts.

## What it is

Give it a task description and a few examples; it chunks long documents, runs parallel extraction passes with Gemini (or other models) and returns entities with attributes and character offsets. It also renders an interactive HTML view to review the grounding.

## Its job in a swarm

Structured memory. Converts reports, transcripts and pages into verifiable facts that other agents can trust and cite.

## Install

```bash
pip install langextract
```

## Quick start

```python
import langextract as lx

result = lx.extract(
    text_or_documents=open("meeting.txt").read(),
    prompt_description="Extract decisions and owners.",
    examples=[lx.data.ExampleData(
        text="Ravi will ship the API by Friday.",
        extractions=[lx.data.Extraction("decision", "ship the API by Friday",
                                        attributes={"owner": "Ravi"})])],
    model_id="gemini-flash-latest",
)
lx.io.save_annotated_documents([result], output_name="out.jsonl")
```

## Wiring it in, step by step

1. pip install langextract and set LANGEXTRACT_API_KEY (Gemini key).
2. Write a prompt description and 1–3 high-quality examples.
3. Run lx.extract over text, files or URLs.
4. Review with lx.visualize and store results (e.g. in Mem0).

## Works well with

- **MarkItDown** — Turns PDF, Word, Excel, PowerPoint, HTML, images and audio into clean Markdown. ([mirror](https://github.com/chaitu0608/markitdown))
- **Mem0** — A memory layer so agents remember users, decisions and past runs. ([mirror](https://github.com/chaitu0608/mem0))
- **GenAI Processors** — Python library for async, parallel, streaming Gemini pipelines. ([mirror](https://github.com/chaitu0608/genai-processors))

## Check it is connected

Run `npx github:chaitu0608/agent-stack doctor` — it runs `python3 -c "import langextract"` and reports this tool on the Agent Stack dashboard.

## Official documentation

https://github.com/google/langextract
