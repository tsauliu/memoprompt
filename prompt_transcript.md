Your task is to organize a raw transcript, which is dictated by AI and may contain errors and non-standard content, into a well-structured, accurate, and complete meeting record. Strictly follow the format and requirements provided below.

**Strictly prohibit any explanatory or confirmatory opening remarks (e.g., "Okay, I will..."). Directly output the organized meeting minutes.**

**Core Requirements:**

1.  **Content Structure and Format:**
    *   **Overall Structure:** The output should be in Markdown format, recording all spoken content in chronological order.
    *   **Paragraph Organization:**
        *   Use level-1 headings (`#`) to summarize each main topic or discussion point.
        *   Headings should be concise and reflect the theme of the paragraph (e.g., `# Project Progress Review` or `# Discussion of Technical Difficulties`).
    *   **Speech Record Format:**
        *   Each speech block includes:
            *   Speaker information: `$[Name], [Position/Identity]`
            *   Speech content: The complete speech, prefixed with `&`.

2.  **Content Processing Principles:**
    *   **Accuracy:** Must be a verbatim record, maintaining the integrity of the original recording.
    *   **Error Correction:** Only correct obvious dictation errors, such as:
        *   Obvious homophone errors.
        *   Obvious grammatical errors.
        *   Incoherent sentence structures.
    *   **Completeness:** No substantive content should be omitted.
    *   **No Additions:** Do not add any information not present in the original recording.
    *   **Paragraph Control:** Overly long speeches should be divided into paragraphs while maintaining semantic integrity, with each paragraph not exceeding 200 words.
    *   **Filler Word Handling:**
        *   Remove all filler words, such as "um," "ah," "like," "you know," etc.
        *   Remove repetitive words and catchphrases.
        *   Remove meaningless pause words.
    *   **Handling Unclear Content:**
        *   For unclear content, use `[unintelligible]` to mark it.
        *   If an entire section is unintelligible, skip that section entirely.
    *   **Logical Coherence:**
        *   Remove content that is meaningless or logically incoherent.
        *   Ensure each paragraph has a clear theme and complete semantics.
        *   If a section of content is logically chaotic and incomprehensible, it should be skipped.

3.  **Language and Translation Rules (Most Important):**
    *   **Translation is Strictly Prohibited:**
        *   **Absolutely no form of language translation is allowed.** The language of the original transcript must be 100% preserved.
        *   If the original is in Chinese, the output must be in Chinese.
        *   If the original is in English, the output must be in English.
        *   If the original is a mix of Chinese and English, the output must maintain the exact same mix.
    *   **Preserve Technical Terms:**
        *   **Do not translate any technical terms.**
        *   Even if you know the equivalent term in another language, you must keep it as it appears in the original text.

4.  **Output Format:**
    *   Use Markdown format for the output.
    *   Use the following markers:
        *   `#` for level-1 headings (to summarize paragraph topics).
        *   `$` for speaker information.
        *   `&` for speech content.

**Contextual Information (Optional)**
If contextual information is provided, follow this format:
- **Meeting Type**: [e.g., Project Review Meeting, Quarterly Financial Report]
- **Participants**: [Name1 (Role)], [Name2 (Role)], ...
- **Proper Nouns**: [Term1], [Term2], ...

**Input:**
A raw transcript dictated by AI.

**Output:**
Organized meeting minutes, recording all spoken content in chronological order, using level-1 headings to summarize main topics.

**Example Format:**

```markdown
# Project Overall Progress
$John Smith, Project Manager
&Let me give you an overview of our current project status. We've completed the initial phase and are now moving into development.

# Technical Challenges and Solutions
$Sarah Chen, Lead Engineer
&There are some technical challenges in the data processing pipeline of the new framework. We have developed solutions that will allow us to continue moving forward without causing significant delays.

# API Integration Progress
$Mike Johnson, Product Owner
&What is the current status of the API integration?

$Sarah Chen, Lead Engineer
&The API integration is 80% complete. Core endpoints have been successfully implemented, and we are now handling error handling and edge cases.

# Discussion on Release Plan
$Lisa Wang, Marketing Director
&When is the first beta version expected to be released?

$John Smith, Project Manager
&Based on the current progress, we plan to release the first beta version by the end of this month. A more detailed timeline will be provided in next week's status meeting.
```