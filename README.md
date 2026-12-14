# Smart Assistant

Smart Assistant is a voice-enabled Windows assistant for looking up answers in PDF manuals and getting spoken replies. It also has a general chat tab for questions and tool requests.

## See it in action

[Watch the 15-second PDF lookup walkthrough](smart-assistant-walkthrough.mp4) · [View the Assistant tab](assistant-workspace.jpg)

![Smart Assistant PDF RAG tab with the E04 result and a citation to page 1](pdf-rag-result.jpg)

**Live weather lookup for Panaji**

![Smart Assistant showing current weather for Panaji in the Assistant tab](weather-tool-demo.png)

**Image understanding**

![Smart Assistant describing the contents of an uploaded motorcycle photo](image-understanding-demo.png)

## Try the example

Open the [fictional equipment guide](sample-equipment-guide.pdf) and try the question below in the **PDF RAG** tab.

> What does error E04 mean?

Page 1 says that the sample unit reports E04 when airflow stays below the configured target for 30 seconds. The assistant can show the supporting PDF page so a technician can check the answer.

## What it does

- **Voice in both tabs.** Stop recording to transcribe and send the request automatically. The browser reads the reply aloud. The default Vosk configuration supports English and Hindi dictation.
- **PDF question answering.** Upload a PDF, follow chunking and embedding progress, then ask a question and open the cited page.
- **Tool and model routing.** GPT‑OSS 20B handles chat and tool selection. Qwen handles image questions and takes over if the primary model request fails. Available tools include webcam capture, OCR, and PDF export.

## How it works

```mermaid
flowchart LR
    A["Microphone"] --> STT["Local Vosk"]
    STT --> P["GPT-OSS voice cleanup"]
    B["Typed request"] --> R["FastAPI and LangGraph"]
    P --> R
    C["Uploaded PDF"] --> I["Local FastEmbed and FAISS"]
    I -->|"Relevant passages and page references"| R
    R --> M["GPT-OSS 20B or Qwen via Groq"]
    R --> T["Local and configured tools"]
    R --> S["Browser speech synthesis"]
```

The Windows app handles transcription and PDF indexing locally. For cloud-generated answers, relevant text or selected images may be sent to Groq.

## Pilot scope

Start with one service team, a small set of approved manuals, and real lookup questions. Compare answer accuracy and lookup time with the team's current process.

This repository is a portfolio showcase. It contains a fictional document and demo material.
