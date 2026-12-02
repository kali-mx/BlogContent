# BlogContent: CTF/TryHackMe Writeup Pipeline

This repo is kali-mx's public writeup site, served via GitHub Pages at
**https://kali-mx.github.io/BlogContent/**. It is linked from the "Writeups"
card on the main portfolio, **https://kali-mx.github.io/** (repo:
`kali-mx/kali-mx.github.io`), whose index.html already points here. That
link doesn't need touching again unless the card text/URL changes.

The repo predates this pipeline and still holds older PDF/Markdown
writeups at the root (not yet migrated). New writeups go through the
process below instead of being added in that old format.

## The process, start to finish

1. **User pastes a raw writeup** (usually Markdown, straight from their
   own notes: a TryHackMe room walkthrough with phases/sections, commands,
   command output, and either a flag or a set of graded Q&A answers).

2. **Build a standalone HTML page** at `writeups/<slug>.html`, where
   `<slug>` is a short kebab-case name for the room (e.g. `portal-drop`,
   `jackpot`, `o365-intrusion`). It's a full `<!DOCTYPE html>` document
   (not an Artifact fragment), linking:
   - Google Fonts: `JetBrains Mono` (headings/code/mono bits) + `Source Sans 3` (body)
   - `../assets/style.css`, the shared stylesheet (see below)

   Structure, reusing the components already in `assets/style.css`:
   - `<header class="page-header">` sticky green bar at the very top of
     `<body>`, before the `.page` div. Contains left-side `.ph-left` with
     `.ph-logo` text link (site name) and `.ph-breadcrumb` (room/lab name),
     and right-side `.ph-badge` pill for lab family / difficulty. See
     `writeups/martiniad.html` for the reference implementation.
   - `.eyebrow` back-link to `../index.html`, then the platform name
   - `<h1>` + `.dek` (one-sentence hook) + `.meta-row` pills (room, category, tools)
   - `.brief` box: 1-2 sentence scenario setup
   - **`.attack-chain`** visual node diagram, placed right after `.brief`.
     Shows the full kill chain at a glance before the step-by-step detail.
     Structure: `.ac-label` heading, `.ac-nodes` (position:relative) with
     one `.ac-node` per stage, each containing `.ac-circle` (icon/emoji)
     and `.ac-name` text. The `::before` on `.ac-nodes` draws the
     connecting line automatically. Use this on every walkthrough.
   - Optional `.skills` grid as a background/glossary section if the room
     needs upfront concept explanations (XFS, SIEM, FNV-1a, etc.)
   - `.steps` timeline: each `.step` is numbered (CSS counter, italic gold
     Cormorant Garamond), has a `.step-title`, prose, a `<pre><code>`
     block for commands/output where useful, and a `.notebook` callout at
     the end explaining **why** the technique works, not just what was
     typed. This "why this works" note on every step is the whole
     pedagogical point, don't skip it.

     **Hard rule: every `<pre><code>` block must be verbatim from the
     source, not a paraphrase, not a reconstruction, not a placeholder.**
     Real commands with real flags, real IPs/hashes/output exactly as
     captured in the source screenshots or notes, never `<victim>`,
     `<target-ip>`, or similar stand-ins unless the source itself never
     actually showed the real value. A step whose only evidence is a
     sentence describing what happened, with no copyable command behind
     it, has failed the one job this site exists to do: let a learner
     reproduce the steps. This regressed once already (the first pass on
     Hacker of the Hill summarized the attack in prose with 2-3 token
     code blocks instead of transcribing the ~20 real commands and
     outputs sitting right there in the source PDF), caught by the user
     reading the published page and noticing it "wasn't reproducible."
     Before considering a writeup done, count the `<pre><code>` blocks
     against the number of distinct commands/outputs actually shown in
     the source, they should roughly match. If a PDF's source is
     screenshots, read every page at full resolution and transcribe the
     terminal/browser text directly, don't summarize what the screenshot
     shows.

     **Syntax highlighting** inside `<pre><code>`: wrap spans with these
     classes for semantic color (all defined in `assets/style.css`):
     - `.cm` muted/comment text
     - `.ca` accent teal (tool names, key identifiers)
     - `.cs` success green `#60C880` (positive output: `Pwn3d!`, hashes
       recovered, shares found)
     - `.ce` error red `#E07070` (failure lines, access denied)
     - `.cb` bold white (critical values worth emphasizing)
     Use these sparingly on the lines that matter most, not every token.

   - Optional "Full Attack Chain" `<pre>` ASCII arrow tree summarizing the
     timeline (nice visual recap; skip if the `.attack-chain` diagram
     already covers it)
   - Optional `table.ref` (see style.css) for a "Tools Used" reference table
   - **Takeaways section** using `.heading-deco` + `hr.heading-sep` +
     `.takeaways` numbered cards (not the old `.skills` grid). Each
     `.takeaway` has a `.tw-num` green circle and a `<p>` with a
     `<strong>Bold lead sentence.</strong>` followed by supporting text.
     Aim for 4-6 takeaways. See `writeups/martiniad.html` Takeaways
     section for the reference HTML structure.
   - `<footer>` with a link back to the room on tryhackme.com

3. **Content policy, always apply this:**
   - **Never publish the literal flag.** Full stop, in code output, in
     prose, anywhere.
   - **Never publish an "answer key."** If the source material has a
     dedicated Q&A answer table/list (like Portal Drop did), drop that
     section entirely, the step-by-step narrative already demonstrates
     the methodology.
   - **Calibrate how much to generalize specific values** (IPs, exact
     timestamps, filenames, usernames) based on how 1:1 they map to a
     graded question:
     - If the room has one flag and the specifics are *evidence found
       along the way* (Portal Drop, Jackpot), keep them in the prose.
       That's normal, expected writeup depth and matches real public
       CTF writeups.
     - If the room is Q&A-dense and nearly every sentence states an
       answer to a specific numbered question (O365 Intrusion), go
       further: generalize the atomic values themselves ("a Windows
       machine" not "Windows10", "roughly eleven minutes" not an exact
       duration, `<victim>` placeholders in shown SPL/queries) while
       keeping every query, technique, and "gotcha" explanation intact.
       Tell the user which calibration you used and that you're willing
       to adjust it.
   - **No em dashes, anywhere**, not the unicode `—` character, not
     `&mdash;`, not a `--` stand-in either. This is a firm, general
     writing-style preference for this user (reads as an obvious AI
     writing tell), not unique to writeups. Restructure with periods,
     commas, or colons instead. Always `grep -n "—\|&mdash;"` the new
     file before committing, and watch for plain `--` too since source
     drafts often use that as a dash substitute.

4. **Add it to `index.html`**: a new `.writeup-card` `<a>` block inside
   `.writeup-list`, with a `.wc-title`, one-sentence `.wc-dek`, and
   `.wc-meta` pills. Put new writeups at the **top** of the list (most
   recent first).

5. **Commit and push.** Git identity needs setting per fresh clone (this
   sandbox has no persistent git config):
   ```bash
   GH_ID=$(gh api user --jq '.id')
   git config user.name "kali-mx"
   git config user.email "${GH_ID}+kali-mx@users.noreply.github.com"
   ```
   Use the GitHub no-reply email with the account's real numeric ID
   (fetched above, don't hardcode it or let a shell `$UID` collision
   silently substitute the Linux UID instead). A wrong numeric ID still
   pushes fine but won't show as a verified/attributed commit on GitHub.

   GitHub auth: `gh auth status` to check; if not logged in, the user
   needs to run `gh auth login` themselves in a real terminal (device
   flow needs an interactive TTY this sandbox doesn't have). Once
   authenticated, `gh auth setup-git` wires the credential helper so
   plain `git push` works.

6. **Verify the Pages build**, don't just assume the push worked:
   ```bash
   gh api repos/kali-mx/BlogContent/pages/builds/latest --jq '.status'
   ```
   Poll every ~10s until it says `built` (first-time Pages enablement is
   already done on this repo, no need to redo
   `gh api -X POST repos/kali-mx/BlogContent/pages ...`). Then spot-check
   the live URL, either `WebFetch` for a text sanity check or
   `omarchy capture screenshot` + `Read` if visual confirmation matters
   (this user runs Omarchy/Hyprland; see the Omarchy skill for capture
   commands if that's relevant in a given session).

## Shared design system (`assets/style.css`)

Token-based light/dark theme (`:root`, `prefers-color-scheme: dark`,
`[data-theme]` overrides). The palette is warm olive-black and gold:
`--accent: #E8BC50` (gold), `--bg: #0C110A` (deep olive-black in dark
mode). Semantic severity colors (`--sev-high/med/low`) follow
EDR-style conventions. Code blocks are always dark-terminal style
regardless of page theme. Fonts: Cormorant Garamond (step numbers,
`.heading-deco` titles, `.skill-title` cards) + JetBrains Mono (code,
`.section-title` labels) + Source Sans 3 (body). All loaded via Google
Fonts in every writeup `<head>`.

Reuse existing classes rather than inventing new ad hoc styles. If a
genuinely new component is needed, add it to the shared stylesheet, not
inline in the page. The martiniad.html writeup is the reference
implementation for every component listed above.

**Key components in `assets/style.css`:**

| Class / element | What it does |
|---|---|
| `.page-header` | Sticky green top bar with breadcrumb and badge |
| `.ph-badge-fill` | Gold-tinted pill variant (lab family, difficulty) |
| `.attack-chain` / `.ac-nodes` / `.ac-node` | Horizontal kill-chain diagram |
| `.brief` | Setup box, border-left accent line |
| `.skills` / `.skill` / `.skill-title` | 2-column concept grid (Background section) |
| `.steps` / `.step` / `.step-num` / `.step-title` | Numbered step timeline with italic gold counters |
| `.step-body` | `display:contents` wrapper (dissolves so children share grid) |
| `.notebook` / `.tag` | Dark callout box with gold left border ("Why this works") |
| `pre` / `pre::before` / `pre::after` | Traffic-light macOS header on all code blocks |
| `.cm .ca .cs .ce .cb` | Syntax highlight spans inside `<pre><code>` |
| `.heading-deco` | Gold-dash decorated serif heading (Key Takeaways) |
| `.heading-sep` | Full-width thin rule below `.heading-deco` |
| `.takeaways` / `.takeaway` / `.tw-num` | Numbered card takeaway list |
| `.ref-wrap` / `table.ref` | Tools-used reference table |
| `.pill` | Inline tag chip (`.meta-row`, `.wc-meta`) |
| `.section-title` | Small-caps mono section label |

## Known gaps / not yet done

- The root-level PDF/Markdown source files are left in place after
  migration (not deleted), both as a backup and because the user hasn't
  asked for cleanup. A handful of originally-skipped files (tool demo
  video stubs, an unrelated Django tutorial, loose scripts/images)
  deliberately have no corresponding writeup, see the git log around
  the initial migration commits for the full skip list and why.
- No RSS/sitemap, no tagging/filtering on the index, it's just a flat
  reverse-chronological list. Fine for now, revisit if the list grows
  large.
