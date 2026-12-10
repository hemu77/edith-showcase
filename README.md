<div align="center">

<img src="https://img.shields.io/badge/EDITH-LOCAL%20DESKTOP%20ASSISTANT-07111f?style=for-the-badge&labelColor=07111f&color=d8a84e" alt="EDITH local desktop assistant">

# E D I T H

### A Windows voice assistant that runs on your own machine and shows its sources.

![EDITH golden HUD: answer panes linked to the reactor, with layers at different depths](assets/edith-hud-3d.gif)

<sub>The native HUD design, with depth layers added for this page.</sub>

[Request a demonstration](mailto:skilaru@arizona.edu?subject=EDITH%20demonstration) · [Private implementation](https://github.com/hemu77/edith-windows-assistant)

</div>

## What EDITH is

EDITH is a personal desktop assistant for Windows. You press a hotkey or speak, ask about a file, a window or a task, and the answer appears in a golden heads-up display next to your work, with the file and lines it came from.

Everything runs locally: speech recognition, the language model (Qwen3-4B, quantized) and the display. By default nothing is sent to a cloud model.

It is also a research test bed for one question: when an assistant tells you what happened on your desktop, how do you make sure it is talking about the right file version and the right attempt?

## What it does today

| You ask | EDITH does |
|---|---|
| "What does this report say about revenue?" | Reads the open or named file (PDF, Word, CSV, text; Excel and PowerPoint in testing), answers in a few sentences and quotes the exact lines it used |
| "Compare these two pages" | Answers from both pinned sources and labels which source each claim came from |
| "Run the tests in my repo" | Prepares the action, then waits for you to approve it in a native Windows dialog and say the confirmation phrase |
| "Stop" | Stops speaking and cancels the turn at once, in every mode |
| "Did that last run succeed?" | Answers from the recorded result of that exact run, not from the model's memory |

If the answer is not in the source, EDITH says so instead of guessing.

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
   golden HUD (native, layered) + spoken reply
```

The model writes the answer. The host software around it decides what counts as evidence, what has really happened, and what is allowed to run.

## Safety design

- **Stop always works.** It is never behind a setting, a voice check or a feature flag.
- **The HUD never approves anything.** Actions go through the native Windows dialog plus a spoken phrase.
- **Text is data.** Instructions found inside a document, a web page or a screen are never followed.
- **Quotes are checked.** A quote shown as a source must exist in that file.
- **New features ship switched off** and are turned on only after they are measured.

## Measured results

Numbers below were measured on one Windows laptop with the local model. Grading is automatic unless noted.

| What was measured | Before | After |
|---|---|---|
| Questions answered correctly about 28 real local files (146 questions) | 34 | 53 |
| Excel and PowerPoint questions answered (23 questions) | 0, all errors | 14 correct |
| Reporting whether a process run really succeeded (32 questions) | 24 with the plain model | 32 with EDITH's host checks |
| Spoken status requests on a physical laptop | | 3 of 3 correct, no duplicate launches |

Things that did not work yet are reported too: talking over EDITH to interrupt her (barge-in) stops speech in 695 ms at p95 against a 300 ms target, so it stays off.

## Research

The research asks where an assistant's "it already happened" mistakes should be fixed: in the model weights, in the evidence given to the model, or in host software that observes the action.

| Approach | Result |
|---|---|
| Fine-tuning the model (LoRA) | Exact answers rose from 84 to 108 of 144, but it rejected all 3 valid approvals the base model accepted. Not deployed. |
| Better retrieval | The needed evidence was retrieved 128 of 128 times, yet no setup solved a whole question bundle (0 of 32) |
| Forcing valid JSON output | Malformed output fell from 20 to 0, but invented numbers rose from 2 of 16 to 16 of 16 |
| Host checks of the exact run | 32 of 32, against 24 of 32 for the plain model |
| Exact commit comparison on public code reviews | 28 of 28, against 14 of 28 |

**Conclusion:** let the host establish what happened and let the model explain it. Neither a missing record nor an old success should become permission to act again.

The manuscript is a private working draft (8 November 2026), not peer reviewed. Most fixtures are synthetic, the physical test is one laptop and three requests, and no second lab has reproduced the results.

## Technology

| Layer | Stack |
|---|---|
| Desktop runtime | Python, Win32 and Windows UI Automation |
| HUD | Native layered window, OpenGL through moderngl, software fallback |
| Model | Qwen3-4B, quantized GGUF, llama.cpp |
| Speech | Local recognition, owner voice verification, local speech output |
| Documents | Local readers for PDF, Word, CSV and text with size limits; Excel and PowerPoint in testing |
| Memory and audit | SQLite, source and version records, action receipts |
| Tools | MCP host with pinned tool definitions and one-use approvals |
| Testing | About 4,000 automated tests, plus live listener scenarios |

## Status

EDITH is a working prototype, not a released product. The source code and the research materials are private.

<div align="center">

### Contact **skilaru@arizona.edu** for a demonstration or repository access

[![Request private repository access](https://img.shields.io/badge/REQUEST%20REPOSITORY%20ACCESS-C62828?style=for-the-badge&logo=gmail&logoColor=white)](mailto:skilaru@arizona.edu?subject=EDITH%20private%20repository%20access)

</div>

## Attribution

EDITH began as a fork of the Apache-2.0 OpenJarvis project and has since developed its own desktop runtime, interface and safety design. It is not an official OpenJarvis product.
