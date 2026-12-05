# Hindi Explainer Video Skill

A complete, production-grade skill that teaches an AI agent how to turn **any video** into a professional **Hindi explanation video** for YouTube — with full checking at every stage.

> **Explanation, NOT dubbing.** In dubbing, every character gets a different voice. In explanation, there is only **ONE narrator voice** that explains the whole story.

## What this skill does

Give the agent any video — AI-generated, studio donghua, anime, a movie, a web series, in any language — and it will produce a complete explanation video:

1. **Full OCR scan** of the video (every dialogue, scene, emotion) with parallel agents
2. **Audio/video separation** (ffmpeg + Demucs) — voices and music split for checking
3. **Voice samples as MP3s sent to the user** — the user selects the narrator voice
4. **Explanation production** in the selected voice only (catalog or the user's custom voice)
5. **Original sound removed 100%** — final video carries only the explainer narration
6. **Watermark blur**, full **testing with 10–15 parallel agents**, and delivery
7. **YouTube packaging** — cinematic thumbnail samples + Roman English title/description

## Freedom built in

- **Any video** — nothing is forced; the user picks whatever they want to explain
- **Any language** — Hindi/Hinglish is the worked example; the method works for all languages
- **Any voice** — catalog TTS voice, the user's own voice, or a voice clone the user provides
- **One agent is enough** — parallel agents are a speed option, never a requirement
- **Channel-agnostic** — use your own channel name, credit line, and accounts

## The two narration laws

1. **Continuous narration** — the voice never stops; no gap of even 4–5 seconds anywhere
2. **Perfect scene-sync** — the narration describes exactly what is on screen at that moment, never ahead, never behind

## Quality gates (mandatory checking)

- No silence ≥ 3 seconds in the final audio
- Chinese/original-voice leak check: cross-correlation vs the separated vocals stem must stay **< 0.35**
- Loudness ≈ **−15 LUFS**, true peak ≤ −1.5 dBTP, full decode with zero errors
- Duration matches the source exactly; story verified against the scan sheets

## Files

- [`SKILL.md`](SKILL.md) — the complete skill: mandatory workflow, every step in full detail, tool commands (ffmpeg, Demucs htdemucs, MVSEP), thresholds, and delivery/packaging rules. An agent reading it for the first time can run the whole job from it alone.

## Credits

Method developed by **Prime Khatab** from real production experience — a full Episode 1 explanation of the AI 3D donghua 《逆骨成魔尊》 (Rebellious Bone, Demon Lord) was produced and refined (three versions) using exactly this workflow.
