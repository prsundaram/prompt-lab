# PromptLab — Zero to Hero

A responsive, single-page learning platform for a practical prompt engineering course. Built with vanilla HTML, CSS, and JavaScript so it can be hosted on GitHub Pages without a build step.

## Run locally

Open `index.html` in a modern browser. No install or build command is required.

## Included in Phase 1

- Responsive dashboard, navigation, course map, Prompt Studio, lesson view, and challenge arena
- XP, levels, lesson completion, exercise rewards, badges, and streak display
- Progress saved in browser `localStorage`
- Reusable scene based lesson player with animated transitions, chapter navigation, a continuous timeline, synchronized sentence captions, playback speed, answer gated checkpoints, replay, and XP rewards
- Interactive lesson navigation and prompt practice
- Prompt builder with copy action
- Curriculum spanning AI foundations, P-R-O-M-P-T, zero/one/few-shot, advanced techniques, developer prompting for Java/Spring Boot, prompt patterns, challenges, and the final boss

## Course content status

Phase 2 adds Lesson 01, a 10 scene P-R-O-M-P-T framework walkthrough with Java 8 and Spring Boot examples. Scene artwork, code transformations, and transitions are animated in HTML/CSS. Captions follow the narration script on the lesson timeline, and checkpoints pause playback until the learner answers. The full voice track script and recording direction are in `audio/lesson-01-voice-track.md`.

**Narration status:** no recorded voice track or audio-generation provider is included. The player labels the voice track as pending and offers browser speech synthesis only as an optional fallback. That device voice cannot guarantee a male voice or a neutral Indian English accent. The recording brief specifies a warm, conversational male mentor with neutral Indian English. Add a generated recording at `audio/lesson-01-narration.mp3` and map its cue timings to the lesson timeline before describing the experience as having real voice-over.

The Prompt Studio assembles prompts locally and does not call an AI provider.
