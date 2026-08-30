# Second Opinion ⚖️

> Two frontier models, one structured argument. Claude drafts, Codex challenges,
> they debate until it converges — and you keep the better answer.

**Second Opinion** is a [Claude Code](https://code.claude.com) skill that turns
the locally installed **OpenAI Codex CLI** into an independent reviewer for
anything Claude produces — a video-model prompt, an architecture plan, marketing
copy, a diff. Claude packages the work *and its own reasoning* into a brief,
Codex answers with a verdict and its reasoning, and the two relay counterpoints
inside one persistent Codex session until they converge (or agree to disagree —
both positions are reported).

The point isn't agreement. Different models have **uncorrelated blind spots**:
when Claude reviews itself, it uses the same priors that produced the mistake.
A different model breaks that loop.

---

## What it does

1. **Brief** — Claude writes a self-contained `brief.md`: the task, the full
   artifact under review, its honest reasoning (doubts included), and 2–4
   pointed questions. No conversation context leaks; no secrets ever.
2. **Round 1** — the brief is piped to `codex exec` (non-interactive,
   **read-only sandbox**, your default Codex model at high reasoning effort).
   Codex must open with a verdict: `AGREE / AGREE WITH CHANGES / DISAGREE`,
   then a revised version and its reasoning.
3. **Claude thinks** — adopts what's actually better, pushes back where it
   disagrees, with reasons.
4. **Relay** — counterpoints go into the *same* Codex session
   (`codex exec resume <session-id>`), with per-point `CONCEDE / HOLD`
   verdicts and word caps so the debate converges instead of rambling.
   Max 3 rounds.
5. **Synthesis** — you get the final artifact, what Codex challenged, what
   changed and why, and any unresolved disagreement with both positions stated.

Bonus: if you share your Claude skills with Codex (`~/.agents/skills`), Codex
grounds its critique in the **same playbooks** — it will open your
`seedance-2-prompt-engineer` skill before judging your Seedance prompt.

## Real test that sold me

First live run: Claude drafted a Seedance 2.0 prompt (a fisherman's hands tying
a knot) and reasoned that the "dramatic music" token was useless since "audio
isn't controlled by the visual prompt." Codex opened the Seedance skill and
**corrected the premise** — Seedance 2.0 generates native audio, so audio
direction belongs in the prompt, just diegetic ("rope creaking, gentle water,
distant gulls; no music") instead of generic music. In the relay round Claude
pushed back on two of Codex's choices (named-knot choreography is risky without
a reference frame; duration is a generation parameter, not prompt text) — Codex
conceded both, with reasons. Two rounds, ~1 minute each, and the final prompt
was better than either model's solo version.

## When it's good, when it isn't

**Use it when you can't test and the mistake would be expensive:**

- Prompts for third-party models (Seedance, Veo, Kling…) — neither model can
  run the prompt, and their knowledge gaps don't overlap
- One-shot decisions: architecture, migration plans, client proposals
- Taste calls: copy, creative direction, naming
- Breaking your own tunnel vision after a long session
- Anything about to go public

**Skip it when:**

- Ground truth is one command away — running the test or generating a 5-second
  draft clip beats any AI debate, and costs about the same
- Routine, low-stakes edits — the round trip costs more than the decision
- Post-cutoff facts — two guesses that agree feel like knowledge but aren't;
  use web search
- You've already decided — the debate would be theater

And read the results asymmetrically: **Codex disagreeing is strong signal;
Codex agreeing is weak comfort, not proof.** Two confident models can share the
same wrong belief — the skill tells Claude to verify factual claims against
docs or skills rather than trust consensus.

## Modes

| Mode | When | Shape |
|------|------|-------|
| **Quick check** | you say "quick" / low stakes | 1 round, 150-word cap |
| **Debate** (default) | normal use | up to 3 rounds with relay |
| **Deep** | you ask for a thorough review | higher word caps, Codex reads project files, more rounds |

## Requirements

- **Claude Code** with skills support
- **OpenAI Codex CLI** v0.144+ installed and logged in (`codex login`);
  the skill uses whatever model + reasoning effort your `~/.codex/config.toml`
  sets
- **Windows, macOS, and Linux** — the skill ships both PowerShell and bash
  command templates and Claude picks the right one by detecting the session's
  OS automatically (it never asks). Built and verified on Windows; the
  `codex exec` flags are identical everywhere
- Optional but recommended: expose your Claude skills to Codex via
  `~/.agents/skills` so both sides argue from the same playbooks

## Install

```powershell
# clone, then copy into ~/.claude/skills/second-opinion
git clone https://github.com/guyaga/second-opinion.git
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills\second-opinion" | Out-Null
Copy-Item second-opinion\SKILL.md "$env:USERPROFILE\.claude\skills\second-opinion\"
```

```bash
# macOS / Linux
git clone https://github.com/guyaga/second-opinion.git
mkdir -p ~/.claude/skills/second-opinion
cp second-opinion/SKILL.md ~/.claude/skills/second-opinion/
```

## Usage

```
/second-opinion
```

Or in plain language, any time Claude just produced something that matters:

> *"get a second opinion from codex on this prompt"*
> *"run this plan by codex before we build it"*
> *"debate this with codex — quick check"*

## Safety notes

- Codex always runs with `-s read-only` — it advises, Claude implements.
  Nothing on disk is touched by the reviewer.
- Briefs must never contain secrets, API keys, or credentials.
- Each round is a real Codex turn (~30–90s and real tokens). The skill is told
  **not** to invoke itself for routine work — it fires when you ask.
- Round transcripts (including Codex's intermediate thinking) are kept as local
  files in the session scratchpad if you want the full play-by-play.

## License

MIT © Guy Aga
