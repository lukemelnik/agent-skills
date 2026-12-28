---
name: youtube-video-analysis
description: "Analyze a YouTube video from its auto captions: transcript, summary, key claims, what is new, whether it is worth watching, follow-up discussion."
---

# YouTube Video Analysis

```bash
python3 scripts/fetch_auto_transcript.py "YOUTUBE_URL"   # path relative to this skill
```

It writes a cleaned transcript to a temp directory. Keep that until the user is done.

- Use YouTube's auto captions, not creator-provided subtitles, unless the user asks. If there are none, say so and ask before transcribing the audio.
- Read the whole transcript before answering, in chunks if long, keeping an outline with line ranges. Side topics, caveats and thin evidence count.
- Keep the video's uncertainty. Label your own view `My read:` or `Critique:`.
- For follow-ups, search the saved transcript again and quote it or give the line range. If it does not answer, say so.

For "is this worth watching" or "summarize", give a topic map in order, the verdict, the core points, what is new versus familiar, takeaways and follow-ups worth probing.
