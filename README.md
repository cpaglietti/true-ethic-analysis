# True Ethic Analysis

An evidence-first, symmetric method for analysing contested conflicts — wars, sabotage claims,
diplomatic crises, accusations between states or groups — packaged as a **Claude skill**.

The analyst acts as a **referee**: neutral between the parties, never neutral between what is
proven and what is not. Every rule applies identically to every party.

## What it does

- Separates **events** from **attributions** ("a drone was found" vs. "country X sent it").
- Rates every claim on a five-tier **evidence scale**, from admissions against interest (strongest)
  to unverified claims (unusable for conclusions).
- Requires the **purpose** of every source to be declared.
- Classifies actions as **threat**, **hostile act**, **incident** or **deterrence**, and tags
  whether each is **initiating** or **responsive** — and whether the premise it responds to is proven.
- Keeps two standards apart: **guilt** (*in dubio pro reo*) and **risk** (base rates).
- Records each party's **perception** separately from the facts.
- Runs a **mirror test**: swap the parties' names; if the verdict changes, it was biased.
- Supports a **collaborative validation mode**: items reviewed one at a time with the user, any
  accepted criterion applied to all parties.

## Install

### Claude apps (claude.ai / desktop)
1. Download `skills/true-ethic-analysis/` as a folder and zip it.
2. In Claude, open **Settings → Capabilities → Skills** and upload the zip
   (availability depends on your plan and organisation settings).

### Claude Code
Copy the folder into your skills directory:

```bash
git clone https://github.com/<owner>/true-ethic-analysis.git
mkdir -p ~/.claude/skills
cp -r true-ethic-analysis/skills/true-ethic-analysis ~/.claude/skills/
```

### Other LLMs
`skills/true-ethic-analysis/SKILL.md` is plain Markdown: paste it into the system prompt or
custom instructions of any model.

## Usage

Ask naturally, for example:

- "Who is really provoking whom between X and Y in the last six months? Use true ethic analysis."
- "Is the attribution of this sabotage to X proven?"
- "Let's validate these accusations together, one at a time."

## Repository layout

```
skills/true-ethic-analysis/
  SKILL.md                      # the method
  references/evidence-tiers.md  # detailed evidence criteria
  references/classification.md  # action labels and chain tags
examples/worked-example.md      # fictional worked example
```

## Limits — read before relying on it

- The model can only weigh the sources it can find; most searchable sources come from a few
  languages and regions. The skill asks the model to disclose this, not to fix it.
- "Not proven" means the public evidence cannot settle the question. It is not an acquittal.
- The method is only as good as the evidence. Where evidence is missing, the honest output is
  "open".

## Contributing

Issues and pull requests are welcome, especially:
- counter-examples where the method favours one side,
- better criteria for evidence tiers,
- translations.

## License

MIT — see [LICENSE](LICENSE).
