# LifeGraph

**Map your life as a graph — and actually execute on it.**

LifeGraph is a local-first Windows desktop app that models your whole life as a connected graph: your **vision → life areas → goals → projects → milestones → tasks, habits, skills and resources**. Every node knows *why* it exists (its purpose chain up to your vision), and progress rolls up automatically — so you always see how today's work ladders up to what matters.

It combines a **visual life map**, a **daily execution layer** (today list, board, calendar, focus timer) and an optional **AI strategist** — all stored privately on your own machine.

> No account, no cloud, no tracking. Your data never leaves your computer.

---

## Download & install

1. Open the [**Releases**](../../releases) page and download the latest `lifegraph_x.y.z_x64-setup.exe`.
2. Run it — it installs per-user (no admin needed).
3. Launch **LifeGraph** from the Start menu.

**Updates install themselves.** When a new version is published, the app shows an *"Update available → Install & restart"* banner. Every release is cryptographically signed, so the app only ever installs genuine updates — and your data is never touched by an update.

**Your data** lives in a local folder (`%APPDATA%\com.zyade.lifegraph` by default), separate from the program — so updating or uninstalling never deletes it.

---

## What it does

### The graph — your life as structure
- **Shared nodes** — one node can serve several parents (a skill that enables three goals is a single node, not three copies).
- **Typed relationships** — contributes-to, supports, part-of, enables, depends-on, requires, blocks, and more.
- **Purpose chains** — open any node and trace *"why am I doing this?"* all the way up to your vision.
- **Rolled-up progress** — finishing a small task propagates progress up through its goals and areas automatically.
- **Multiple layouts** — arrange the map vertically, horizontally, or grouped by type.

### Reasoning about your plan
- **Contributors & impact** — see what feeds a goal, and what a single action would advance.
- **Blockers** — surfaces dependencies that aren't done yet.
- **Unaligned work** — flags tasks that serve no stated goal.
- **What-if simulator** — preview *"if I complete / drop this"*: the progress ripple, what it unblocks, what becomes unaligned — computed without changing anything.
- **Coach** — prioritized insights: unaligned work, goals with no steps, neglected areas, quick wins, and your best next actions.

### Daily execution
- **Today** — a quick-add box: type tasks one per line, pick **Today / Tomorrow / any date**, and file them under the goals they serve (your last choice is remembered). See overdue, due-today, tomorrow and the week ahead, plus your habits with streaks.
- **To-dos, kept tidy** — lightweight daily to-dos stay **off the graph canvas** and appear as a **checklist inside the node** they belong to, so hundreds of daily items never clutter your map. Ticking one counts as activity toward that node.
- **Board** — a kanban of all actionable work by status; drag cards between columns.
- **Calendar** — a month view of everything dated; click a day to add a task or a reminder.

### Focus / study timer
- A Pomodoro-style timer that keeps running across the whole app and **survives reloads and sleep** (wall-clock based, so it never drifts).
- Adjustable focus / break lengths and rounds, a chime, and a completion popup.
- Link a session to a node to log real time against it.
- Counts study and break minutes per day, with a daily **streak**, a 7-day chart, and an all-time total.

### Reminders & notifications
- Native Windows notifications when a focus session ends — even if the app is minimized.
- A once-a-day summary of what's due and overdue.

### AI strategist (optional)
Bring your own key — works with **Anthropic (Claude)**, **Google Gemini** (free tier) or **OpenRouter** (free models). The AI sees your actual graph and can:
- **Answer questions** about your goals and tasks by name.
- Write a **weekly review**.
- **Break a goal down** into concrete steps you approve.
- **Change your graph** — describe what you want, review the proposed edits (new nodes, links, status updates), then **apply or undo** them in one click.

Keys are stored **encrypted** on your machine and never leave it except to the provider you choose.

### Multiple graphs
Keep separate graphs (for example *personal* vs. a specific *project*) and switch between them instantly. Each is its own isolated database; switching never deletes anything.

### Analytics, journal & more
- **Analytics** — completion trends, time invested, habit consistency, stalled goals, and life-area balance.
- **Journal & decision log** — dated reflections and a record of decisions with expected vs. actual outcomes.
- **Lossless export / import** — back up everything to a single file and restore it anywhere.

---

## A quick start

1. On first launch, hit **Seed demo** to explore an example life graph, or **Add node** to start your own vision.
2. Add a few **life areas** (Career, Health, Family, Finances…) and connect them to your vision.
3. Under an area, add a **goal**, then break it down (manually or with **Suggest breakdown** / the AI).
4. Open **Today** and quick-add the tasks you'll do today, filed under the goals they serve.
5. Use the **Focus** timer while you work — it logs real time against the node you pick.
6. Check **Coach** and **Stats** to see what's aligned, what's stalling, and where your time is going.

---

## Privacy & data

- **Local-first** — everything is stored in a local SQLite database on your machine.
- **No account, no cloud, no telemetry.**
- **API keys** (only if you use the AI) are encrypted at rest with Windows DPAPI, tied to your Windows account.
- **Your data is yours** — export it any time; updates and reinstalls never touch your data folder.

---

## System requirements

- Windows 10 / 11 (64-bit).
- Runs on the built-in WebView2 runtime (already present on modern Windows); a few hundred MB of disk.

---

*Built with Tauri, React and SQLite.*
