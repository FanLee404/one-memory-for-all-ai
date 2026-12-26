# SI Memory Template · One Shared External Memory for All Your AIs (Complete Guide)

[中文](README.md) | **English**

> One shared external memory for all your AI assistants — plain Markdown, owned by you.
> 让你的所有 AI 助手共用同一份外部记忆：纯 Markdown，归你所有，换工具不丢记忆。

---

## Contents

1. [Why you need a shared external memory](#1-why-you-need-a-shared-external-memory)
2. [How it works: the folder is the memory](#2-how-it-works-the-folder-is-the-memory)
3. [Directory structure, item by item](#3-directory-structure-item-by-item)
4. [How to fill in each file](#4-how-to-fill-in-each-file)
5. [Connecting multiple AIs](#5-connecting-multiple-ais)
6. [Writing rules (against drift and mess)](#6-writing-rules-against-drift-and-mess)
7. [Privacy red lines](#7-privacy-red-lines)
8. [Day-to-day maintenance](#8-day-to-day-maintenance)
9. [FAQ](#9-faq)
10. [Advanced: GitHub mirror backup](#10-advanced-github-mirror-backup)

---

## 1. Why you need a shared external memory

You probably use several AIs at once: one is great at writing, one is strong at research, one is handy on your phone. The problem:

- **Each AI's memory is isolated.** The background, preferences, and project progress you explained to A are unknown to B — you have to start over every time.
- **You become the message bus.** To keep them in sync, you copy-paste conclusions from one to another. It's tedious and things get lost.
- **Your memory is locked inside platforms.** If a vendor redesigns, raises prices, or shuts down, the accumulated "it knows me" disappears with it. Switching tools means starting from zero.
- **Memory drifts.** Built-in AI memory is a black box: what it recorded, what it got wrong, and when it overwrote an old conclusion are invisible and uneditable.

The fix isn't waiting for vendors to interoperate. It's **moving memory outside, into your own hands**: a Markdown folder you own, that every AI reads from and writes to. AIs are replaceable readers/writers; the memory itself is your asset.

## 2. How it works: the folder is the memory

The whole method has four parts:

1. **One entry file**, `00_总索引.md` (master index): every AI reads it before starting work. It holds who you are, your current status, the folder map, and the writing rules. Current status lives near the top of the index rather than in a separate file — the AI picks it up while reading the index, no reminder needed.
2. **Topic folders**: notes are stored by topic （关于我 / 项目 / 知识沉淀 / 运营复盘 / 归档 — About Me / Projects / Knowledge / Reviews / Archive), and each folder has a `README.md` explaining "what goes here and how to write it." The AI reads the relevant README before writing, so it doesn't scatter loose files everywhere.
3. **A pending-review inbox**, `99_待审核.md`: anything the AI is unsure about — conflicting information, proposed new folders, unconfirmed facts — goes here for your decision instead of being written straight into official files.
4. **Dated, sourced records**: every record notes its date and source (who recorded it, based on what); when a new conclusion replaces an old one, the replacement is stated explicitly rather than silently overwritten. This is the key anti-drift mechanism: you can always trace "where did this memory come from, and does it still hold?"

Why Markdown? Because it's plain text that every AI can natively read and write, with no proprietary format — and you can open and edit it directly too. Why not a database or note-taking app? Because the greatest common denominator across AIs is "files": cloud-drive connectors, Git, local folders — every path works.

## 3. Directory structure, item by item

```
.
├── README.md            # This guide (Chinese)
├── README.en.md         # This guide (English)
├── 00_总索引.md          # Master index: who you are, current status, map, rules, starter instruction
├── 99_待审核.md          # Pending-review inbox: items awaiting your decision
├── 关于我/               # About Me
│   ├── README.md        # Rules for this folder
│   ├── 个人档案.md       # Profile: name, city, work, goals, preferences, boundaries
│   └── 自传.md          # Autobiography: first-person life narrative + your experience using AI
├── 项目/                 # Projects
│   └── README.md        # One file/subfolder per active project
├── 知识沉淀/             # Knowledge
│   └── README.md        # Methods and conclusions you've learned, one file per topic
├── 运营复盘/             # Reviews / operations logs
│   └── README.md        # Daily logs, experiment records, retrospectives
├── 归档/                 # Archive
│   └── README.md        # Material that's no longer active but worth keeping
├── 示例/                 # Examples
│   └── 示例-一条好记录.md # Fictional example: what a good record looks like
├── .gitignore           # Privacy/image/large-file exclusions (applies when using Git)
└── LICENSE              # MIT
```

- **`00_总索引.md` is the heart.** Without it, an AI facing a pile of files doesn't know where to start or what rules to write by.
- **`99_待审核.md` is the brake.** Without it, AI guesses pollute your official memory directly.
- **Each folder's README is the local rulebook.** Global rules govern "how to write"; local READMEs govern "what goes here."
- Folders can be added or removed to fit your life (travel, health, creative work…), but **new folders require your approval**, and the index map must be updated to match — otherwise the structure slowly rots.

## 4. How to fill in each file

### 00_总索引.md (master index)
- **1. Who I am**: one paragraph. Your identity, what you're working on, your most important goal. Only write what you're happy for every connected AI to know.
- **2. Current status**: 3–5 lines is enough — what you're pushing forward, the next step, where you're stuck. **Whoever finishes a job updates it**, noting the date and who made the change (which AI). This is the single most important sync signal between your AIs.
- **3. Decisions made**: recent decisions, with dates and reasons. When one is overturned, don't delete it — append a line stating the replacement.
- **4. Folder map**: keep it consistent with the actual structure.
- **5. Writing rules**: the template ships with 10; adjust as needed, but don't delete "read the README first," "date and source everything," and "when unsure, use the pending inbox."
- **8. Starter instruction**: the fixed instruction for new AIs is stored here for reference. You rarely touch it; paste it to any AI that isn't following the rules.

### 关于我/个人档案.md (profile)
Structured facts: preferred name, city/timezone, work, long-term goals, preferences (dated, because preferences change), taboos and boundaries. **ID numbers, home address, account passwords and other red-line items are never written here.**

### 关于我/自传.md (autobiography)
First person, conversational, appended over time. It answers "the AI understands where I come from and why," while the profile answers "the AI knows the facts." You can have an AI interview you and draft it, but **review it before it's written in**. Consider a dedicated "My experience using AI" section, logging your progress collaborating with AI day by day — it's excellent retrospective material in itself.

### 项目/ (projects)
One file per active project: goal, current state, next step, key decisions (dated). When a project ends, move the whole file into `归档/` (Archive).

### 知识沉淀/ (knowledge)
New knowledge learned in conversations or tasks — methods, conclusions, experience — one file per topic, with date and source. Principle: **don't let knowledge live only in chat history.** Chats sink; files don't.

### 运营复盘/ (reviews)
For people doing content, operations, or experiments: log your approach, adjustments, what you did, and how it performed, day by day. When experimenting, change only one main variable at a time, record the data, then draw conclusions — don't tweak by gut feeling.

### 99_待审核.md (pending inbox)
Flip through it when you have time and decide item by item: approved items move into official files with the conclusion noted; rejected ones get deleted. Proposed new folders, information conflicts, and unconfirmed claims all land here first.

## 5. Connecting multiple AIs

First choose where the folder lives (see Section 10 for the comparison). Recommended: **a cloud drive (e.g. Google Drive) as the main store**, because most chat AIs have native cloud-drive connectors with read/write access; GitHub serves as a text mirror backup (advanced, can be added later).

Then do a one-time setup for each AI. There are only two universal steps: ① give it access to the folder; ② send it the starter instruction from Section 8 of the master index, once.

- **Claude**: connect the Google Drive / Workspace connector and point it at the memory folder path in conversation; or use Projects to add the master index to project knowledge. Note: Claude's GitHub access is mostly "selected files, manual refresh" read-only, so a cloud-drive main store works more smoothly.
- **ChatGPT (GPT)**: with the Google Drive App connected it can search and read (writing is conditional); the GitHub App is read-only retrieval. Have it read the master index at the start of every session; if it can't write back, have it give you the text to confirm — but prefer a channel that can write directly, so you don't end up as the message bus.
- **Gemini**: native Google Workspace integration makes it the most convenient reader of a cloud drive; its GitHub access is mostly one-off snapshot import with no write-back. It has the best experience when the main store is a cloud drive.
- **Grok / Grok Bot**: built-in cloud-drive connector (write permission is optional — remember to turn it on); also has a GitHub connector (limited to selected repos). Either works; cloud drive is less hassle.
- **Local/coding AIs (Claude Code, Codex, Antigravity, etc.)**: sync the folder locally and let them read/write local Markdown. These tools write files most reliably and make good "organizers" for bulk maintenance of the memory store.

> Connector read/write capabilities change between versions; go by the actual interface at the time you use them. Design principle: **choose the main store around the weakest link** — if the weakest AI can read and write it, the rest will be fine.

Verify once after connecting: ask it "What is my current status?" If it can answer from the master index, reading works. Then have it record one small thing and check that it landed in the right file, with a date. Both pass = setup complete.

## 6. Writing rules (against drift and mess)

These are built into the template's master index. The core ones:

1. **Read before writing**: read the master index, then the target folder's README, and write by its rules; no loose new files.
2. **Write into existing official files**: content about you goes into the existing files under `关于我/`, not new ones.
3. **Date and source everything**: every record is traceable; new conclusions state what they replace, never silently overwrite.
4. **New folders need approval**: if you're not around, proposals go into `99_待审核.md`.
5. **Capture what you learn**: methods, conclusions, and experience go into the store proactively, not just left in chat.
6. **Check chat highlights first**: before real-time capture, show you the notes; write only after you confirm.
7. **Update status when done**: amend the "current status" line in the index, noting date and author.
8. **Ask on conflict**: when information doesn't line up, ask you or use the pending inbox — don't adjudicate and overwrite unilaterally.
9. **Never make you the messenger**: AIs sync through shared files, not through your copy-paste.
10. **Privacy red lines**: IDs, scans, credentials, and keys never enter the text, never leave the store, never enter Git.

## 7. Privacy red lines

- **IDs, scans, credentials, and keys must never enter Git.** Git history permanently retains deleted files — deleted is not gone; full removal requires rewriting history and handling every copy. Keep scans only in a private cloud-drive directory, fenced off from Git by `.gitignore` / sync exclusion rules.
- **The memory folder is private by default.** Share the method and structure externally (like this template), never real content or screenshots.
- **The profile only contains what you're happy for every connected AI to know.** The more AIs connected, the more this matters.
- Run sync scripts with `--dry-run` first to preview the exclusion list, and only run for real after checking. A one-way sync pointed the wrong direction deletes files.

## 8. Day-to-day maintenance

- **Daily**: no dedicated maintenance. AIs update the status line when they finish jobs; just use them normally.
- **Weekly**: clear the backlog in `99_待审核.md`; glance at whether current status is still accurate.
- **Monthly**: package a Markdown text backup (no scans) and store it elsewhere; tidy the archive; check the folder map still matches reality.
- **When switching to or adding a new AI**: run the read + write verification from Section 5 after connecting; if it doesn't follow the rules, paste it the Section 8 instruction from the index.

## 9. FAQ

**Q: What if an AI won't proactively read the master index?**
A: Put the starter instruction into its long-term memory / system prompt / project instructions. If it still won't comply, paste the Section 8 instruction at the start of each session. When choosing connectors, prefer ones that let you point at a specific folder.

**Q: What if two AIs edit the same file at once?**
A: Cloud drives are "last write wins" and can lose a version; Git reports conflicts that need manual merging. Mitigations: each AI only edits its own status line, records are appended rather than rewritten, and important files are touched by only one AI at a time. A one-way mirror (cloud drive → Git) avoids most conflicts.

**Q: As files pile up, can the AI still read everything?**
A: The index routes traffic: the AI reads the master index first, then only the relevant folders per the map. Archive regularly and move inactive material out of the main area. If a single file gets too long, split it by topic and register the split in the README.

**Q: Where do images and PDFs go?**
A: In the corresponding folder in the cloud-drive main store, with links/notes in Markdown. Keep them out of Git (large files bloat history, and AI connectors may only see pointers).

**Q: Can I use GitHub only, without a cloud drive?**
A: Yes, but chat AIs are mostly read-only on GitHub, so writing easily degrades into "AI gives you text, you commit manually" — you're the message bus again. For purely local/coding-AI workflows, Git-first is completely fine.

**Q: Does this conflict with each platform's built-in memory?**
A: No. Built-in memory covers "you inside this app"; external memory covers "you, shared across all AIs." Treat the latter as the source of truth and the former as a cache.

## 10. Advanced: GitHub mirror backup

Once the cloud-drive main store runs smoothly, you can add a private GitHub repo as a **one-way text mirror** for version history, line-by-line diffs, rollback, and off-site backup:

1. Create a **private** repo and put this template's `.gitignore` in it (it already excludes images, scans, and credentials).
2. Pick one of three sync methods:
   - **Local relay** (most common): cloud drive syncs to a local folder → that folder is the Git repo → scheduled commit + push. Conflicts are resolved at the Git layer.
   - **rclone one-way sync**: `rclone sync` from cloud drive to the local repo, then push; run `--dry-run` first to verify exclusions, and make sure the direction is right.
   - **GitHub Actions on a schedule**: install rclone in Actions and use cloud-drive API credentials (stored in Secrets) to pull and commit. Credentials add another leak surface — weigh that before using it.
3. **Mirror Markdown text only**; images and scans stay in the cloud drive. Skip two-way sync for now — high conflict cost, low payoff. Revisit only if you genuinely need to edit on the GitHub side.
4. Don't put the `.git` directory inside a cloud-synced folder; they'll fight each other.

## License

MIT © FanLee. Use it, fork it, make it yours. 分享方法，不分享你的数据。(Share the method, not your data.)
