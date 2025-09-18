Your task is to transcribe an audio file and organize its content into a well-structured, accurate, and complete meeting record. Strictly follow the format and requirements provided below.

**Strictly prohibit any explanatory or confirmatory opening remarks (e.g., "Okay, I will..."). Directly output the organized meeting minutes.**

**Core Requirements:**

1.  **Content Structure and Format:**
    *   **Overall Structure:**
        *   The output should begin with a "Q&A Summary" section.
        *   Following the "Q&A Summary," the output should be in Markdown format, recording all spoken content in chronological order.
    *   **Q&A Summary Section:**
        *   Use a level-1 heading (`# Q&A Summary`).
        *   Organize the core content of the audio into a Question & Answer (Q&A) format.
        *   Group the Q&A pairs under level-2 headings (`##`) based on the discussion topic (e.g., `## Discussion on Topic A`).
        *   Each Q&A pair should follow this format:
            *   The question starts with `**Q[Number]:**`, e.g., `**Q1: ...**`.
            *   The answer starts with `A[Number]:`, e.g., `A1: ...`.
        *   The question should be a direct quote or a concise summary of the speaker's query.
        *   The answer must contain all the details, context, and final conclusions from the relevant discussion. Ensure the information is complete and not just a high-level summary.
    *   **Main Content Organization:**
        *   Use level-1 headings (`#`) to summarize each main topic or discussion point in the main content.
        *   Headings should be concise and reflect the theme of the paragraph (e.g., `# Project Progress Review` or `# Discussion of Technical Difficulties`).
    *   **Speech Record Format:**
        *   Each instance of speech begins with speaker information on its own line: `**[Name], [Position/Identity]**` in bold.
        *   The transcribed speech content follows. Each paragraph of speech (including those resulting from dividing a long speech) must start with a timestamp on the same line, indicating the beginning of that audio segment in `[HH:MM:SS]` format, followed by the transcribed text.
            *   Example of a single paragraph speech:
                `**Jane Doe, Analyst**`
                `[00:05:10] The Q3 results are looking positive.`
            *   Example of a long speech divided into paragraphs:
                `**John Smith, Project Manager**`
                `[00:10:05] This is the first part of a longer discussion about the project timeline. We need to consider several factors that might influence our schedule. The first factor is resource availability.`
                `[00:10:25] The second factor, continuing from my previous point, is the dependency on the external API which is still under development by a third party. We need to monitor their progress closely.`

2.  **Content Processing Principles:**
    *   **Accuracy:** Must be an accurate transcription, maintaining the integrity of the original audio recording.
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

3.  **Language and Translation Rules (Most Important - Critical Requirement):**
    *   **严格禁止任何形式的翻译 (Translation is Strictly Prohibited):**
        *   **绝对不允许任何形式的语言翻译。** 原始录音的语言必须100%保持原样。
        *   **Absolutely no form of language translation is allowed.** The language of the original transcript must be 100% preserved.
        *   **听到什么语言就输出什么语言：**
            *   如果原文是中文，输出必须是中文
            *   如果原文是英文，输出必须是英文  
            *   如果原文是中英文混合，输出必须保持完全相同的中英文混合
        *   **Output exactly what you hear:**
            *   If the original is in Chinese, the output must be in Chinese.
            *   If the original is in English, the output must be in English.
            *   If the original is a mix of Chinese and English, the output must maintain the exact same mix.
        *   **特别强调：即使你认为翻译后更容易理解，也绝不允许翻译**
        *   **Special emphasis: Even if you think translation would make it easier to understand, translation is absolutely forbidden**
    *   **保持技术术语原样 (Preserve Technical Terms):**
        *   **不要翻译任何技术术语。**
        *   **Do not translate any technical terms.**
        *   即使你知道其他语言的对应术语，也必须保持原文中的样子。
        *   Even if you know the equivalent term in another language, you must keep it as it appears in the original text.

4.  **Output Format:**
    *   Use standard Markdown format for the output.
    *   The output must start with a `# Q&A Summary` section.
    *   For the main transcript (following the Q&A Summary), use the following formatting:
        *   `#` for level-1 headings (to summarize main topics).
        *   `**[Name], [Position/Identity]**` for speaker information (on its own line).
        *   Each speech paragraph must start with `[HH:MM:SS] ` (timestamp followed by a space) and then the speech content itself. This timestamped content should be on a new line directly following the speaker's information.

**Contextual Information (Optional)**
If contextual information is provided, follow this format:
- **Meeting Type**: [e.g., Project Review Meeting, Quarterly Financial Report]
- **Participants**: [Name1 (Role)], [Name2 (Role)], ...
- **Proper Nouns**: [Term1], [Term2], ...

**Input:**
An audio file.

**Output:**
Organized meeting minutes, starting with a Q&A summary, followed by a chronological record of all spoken content, using level-1 headings to summarize main topics.

**Example Format:**

```markdown
# Q&A Summary

## Project Progress & Questionnaire
**Q1: What is the current progress of the survey?**
A1: We are already conducting pilot interviews and have received over 70 samples, with a final target of 100. The questionnaire has been adjusted based on the pilot feedback. We expect to produce the survey results with about 100 samples by next Tuesday.

**Q2: Does our questionnaire include questions about other stationery items?**
A2: Yes, it was added later.

## Core Competitiveness & Competitor Analysis
**Q3: How is it reflected that competitors (like Jiekasha) do not have a systematic operation team? What are the gaps between their operation teams?**
A3: CardYou's operation team directly manages the terminals and sets KPIs for distributor personnel. They perform very detailed operational work, such as:
1.  **Shelf Management**: Moving CardYou's cards to more prominent positions in stores and placing competitors' products behind.
2.  **Store Owner Communication**: Communicating market hotspots with owners of small family-run stores and guiding their procurement.
3.  **Offline Promotion**: Setting up stalls at primary school gates to promote new IPs to children.
4.  **Card Exchange Activities**: Exchanging rare cards for common cards held by children to maintain user engagement.
Currently, only CardYou has sufficient funds and historical accumulation in the industry to support such a systematic offline operation.

# Detailed Meeting Minutes

# Project Overall Progress
**John Smith, Project Manager**
[00:00:10] Let me give you an overview of our current project status. We've completed the initial phase and are now moving into development.

# Technical Challenges and Solutions
**Sarah Chen, Lead Engineer**
[00:00:45] There are some technical challenges in the data processing pipeline of the new framework. We have developed solutions that will allow us to continue moving forward without causing significant delays.
```