# Roleplay Agent (`roleplay` Skill)

An interactive, literary-grade roleplay skill for Antigravity (`SKILL.md` + resource templates). It combines an **Immutable Worldcrafting Engine**, a **1-Prompt Session Synthesizer**, a **Safe-In** casual/slang input parser, strict **Third-Person Limited POV**, and turn-by-turn narrative logging.

---

## Features

- **Two Play Modes:**
  - **Default Mode:** Standard literary roleplay without stat meters.
  - **System Mode:** User-defined NPC parameters (meters/stats) tracked per turn in `roleplay_log.txt`.
- **1-Prompt Session Synthesis:** Generates `worldbuilding.txt`, character profiles, `scenario.txt`, `memory_bank.txt`, and `roleplay_log.txt` from a single setup prompt.
- **Safe-In Engine:** Converts casual, shorthand, or bilingual slang inputs into grounded literary prose without breaking character.
- **To-the-Point Narration & Natural Dialogue:**
  - Concise, direct narration without strict sentence-count caps.
  - Natural, imperfect speech matching character register and mood.
  - Motive-driven dialogue, subtext, silence, interruptions, callbacks, and action-grounded beats.
  - Plain, literal, everyday words—even in technical settings (no jargon, idioms, or formulaic anti-slop).
- **Turn Control Commands:** Supports `retry`, `impromptu`, `mode: system` / `mode: default`, and `/roleplay recap`.

---

## Repository Structure

```text
.
├── SKILL.md                             # Main skill definition and roleplay rules
├── README.md                            # Project overview and usage
├── CHANGELOG.md                         # Version history and rule updates
└── resources/
    ├── worldbuilding_template.txt       # Custom worldbuilding blueprint
    ├── preset_beastmanworld.txt         # Default Modern Earth Beastman World preset
    ├── character_template.txt           # 13-pillar character profile template
    ├── scenario_template.txt            # 8-pillar initial scenario template
    ├── memory_bank_template.txt         # Ongoing state and memory tracker
    └── roleplay_log_template.txt        # Turn-by-turn transcript template
```

---

## Installation & Usage

1. Copy `SKILL.md` and the `resources/` folder into your global skills directory:
   ```text
   ~/.gemini/config/skills/roleplay/
   ```
   *(On Windows: `C:\Users\<username>\.gemini\config\skills\roleplay\`)*
2. Trigger the skill in chat with `/roleplay`, `/rp`, or any interactive roleplay prompt.
