# Project notebook

I’m Jacob Ondrasik, a Cybersecurity Analytics & Operations student at Penn State. These are personal builds, prototypes and learning projects. I use AI for coding, debugging, documentation and editing. I also build tools that use models directly. The notes below explain where each approach fits.

[Interactive demos](https://jacob-ondrasik06.github.io/) · [Profile](https://github.com/Jacob-Ondrasik06) · [LinkedIn](https://www.linkedin.com/in/jacob-ondrasik/)

[Cybersecurity](#cybersecurity) · [Business tools](#business-tools) · [AI and automation](#ai-and-automation) · [Servers and IT](#servers-and-it) · [Trading and data](#paper-trading-and-data) · [Video and design](#video-and-design) · [Learning projects](#learning-projects)

## Cybersecurity

### Receipt Gap

[Interactive audit](https://jacob-ondrasik06.github.io/receipt-gap/) · [SQLite experiments](https://github.com/Jacob-Ondrasik06/receipt-gap/blob/main/docs/experiments.md) · [Code and tests](https://github.com/Jacob-Ondrasik06/receipt-gap)

Quote Queue resets approval when a person edits a draft. I wanted to know what a reviewer could establish later, after an export. In one case an approval happens four seconds before the export, but its log arrives sixteen seconds after the export log. In another, both records name the same quote and the text differs by two words.

I took two correctly approved fictional exports and built 11 test cases around them. The Python and JavaScript versions check the approval ID, workspace, quote, full draft fingerprint and event order. You can [replay the deadline case](https://jacob-ondrasik06.github.io/receipt-gap/#boundary) to see why a repeated receipt leaves a match alone and a later conflict reopens it. Supplied records can agree even when their source is incomplete or untrusted.

I also measured the effect of delayed writes. Polling by event time found 126 of 240 synthetic records. Arrival time found all 240 in a single loop, then missed a row in a separate two-connection test. I stored the finding and checkpoint in one transaction and [tested restart behavior](https://github.com/Jacob-Ondrasik06/receipt-gap/blob/main/test_recovery.py) by interrupting a disposable reader process at three points.

## Business tools

### Quote Queue

[Open the review queue](https://jacob-ondrasik06.github.io/quote-queue/) · [Source and tests](https://github.com/Jacob-Ondrasik06/quote-queue) · [Sample file](https://github.com/Jacob-Ondrasik06/quote-queue/blob/main/sample.csv)

An estimate can look overdue even though another row says the customer opted out. I check the entire file for contact restrictions and repeated IDs before ranking a single row. Changing the order of the rows can’t turn a blocked name into an eligible one. The browser and the Node.js command line use the same rules.

In the fictional ten-row example, the five-day rule makes three drafts available. Three records need checking, one needs more time and three are excluded. A person must approve each draft before export. Editing a draft cancels its approval. The tool cannot know what happened after the file was exported, recognize every customer alias or send email.

### Workflow Payback

[Try the calculator](https://jacob-ondrasik06.github.io/workflow-payback/) · [Model](https://github.com/Jacob-Ondrasik06/workflow-payback/blob/main/model.mjs) · [Boundary tests](https://github.com/Jacob-Ondrasik06/workflow-payback/blob/main/test/model.test.mjs)

To decide whether a change is worth building, I compare the time the old process takes with the time the new one takes after review. The model discounts minutes that can’t be reused and includes both the initial build and monthly upkeep. It finds the smallest monthly workload that covers a year of modeled costs. Tests check the result one task below that point as well as at the threshold.

In one example, four reports a month take 25 fewer minutes each, but the monthly value of those minutes falls short of the running cost. The estimate assumes constant workload and costs. Whether the business saves cash depends on how it uses the time.

### How I would run a paid pilot

I’d start with one repetitive task and an anonymized batch. The owner and I would agree on examples that must pass, including cases where the tool must stop. We’d compare elapsed time and corrections against the existing process, then decide whether it’s worth expanding. Optional support can cover changed spreadsheet columns, rule updates and troubleshooting.

[Read the one-page pilot outline](https://jacob-ondrasik06.github.io/Jacob-Ondrasik-Quote-Pilot.pdf) · [Describe a workflow on LinkedIn](https://www.linkedin.com/in/jacob-ondrasik/)

## AI and automation

### Local AI Studio

[Source and tests](https://github.com/Jacob-Ondrasik06/local-ai-studio) · [Trace a source](https://jacob-ondrasik06.github.io/#studio)

I wanted one Windows workspace where I could switch models without losing track of the project or sending a local attachment to a hosted model. I built an Electron app with project folders, saved drafts, a PowerShell terminal, dictation and local inference through Ollama. Codex and Claude are separate provider options.

A question about a scanned PDF exposed two design problems. A long first document could dominate the prompt, and a follow-up question could lose the original source. My selector alternates between documents and carries page and line labels across turns. I can inspect what fit and open the source page. OCR mistakes still need a human check.

### Agent Desk and the role catalog

[Review logic](https://github.com/Jacob-Ondrasik06/agent-desk) · [Challenge an approval](https://jacob-ondrasik06.github.io/#agents)

My self-hosted Agent Desk has six configurable chat roles and a project worker. I separate the proposed work from its review. A worker records changes, runs checks and asks for an assessment against the original criteria. The public example shows why a reviewer saying “approved” can still leave a task on hold.

In a separate **Grok and Codex workflow**, I organized 25 role definitions into seven managers, thirteen workers and five specialists. Examples include inbox triage, scheduling, research and evidence review. Those counts describe role configurations. Several roles can share a model, and a handoff still needs a runner.

| Related build | Design choice |
| --- | --- |
| Desk Glass | A Windows Electron interface for Codex projects. It lists threads, tracks active work and supports starting, resuming and interrupting a task. I added a separate read-only path for voice requests. |
| Mission Control | A Python desktop interface streams agent output from a background thread, supports stopping a run and keeps SQLite history. |
| Local task handoffs | A validator checks a structured request before local work begins. The receiving project records a result for the originating role to verify. |
| Daily Command Center | A local task list produces a daily focus brief from JSON without requiring mail or calendar access. |
| Assistant skills and integrations | I packaged repeatable instructions for project routing, tool selection, research and local fallback. I integrated existing tools such as Concat and document converters. Their underlying software belongs to their respective authors. |

### Small-business prototypes

The **quote assistant** is a Node.js and SQLite prototype for taking a service inquiry through an owner review. Business instructions are versioned. A delayed job can survive a restart. An interrupted provider request is flagged to avoid blindly charging for a second call. The [public validator](https://github.com/Jacob-Ondrasik06/agent-desk/blob/main/quote.mjs) takes the recipient from the original form even when the model suggests another address.

I also built a **lead assessment site** with configuration checks and draft generation, and a **browser voice assistant** with selectable voices, local notes and a follow-up approval queue. I used these projects to practice operating costs, human review and deployment planning. They are prototypes.

## Servers and IT

### Homebase

[Python monitor](https://github.com/Jacob-Ondrasik06/homebase-monitor) · [Replay an incident](https://jacob-ondrasik06.github.io/#homebase)

I built and administer a home lab using Proxmox VE, Linux VMs and containers, Docker, TrueNAS SCALE, ZFS and network shares. My Homebase dashboard brings host reports, guest state, resource trends, services and backup inventory into one view.

**A monitoring problem I worked through.** When one host misses a report, its guests disappear from the latest input. Counting them as stopped creates a false outage. I kept the last known state and report the collection gap separately. I also added a regression case in the public monitor for two reports from one host masquerading as a complete pair.

**A storage lesson.** A running VM, an accessible file share and a restorable backup answer different questions. During a ZFS data-error investigation I checked file-level evidence and backup readability separately. A stalled read left recovery unconfirmed. My dashboard distinguishes an archive appearing in inventory from a verified copy.

| Related build | Work involved |
| --- | --- |
| OpenClaw integration | I wrote Windows PowerShell tools to test a private API on a Proxmox server and send structured tasks to an agent through a tunnel. |
| Self-hosted AI | Container configuration, model and context-window comparisons, local document checks and backup scripts. |
| Game server hosting | Java and Bedrock server environments, service management, status checks, update tooling and separate backup copies. |
| Home dashboard and voice experiments | Tablet views and device status checks. I prototyped a voice bridge. A complete wake-word-to-assistant path remains experimental. |
| Shift calendar sync | A Python service parses schedule messages, records processed IDs in SQLite and limits Outlook updates to events it created. |
| Windows file inventory | PowerShell and Python utilities inventory drives, generate review reports and compare files during migrations. |
| [SecureScout](https://github.com/Jacob-Ondrasik06/securescout) | A Flask reporting prototype. I worked on readable findings, false positives and separating results from optional email delivery. |

### Document and data tools

* **PDF evidence library.** I built a local SQLite catalog and Python tools to extract tables, link review notes to page evidence and check file identity. A coverage check can flag a missing reference. It still takes a person to decide whether the underlying work is correct.
* **CSV reconciliation.** I wrote tools to normalize dates, names and decimal amounts and flag records missing a category. I keep the source records and business details private.

## Paper trading and data

[Atlas source and tests](https://github.com/Jacob-Ondrasik06/atlas-paper-lab) · [Change the cost assumptions](https://jacob-ondrasik06.github.io/#atlas)

I use paper accounts and local simulations to study software behavior. The projects below keep historical replays, forward simulations and broker-reported paper fills separate. I don’t claim live returns.

### Atlas and Atlas 50K

The original simulator allocates budgets across three strategies and saves checkpoints in SQLite. On restart, a missing or inconsistent checkpoint stops recovery. Starting over with a blank account could hide an open position.

My newer **Atlas 50K** experiment compares an active simulated account with a passive benchmark and ten research copies. I’m working on how to record missed sessions and compare decisions against the next observed price. The public audit recomputes the ledger independently so a disagreement can be traced to a fill, a distribution or a modeled cost.

### Interactive terminal and Bot Office

The terminal combines charts, quote timestamps and paper order state. I keep an order acknowledgment separate from a confirmed fill. The animated **Bot Office** provides a second, read-only view with filters, activity, warnings and trade details. Its 50 desks represent assignments, including standby roles. Several desks share a process.

| Related build | Question I wanted to answer |
| --- | --- |
| SPY paper worker | Can a resident process keep session history, prevent duplicate runs and reconcile order state after an interruption? |
| BTC and ETH paper terminal | Can I show quote age, simulated costs and broker paper positions without mixing in experimental ledgers? |
| Crypto shadow studies and stock watch | How do fixed rules compare when they see the same observation window and gaps are recorded? |
| Prime Lab | Can I track a virtual strategy contest while preserving the original rule definitions for review? |
| [Dated position calculator](https://github.com/Jacob-Ondrasik06/atlas-paper-lab/tree/main/portfolio_research) | Can I calculate a gross target with decimal arithmetic and leave missing inputs unknown? |
| Trading research tools | I organized reusable checks for market data, filings, claims, execution records and paper journals. |

## Video and design

### Edit Lab

[Keyframe code](https://github.com/Jacob-Ondrasik06/edit-lab) · [Step through the overlay](https://jacob-ondrasik06.github.io/#edit)

I use AI to help plan edits and write tools for timing, compositing and review. In Edit Lab I compared **nine cuts across three scenes**. Each set shares a clock and audio track so I can switch versions without losing the moment I’m judging.

| Scene | What changed between edits |
| --- | --- |
| Pool | Clean shot, a short question, then a tracked ring. I checked 18 positions by hand and delayed the cue until the balls separated. |
| Motorcycle | Straight cuts, a light match between angles, then a masked title. The engine sound carries through the transition. |
| Hiking | A hard cut, an iris and a moving postcard reveal timed to a footfall. I compared how long each version leaves the view unobstructed. |

I use Python, OpenCV, FFmpeg, audio stems and timeline tools for these studies. Other experiments include selective color work on night photography, camera movement and transition comparisons. The public example uses drawn shapes and measured motion.

### Motorcycle photography and 3D design

[Motorcycle Photo Editor](https://github.com/Jacob-Ondrasik06/motorcycle-photo-editor) is a standalone Python tool with four grading profiles. It builds a soft subject mask using detail, color and framing, then adjusts the subject and background separately. I included side-by-side and split previews so I can spot a poor mask. The public version preserves earlier exports when the same image is processed twice.

I also wrote a **parametric flyscreen generator** for a motorcycle design study. The Python code builds a curved mesh, exports an STL and draws a scaled SVG template. I created a browser viewer to inspect the shape. The mounting points are placeholders and the design has no verified road fit.

### Motion graphics, voice and print

* **Camera Tricks.** I made two short animated explainers about wheels appearing to turn backward and rolling shutters bending fan blades. I scripted the scenes, timed narration and captions, and checked the rendered wheel motion by sampling the repeated pattern across frames.
* **Unpacked in Motion.** I built a graphic that turns a purchase price into hours of pay, inserts it into vertical footage and returns to the source on a frame boundary. I also worked on local narration with Kokoro and timing checks for voice revisions.
* **Sunny Gate Studio.** I used Python to assemble a 20-book coloring series with scene variations, cover layouts, review sheets and print files. This was a production and quality-control project. Preparing the files is separate from publishing or selling the books.

## Learning projects

I’ve also worked with SQL queries and relational datasets, Python file handling, a small café menu application, Java Swing exercises and networking labs. For a group study tracker, my part was the reporting logic that totals time by subject and identifies the most studied subject. Course submissions, third-party source, private footage, account records and deployment details stay outside this collection.

[Back to the demos](https://jacob-ondrasik06.github.io/) · [Connect on LinkedIn](https://www.linkedin.com/in/jacob-ondrasik/)
