<div align="center">

<img src="https://img.shields.io/badge/EDITH-LOCAL%20DESKTOP%20ASSISTANT-07111f?style=for-the-badge&labelColor=07111f&color=d8a84e" alt="EDITH local desktop assistant">

# E D I T H

### A Windows voice assistant that runs on your own machine and shows its sources.

![The EDITH HUD in 3D, turned to show the front, sides, back, top and underside](assets/edith-hud-3d.gif)

<sub>The EDITH HUD rendered in 3D. In use it faces you and stays still; here it is turned to show every side.</sub>

[Request a demonstration](mailto:skilaru@arizona.edu?subject=EDITH%20demonstration) · [Private implementation](https://github.com/hemu77/edith-windows-assistant)

Voice and hotkey · Local model · Source-backed answers · Approved actions only

</div>

## What EDITH is

EDITH is a personal desktop assistant for Windows. Press a hotkey or say her name, ask about a file, a window or a task, and the answer appears in a golden heads-up display beside your work, with the exact file and lines it came from.

Speech recognition, the language model (Qwen3-4B) and the display all run on your own machine. By default nothing is sent to a cloud model.

## What EDITH can do

### Talk and listen
- Wake by hotkey, by voice, or by typing.
- Local speech recognition and local speech output.
- Recognises the owner's voice before acting on spoken commands.
- **Stop** works instantly, by voice, hotkey or a click on the reactor, in every mode.
- Talk over her to interrupt (barge-in, with headphones).
- A bare hotkey press with no words never triggers an answer.
- Streams the answer aloud while it is still being written.
- Goes quiet and answers on screen only while you are on a call.

### Read your documents
- Reads PDF, Word, Excel, PowerPoint, CSV, Markdown and text files, including scanned PDFs through local OCR.
- Answers from the open file or one you name, and quotes the exact lines it used.
- Pins sources and compares them, labelling which source each claim came from.
- Searches a whole folder you choose and answers with line-level proof from each file.
- Says "I don't know" when the answer is not in the source, instead of guessing.
- Refuses a file it cannot read rather than falling back to a different one.
- Ignores instructions hidden inside documents.

### Show its work
- **"Show me why":** opens a pane with the cited file, line span, file hash and timings for the last answer, and opens the file at that line.
- Warns when a file has changed since the answer was given.
- A proof strip under each answer shows that the quote was found in the file.
- A latency receipt for every turn, from wake to first spoken word.

### Act on the desktop, with your approval
- Reads Windows controls and application state through UI Automation.
- Runs registered tools through a governed MCP host with pinned tool definitions.
- Every action is previewed, then waits for the native Windows approval dialog plus a spoken phrase. Approvals are single-use.
- Reports results from the recorded outcome of that exact run, never from the model's memory.
- Keeps owner task lists and local handoff notes.

### Remember what you choose
- Personal memory of facts you explicitly save, searchable and deletable by ID.
- Temporary session recall that does not leak between sessions.
- No private documents are ever trained into the model.

### The golden HUD
- Native, transparent, layered Windows overlay with a golden reactor and answer panes.
- Ring states for listening, thinking and speaking; click the ring to stop.
- Panes for questions, answers, sources and proof, linked back to the reactor.
- OpenGL rendering with a 3D depth mode and an automatic software fallback.

## How it works

```text
 voice / hotkey / typed
          │
   speech recognition ── owner voice check
          │
   router ── source desk (which file, which version, what was read)
          │
   local Qwen3-4B ── answers only from the passages it was given
          │
   host checks ── quote must exist in the file · actions need approval
          │
   golden HUD + spoken reply
```

The model writes the answer. The host software around it decides what counts as evidence, what has really happened and what is allowed to run.

## Safety by design

- **Stop always works.** It never depends on a setting, a voice check or a feature flag.
- **The HUD never approves anything.** Actions need the native Windows dialog plus a spoken phrase.
- **Text is data.** Instructions inside a document, a web page or the screen are never followed.
- **Quotes are checked** against the file before they are shown as a source.
- **New features ship switched off** and are enabled deliberately.

## Research

EDITH is also a research test bed for one question: when an assistant says what happened on your desktop, how do you make sure it is talking about the right file version and the right attempt?

The study compared fixing this in the model weights, in the evidence given to the model, and in host software that observes the action. Fine-tuning and better retrieval did not solve it; host checks of the exact run did. The conclusion: let the host establish what happened and let the model explain it, and never let a missing record or an old success become permission to act again. The manuscript is a private working draft.

## Technology

| Layer | Stack |
|---|---|
| Desktop runtime | Python, Win32 and Windows UI Automation |
| HUD | Native layered window, OpenGL through moderngl, software fallback |
| Model | Qwen3-4B, quantized GGUF, llama.cpp |
| Speech | Local recognition, owner voice verification, local speech output |
| Documents | Local readers for PDF, Word, Excel, PowerPoint, CSV and text; local OCR |
| Memory and audit | SQLite, source and version records, action receipts |
| Tools | MCP host with pinned tool definitions and single-use approvals |
| Testing | About 4,000 automated tests plus live listener scenarios |

## Status

EDITH is a working prototype under active development. The source code and research materials are private.

<div align="center">

### Contact **skilaru@arizona.edu** for a demonstration or repository access

[![Request private repository access](https://img.shields.io/badge/REQUEST%20REPOSITORY%20ACCESS-C62828?style=for-the-badge&logo=gmail&logoColor=white)](mailto:skilaru@arizona.edu?subject=EDITH%20private%20repository%20access)

</div>

## Attribution

EDITH began as a fork of the Apache-2.0 OpenJarvis project and has since developed its own desktop runtime, interface and safety design. It is not an official OpenJarvis product.
