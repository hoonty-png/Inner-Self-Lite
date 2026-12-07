# Inner Self Lite v2.1 (Lean Stack Edition)

> **Simulate deep, evolving NPC psychology, subtext, and hidden motives without sacrificing your context window.**

**Inner Self Lite v2.1** is a token-efficient rewrite of LewdLeah's classic *Inner Self v1.0.2* for **AI Dungeon**. Specifically re-engineered for **Free-to-Play (F2P)** accounts (2k–4k models), mobile play (iOS/iPadOS/Android), and complex multi-mod script stacks.

---

## 🌟 Why the "Lean Stack" Edition?

Standard memory and agent mods often bloat your context with massive JSON blobs and prompt injections, quickly crowding out your active story history. **Inner Self Lite** fixes this:

* **Token-Budgeted Context (~50–150 tokens max):** Injects ultra-compact, pipe-delimited subtext strings instead of raw lore dumps. Leaves 1,000–1,500+ tokens completely free for story memory.
* **Non-Destructive Roster Parsing:** Safely supports aliases (`Ilan = The Being, Ancient One`) without erasing player edits or resetting after a turn.
* **Auto-Purge for Orphaned Cards:** Deleting an NPC from your config card automatically removes their Brain card, preventing ghost triggers and card limits from piling up.
* **F2P Anti-Leak System:** Catches model hallucinations on smaller LLMs (e.g. *Dynamic Small*, *Madness*, *DeepSeek Flash*) so internal thoughts (`MISSELF:`, `REACTION:`, or unbracketed tags) never bleed into visible prose.
* **Zero Special Syntax for Players:** Scenario players don't need to know formatting tricks or prefix lines with `>`.

---

## ⚙️ How It Works

Inner Self operates like a novel editor giving your NPCs an internal monologue:

1. **Triggering:** If an NPC is mentioned in recent actions (default: last 5 turns), the mod selects them for scene subtext.
2. **Subtext Injection:** The mod injects their psychological profile right above `Recent Story:`, keeping their tone, secrets, and motives consistent.
3. **Dynamic Monologues:** On a periodic dice roll (default: 60% chance, halved to 30% for Say/Do actions), the AI is prompted on line 1 to generate a hidden internal beat:
   ```text
   [[INNER: I need to keep him quiet before the council arrives.]]
