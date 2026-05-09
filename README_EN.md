# github-as-resume

> In the AI era, a developer's GitHub speaks louder than their résumé.

A [Claude Code](https://claude.com/claude-code) skill — drop a GitHub URL, get a candidate evaluation from both HR and technical perspectives.

**Built by an HR with 10 years of experience, not by an engineer** — so the output is friendly to non-technical recruiters (no jargon) while remaining credible to engineering leads (with evidence trails).

[中文](./README.md) · [Ethics](./ETHICS.md)

---

## What It Does

Input a URL, output a candidate evaluation:

- **GitHub user profile** → full picture + learning curve + primary domain
- **Single repo** → deep eval of the capability the project demonstrates
- **Demo link** → online product experience evaluation
- **Resume + multiple links** → JD match + comprehensive evaluation

Reports come in two parts:

1. **HR / Business view (90 seconds)**: recommendation, three-sentence portrait, highlights, risks, 5 interview angles, contact strategy
2. **Technical view (scorecard)**: four-dimensional rating with evidence trail + tech stack depth

## Five Evaluation Paths

Different candidate profiles take different paths — this is what separates it from a "scoring machine":

| Trigger | Path | Output |
|---|---|---|
| Standard candidate with sufficient data | **Standard 4-dim scoring** | Full dual-view report |
| Sparse personal namespace + org affiliation | **Org-level audit** | Check contributor rank, PR history |
| KOL signals (high followers / 0 following) | **Identity inference** | Infer identity + adjust contact strategy |
| Old GitHub user + cross-era activity + high followers | **OG mode** | **No scoring**, give collaboration suggestions |
| Below data threshold (new account / 1 repo) | **Thin data mode** | **No scoring**, give signal list + follow-up window |

> A tool that knows when to say "I can't evaluate this" is more trustworthy than one that always forces a score.

## Installation

Drop the entire directory into your Claude Code skills folder:

```bash
git clone https://github.com/<your-username>/github-as-resume.git ~/.claude/skills/github-as-resume
```

Or install via Claude Code's plugin marketplace (if published):

```
/plugin install github-as-resume
```

## Usage

In Claude Code:

```
Evaluate candidate https://github.com/<some-user>
```

Or explicitly:

```
/github-as-resume https://github.com/<some-user>
```

Trigger phrases (in Chinese, since the skill is built by a Chinese HR for the Chinese-speaking AI hiring market): `评估候选人`, `评估 repo`, `看 GitHub`, `招人评估`, etc. English triggers welcome via PR.

## A Skill That Self-Corrects

This skill made a mistake during iteration — v1 used "engineer standards" to evaluate an AI-native builder, producing an underestimated "engineering quality: above average" verdict. v2 went back and corrected it, realizing **using the wrong dimension is more dangerous than getting the score wrong**.

The insight from this correction was distilled into [`rubric.md`](./rubric.md) under "Domain-differentiated AI Collaboration Evaluation" — the same signal (AI collaboration ratio) means opposite things for AI-native builders vs. systems engineers.

The full "v2 reassessment" story lives in [examples/](./examples/) as anonymized cases.

## What It Doesn't Do

Full ethical boundaries are in [ETHICS.md](./ETHICS.md). In short:

- ❌ Does not evaluate non-public identity info (private social media, employment-info platforms)
- ❌ Does not produce "is X an employee of Y company" final verdicts — only probability judgments
- ❌ Does not evaluate protected attributes (education / age / gender)
- ❌ Does not make hire/no-hire decisions for you — gives recommendations, decisions stay with you
- ❌ Does not publish reports with real identity inferences — evaluation is sourcing aid, not journalism

## Who Should Use It

- **HR / Recruiters** — translate candidates' GitHub into talent signals, avoid missing gems / misjudging KOLs
- **Business / Engineering leads** — 30-minute pre-screen before deciding on interviews
- **Headhunters / sourcers** — adjust outreach strategy (standard flow / referral / founding offer)
- **Startup teams** — find the rare "humans who can direct AI well" profile

## Who Shouldn't

- For harassing candidates / aggressive cold outreach (violates ETHICS)
- For implicit discrimination ("does this person fit our 35-and-under team")
- For evaluating your own job applications (that's a different skill's territory)

## Project Structure

```
github-as-resume/
├── README.md / README_EN.md     # You are here
├── LICENSE                      # MIT
├── ETHICS.md                    # Ethical boundaries (required reading)
├── SKILL.md                     # Claude Code skill entry point
├── rubric.md                    # 4-dim scorecard + special profile handling
├── red-flags.md                 # Authenticity audit (anti-AI-generated-fakes)
├── identity-inference.md        # 5-step identity inference method
├── templates/
│   └── report.md                # Dual-view report template
└── examples/                    # Anonymized cases (showing different paths)
```

## Contributing

Welcome:
- New "special profile" modes (if you encounter a candidate that doesn't fit the existing 5 paths)
- New rubric dimensions (especially the "non-engineer creator works" dimension — still gathering samples)
- Translations (currently Chinese + English only)

But **do not submit real candidate evaluation reports** as examples — `examples/` only accepts anonymized cases.

## Acknowledgments

This skill evolved through multiple real-world evaluations. Each evaluation surfaced edge cases that pushed the skill to evolve — this is the core mechanism for turning "a tool engineers wrote" into "a tool that understands hiring."

Special thanks to [Claude Code](https://claude.com/claude-code) for letting a non-engineer HR build a tool used by other HRs.

## License

[MIT](./LICENSE)
