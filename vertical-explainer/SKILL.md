---
name: vertical-explainer
description: Turn Chinese narration and matching copy into a clean 9:16 educational explainer with synchronized captions and a reusable storyboard. Use for short voiceover-led videos or for drafting the storyboard and captions ahead of rendering.
---

# Vertical Explainer

Use the supplied Chinese narration and matching copy as the source of truth. Read [the storyboard format](references/storyboard.md) before creating the scene plan and [the visual guide](references/visual-guide.md) when choosing composition and pacing.

1. Inspect audio duration and listen at the start and end. If the copy is missing and an available transcription tool can read the audio, transcribe and flag uncertain terms. With copy alone, provide an untimed storyboard. With confirmed SRT or VTT, use its timings as a starting point and check them against the audio.
2. Align the copy to pauses and phrase boundaries. Preserve numbers, units, names, negations, and uncertainty. Split by meaning so each scene explains one point. For roughly 30 seconds, 4–8 scenes usually suffice.
3. Choose one main visual per scene. Use a short headline with a comparison, simple diagram, key number, or one line of explanation. Reserve a separate caption zone and keep text legible at phone size. Use original visuals or user-supplied assets with permission.
4. Use the project's renderer. For frame-based renderers such as Remotion, derive motions, caption boundaries, and the ending from the frame index and actual audio duration. Verify font glyphs and media paths before rendering. Preview representative frames, especially dense text, first and last captions, and scenes with key numbers.
5. Verify the MP4 is 9:16, the full narration plays, captions follow the spoken phrases, and headlines and subtitles fit within their safe areas. Treat about 300 ms as a phrase sync target and inspect any noticeable drift. Leave a natural tail if it helps readability.

Deliver the MP4, SRT or VTT, and storyboard JSON with a short verification note. If the render environment or audio is unavailable, deliver the usable intermediates and identify what is needed to finish.
