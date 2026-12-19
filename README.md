<div align="center">

<img src="https://img.shields.io/badge/EDITH-LOCAL%20DESKTOP%20ASSISTANT-07111f?style=for-the-badge&labelColor=07111f&color=d8a84e" alt="EDITH local desktop assistant">

# E D I T H

### Your desktop assistant. On your machine. With its sources.

<p>
<img src="https://img.shields.io/badge/Windows-native-0b1220?style=flat-square&logo=windows&logoColor=d8a84e&labelColor=0b1220&color=1c2333" alt="Windows native">
<img src="https://img.shields.io/badge/AI-fully%20on%20device-0b1220?style=flat-square&labelColor=0b1220&color=1c2333" alt="AI fully on device">
<img src="https://img.shields.io/badge/Speech-fully%20local-0b1220?style=flat-square&labelColor=0b1220&color=1c2333" alt="Fully local speech">
<img src="https://img.shields.io/badge/HUD-3D-0b1220?style=flat-square&labelColor=0b1220&color=1c2333" alt="3D HUD">
<img src="https://img.shields.io/badge/Actions-approval%20first-0b1220?style=flat-square&labelColor=0b1220&color=1c2333" alt="Actions need approval first">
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
- **Tasks that survive a restart.** EDITH keeps an honest record of what each task is doing and reports its own status from it.
- **Receipts with a verdict the model cannot write.** Code checks the run and decides between done, done but not verified, and failed.
- **A hard stop.** Press Esc twice, or simply use your keyboard or mouse, and a running action stops.
- **Faster simple answers.** Simple requests take a fast path and never wait for the language model.
- **Measured privacy.** A ledger of the network endpoints that EDITH's own processes use.
- **Better ears.** Stronger local speech recognition, and an experiment ledger that records what was tried and what was rejected.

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
> **EDITH** does it at once. The language model is never woken for it.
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
- A chip on every answer that shows how long it took

</td>
<td width="50%" valign="top">

#### Act with your approval
- Reads and controls Windows apps, only with your approval
- Runs tools through a governed host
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
- Stop reaches every running task at once

</td>
<td width="50%" valign="top">

#### Answer fast when it can
- Simple requests get a fast path, so most of them never wait for the language model
- The local model takes over only for the rest
- The fast path only proposes; approvals still apply to anything that changes your machine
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

The answer is written into the front pane while the reactor speaks it. While EDITH works, the chip on the pane counts the seconds. When the answer is complete, the chip shows how long it took.

The Control Center sits in the top left corner. Its "needs you" card states what EDITH wants to do, why, and with which arguments. There is no approve button on it, on purpose: approval happens in the Windows dialog or by the spoken phrase, never on the display. The badge beside the title reads **ON DEVICE** in gold only while a running egress ledger has counted no connection leaving the machine.

### You took over

![The EDITH HUD during an action run: the owner takes over, the run is cancelled, and a chip above the reactor reads "You took over, nothing more was sent"](assets/edith-hud-you-took-over.gif)

While EDITH is working in a window, a guard watches for you. Esc twice, a real key press, a click or a mouse movement stops the run. The card reads "Stopped.", the reactor dims, and for a few seconds a chip above it says what happened. "Nothing more was sent" appears only when the recorded run confirms it. A stopped run always needs a fresh approval before anything continues.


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

The HUD is drawn as real 3D geometry: the reactor's rings sit at different depths with solid edges, the core glows, and each answer pane is a slab you can see from the side. Seen from behind, a pane shows its words mirrored and dimmed like a hologram. In daily use it simply faces you and never moves while EDITH is answering.

![The idle EDITH HUD is turned to one side by hand, a caption reads "Demo view, press the reactor to stop, Home faces front", and it returns to the front](assets/edith-hud-demo-turn.gif)

Turning the scene is a demo you do by hand while EDITH is idle. A turned view accepts exactly two things, and the caption names them: a press on the reactor is still Stop, and Home faces it front again. The thin outline round the reactor is the very area the window treats as Stop in that view. Ask it to turn while EDITH is listening, thinking or speaking and it refuses.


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

All speech stays on the machine: listening, recognition, the owner voice check and the spoken reply all run locally. Commands are checked against a small set of known mishearings, for whole commands only and never for approval words.

## Research

> [!NOTE]
> **When should an assistant look again?** A desktop assistant can be wrong while quoting something real: the right number from the wrong version of a file, or a real success from the wrong attempt.

The study tested three places to fix this: the model's weights, the evidence given to the model, and host software that observes the action. Fine-tuning and better retrieval did not solve it. Host checks of the exact run did. The conclusion that shapes EDITH: let the host establish what happened, let the model explain it, and never let a missing record or an old success become permission to act again.

<sub>The manuscript is a private working draft.</sub>

### An experiment ledger

Changes to voice, models, the interface or desktop control are decided by experiment, and every experiment gets a row in an append-only ledger: the question, the setup, the result and the decision. Rejections are recorded as carefully as adoptions. Some recent decisions:

- A newer voice activity detector was measured against the current one on command clips over real room noise. The current one was kept.
- Decoder hotwords were tried for a command word the recogniser kept mishearing. They did not help and were rejected; the decision was to extend the command correction step instead.
- The suggestion to switch the microphone to a different Windows capture mode was tested with recordings. The current capture was kept.
- Three ways to control Windows apps were compared on the same small task set before one was selected.

Raw recordings and other private data stay outside the repository and are referenced only by hash.



## Status and roadmap

EDITH is a working prototype in active development, built and used on one Windows laptop.

**On by default:** the local model, local speech, sourced answers with checked quotes, approvals, and Stop.

**Opt-in, off by default while they are proven:** the 3D depth view and the December HUD additions, the Control Center, the "Show me why" pane and run receipts, the "needs you" queue, the fast path, the hard stop guard, the egress ledger, the tool containment, idle unloading of speech models, the pointer ring, and the new desktop control provider.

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

