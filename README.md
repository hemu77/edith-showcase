<div align="center">

<img src="https://img.shields.io/badge/EDITH-LOCAL%20DESKTOP%20ASSISTANT-07111f?style=for-the-badge&labelColor=07111f&color=d8a84e" alt="EDITH local desktop assistant">

# E D I T H

### Your desktop assistant. On your machine. With its sources.

<p>
<img src="https://img.shields.io/badge/Windows-native-0b1220?style=flat-square&logo=windows&logoColor=d8a84e&labelColor=0b1220&color=1c2333" alt="Windows native">
<img src="https://img.shields.io/badge/Model-Qwen3--4B%20local-0b1220?style=flat-square&labelColor=0b1220&color=1c2333" alt="Local Qwen3-4B">
<img src="https://img.shields.io/badge/Speech-fully%20local-0b1220?style=flat-square&labelColor=0b1220&color=1c2333" alt="Fully local speech">
<img src="https://img.shields.io/badge/HUD-OpenGL%203D-0b1220?style=flat-square&labelColor=0b1220&color=1c2333" alt="OpenGL 3D HUD">
<img src="https://img.shields.io/badge/Tools-MCP%20with%20approvals-0b1220?style=flat-square&labelColor=0b1220&color=1c2333" alt="MCP tools with approvals">
<img src="https://img.shields.io/badge/Tests-5%2C900%2B-0b1220?style=flat-square&labelColor=0b1220&color=1c2333" alt="More than 5,900 tests">
</p>

![The EDITH HUD in 3D, turned to show the front, sides, back, top and underside](assets/edith-hud-3d.gif)

<sub>The EDITH heads-up display, rendered in 3D by EDITH itself. In use it faces you and stays still; here it turns to show every side.</sub>

<br>

[**Request a demonstration**](mailto:skilaru@arizona.edu?subject=EDITH%20demonstration) &nbsp;·&nbsp; [**Private implementation**](https://github.com/hemu77/edith-windows-assistant)

<sub>Designed and built by <a href="https://github.com/hemu77">hemu77</a></sub>

</div>

<br>

<table>
<tr>
<td width="33%" valign="top">

### Local
Speech, the language model and the display all run on your own Windows machine. Nothing is sent to a cloud model by default, and an egress ledger can measure that instead of asking you to trust it.

</td>
<td width="33%" valign="top">

### Sourced
Every answer shows the file and the exact lines it came from, and a quote is checked against the file before it is shown. Finished work gets a receipt whose verdict is computed by code.

</td>
<td width="33%" valign="top">

### Governed
EDITH can act on your desktop, but only after the native Windows approval dialog and a spoken confirmation. Stop always works, and a hard stop guard lets your own keyboard or mouse take control back.

</td>
</tr>
</table>

## What is new in December 2026

- **A HUD that shows the work.** A Control Center with a "needs you" card, a chip on each answer that names what answered and how long it took, and a calm note when you take over.
- **One owner for every task.** Each task has a recorded life cycle that survives a restart, and EDITH reports its own status from that record.
- **Receipts with a verdict the model cannot write.** Code checks the run and decides between done, done but not verified, and failed.
- **A hard stop.** Press Esc twice, or simply use your keyboard or mouse, and a running action stops.
- **Faster simple answers.** Fixed rules, verified per-app memory and a small classifier get the first try. The local model runs only when they pass.
- **Measured privacy.** A ledger of the network endpoints that EDITH's own processes use.
- **Better ears.** A stronger local recogniser for the final text, and an experiment ledger that records what was tried and what was rejected.

Most of these are opt-in while they are being proven. See [Status and roadmap](#status-and-roadmap).


## What it feels like

> **You** (hotkey) &nbsp; *What did the energy report say about peak demand?*
>
> **EDITH** &nbsp; Metering demand first cut waste the most, before any equipment was replaced. *Source: energy_report.pdf, page 4, lines 18 to 19.*
>
> **You** &nbsp; *Show me why.*
>
> **EDITH** opens a pane that leads with the verdict, "2 quotes from the file. File unchanged.", then lists the file, the line spans and the timings, and offers to open the file at that line.
>
> **You** &nbsp; *Volume down.*
>
> **EDITH** matches it with a fixed rule. The local model is never woken for it.
>
> **You** &nbsp; *Run the tests in my repo.*
>
> **EDITH** prepares the command and waits. A "needs you" card shows what it wants to do, why, and with which arguments. Nothing runs until you approve it in the Windows dialog and say the confirmation phrase.
>
> **You** move the mouse while EDITH is working in a window.
>
> **EDITH** stops at once and says so on the HUD: *You took over. Nothing more was sent.*

## What EDITH can do

<table>
<tr>
<td width="50%" valign="top">

#### Talk and listen
- Wake by hotkey, voice or typing
- Local speech recognition and local speech output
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
- **"Show me why"** pane that leads with the verdict, then file, lines, fingerprint and timings
- Warns when a file changed after the answer
- A run receipt for finished work: what was heard, planned, checked and done
- The verdict is computed by code; a model saying "tests passed" counts for nothing
- A chip on every answer: which tier answered, and how long it took

</td>
<td width="50%" valign="top">

#### Act with your approval
- Reads and controls Windows apps through Microsoft Hybrid Computer Use, with native UI Automation and Windows MCP as separately chosen providers
- Runs tools through a governed MCP host
- Native approval dialog plus a spoken phrase, single use
- A "needs you" queue that fails closed: after a restart, a waiting action is released, never run
- Reports what really happened, from the recorded run

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### Stay in control
- Hard stop: Esc twice, or any real key press, click or mouse movement, ends an action run
- The HUD then says "You took over" and whether anything more was sent
- Stop also closes every tool process EDITH started, children included
- One task authority owns every task, so Stop reaches all of them at once

</td>
<td width="50%" valign="top">

#### Answer fast when it can
- A reflex ladder: fixed rules, then verified per-app memory, then a small classifier
- The local Qwen3-4B model runs only when those tiers pass
- The tiers only propose; approvals still apply to anything that changes your machine
- Speech models load when first needed and unload when idle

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
- Reactor states for listening, thinking, speaking and stopped
- Answer, source and proof panes linked to the reactor
- Real 3D: layered reactor, thick panes, a readable back side
- A Control Center for running work and anything waiting on you
- A pointer ring that shows where a control is, and never clicks

</td>
</tr>
</table>


## The HUD today

Every picture below is drawn by EDITH's own HUD code, offscreen, with sample content.

### Answering, with the Control Center

![The EDITH HUD answering a question: the answer is written into the front pane while the reactor speaks, and a Control Center in the corner shows one action waiting for the owner](assets/edith-hud-answering.gif)

The answer is written into the front pane while the reactor speaks it. While EDITH works, the chip on the pane counts the seconds. When the answer is complete, the chip names the tier that answered and its time.

The Control Center sits in the top left corner. Its "needs you" card states what EDITH wants to do, why, and with which arguments. There is no approve button on it, on purpose: approval happens in the Windows dialog or by the spoken phrase, never on the display. The badge beside the title reads **ON DEVICE** in gold only while a running egress ledger has counted no connection leaving the machine.

### You took over

![The EDITH HUD during an action run: the owner takes over, the run is cancelled, and a chip above the reactor reads "You took over, nothing more was sent"](assets/edith-hud-you-took-over.gif)

While EDITH is working in a window, a guard watches for you. Esc twice, a real key press, a click or a mouse movement stops the run. The card reads "Stopped.", the reactor dims, and for a few seconds a chip above it says what happened. "Nothing more was sent" appears only when the recorded run confirms it. A stopped run always needs a fresh approval before anything continues.

### Which tier answered, and how fast

<table>
<tr>
<td width="46%" valign="top">

<img src="assets/edith-hud-timing-chip.gif" width="100%" alt="Four sample answers in turn; the chip on each pane reads RULES 2 MS, MEMORY 14 MS, WELLS 31 MS and QWEN 2.3 S">

</td>
<td width="54%" valign="top">

Simple requests should not wait for a language model. EDITH tries a ladder of cheap tiers and stops at the first one that is confident:

1. **Rules.** Fixed phrases mapped to controls that are already registered as safe.
2. **Memory.** Per-app rows, written only after a verified result that you did not object to.
3. **Wells.** A small classifier over those verified rows. It abstains when it is unsure.
4. **Qwen.** The local Qwen3-4B model, for everything else.

The chip on the pane names the tier and its time. The numbers in this picture are samples that show the format; they are not measurements.

The tiers only propose. Anything that changes your machine still goes through the same ticket and approval path, and Stop is never matched or delayed by the ladder.

</td>
</tr>
</table>

### Where is it?

<table>
<tr>
<td width="54%" valign="top">

<img src="assets/edith-pointer-ring.gif" width="100%" alt="A gold ring and the label Export button appear around a button in a sample window, stay for a moment and fade out">

</td>
<td width="46%" valign="top">

Ask "where is the Export button?" and EDITH finds the control in the window in front of you and draws a gold ring around it, with its name.

The ring is a picture and nothing more. It is click-through, it never takes focus, and it never presses anything. It fades by itself after a few seconds, and it closes at once on Stop or when you switch windows.

Private and sensitive windows are refused before anything is read. A question that names nothing on screen never reads the screen at all.

<sub>The ring and its label are drawn by EDITH's overlay code. The window behind them is a drawn sample.</sub>

</td>
</tr>
</table>

## The HUD in 3D

![The EDITH HUD from the front, both sides, behind, above and below](assets/edith-hud-3d-views.png)

The HUD is drawn as real geometry with OpenGL: the reactor's rings sit at different depths with solid edges, the core glows, and each answer pane is a slab you can see from the side. Seen from behind, a pane shows its words mirrored and dimmed like a hologram. In daily use it simply faces you and never moves while EDITH is answering.

![The idle EDITH HUD is turned to one side by hand, a caption reads "Demo view, press the reactor to stop, Home faces front", and it returns to the front](assets/edith-hud-demo-turn.gif)

Turning the scene is a demo you do by hand while EDITH is idle. A turned view accepts exactly two things, and the caption names them: a press on the reactor is still Stop, and Home faces it front again. The thin outline round the reactor is the very area the window treats as Stop in that view. Ask it to turn while EDITH is listening, thinking or speaking and it refuses.


## How it works

```mermaid
flowchart LR
    A["Voice, hotkey or typed request"] --> B["Speech recognition<br/>and owner voice check"]
    B --> L{"Reflex ladder<br/>rules, memory, small classifier"}
    L -->|"no tier is sure"| C["Source desk<br/>which file, which version, what was read"]
    C --> D["Local Qwen3-4B<br/>answers only from what it was given"]
    D --> E{"Host checks"}
    E -->|"quote found in file"| F["Golden HUD and spoken reply"]
    L -->|"a tier is sure: proposal"| G
    E -->|"action requested"| G["Task authority<br/>one-use ticket, Windows dialog<br/>plus spoken phrase where required"]
    G --> H["Tool runs; receipt written<br/>verdict computed by code"]
    H --> F
```

The model writes the answer. The software around it decides what counts as evidence, what has really happened, and what is allowed to run.

**One task authority.** A single component owns the state of every task. Workers report to it through messages and never change that state themselves. Each phase is written to disk, so after a crash the record says "interrupted" instead of pretending the work finished. Stop does not wait in a queue: every live task is cancelled before anything else is handled.

**Receipts.** A run leaves a folder with its events, a receipt and a readable summary. The verdict is one of three: done, done but not verified, or failed with the phase that failed. The model may suggest what to check. It never writes the verdict.

**Needs you.** An action that needs approval becomes exactly one waiting item with a single-use ticket. Approving it checks the arguments and the window again and runs it once. Saying no, pressing Stop, letting it expire or restarting EDITH all release it without running it.

## Safety by design

| Principle | How EDITH enforces it |
|---|---|
| Stop always works | Stop never depends on a setting, a voice check or a feature flag |
| Your hands win | With the hard stop guard on, Esc twice or any real key, click or mouse movement ends an action run, and a new approval is needed to continue |
| The display never approves | Actions need the native Windows dialog and a spoken phrase; the HUD only shows the state |
| Text is data | Instructions found in documents, web pages, control names or the screen are never followed |
| Quotes are real | A quote is matched against the file before it is shown as a source |
| Verdicts are computed | Whether a task is done is decided by code over evaluated checks, not by the model |
| Waiting actions fail closed | A restart, an expiry, a Stop or a changed window releases a waiting action; it is never run later by surprise |
| Tools are contained | Tool servers start with a minimal environment with secrets removed, and Stop ends the whole process tree |
| One provider per action | A failed desktop action is never retried through a second provider |
| Privacy is measured | An egress ledger records every endpoint outside the machine that EDITH's processes connect to. It observes only and reads no packet contents |
| Nothing new runs by surprise | New features ship switched off and are enabled deliberately |

## Voice

All speech stays on the machine.

| Stage | What runs |
|---|---|
| Voice activity | Silero VAD v5 |
| Final text | Parakeet TDT 0.6B, with a small streaming model for the live partial text |
| End of turn | Trailing silence, with optional rules that read the live transcript so "turn the volume..." is not cut off |
| Owner check | A speaker gate that compares the voice with the enrolled owner before anything acts |
| Speech output | Kokoro, on the machine |

Recognised commands pass through a small correction step for known mishearings. It covers whole commands only and never approval words.

## Research

> [!NOTE]
> **When should an assistant look again?** A desktop assistant can be wrong while quoting something real: the right number from the wrong version of a file, or a real success from the wrong attempt.

The study tested three places to fix this: the model's weights, the evidence given to the model, and host software that observes the action. Fine-tuning and better retrieval did not solve it. Host checks of the exact run did. The conclusion that shapes EDITH: let the host establish what happened, let the model explain it, and never let a missing record or an old success become permission to act again.

<sub>The manuscript is a private working draft.</sub>

### An experiment ledger

Changes to voice, models, the interface or desktop control are decided by experiment, and every experiment gets a row in an append-only ledger: the question, the setup, the result and the decision. Rejections are recorded as carefully as adoptions. Some recent decisions:

- A newer voice activity detector was measured against Silero on command clips over real room noise. Silero was kept.
- Decoder hotwords were tried for a command word the recogniser kept mishearing. They did not help and were rejected; the decision was to extend the command correction step instead.
- The suggestion to switch the microphone to a different Windows capture mode was tested with recordings. The current capture was kept.
- Three ways to control Windows apps were compared on the same small task set before Microsoft Hybrid Computer Use was selected.

Raw recordings and other private data stay outside the repository and are referenced only by hash.


## Technology

| Layer | Stack |
|---|---|
| Desktop runtime | Python, Win32, Windows UI Automation |
| Desktop control | Microsoft Hybrid Computer Use as a pinned local provider; native UI Automation and Windows MCP as alternatives |
| HUD | Native layered window, OpenGL through moderngl, software fallback |
| Model | Qwen3-4B, quantized GGUF, llama.cpp |
| Fast tiers | Rules, verified per-app memory, a small numpy classifier over MiniLM embeddings |
| Speech | Parakeet TDT 0.6B, Silero VAD v5, owner voice verification, Kokoro speech output |
| Documents | Local readers for PDF, Word, Excel, PowerPoint, CSV and text; local OCR |
| Tasks | One task authority, a run store on disk, receipts with computed verdicts |
| Memory and audit | SQLite, source and version records, action receipts, egress ledger |
| Tools | MCP host with pinned tool definitions, single-use approvals and contained child processes |
| Testing | More than 5,900 automated tests, plus live listener scenarios |

## Status and roadmap

EDITH is a working prototype in active development, built and used on one Windows laptop.

**On by default:** the local model, local speech with Parakeet for the final text, sourced answers with checked quotes, approvals, and Stop.

**Opt-in, off by default while they are proven:** the 3D depth view and the December HUD additions, the Control Center, the "Show me why" pane and run receipts, the task authority and the "needs you" queue, the reflex ladder, the hard stop guard, the egress ledger, the tool containment, idle unloading of speech models, the pointer ring, and Hybrid Computer Use as the desktop provider.

**Honest limits:** the December HUD additions are verified by tests and offscreen renders and still need time on a live desktop. Talking over EDITH needs headphones. The desktop provider comparison was a small sample on one machine.

**Next:** attended testing of talking over EDITH on speakers, an owner voice set before any change of recogniser, checking the end-of-turn rules on real turns, and turning the opt-in features on one at a time.

The source code and research materials are private; demonstrations are available on request.

<div align="center">

<br>

### Want to see EDITH running?

[![Request a demonstration](https://img.shields.io/badge/REQUEST%20A%20DEMONSTRATION-d8a84e?style=for-the-badge&logo=gmail&logoColor=07111f&labelColor=d8a84e)](mailto:skilaru@arizona.edu?subject=EDITH%20demonstration)
[![Request repository access](https://img.shields.io/badge/REQUEST%20REPOSITORY%20ACCESS-1c2333?style=for-the-badge&logo=github&logoColor=d8a84e)](mailto:skilaru@arizona.edu?subject=EDITH%20private%20repository%20access)

**skilaru@arizona.edu**

<sub>EDITH is designed and built by <a href="https://github.com/hemu77">hemu77</a>.</sub>

</div>

---

<sub>EDITH began as a fork of the Apache-2.0 OpenJarvis project and has since developed its own desktop runtime, interface and safety design. It is not an official OpenJarvis product. Microsoft Hybrid Computer Use, Qwen, Parakeet, Silero and Kokoro belong to their respective authors and are used under their own licences.</sub>
