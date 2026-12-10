<div align="center">

<img src="https://img.shields.io/badge/EDITH-LOCAL%20DESKTOP%20ASSISTANT-07111f?style=for-the-badge&labelColor=07111f&color=d8a84e" alt="EDITH local desktop assistant">

# E D I T H

### Your desktop assistant. On your machine. With its sources.

<p>
<img src="https://img.shields.io/badge/Windows-native-0b1220?style=flat-square&logo=windows&logoColor=d8a84e&labelColor=0b1220&color=1c2333" alt="Windows native">
<img src="https://img.shields.io/badge/Model-Qwen3--4B%20local-0b1220?style=flat-square&labelColor=0b1220&color=1c2333" alt="Local Qwen3-4B">
<img src="https://img.shields.io/badge/HUD-OpenGL%203D-0b1220?style=flat-square&labelColor=0b1220&color=1c2333" alt="OpenGL 3D HUD">
<img src="https://img.shields.io/badge/Tools-MCP%20with%20approvals-0b1220?style=flat-square&labelColor=0b1220&color=1c2333" alt="MCP tools with approvals">
<img src="https://img.shields.io/badge/Tests-4%2C000%2B-0b1220?style=flat-square&labelColor=0b1220&color=1c2333" alt="4,000+ tests">
</p>

![The EDITH HUD in 3D, turned to show the front, sides, back, top and underside](assets/edith-hud-3d.gif)

<sub>The EDITH heads-up display, rendered in 3D by EDITH itself. In use it faces you and stays still; here it turns to show every side.</sub>

<br>

[**Request a demonstration**](mailto:skilaru@arizona.edu?subject=EDITH%20demonstration) &nbsp;·&nbsp; [**Private implementation**](https://github.com/hemu77/edith-windows-assistant)

</div>

<br>

<table>
<tr>
<td width="33%" valign="top">

### Local
Speech, the language model and the display all run on your own Windows machine. Nothing is sent to a cloud model by default.

</td>
<td width="33%" valign="top">

### Sourced
Every answer shows the file and the exact lines it came from, and a quote is checked against the file before it is shown.

</td>
<td width="33%" valign="top">

### Governed
EDITH can act on your desktop, but only after the native Windows approval dialog and a spoken confirmation. Stop always works.

</td>
</tr>
</table>

## What it feels like

> **You** (hotkey) &nbsp; *What did the energy report say about peak demand?*
>
> **EDITH** &nbsp; Metering demand first cut waste the most, before any equipment was replaced. *Source: energy_report.pdf, page 4, lines 18 to 19.*
>
> **You** &nbsp; *Show me why.*
>
> **EDITH** opens a pane with the file, the line span, the file's fingerprint and the timings, and offers to open the PDF at that line.
>
> **You** &nbsp; *Run the tests in my repo.*
>
> **EDITH** prepares the command and waits. Nothing runs until you approve it in the Windows dialog and say the confirmation phrase.
>
> **You** &nbsp; *Stop.*
>
> **EDITH** stops speaking and cancels the turn at once.

## What EDITH can do

<table>
<tr>
<td width="50%" valign="top">

#### Talk and listen
- Wake by hotkey, voice or typing
- Local speech recognition and speech output
- Checks the owner's voice before acting
- **Stop** is instant: voice, hotkey or a click on the reactor
- Interrupt her by talking over her (with headphones)
- Speaks the answer while it is still being written
- Stays quiet and answers on screen while you are on a call

</td>
<td width="50%" valign="top">

#### Read your documents
- PDF, Word, Excel, PowerPoint, CSV, Markdown and text
- Scanned PDFs through local OCR
- Quotes the exact lines it used
- Compares pinned sources and labels each claim
- Searches a whole folder with line-level proof
- Says "I don't know" instead of guessing
- Ignores instructions planted inside documents

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### Show its work
- **"Show me why"** pane: file, lines, fingerprint and timings
- Warns when a file changed after the answer
- A proof strip under every sourced answer
- A timing receipt for every turn, wake to first word

</td>
<td width="50%" valign="top">

#### Act with your approval
- Reads Windows apps through UI Automation
- Runs tools through a governed MCP host
- Native approval dialog plus a spoken phrase, single use
- Reports what really happened, from the recorded run
- Task lists and local handoff notes

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### Remember what you choose
- Personal facts you save on purpose, searchable and deletable
- Session recall that never leaks between sessions
- Your documents are never trained into the model

</td>
<td width="50%" valign="top">

#### The golden HUD
- Transparent overlay that sits beside your work
- Reactor states for listening, thinking and speaking
- Answer, source and proof panes linked to the reactor
- Real 3D: layered reactor, thick panes, a readable back side

</td>
</tr>
</table>

## The HUD in 3D

![The EDITH HUD from the front, both sides, behind, above and below](assets/edith-hud-3d-views.png)

The HUD is drawn as real geometry with OpenGL: the reactor's rings sit at different depths with solid edges, the core glows, and each answer pane is a slab you can see from the side. Seen from behind, a pane shows its words mirrored and dimmed like a hologram. In daily use it simply faces you and never moves while EDITH is answering.

## How it works

```mermaid
flowchart LR
    A["Voice, hotkey or typed request"] --> B["Speech recognition<br/>and owner voice check"]
    B --> C["Source desk<br/>which file, which version, what was read"]
    C --> D["Local Qwen3-4B<br/>answers only from what it was given"]
    D --> E{"Host checks"}
    E -->|"quote found in file"| F["Golden HUD and spoken reply"]
    E -->|"action requested"| G["Windows approval dialog<br/>plus spoken phrase"]
    G --> H["Tool runs; result recorded"]
    H --> F
```

The model writes the answer. The software around it decides what counts as evidence, what has really happened, and what is allowed to run.

## Safety by design

| Principle | How EDITH enforces it |
|---|---|
| Stop always works | Stop never depends on a setting, a voice check or a feature flag |
| The display never approves | Actions need the native Windows dialog and a spoken phrase |
| Text is data | Instructions found in documents, web pages or the screen are never followed |
| Quotes are real | A quote is matched against the file before it is shown as a source |
| Nothing new runs by surprise | New features ship switched off and are enabled deliberately |

## Research

> [!NOTE]
> **When should an assistant look again?** A desktop assistant can be wrong while quoting something real: the right number from the wrong version of a file, or a real success from the wrong attempt.

The study tested three places to fix this: the model's weights, the evidence given to the model, and host software that observes the action. Fine-tuning and better retrieval did not solve it. Host checks of the exact run did. The conclusion that shapes EDITH: let the host establish what happened, let the model explain it, and never let a missing record or an old success become permission to act again.

<sub>The manuscript is a private working draft.</sub>

## Technology

| Layer | Stack |
|---|---|
| Desktop runtime | Python, Win32, Windows UI Automation |
| HUD | Native layered window, OpenGL through moderngl, software fallback |
| Model | Qwen3-4B, quantized GGUF, llama.cpp |
| Speech | Local recognition, owner voice verification, local speech output |
| Documents | Local readers for PDF, Word, Excel, PowerPoint, CSV and text; local OCR |
| Memory and audit | SQLite, source and version records, action receipts |
| Tools | MCP host with pinned tool definitions and single-use approvals |
| Testing | More than 4,000 automated tests, plus live listener scenarios |

## Status

EDITH is a working prototype in active development. The source code and research materials are private; demonstrations are available on request.

<div align="center">

<br>

### Want to see EDITH running?

[![Request a demonstration](https://img.shields.io/badge/REQUEST%20A%20DEMONSTRATION-d8a84e?style=for-the-badge&logo=gmail&logoColor=07111f&labelColor=d8a84e)](mailto:skilaru@arizona.edu?subject=EDITH%20demonstration)
[![Request repository access](https://img.shields.io/badge/REQUEST%20REPOSITORY%20ACCESS-1c2333?style=for-the-badge&logo=github&logoColor=d8a84e)](mailto:skilaru@arizona.edu?subject=EDITH%20private%20repository%20access)

**skilaru@arizona.edu**

</div>

---

<sub>EDITH began as a fork of the Apache-2.0 OpenJarvis project and has since developed its own desktop runtime, interface and safety design. It is not an official OpenJarvis product.</sub>
