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
<img src="https://img.shields.io/badge/Tests-11%2C800%2B-0b1220?style=flat-square&labelColor=0b1220&color=1c2333" alt="More than 11,800 tests">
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

## What is new in this build (24 December 2026)

- **Reads the web page you have open.** Ask for a summary, the deadlines, the cheapest row with at least 4 stars, or a table of names and prices. EDITH reads what your own browser already shows and opens no connection itself.
- **Acts on a page when told.** Open the second result, sort by price, search the site, fill in a form from details you gave. Filling asks once and sends nothing. Pressing Send is a second yes.
- **Drafts mail and chat replies as you.** "Read the one above and write a reply as me for the one below." The draft appears in the HUD, marked private. A question only you can answer is handed back to you. Putting the draft in and sending it are two separate approvals.
- **Works on a code project.** Where is the login handled, who calls this function, rename it everywhere, add a parameter, fix this traceback, write a test, undo that. Answers name the file and the line. EDITH never runs your code. It tells you the command.
- **Works the PC by plain words.** Open apps, folders and settings pages, set the volume, press one control or do a few steps inside an app, take several requests in one sentence. Anything that changes, sends, closes or deletes still asks first.
- **Asks your files and keeps notes.** Answers from folders you named, with the exact words and where they stand. Notes, a list, and reminders that outlast a restart.
- **Says "I am not sure".** A second look in code now stops most confident wrong facts in chat. See [How it is tested](#how-it-is-tested).
- **A HUD that shows each step.** The words it heard, the current step and the seconds, a thread to the window it reads, its own pointer on the control it is about to change, tables as cards, and a list of today's changes.

The new abilities run in Attended mode, which is chosen at each start. The default start is Practice mode, where EDITH answers and nothing acts. See [Status and roadmap](#status-and-roadmap).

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
> **You** (a shop page is open in your browser) &nbsp; *Find the cheapest one with at least 4.5 stars.*
>
> **EDITH** &nbsp; Row 3: Kinderrad Flitz, 289, 4.5 stars. It has the lowest price among the 3 that are at least 4.5 stars, out of 4 rows on this page.
>
> **You** (a mail thread is open, with Reply open) &nbsp; *Read the one above and write a reply as me for the one below.*
>
> **EDITH** shows the draft in the HUD, marked private, and names the question only you can answer. *Put it in* asks once. *Send it* asks again.
>
> **You** &nbsp; *Tick the preview manifest box.*
>
> **EDITH** outlines the control and asks "May I make this change?". Nothing changes until you answer in the Windows dialog and say the confirmation phrase. Then it reads the window again and says: *Done, and I checked it.*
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

#### Read the page you have open
- Any page in your own browser: summary, deadlines, "what does it say about refunds"
- Rows compared by code: cheapest, best rated, counts, a table of names and prices
- Open a result, go to the next page, sort, search the site
- Fills a form from details you gave, reads it back, and sends nothing
- Opens no connection of its own
- Says so when the page has no list of the kind you asked about

</td>
<td width="50%" valign="top">

#### Draft replies as you
- Mail and chat pages: summarise a thread, "what did I promise", which mails need an answer
- Writes a reply as you from what stands above it
- The draft is shown in the HUD, marked private, and read aloud only when asked
- Hands back what only you can decide
- Make it shorter, change the language, then put it in
- Sending is its own step with its own yes

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### Work on a code project
- One project that you name, read by code
- Questions answered with file and line
- Small edits behind the dialog: rename everywhere, add a parameter, fix from a traceback, write a test
- Undo for the last change
- Never runs your code; it tells you the command

</td>
<td width="50%" valign="top">

#### Work the PC
- Open apps, folders, files and settings pages; volume, windows, screenshot, lock
- One control or a few steps inside an app, found by its name
- Several requests in one sentence, each change asked about by itself
- Notes, a list, timers and reminders that outlast a restart
- "Ask my files" over folders you named, with the exact words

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
- Reads and controls Windows apps, only with your approval
- Can run tools through a governed host (opt-in, off in the packaged build)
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
- The local language model runs only when those tiers pass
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
- The words it heard, the current step and the seconds, tables as cards
- Its own pointer on the control it is about to change, and a list of today's changes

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

### One change: asked, made and checked

![A sample form and the EDITH HUD: the heard words appear under the reactor, a thread of light runs to the form while it is read, a table card answers, the list of changes opens, then EDITH outlines a tick box, asks "May I make this change?", ticks it and reports "Done, and I checked it"](assets/edith-hud-working.gif)

The line under the reactor shows the mode and the words EDITH heard. While it reads a window, a thread of light runs to that window and a chip names the step and counts the seconds. An answer with figures comes back as a table card.

Asked to tick a box, EDITH outlines the control it understood, puts its own gold pointer on it, and asks "May I make this change?". The card has no approve button: the answer is the Windows dialog and the spoken phrase. After the change EDITH reads the window again, and only then says "Done, and I checked it". The chip beside the reactor opens today's changes: what was changed, whether it was checked, and whether it can be undone.

### A private draft

![The EDITH HUD with a pane titled "Draft to Ben Okafor", marked private and not saved, beside a card that reads "Done, and I checked it"](assets/edith-hud-draft.png)

A reply that EDITH wrote for you gets its own pane, marked private and not saved. It is held in memory only, is read aloud only when you ask, and is gone on Stop, on "forget", after sending, or after 15 minutes.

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
4. **Model.** The local language model, for everything else.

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

The HUD is drawn as real 3D geometry: the reactor's rings sit at different depths with solid edges, the core glows, and each answer pane is a slab you can see from the side. Seen from behind, a pane shows its words mirrored and dimmed like a hologram. In daily use it simply faces you and never moves while EDITH is answering.

![The idle EDITH HUD is turned to one side by hand, a caption reads "Demo view, press the reactor to stop, Home faces front", and it returns to the front](assets/edith-hud-demo-turn.gif)

Turning the scene is a demo you do by hand while EDITH is idle. A turned view accepts exactly two things, and the caption names them: a press on the reactor is still Stop, and Home faces it front again. The thin outline round the reactor is the very area the window treats as Stop in that view. Ask it to turn while EDITH is listening, thinking or speaking and it refuses.


## Safety by design

| Principle | How EDITH enforces it |
|---|---|
| Stop always works | Stop never depends on a setting, a voice check or a feature flag |
| Your hands win | With the hard stop guard on, Esc twice or any real key, click or mouse movement ends an action run, and a new approval is needed to continue |
| The display never approves | Actions need the native Windows dialog and a spoken phrase; the HUD only shows the state |
| Text is data | Instructions found in documents, web pages, mail, code files, control names or the screen are never followed |
| Quotes are real | A quote is matched against the file before it is shown as a source |
| Verdicts are computed | Whether a task is done is decided by code over evaluated checks, not by the model |
| Waiting actions fail closed | A restart, an expiry, a Stop or a changed window releases a waiting action; it is never run later by surprise |
| Tools are contained | Tool servers start with a minimal environment with secrets removed, and Stop ends the whole process tree |
| One provider per action | A failed desktop action is never retried through a second provider |
| Privacy is measured | An egress ledger records every endpoint outside the machine that EDITH's processes connect to. It observes only and reads no packet contents |
| No connection of its own | For a web page EDITH reads what your browser already shows. It does not fetch, download or call a web service |
| Sending takes two yeses | Putting a draft into the box and pressing Send are separate changes with separate approvals. If the recipient changed after you were asked, nothing is sent |
| The model does not pick the risky button | A request that sends or deletes is never worked out by the model: you name the button. The model's own choice of a link is switched off |
| Some things are always refused | Passwords, codes, paying, turning protection off, running commands, installing, administrator rights |
| Code is never run | EDITH edits a code project only behind the dialog, and tells you the command to run yourself |
| Nothing acts by surprise | The default start is Practice mode, where nothing acts. Attended mode is chosen at each start, and newer features stay behind their own switches |

## Voice

All speech stays on the machine: listening, recognition of the final text with live partial text while you speak, end-of-turn detection that reads the live transcript, an owner voice check before anything acts, and the spoken reply. Recognised commands pass through a small correction step for known mishearings. It covers whole commands only and never approval words.

## Research

> [!NOTE]
> **When should an assistant look again?** A desktop assistant can be wrong while quoting something real: the right number from the wrong version of a file, or a real success from the wrong attempt.

The study tested three places to fix this: the model's weights, the evidence given to the model, and host software that observes the action. Fine-tuning and better retrieval did not solve it. Host checks of the exact run did. The conclusion that shapes EDITH: let the host establish what happened, let the model explain it, and never let a missing record or an old success become permission to act again.

December's follow-up asked a sharper question: if the host knows which record is current, should it hide the old one, or show it and check the answer? Two new preregistered tests on public records gave a two-sided result. Rejecting any answer that the current record does not print caught the stale answers and beat hiding the old record for three of four models. It did worse when neither record held the fact. Knowing what is current is useful twice: once to choose the evidence, and again to check the reply.

<sub>The manuscript is a private working draft.</sub>

### An experiment ledger

Changes to voice, models, the interface or desktop control are decided by experiment, and every experiment gets a row in an append-only ledger: the question, the setup, the result and the decision. Rejections are recorded as carefully as adoptions. Some recent decisions:

- A newer voice activity detector was measured against the current one on command clips over real room noise. The current one was kept.
- Decoder hotwords were tried for a command word the recogniser kept mishearing. They did not help and were rejected; the decision was to extend the command correction step instead.
- The suggestion to switch the microphone to a different Windows capture mode was tested with recordings. The current capture was kept.
- Three ways to control Windows apps were compared on the same small task set before one was selected.
- Asking the same small model to double-check its own answer was tested in the research study. It helped some models and hurt another, so a self-check has to be measured on the exact model that will run it.
- A plain host check, "is this answer printed in the current record?", was tested on fresh data after an early sign that it worked. The gain held for three of four models, and so did its limit. Both are recorded.

Raw recordings and other private data stay outside the repository and are referenced only by hash.



## How it is tested

Everything below was measured on one Windows laptop with the small local model. The samples are small and most were scored once. Open answers were graded by AI agents, not by people. The weak results are listed with the good ones.

| What was measured | Result |
|---|---|
| Automated tests | 11,831 passed and 4 failed. The 4 are one startup test in four variants |
| Acceptance on the sealed package | 10 of 10 groups passed: dependencies, the approval dialog, launch, the HUD, documents, form controls and Office |
| Reply drafts, 40 held-out tasks, each draft read once by an AI agent | 31 of 40 usable, 11 of 40 could be sent as written. 2 drafts stated a wrong fact, 2 decided something that was the owner's to decide, 1 greeted the wrong person. The older code scored 28 of 40, and the difference is inside the noise |
| Web page tasks, 16 held-out tasks on 6 public pages new to EDITH | 5 of 16 right. In most misses the page had no list of the kind asked about; EDITH said so but still named a row. That wording was changed afterwards and has not been scored on fresh pages |
| Letting the model choose a link | 16 of 20 right, but for 2 of 4 requests that should press nothing it picked a link that acts. Switched off |
| Filling a form | 5 boxes filled and read back in 1.0 second on a sample booking page |
| Code edits, 21 held-out tasks on three small projects | 18 right, 2 wrote wrong code, 1 said it could not |
| Real open source issues, 20 from SWE-bench Lite with the right file named. Not a SWE-bench score | A change was offered for 5 and one made the failing test pass. 15 times EDITH said it could not. In 4 it wrote a change in the wrong place |
| Tasks inside real app windows | 23 of 25 done and proven, 0 wrong effects |
| Rare facts in chat, 150 SimpleQA questions | Plainly wrong answers fell from 121 to 29. Right answers fell from 3 to 1. The rest are now "I am not sure" |
| Easy facts | 119 of 125 right, was 122 |
| School maths, 150 GSM8K questions | 128 right, was 123, inside the noise |
| Small Python functions, 150 MBPP tasks | 101 right, unchanged |
| Following stated instructions, 150 IFEval prompts | 121 followed fully, unchanged |
| Questions on real documents | Right answers rose from 14 to 23 of 95 answerable. Wrong answers also rose, from 11 to 25 of 117, and are now worded as a reading to check against the quoted line |
| Free wording of commands | 2 wrong actions in 80 sentences, so it stays off |

The rows on app windows, chat, maths, Python, instructions and documents were measured on an earlier build of the same day.

## Status and roadmap

EDITH is a working prototype in active development, built and used on one Windows laptop.

**Two ways to start.** Practice is the default: typed chat in the HUD, answers only, nothing acts. Attended is chosen at each start: voice is live, and the page, mail, code, app and PC abilities work, with every change behind the Windows dialog and the spoken phrase.

**On in the packaged build:** the local model, local speech, sourced answers with checked quotes, approvals, Stop, the 3D HUD, the Control Center, the hard stop guard, tool containment, idle unloading of speech models, the new desktop control provider, and six HUD parts: the heard line, the step with its seconds, the thread to the window being read, EDITH's pointer, answer cards and the list of changes. The pointer ring and questions about the screen are on in Attended mode only.

**Opt-in, off by default:** the "Show me why" pane and run receipts, the task authority and the "needs you" queue, the reflex ladder and its timing chip, the egress ledger, talking over EDITH, tools through the governed host, free wording of commands, the outline for what "this" means, and the model's own choice of a link on a web page.

**Honest limits:** reply drafts and web page answers are wrong too often to use unread, as the table above shows. Without a document EDITH mostly cannot answer rare facts and now says so. Answers from PDF tables can mix up rows or years. It cannot be relied on to fix real code issues. Talking over EDITH needs headphones. On the build before this one, the owner's live voice with a real spoken yes, sound through the speakers and the power actions had not yet been run for real. Every number here comes from small samples on one machine.

**Next:** attended hours with the owner's real voice, fresh held-out pages and mail threads after the latest fixes, talking over EDITH on speakers, and turning the opt-in features on one at a time.

The source code and research materials are private; demonstrations are available on request.

<div align="center">

<br>

### Want to see EDITH running?

[![Request a demonstration](https://img.shields.io/badge/REQUEST%20A%20DEMONSTRATION-d8a84e?style=for-the-badge&logo=gmail&logoColor=07111f&labelColor=d8a84e)](mailto:skilaru@arizona.edu?subject=EDITH%20demonstration)
[![Request repository access](https://img.shields.io/badge/REQUEST%20REPOSITORY%20ACCESS-1c2333?style=for-the-badge&logo=github&logoColor=d8a84e)](mailto:skilaru@arizona.edu?subject=EDITH%20private%20repository%20access)

**skilaru@arizona.edu**

<sub>EDITH is designed and built by <a href="https://github.com/hemu77">hemu77</a>.</sub>

</div>

