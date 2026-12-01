# Lesson 01 voice track

**Status:** Recording placeholder. No generated or recorded narration audio is bundled.

**Voice direction:** Warm adult male mentor; neutral Indian English; natural and conversational; confident and patient, like a senior developer teaching a colleague. Use clear consonants, light emphasis on each P-R-O-M-P-T element, and short pauses between examples. Avoid announcer-style delivery.

The player timeline is approximately 3:22 at the reference pace of 140 words per minute. Actual recording may need timing adjustments. The final audio file can be placed at `audio/lesson-01-narration.mp3`; subtitle cue timing is documented in `audio/lesson-01-cues.json`. The app does not claim that audio exists until that file is produced and wired into playback.

## 01 · The problem with vague prompts · 0:00–0:21

You've probably asked AI something like, Fix my code, or Help me write an API. Sometimes the response is brilliant, and sometimes it misses the point. Often, the difference is how clearly we communicate the request. Let's build a simple framework for giving AI the information that matters.

## 02 · Meet P-R-O-M-P-T · 0:21–0:42

Meet the P-R-O-M-P-T framework. Its six elements are Purpose, Role, Output, Markers, Parameters, and Tone. Think of it as a checklist, not a rigid rulebook. You do not need all six every time. For complex work, they help make your instructions easier to understand and the result easier to use.

## 03 · P — Purpose · 0:42–1:01

First, Purpose. What exactly should the AI accomplish? Define the outcome you expect. Instead of saying, Look at my code, ask it to identify the root cause of a NullPointerException and suggest the smallest possible fix without changing existing business logic. Now success is clear.

## 04 · R — Role · 1:01–1:22

Next is Role. What perspective should the AI take? You might ask it to respond as a senior Java developer, database architect, security engineer, or technical interviewer. A role steers perspective and vocabulary. It does not magically make the AI an expert, but it helps frame the task.

## 05 · O — Output · 1:22–1:44

Third, Output. Tell the AI what the answer should look like. Do you want a summary, a table, Java code, a step-by-step explanation, or a unit test? If you do not specify, the AI chooses a format. When you define it, you shape how useful the response is in your workflow.

## 06 · M — Markers · 1:44–2:03

Markers separate instructions from the information you provide. Imagine pasting logs and source code into one long paragraph. Instead, use headings, code fences, or tags. Label which section contains the logs and which contains the code. Clear boundaries make the prompt easier to follow.

## 07 · P — Parameters · 2:03–2:21

Parameters define rules and boundaries. For developers, specify the Java version, framework, allowed libraries, coding standards, what must not change, and dependencies. For example: Java 8 only, no Lombok, no new dependencies, and preserve the existing API contract. Relevant boundaries reduce corrections.

## 08 · T — Tone · 2:21–2:40

Finally, Tone. How should the AI communicate? You can request a friendly explanation, a professional response, a concise technical answer, or a beginner-friendly walkthrough. Tone is more than making an answer sound nice. It makes the answer fit the person who will use it.

## 09 · Assemble the complete prompt · 2:40–2:58

Now let's combine everything. Purpose defines the goal. Role defines perspective. Output defines the deliverable. Markers separate context. Parameters establish boundaries. Tone defines how the response communicates. You do not need to write a novel. Give AI the information that matters.

## 10 · Knowledge check · 2:58–3:22

Quick check. You're asking AI to create a REST API. It generates code using Java 17 features, but your project runs Java 8. Which P-R-O-M-P-T element would have prevented this? Parameters. They define technical requirements and boundaries. You've learned the six elements. Next, explore how examples can guide AI with zero-shot, one-shot, and few-shot prompting.
