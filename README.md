<div align="center">

<img src="https://img.shields.io/badge/EDITH-LOCAL%20DESKTOP%20ASSISTANT-07111f?style=for-the-badge&labelColor=07111f&color=d8a84e" alt="EDITH local desktop assistant">

# E D I T H

### A desktop assistant that runs locally and cites your documents.

<p>
<img src="https://img.shields.io/badge/Windows-native-0b1220?style=flat-square&logo=windows&logoColor=d8a84e&labelColor=0b1220&color=1c2333" alt="Windows native">
<img src="https://img.shields.io/badge/AI-fully%20on%20device-0b1220?style=flat-square&labelColor=0b1220&color=1c2333" alt="AI fully on device">
<img src="https://img.shields.io/badge/Speech-fully%20local-0b1220?style=flat-square&labelColor=0b1220&color=1c2333" alt="Fully local speech">
<img src="https://img.shields.io/badge/HUD-3D-0b1220?style=flat-square&labelColor=0b1220&color=1c2333" alt="3D HUD">
<img src="https://img.shields.io/badge/Actions-approval%20first-0b1220?style=flat-square&labelColor=0b1220&color=1c2333" alt="Actions need approval first">
<img src="https://img.shields.io/badge/Tests-11%2C800%2B-0b1220?style=flat-square&labelColor=0b1220&color=1c2333" alt="More than 11,800 tests">
</p>

![The EDITH HUD in 3D, turned to show the front, sides, back, top and underside](assets/edith-hud-3d.gif)

<sub>An offscreen rendering of the 3D HUD. You can turn it by hand while EDITH is idle. It faces you again when work starts.</sub>

<br>

[**Request a demonstration**](mailto:skilaru@arizona.edu?subject=EDITH%20demonstration) &nbsp;·&nbsp; [**Private implementation**](https://github.com/hemu77/edith-windows-assistant)

<sub>Designed and built by <a href="https://github.com/hemu77">hemu77</a></sub>

</div>

<br>

<table>
<tr>
<td width="33%" valign="top">

### Local
Speech, the language model and the display run on the Windows laptop. The packaged profiles use local models. The optional network log shown below is disabled.

</td>
<td width="33%" valign="top">

### Sourced
In Attended mode, Ask my files checks quoted words against a fresh reading and points to a page, paragraph or cell. Ordinary chat can answer without a file. A real quote can still support the wrong interpretation.

</td>
<td width="33%" valign="top">

### Governed
Protected desktop changes require a native Windows dialog and a spoken confirmation. The reactor can stop a request. During guarded input, your keyboard or mouse can take control back.

</td>
</tr>
</table>

## What is new in this build (24 December 2026)

- **Reads the web page you have open.** Ask for a summary, the deadlines, the cheapest row with at least 4 stars, or a table of names and prices. EDITH reads what your own browser already shows and opens no connection itself.
- **Acts on a page when told.** Open the second result, sort by price, search the site, fill in a form from details you gave. Filling asks once and sends nothing. Pressing Send is a second yes.
- **Drafts mail and chat replies.** Ask for a reply to the thread on screen. The HUD marks the draft private. Review names, commitments and any decision that belongs to you. Inserting a draft and sending it need separate approvals.
- **Works on a code project.** Where is the login handled, who calls this function, rename it everywhere, add a parameter, fix this traceback, write a test, undo that. Answers name the file and the line. EDITH never runs your code. It tells you the command.
- **Works the PC by plain words.** Open apps, folders and settings pages, set the volume, press a control or request several steps. Protected changes require approval.
- **Asks your files and keeps notes.** Answers from folders you named, with the exact words and where they stand. Notes, a list, and reminders that outlast a restart.
- **Says "I am not sure".** In a check on rare facts, EDITH declined more often. It made fewer wrong claims and gave fewer correct answers. See [How it is tested](#how-it-is-tested).
- **A HUD that shows each step.** The words it heard, the current step and the seconds, a thread to the window it reads, its own pointer on the control it is about to change, tables as cards, and a list of today's changes.

The new abilities run in Attended mode, which is chosen at each start. The default start is Practice mode, where EDITH answers and nothing acts. See [Status and roadmap](#status-and-roadmap).

## What it feels like

The examples below illustrate the design. The proof pane is a demonstration feature.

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
- Request Stop by voice, hotkey or a click on the reactor
- The separate talk-over demonstration uses headphones and is disabled in the packaged profiles
- Speaks the answer while it is still being written
- Stays quiet and answers on screen while you are on a call

</td>
<td width="50%" valign="top">

#### Read your documents
- PDF, Word, Excel, PowerPoint, CSV, Markdown and text
- Scanned PDFs through local OCR
- Check quotes against the source in Ask my files
- Compares pinned sources and labels each claim
- Search a named folder with a reference to the matching passage
- Ask for clarification when evidence is missing. Check the source before relying on the answer.
- Ignores instructions planted inside documents

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### Read the page you have open
- Read accessible page content in Edge or Chrome and ask for a summary, deadlines or a specific fact
- Rows compared by code: cheapest, best rated, counts, a table of names and prices
- Open a result, go to the next page, sort, search the site
- Fills a form from details you gave, reads it back, and sends nothing
- Opens no connection of its own
- Check whether the requested list is present. See the two public-page tests below.

</td>
<td width="50%" valign="top">

#### Draft replies as you
- Mail and chat pages: summarise a thread, "what did I promise", which mails need an answer
- Writes a reply as you from what stands above it
- The draft is shown in the HUD, marked private, and read aloud only when asked
- Flags some open decisions for review. Check the draft before using it.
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
- Ask to undo the most recent eligible code edit within 15 minutes
- Never runs your code; it tells you the command

</td>
<td width="50%" valign="top">

#### Work the PC
- Open apps, folders, files and settings pages; volume, windows, screenshot, lock
- One control or a few steps inside an app, found by its name
- Several requests in one sentence, each change asked about by itself
- Keep notes, lists and saved reminders across restarts. Short timers last only for the current session.
- "Ask my files" over folders you named, with the exact words

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### Show its work (demonstration features)
- **"Show me why"** pane that leads with the verdict, then file, lines, fingerprint and timings
- Warns when a file changed after the answer
- A run receipt for finished work: what was heard, planned, checked and done
- The verdict is computed by code; a model saying "tests passed" counts for nothing
- A chip on every answer: which tier answered, and how long it took

</td>
<td width="50%" valign="top">

#### Act with your approval
- Attended mode can read and control Windows apps. Protected changes need approval.
- The governed tool host is disabled in the packaged profiles
- Native approval dialog plus a spoken phrase, single use
- A demonstration queue for pending actions discards them on restart
- Reports what really happened, from the recorded run

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### Stay in control
- Hard stop: Esc twice, or any real key press, click or mouse movement, ends an action run
- The HUD then says "You took over" and whether anything more was sent
- The optional tool host can stop a running tool and its child processes
- The task authority is a separate feature, disabled in the packaged profiles

</td>
<td width="50%" valign="top">

#### Answer fast when it can
- A separate demonstration uses fixed rules, per-app memory and a small classifier
- That demonstration can fall back to a local language model
- The tiers only propose; approvals still apply to anything that changes your machine
- Speech models load when first needed and unload when idle

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### Remember what you choose
- Attended mode includes notes, a list and saved reminders on this laptop.
- The separate session notebook and memory view are disabled in the packaged profiles.
- Your documents are never trained into the model

</td>
<td width="50%" valign="top">

#### The golden HUD
- Transparent overlay that sits beside your work
- Reactor states for listening, thinking, speaking and stopped
- Answer panes linked to the reactor, with a separate proof-pane demonstration
- Real 3D: layered reactor, thick panes, a readable back side
- A Control Center for running work and anything waiting on you
- A pointer ring that shows where a control is, and never clicks
- The words it heard, the current step and the seconds, tables as cards
- Its own pointer on the control it is about to change, and a list of today's changes

</td>
</tr>
</table>


## The HUD today

These are offscreen illustrations with sample content from different builds. The timing chip, proof pane and “needs you” queue illustrate features outside the packaged profiles.

### Answering, with the Control Center

![The EDITH HUD answering a question: the answer is written into the front pane while the reactor speaks, and a Control Center in the corner shows one action waiting for the owner](assets/edith-hud-answering.gif)

This older sample includes a timing chip that shows how the example answer was selected. The chip is off in the packaged profiles.

The Control Center is at the top left. The example queue explains a proposed action. Approval belongs in the native dialog and the spoken confirmation step.

### You took over

![The EDITH HUD during an action run: the owner takes over, the run is cancelled, and a chip above the reactor reads "You took over, nothing more was sent"](assets/edith-hud-you-took-over.gif)

While EDITH is working in a window, a guard watches for you. Esc twice, a real key press, a click or a mouse movement stops the run. The card reads "Stopped.", the reactor dims, and for a few seconds a chip above it says what happened. "Nothing more was sent" appears only when the recorded run confirms it. A stopped run always needs a fresh approval before anything continues.

### One change: asked, made and checked

![A sample form and the EDITH HUD: the heard words appear under the reactor, a thread of light runs to the form while it is read, a table card answers, the list of changes opens, then EDITH outlines a tick box, asks "May I make this change?", ticks it and reports "Done, and I checked it"](assets/edith-hud-working.gif)

The line under the reactor shows the mode and the words EDITH heard. While it reads a window, a thread of light runs to that window and a chip names the step and counts the seconds. An answer with figures comes back as a table card.

The example shows EDITH locating a checkbox and asking “May I make this change?” Approval happens in a Windows dialog and a spoken confirmation. EDITH checks the result before saying “Done, and I checked it”. The change list records what EDITH could verify. The UNDO button in this illustration is disconnected in the prototype. Separate spoken or typed commands can undo some recent changes, including eligible code edits.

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

This demonstration routes simple requests through several stages. It is disabled in the packaged profiles.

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

While EDITH is idle, hold the right mouse button on the reactor and drag to turn it. Flick to let it coast. Right-click the turned reactor to face front again. A left press on the turned reactor still means Stop. For the keyboard controls, hold Ctrl+Alt+Shift and use the arrows to turn or Home to reset. The older animation shortens that shortcut to “Home”.


## Safety by design

| Principle | How EDITH enforces it |
|---|---|
| Stop stays available | Stop does not depend on an owner voice check or an action approval |
| Your hands win | With the hard stop guard on, Esc twice or any real key, click or mouse movement ends an action run, and a new approval is needed to continue |
| The display never approves | Protected changes need the native Windows dialog and a spoken phrase. The HUD shows the state. |
| Text is data | Page and file content can inform an answer. It cannot grant permission to make a protected change. |
| Source checks | Ask my files checks quoted words against the file. A citation cannot guarantee that the answer interprets the right row or year. |
| Checking a change | EDITH looks for an expected result before marking a protected change as verified. An unconfirmed result can still mean something changed. |
| Waiting for approval | Stop, expiry and a changed target cancel pending approval. The 24 December build can leave a restart scheduled if the process exits during its countdown. |
| Optional tool host | The demonstration host limits the environment and can stop child processes. The packaged profiles have no configured tool servers. |
| One provider per action | A failed desktop action is never retried through a second provider |
| Network visibility | The development ledger can record external endpoints without packet contents. It is disabled in the packaged profiles. |
| No connection of its own | For a web page EDITH reads what your browser already shows. It does not fetch, download or call a web service |
| Sending takes two yeses | Putting a draft into the box and pressing Send are separate changes with separate approvals. If the recipient changed after you were asked, nothing is sent |
| The model does not pick the risky button | A request that sends or deletes is never worked out by the model: you name the button. The model's own choice of a link is switched off |
| Some things are always refused | Passwords, codes, paying, turning protection off, running commands, installing, administrator rights |
| Code is never run | EDITH edits a code project only behind the dialog, and tells you the command to run yourself |
| Desktop access | Practice starts by default with desktop actions disabled. You can choose Attended at launch. |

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

EDITH is a working prototype on one Windows laptop. Only the automated suite and package checks below ran on the 24 December build described here. The other figures come from earlier runs. Model answers were generated locally. Some checks used no model. Scoring included scripts and AI graders, some running separately. No human review of the open-answer or reply grades is documented.

| What was measured | Result |
|---|---|
| 24 December build, automated tests | 11,831 passed, 52 skipped and 4 failed. A restricted PowerShell host blocked four variants of the same startup test. |
| Same build, package checks | 10 of 10 groups passed. The checks included native windows, document reads and changes on copies. Approval signals for changes were simulated. |
| Earlier reply check, 40 tasks on five threads | AI graders accepted 31 of 40 with or without edits, up from 28. They gave 11 top grades, including two promise lookups. Of 38 drafting requests, 36 produced drafts and nine were rated ready as written. Two drafts got a fact wrong, two decided for the owner and one greeted the wrong person. Changes followed this check. |
| Sample web tasks, first scored Edge pass | 34 of 36 correct. |
| First held-out public-page set, eight pages | 19 of 24 correct in Edge and 19 of the same 24 in Chrome. The checks accepted two missing-list replies that also named a row. |
| Second held-out public-page set, six other pages in Edge | 5 of 16 correct. Thirteen requests concerned missing lists or controls. In all ten missing-list replies, EDITH reported the absence but still named a row. The stricter check counted each as wrong. Three correct outcomes involved missing controls. |
| Model selection of a link, 20 development cases | 16 of 20 correct. It chose a link in two of four cases that required no selection. This feature is disabled. |
| Sample booking form | Five fields filled and read back in 1.01 seconds in one Edge run. |
| Code edits, 21 held-out tasks on three small projects | 18 correct changes, two wrong edits and one refusal. |
| Custom exercise on 20 issues drawn from SWE-bench Lite | With the file named, EDITH proposed five edits and declined 15. Four edits landed outside the intended function. Two reached test execution and one passed. In the search setting, none of three edits reached test execution, leaving zero verified successes. This exercise has no official SWE-bench score. |
| First held-out app-window run | 12 of 20 after a stale result was excluded. The run review flagged two unrequested presses. |
| After fixes, 25 new app-window tasks without a model | 23 of 25 met their checks, including 12 expected refusals or unchanged states. Zero wrong effects were recorded. |
| Earlier chat check, 150 SimpleQA questions | Plainly wrong answers fell from 121 to 29. Correct answers fell from 3 to 1. The later run also had one hedged wrong guess and 119 unanswered questions. |
| Earlier easy facts | 119 of 125 plainly correct, previously 122. |
| Earlier school maths, 150 GSM8K questions | 128 correct, previously 123. The sample does not establish an improvement. |
| Earlier Python functions, 150 MBPP tasks | 101 correct in each run, as reported. The prompts included a first assertion. |
| Earlier instruction following, 150 IFEval prompts | 121 fully followed in each run, as reported on a reused sample. |
| Earlier real-document questions | Correct answers rose from 14 to 23 of 95 answerable questions. Wrong answers also rose, from 11 to 25 across all 117 questions. A later change asks the reader to check some paraphrases against the quoted line. |
| Free wording of commands, 80 held-out sentences | Two rewrites would have triggered the wrong action. The test executed no desktop commands. This option stays off. |

The two public-page sets used different questions and scoring rules. They replayed saved accessibility trees. Proposed clicks were logged without acting on the sites. A later wording change has no new held-out score here. Replays of previously seen tasks are excluded.

The 24 December build has no comparable scores here for app windows, chat, maths, Python, instruction following or document answers. The Python and instruction-following totals come from the earlier report. Individual verdicts were unavailable for a recount.

### A separate development check

We read four new local sample pages in Edge and Chrome, then replayed the same 13 requests against each browser’s saved page data with actions disabled. The 24 December build picked excursions when asked for a hotel and a book. A development branch passed all 13 checks in each browser, including eight requests where the requested list or fields were missing. This small check leaves the two public-page scores above unchanged.

## Status and roadmap

EDITH is a working prototype in active development, built and used on one Windows laptop.

**Starting the prototype.** Practice is the default. It offers local typed chat and voice practice without desktop actions. Choose Attended at launch for live voice, screen questions, document and sheet reading, notes and the pointer ring. Protected changes require a verified owner, a Windows Yes and the current spoken phrase. They stay blocked if the owner check is unavailable.

**Display and controls.** The local model, local speech, 3D HUD, Control Center, hard Stop guard, idle speech unloading and desktop control provider are configured. Six optional display parts are enabled on this laptop. The launcher’s third choice toggles them. They show the words heard, elapsed step time, a thread to the window, a pointer, answer cards and recent changes.

**Disabled in the packaged profiles.** The proof pane, run receipts, task authority, “needs you” queue, reflex ladder, timing chip, network ledger, talk-over, governed tool host and free wording of commands are separate development features. No tool servers are configured. The optional outline for “this” and the nudge pause are off. Model selection of links is disabled in code.

**Limits.** Read every draft and verify web answers against the page. EDITH often declines rare facts. Its PDF reader can confuse rows or years. A code edit still needs independent tests. The package checks do not establish a real owner’s spoken approval, playback over speakers or safe power actions.

**Next.** Check voice and Stop with the owner present, and evaluate new mail and web tasks on material kept separate from development.

The source code and research materials are private; demonstrations are available on request.

<div align="center">

<br>

### Want to see EDITH running?

[![Request a demonstration](https://img.shields.io/badge/REQUEST%20A%20DEMONSTRATION-d8a84e?style=for-the-badge&logo=gmail&logoColor=07111f&labelColor=d8a84e)](mailto:skilaru@arizona.edu?subject=EDITH%20demonstration)
[![Request repository access](https://img.shields.io/badge/REQUEST%20REPOSITORY%20ACCESS-1c2333?style=for-the-badge&logo=github&logoColor=d8a84e)](mailto:skilaru@arizona.edu?subject=EDITH%20private%20repository%20access)

**skilaru@arizona.edu**

<sub>EDITH is designed and built by <a href="https://github.com/hemu77">hemu77</a>.</sub>

</div>

