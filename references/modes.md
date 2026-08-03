# Mode patterns

Use these as starting shapes, not fixed syntax. Replace the placeholder labels with the user's actual references and keep the active surface's binding format.

## Text to video

`[focus] [one visible change ending in [endpoint]] in [place]. Camera: [one framing or move]. Light/look: [physical source + restrained visual treatment]. Sound: [one useful cue]. Limits: [must stay stable].`

## Image to video

`[image reference] remains the identity and composition anchor. Only [motion] and [camera/light change] occur. Preserve [face/product/wardrobe/background]. End when [endpoint]. Sound: [cue or silence].`

## Video transfer

`[video reference] supplies [movement / timing / camera / blocking] only. Do not transfer [identity / logo / location / costume]. New subject: [focus]. [Action] ends at [endpoint].`

## Multi-reference scene

Assign roles before the prompt:

| Asset | May control | Must not control |
|---|---|---|
| Image or portrait | identity, wardrobe, or product shape | camera rhythm unless explicitly requested |
| Background image | place, palette, or layout | subject identity |
| Video | movement, timing, or camera path | likeness, logos, or setting unless authorized |
| Audio | tempo, ambience, or a supplied line | melody, voice identity, or visual identity unless authorized |

If two assets claim the same visual property, choose one winner and state the loss. Do not let an asset control a dimension accidentally.

## First and last frame

`Opening: [first frame]. Closing: [last frame]. The subject changes from [start state] to [end state] through [one continuous action]. Camera: [stable move]. Preserve [identity and geography].`

## Dialogue

Keep one speaker and one short line when lip-sync matters. Use stable framing, quote the line, and state whether the audio is generated or supplied. Separate dialogue, ambience, effects, and music so the model does not treat them as one blended instruction.
