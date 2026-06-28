# 🐕 The Dog Pound

**Build your own personal board of directors — and consult it inside Claude Code.**

Pick the advisors you actually learn from. The Dog Pound pulls their talks, synthesizes each one's
*voice*, and turns them into a board you can summon anytime: ask a strategic question and your
hand-picked advisors answer **in their own voices**, show you **where they agree and disagree**,
then synthesize **what to actually do.**

It ships **empty**. You bring the advisors; a guided wizard does the rest.

```
/dog-pound-setup     → build your board (brainstorm → pull talks → synthesize voices → wire it up)
/dog-pound <q>       → consult your board on any decision
```

It's two layers:
- **Director seats** — named people *you* choose, each with a real voice synthesized from their
  own talks/essays.
- **A shared 14-book framework library** every director can cite (*$100M Offers/Leads*,
  *Influence*, *The Mom Test*, *Traction*, *StoryBrand*, *Blue Ocean Strategy*, *SPIN Selling*,
  *Lean Startup*, *Crossing the Chasm*, *Obviously Awesome*, *Four Steps*, *Monetizing
  Innovation*, *Made to Stick*) + a `diagnose` router.

> **Disagreement is the feature.** A board of clones is useless — pick advisors who'll genuinely
> split on hard calls, and the skill surfaces the fork instead of mushing it into bland advice.

---

## Quick start

1. **Get it** (clone this repo) and open the folder in **Claude Code**.
2. Make sure **yt-dlp** is installed (for pulling talk transcripts):
   `brew install yt-dlp` (macOS) or `pipx install yt-dlp`.
3. Run **`/dog-pound-setup`** and follow along — it interviews you for your advisors, finds/pulls
   their best long-form talks, synthesizes each one's voice, and wires up your board.
4. Consult it: **`/dog-pound should I ship the rough version or polish first?`**
5. (Optional) install it **globally** so it works in every project:
   `bash .claude/skills/dog-pound/install.sh`

That's it. Full usage in
**[`.claude/skills/dog-pound/MANUAL.md`](.claude/skills/dog-pound/MANUAL.md)**.

---

## Repo structure
```
dog-pound/
├─ README.md
├─ knowledge/                       ← your board's brain
│  ├─ BOARD.md                      ← roster + routing map (template; the wizard fills it)
│  ├─ wiki/                         ← each director's VOICE  (starts with _EXAMPLE.md only)
│  ├─ raw/                          ← source transcripts the voices are built from
│  └─ library/                      ← the shared 14-book framework library (+ diagnose, PROVENANCE)
├─ scripts/                         ← transcript pipeline (yt-dlp → clean text)
│  ├─ find.sh        · yt_to_raw.py · vtt_to_md.py
└─ .claude/skills/
   ├─ dog-pound-setup/SKILL.md      ← the build-your-board wizard
   └─ dog-pound/                    ← the consult skill (SKILL.md, MANUAL.md, install.sh, board→knowledge)
```

---

## How the wizard works
`/dog-pound-setup` codifies the whole method:
1. **Brainstorm** your board (it interviews you; suggests lanes — sales, shipping, ideas, mindset…).
2. **Source** each director — paste YouTube links / article URLs, or let it **find** their best
   long-form talks for you.
3. **Pull & clean** transcripts (`scripts/`), saved to `knowledge/raw/<slug>/`.
4. **Synthesize** each `knowledge/wiki/<slug>.md` — the director's mandate, frameworks, and voice,
   built only from their actual words.
5. **Wire up** `BOARD.md` — roster, topic→director routing, and the real disagreements between
   your seats.

Add or upgrade a single director anytime by re-running it.

---

## Use it across all your projects (global install)
```bash
bash .claude/skills/dog-pound/install.sh
```
Symlinks the skill into `~/.claude/skills/dog-pound` (reads your live board, so edits show up
instantly). **Windows:** symlinks-into-home are awkward — just use it in **project mode** (open
this repo's folder in Claude Code); if you cloned with Git, enable symlinks first
(`git config --global core.symlinks true`).

---

## Make it yours
Everything is editable, plain markdown:
- Swap advisors, add your own mentors, drop ones that don't earn their seat.
- Hand-edit any voice in `knowledge/wiki/`.
- Keep a private `career-coach-profile.md` at the root (git-ignored) and the board grounds its
  advice in *your* goals.

---

## Attribution & license
- The **framework library** (`knowledge/library/`) is the MIT-licensed
  [`getagentseal/founder-playbook`](https://github.com/getagentseal/founder-playbook) — see
  `knowledge/library/PROVENANCE.md`. It's *commentary*, not the authors' verbatim text.
- **Director voices you build** are synthesized from each person's own public talks, captured as
  personal **study aids** — they paraphrase frameworks and ideas, they don't redistribute anyone's
  books or paid content. If a creator's work helps you, support them. Don't sell the voices or
  pass them off as the real people.
- The Dog Pound is a thinking tool — directionally faithful models of advisors, not the actual
  humans. Treat output as "what this framework would suggest," not gospel.

## Provenance

Formalized by Open Design from candidate 1e708abd-15f0-4f92-800a-09b738a7a115.
