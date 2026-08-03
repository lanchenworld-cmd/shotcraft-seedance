# Lightweight continuity handoff

Use this file only when the user is making connected clips or continuing accepted footage.

## Minimal ledger

```text
Story endpoint: [where the complete story should land]
Scene: [place + time envelope]
Current clip: [one narrative job]
Accepted opening: [what is visibly true at the start]
Current endpoint: [what this clip must visibly reach]
Locked: [identity / wardrobe / product / geography / direction / audio]
Allowed change: [the one main change]
Reserved: [what must wait for later]
Source evidence: [accepted clip, final frame, or user-reported description]
```

## Handoff rules

1. Plan the whole story briefly, but finish only the next prompt.
2. Keep a visible endpoint for each clip.
3. Do not replay completed action unless the user explicitly wants a reprise.
4. Do not bring reserved later action into the current clip.
5. Treat the accepted take as authoritative when it differs from the plan.
6. A rejected take cannot become the parent of a later clip.
7. If a new scene begins, use a deliberate cut or a canonical reference rather than promising perfect frame continuity.
8. If the ending cannot be seen or described, pause the continuation and request evidence.

## Continuation types

- **Carry forward:** same place and motion; start from the visible final state.
- **Cut forward:** story continues after an editorial cut; preserve only the important identity and world locks.
- **Bridge:** both the opening and closing states are known; describe one transition.
- **Tail repair:** fix the damaged ending before using it as a source.
- **Re-anchor:** return to a trusted image, clip, or product reference after drift.

## Compact next-clip output

```text
Source: [what was accepted or reported]
Start: [visible opening state]
Next beat: [one action]
Stop: [visible endpoint]
Locks: [must not change]
Prompt: [natural-language prompt for this clip only]
Check next: [what the user should review in the result]
```
