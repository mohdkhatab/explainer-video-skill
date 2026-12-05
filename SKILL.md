# Hindi Explainer Video — Explanation of ANY Video (NOT Dubbing)

This skill teaches an AI agent how to turn **any video the user chooses** into a complete, professional Hindi explanation video for YouTube, with full checking at every stage. An agent reading this skill for the first time should be able to do the whole job from it alone.

**This is EXPLANATION, not dubbing.** In dubbing, every character gets a different voice. In explanation, there is only **ONE narrator voice** that explains the whole story. Never mix the two.

**The user has full freedom of choice.** The user may pick ANY video — AI-generated, studio donghua, anime, a movie, a web series, anything, in any language. This skill does NOT force any type of video on the user. The method below stays exactly the same whatever the video is. (Proven niche, as a suggestion only: Chinese AI-generated 3D donghua of 50 minutes–2 hours with a complete story works very well for this format. Copyright of the chosen video is the user's own responsibility — this skill only teaches the production method.)

**The user also has full freedom of language and voice.** The explanation can be made in **ANY language the user chooses** — Hindi, English, or any other language. This skill is for all languages, and the method stays exactly the same in every language. (Hindi/Hinglish is the worked example below because it is the proven format; apply the same spoken-style principles in whichever language is chosen.) The narrator voice can likewise be a **custom voice of the user's own choice** — the user's own voice, a voice clone the user provides, or a catalog TTS voice. Nothing about the language or the voice is forced.

**This skill is channel-agnostic**: anyone can use it for their own channel. Wherever a channel name, credit line, voice choice, or account appears below, use YOUR OWN — the examples (e.g. the channel "Prime Khatab") only show the format.

## MANDATORY WORKFLOW — follow this exact order, every time

Whenever a user hands over ANY video for explanation, the agent MUST work in this order. Do not skip steps, do not reorder them, and do not start production early:

1. **Confirm the video** with the user (§1) and study the reference style (§2) if this is a new series.
2. **Full OCR scan FIRST**: scan the COMPLETE video with parallel agents (§3) — every dialogue line, scene, and emotion, start to finish. No script work before the scan is complete.
3. **Separation SECOND**: separate the video and its audio, and separate the voices from the music/effects (§8 — ffmpeg + Demucs). The stems are needed for the script's accuracy and for the final leak check.
4. **Voice samples THIRD — as MP3, sent to the user**: prepare 3–4 candidate narrator voices (catalog voices and/or the user's custom voice options), generate a short sample of the SAME test line in each voice, export each sample as an **MP3 file**, and **send the MP3s to the user** with a suggestion of which voice fits best and why.
5. **The USER selects the voice.** Wait for the user's pick. **Production must NOT begin before the user has selected the voice.** Once picked, lock that voice (§6).
6. **Explanation production** with ONLY the selected voice: write the script (§4, following the two laws in §5), generate and fit the narration (§7), remove the original sound completely (§8.3), blur the watermark (§9), and mux the final video (§8.4).
7. **Full testing** (§10): 10–15 parallel testing agents check the finished video; fix everything they find and re-test the fixed parts.
8. **Delivery + packaging** (§11–12): Drive upload with size verification, then thumbnails and the Roman English title/description.

**Agent count is flexible — one agent is enough.** Wherever this skill says "parallel agents" (scanning, narration generation, testing), that is a SPEED option, not a requirement. If you can run multiple agents in parallel, do so — the work finishes much faster. If you cannot, **a single agent doing the same steps one by one is completely fine** and must produce the same quality: same scan coverage, same checks, same thresholds. Never skip a step or lower a standard just because you are working alone — only the speed changes, never the method.

## 1. Confirm the video with the user

- The user names or links the video. Before any production, tell the user exactly which video you will explain (title, source, length, episodes) and start only after his go-ahead.
- If it is a series, work **episode by episode**: finish one episode completely (scan → script → voice → test → deliver) before touching the next, and start the next episode only when the user says so.
- Everything locked for episode 1 (narrator voice, style, rules) is reused as-is for the whole series.

## 2. Study the reference style first

- Before producing anything, fully study one successful Hindi explainer video of the same niche (get its full transcript) and copy its structure:
  - **Cold open**: the video starts directly with the most shocking fact of the story — no intro, no channel name first.
  - **First-person narration**: the narrator speaks AS the hero ("मैंने अपनी सुप्रीम बोन निकालकर अपनी बहन को दे दी थी..."). The whole story is told in the hero's voice.
  - All character dialogue is delivered inside the narration as quotes — there is no separate dubbing.
  - Rhetorical questions before reveals, short hard-hitting sentences at emotional peaks.
  - **No audience address in the middle of the story.** The like/subscribe/comment appeal comes ONLY in the last ~15 seconds, ending with a "comment NEXT" gate for the next episode.

## 3. Scan the episode (OCR / subtitle scan)

- Split the episode into time windows and scan them with **parallel agents** (as a rule: enough agents that the whole episode is covered in one pass; for a ~21-minute episode, 15 agents on ~85-second windows works well).
- For every window record: every subtitle/dialogue line with its **exact time**, the **speaker**, the **scene** on screen, the **English meaning**, and the **emotion**.
- Note scenes with no dialogue (fights, montages, songs) too — the narration still has to cover them.
- Watch out: AI-generated subtitles often censor words with look-alike characters (e.g. blood/kill/death written with similar-looking words). Always read lines by their intended meaning.
- Cross-check window boundaries between neighbouring agents before treating the scan as final.

## 4. Write the narration script

- Language: **whatever language the user chooses** (see the freedom note at the top) — this skill works for all languages. Write it the way people actually speak in that language: everyday spoken style, **no bookish/formal words**. Worked example (Hindi): **spoken Hinglish** — everyday Hindi mixed with English words, the way people actually talk; never use साधना; genre and everyday concepts stay in **English words** (cultivation, level, emperor, legendary, student), transliterated into the Devanagari TTS text.
- Write the script in **timed blocks**, one block per scene window, so every line lands on the scene it describes. Aim for a natural spoken pace of roughly 140–170 words per minute per block.
- **Opening credit**: the very first line, spoken in the narrator's voice before the cold open, is your channel's credit line in this format — e.g. दिस वीडियो डबिंग बाय प्राइम ख़ताब। ("This video dubbing by <your channel name>", transliterated into Devanagari for the TTS).
- Then the cold open line = the most shocking plot fact, in the hero's first person.
- The ending wraps up the episode, teases the next episode, and the **only** CTA (like, subscribe, comment "NEXT") sits in the final block.
- Before generating any audio, machine-check the script: blocks must cover the full episode duration with **no gaps and no overlaps**.

## 5. The two narration laws (never break these)

1. **Continuous narration**: the voice never stops. There must be **no gap of even 4–5 seconds** without narration anywhere in the video — the narrator keeps explaining in every scene, including fights and montages. When you build the audio, measure the longest silence; it must stay under ~3 seconds.
2. **Perfect scene-sync**: the narration must describe **exactly what is on screen at that moment** — never 1–2 seconds ahead of the scene and never behind it. If the picture has moved on, the line is wrong, even if the words are right. This is what keeps the viewer from getting bored.

## 6. Lock ONE narrator voice

- Generate **voice samples as MP3 files and SEND them to the channel owner** (see Mandatory Workflow step 4): 3–4 candidate voices, the same test line in each, sent as playable MP3s — never just names on a list. Suggest which one you recommend, but **the owner selects** the narrator voice. Do not choose it for him, and do not start production before his pick.
- **Custom voice is allowed**: instead of a catalog voice, the owner may use a custom voice of his own choice — his own recorded voice, or a voice clone he provides. The lock rules are identical: one voice for the whole series, and consistency verified by pitch (F0) checks.
- Once selected, **lock the voice** for the whole series: same voice model for every episode. Save the lock (voice name + full catalog ID + measured pitch) in a file the next episode will reuse.
- For a catalog TTS voice, always pass the voice's full **catalog ID** to the TTS tool, never just its display name (a display name silently falls back to a default voice). After every TTS call, **verify the returned voice field** matches the locked ID; redo any call that does not.
- Measure the pitch (median F0) of generated blocks; the narrator must sound like the same person from start to end. Working method for F0: decode to 22050 Hz mono, 40 ms Hann frames / 20 ms hop, skip frames with RMS < 0.02, take the autocorrelation peak in 60–400 Hz (> 0.3 × ac[0]), and use the median of the frame values.

## 7. Build the narration audio

- Generate the narration block by block against the script's time windows, using **parallel agents** for speed (e.g. 5 agents × 5 blocks).
- Fit each block into its window (adjust TTS speed / pacing, trim pauses) so the narration stays scene-synced and no block overruns into the next scene.
- Assemble all blocks into **one continuous narration track** at the exact episode length (sample-accurate assembly; one loudness pass at the end).
- Verify the track before going further: total duration matches the video exactly, longest silence < ~3 seconds, loudness ≈ **−15 LUFS**, true peak ≤ −1.5 dBTP.

## 8. Separate the video and its audio — full detail, with tools

The source video's picture and sound must be separated, and the original sound must then be removed **completely**. Use these tools:

### 8.1 Split picture and sound with ffmpeg (always do this)

```bash
# Picture only (no audio track at all)
ffmpeg -i input.mp4 -map 0:v -c copy -an video_only.mp4

# Sound only, decoded to WAV for separation/checking
ffmpeg -i input.mp4 -map 0:a -vn audio.wav
```

### 8.2 Separate voices from music/effects with Demucs (for checking and proof)

Tool: **Demucs**, model **htdemucs**, two-stems mode. It splits the audio into `vocals` (all voices/dialogue/singing) and `no_vocals` (music + effects).

```bash
python -m demucs --two-stems vocals -n htdemucs audio.wav
# Output: separated/htdemucs/audio/vocals.wav and no_vocals.wav
```

- Demucs is **much faster on a GPU** (a ~21-minute episode separates in ~1–2 minutes on a T4-class GPU, versus very slow on CPU). Run it in whatever GPU environment you have; on CPU it still works, just slowly.
- **Online alternative**: if you cannot run Demucs, use an online separator such as **MVSEP** (mvsep.com) — upload the audio, choose the Demucs/vocal-separation model, download the `vocals` and `no_vocals` stems.

### 8.3 The rule for the final video: original sound = ZERO percent

- The final video's audio is **only the explainer narration track** (§7). **Nothing** of the original audio goes in — no dialogue, no voices, **not even the separated music bed**. (A music-only bed was tried and rejected: listeners can still catch traces of the original voices/song in it. Zero is zero.)
- The Demucs stems are still required — they are your **checking tools**:
  - Keep `vocals.wav`: the leak check in §10 cross-correlates the final audio against it to prove no original voice remains.
  - `no_vocals.wav` shows you exactly what would have leaked if a bed had been used — useful evidence, never an ingredient.

### 8.4 Put the narration on the picture (final mux)

If the picture track needs no re-encode (no blur), the final video is a fast stream-copy mux:

```bash
ffmpeg -i video_only.mp4 -i narration_track.wav -map 0:v -map 1:a \
  -c:v copy -c:a aac -b:a 192k -ar 48000 -ac 2 -movflags +faststart final.mp4
```

If the watermark blur (§9) is needed, do the blur encode of the picture first, then mux the narration onto the blurred video the same way (video stream-copied, only the audio is encoded).

## 9. Blur the platform watermark

- Videos from Chinese platforms usually carry a burned-in watermark/logo (creator name + platform name, typically in the **top-left corner**).
- Measure its exact box once: extract frames at several timestamps, find the watermark's pixel extent, add ~10 px margin on every side (keep coordinates even for yuv420).
- Blur only that box in the encode, e.g. with ffmpeg:

```bash
-vf "split[a][b];[b]crop=W:H:X:Y,gblur=sigma=15[blurred];[a][blurred]overlay=X:Y"
```

- Verify the blur in frames extracted from the **encoded final file**: the watermark must be unreadable and the rest of the picture untouched.

## 10. Checking — test the finished video before delivery (mandatory)

Run **10–15 parallel testing agents**, each checking one slice of the finished video, and fix everything they find before delivery. Never deliver an untested video. Every tester checks:

1. **Continuity** — run silence detection (e.g. ffmpeg `silencedetect`) on the final audio: there must be **no silence ≥ 3 seconds** anywhere (the narration law is no 4–5 second gap).
2. **Scene-sync** — sample ~10 frames across the slice and confirm the narration at that second describes what the frame shows (not the previous or next scene).
3. **Voice consistency** — measure median F0 (§6 method) at several points: one narrator, no voice change, no default-voice fallbacks.
4. **Zero original sound (leak check)** — cross-correlate the final audio against the Demucs `vocals.wav` stem in 10-second windows across the whole video. **Max correlation must stay below 0.35** (a clean narration-only mix measures ≈ 0.09). Any window above the limit fails the video.
5. **Story accuracy** — spot-check narration claims against the scan sheets (§3): names, who did what, and the order of events must match.
6. **Audio health** — full decode with **zero errors**, loudness ≈ **−15 LUFS** (±1), true peak ≤ −1.5 dBTP, no clipping.
7. **Picture health** — duration matches the source episode **exactly**, resolution unchanged (e.g. 1080p), watermark blur present and effective in the encoded frames.

A slice passes only if ALL seven checks pass. If anything fails, fix that part (re-generate the block, re-fit, re-mux) and re-test the affected slice.

## 11. Deliver

- Upload the finished video to your **Google Drive** (or your chosen storage), set **anyone-with-the-link** sharing, and **verify the uploaded size matches the local file byte-for-byte** before sending the link.
- Practical note: some upload routes fail on very large files (~1.6 GB). Keep the delivery encode at a size that uploads cleanly (≈700–800 MB at 1080p is proven) and keep the big master saved locally.

## 12. YouTube packaging

- **Thumbnails**: pull 2–3 **cinematic screenshots** straight from the finished video — the most dramatic, sharp, expressive frames (the climax/rebirth moment, the most emotional sacrifice scene, a striking character close-up). Give the samples to the user; **he picks** the one he keeps. YouTube size: 1280×720.
- **Title and description in ROMAN ENGLISH only** — full English in Latin script. Devanagari Hindi titles/descriptions do NOT work for this audience; the user has rejected them.
- Title: lead with the most shocking plot fact, key words in CAPS, one emoji, and end with "| Donghua Explained in Hindi".
- Description must be **full and detailed** so the video can go viral: a 2-line hook, an "IN THIS EPISODE" bullet list of the biggest questions/mysteries, a short emotional story summary, series name + episode number + genre, the credit line "Hindi Explanation By: <your channel name>", the CTA (comment "NEXT" for the next episode, like, subscribe, share), chapter timestamps, a short disclaimer (entertainment/explanation only, credit to the original creators), and hashtags (#DonghuaExplained #HindiExplained #ChineseDonghua #AIDonghua #Cultivation #DemonLord #DonghuaRecap, plus your own channel hashtag).
- Give the title and the description each in its **own copyable code block**.
