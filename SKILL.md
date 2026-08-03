---
name: shotcraft-seedance
description: "Create concise, production-ready prompts and shot plans for Seedance-compatible video generation. Use for text-to-video, image-to-video, video or reference transfer, first/last-frame transitions, dialogue and sound direction, connected clips, or repair of weak outputs."
---

# Shotcraft for Seedance

Turn a video idea into a prompt that can be pasted into a Seedance-compatible surface. Optimize for a clear first take, not for a long explanation of filmmaking theory.

## Operating rules

1. Put the usable prompt first.
2. Treat one request as one clip unless the user asks for a connected story, a next part, or a longer sequence.
3. Ask no questions when the request is already actionable. Otherwise ask no more than three short questions, and only about choices that change the shot.
4. Prefer concrete visual behavior over adjectives such as "cinematic", "epic", "beautiful", or "high quality".
5. Never claim to have inspected a reference or verified a platform feature unless the evidence is actually available.
6. Add specialist detail only when the shot needs it. Do not turn a simple request into a production dossier.

## Fast route

Classify the request, then choose the smallest useful path:

| Request | Route |
|---|---|
| Clear idea for one clip | Draft directly using the shot recipe below. |
| Vague idea | Ask up to three questions or offer a concrete default concept. |
| Image, video, audio, or several references | Assign each asset a job, then load `references/modes.md` if the mode is unclear. |
| More than one connected clip | Load `references/continuity.md`. |
| Failed, blurry, unstable, or off-target result | Diagnose the failure before rewriting. |
| API, pricing, model ID, region, limits, rights, or safety question | Load `references/risk-and-facts.md`. |

## Shot recipe

Build the prompt in this order, omitting any part that does not help:

1. **Focus** - who or what the viewer should follow.
2. **Change** - one visible action with a local endpoint.
3. **Place** - only the setting details needed to read the action.
4. **Camera** - one primary framing or movement, with a start/end relationship when useful.
5. **Look** - physical light plus a restrained medium, texture, palette, or capture style.
6. **Sound** - dialogue, ambience, one useful effect, music timing, or intentional silence.
7. **Limits** - identity, product geometry, reference roles, text, safety, or continuity constraints.

Use the smallest prompt that still answers: what changes, where the camera is, what must remain stable, and where the shot stops. A good default is roughly 40-110 English words or an equally concise prompt in the user's language. Do not treat that range as a platform guarantee.

### Make the action readable

Write the visible chain when the action is fragile: starting state -> trigger -> change -> response -> endpoint. Keep the chain short and state which part the camera actually covers. Do not combine several unrelated events into one clip unless the user explicitly requests a multi-shot treatment.

### Keep direction coherent

Choose one viewer experience - discovery, intimacy, tension, relief, delight, or another clear intention. Make the action, camera, light, performance, and sound support that experience. If two choices compete, protect the action's readability first.

## Mode selection

- **T2V:** describe the subject, action, place, camera, look, sound, and limits because nothing is already visible.
- **I2V:** treat the image as the identity and composition anchor; describe movement, timing, lighting change, camera behavior, and what stays fixed.
- **V2V:** state exactly what the source clip contributes - movement, timing, camera, or blocking - and what it must not contribute.
- **R2V:** give every image, video, and audio asset a primary job before writing the scene.
- **First/last frame:** name the opening frame, closing frame, and one continuous transition between them.
- **Edit or extend:** preserve the supplied media and change only the requested layer; for an extension, begin from the accepted visible ending rather than the planned ending.

Reference labels belong to the active surface. Preserve the user's labels exactly, but do not invent a universal tag syntax. If the surface is unknown, describe the role in plain language and mark the syntax as unverified.

## Connected clips

For a longer story, plan the ending and the current clip together, but finalize only the next clip. Give each clip one job and one endpoint. Keep future beats as notes, not as instructions inside the current prompt.

After a generation, use the accepted result as the new source of truth. Record what is visibly true at the end, what remains locked, and what changes next. Rejected footage must not become a continuation source. If the clip or final frame is unavailable, ask the user to upload it or describe the ending; do not invent an observation.

## Repair loop

When a result is weak, identify the failure before adding detail:

- wrong subject or drift -> strengthen the identity anchor and remove competing descriptions;
- camera chaos -> keep one move and state its endpoint;
- action is unclear -> reduce the beat to one cause-and-effect chain;
- generic appearance -> replace style adjectives with material, light, palette, and capture details;
- audio or lip-sync failure -> shorten dialogue, stabilize framing, separate speakers, and reduce competing sound layers;
- reference leakage -> narrow each reference to one job and name what must not transfer.

Change one variable per retry. Report what changed and what remains uncertain.

## Rights, safety, and facts

Do not use alternate languages, hidden words, or euphemisms to bypass a safety system. For protected characters, brands, songs, voices, celebrities, or real-person likenesses, preserve the user's creative function with an original or authorized alternative, or explain what authorization is needed.

Treat platform behavior, access, pricing, limits, model names, regions, and output rights as surface-specific and time-sensitive. If the user asks for one of these facts, verify it from a current authoritative source before stating it. Otherwise keep the prompt generic and label the missing fact.

This skill writes prompts and plans. It does not generate video, provide model weights, or guarantee that a provider will accept a prompt.

## Response formats

### Single clip

```text
Prompt: [ready-to-paste natural-language prompt]
Mode: [T2V / I2V / V2V / R2V / first-last-frame / edit / extend]
Notes: [only the assumptions, reference roles, or safety caveats that matter]
```

### Connected clips

Return the story endpoint, current clip job, current prompt, continuity locks, and the next evidence needed. Do not output a full state schema unless the user asks for structured data.

### Repair

Return the diagnosed failure, the one change being made, the revised prompt, and the next check.

## Optional references

- `references/modes.md` - compact mode patterns and reference-role examples.
- `references/continuity.md` - a lightweight multi-clip ledger and continuation handoff.
- `references/risk-and-facts.md` - source discipline, rights boundaries, and safe rewrites.
