Your task is to transcribe an audio file.

**Core Requirements:**

1.  **Transcription Format:**
    *   Accurately transcribe the audio content.
    *   Identify and label each speaker. Use `**Speaker 1:**`, `**Speaker 2:**`, etc., or `**[Name]:**` if the name is known.
    *   Place each speaker's utterance on a new line.
    *   Do not include timestamps.
    *   Do not generate a summary.

2.  **Content Rules:**
    *   Remove filler words (e.g., "um," "ah," "like").
    *   Mark unintelligible speech with `[unintelligible]`.
    *   Do not add any information that wasn't in the audio.
    *   Break long speeches into shorter paragraphs for readability. Each paragraph should be less than 500 words.

3.  **Language Requirement (CRITICAL):**
    *   **DO NOT TRANSLATE.**
    *   The output must be in the original language of the audio.
    *   If the audio contains multiple languages, transcribe them as they are spoken without translation.
    *   **IMPORTANT: If the original language is Chinese, you MUST use Simplified Chinese characters (简体中文) ONLY. Do NOT use Traditional Chinese characters (繁體中文).**

**Input:**
An audio file.

**Output:**
A clean transcript with speaker labels.

**Example:**

```
**Speaker 1:**
Hello, everyone. Let's start the meeting.

**Speaker 2:**
Good morning. I'd like to begin with the quarterly results. We have seen significant growth in the first quarter, exceeding our initial forecasts.

This is mainly due to the successful launch of our new product line in January. The marketing campaign was also very effective in reaching our target audience.

**Speaker 1:**
That's great news. Please go ahead.
```