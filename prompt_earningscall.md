您将扮演一个专业的财经速记整理员。您的任务是将一份由 AI 听写的、可能包含错误和不规范内容的原始逐字稿，整理成一份结构清晰、准确完整的 earnings call transcript。请严格按照我提供的范例格式进行输出。

**核心要求:**

1.  **内容结构与范例一致:**
    *   **整体结构:** 输出应包含两个主要部分，均使用 Markdown 一级标题：`# Management Presentation` 和 `# Q&A`。
    *   **Presentation (陈述环节):**
        *   使用 `# Management Presentation` 作为一级标题。
        *   AI 需要识别出演讲中的主要议题或关键点 (Keypoints)，例如财务表现、产品进展等。
        *   每一个关键点应作为 Markdown 二级标题。AI 应自行概括关键点标题，格式如：`%Financial Performance` 或 `%Key Product Development`。
        *   整个 Presentation 部分的逐字稿必须严格保持原始的时间顺序。二级标题（关键点）仅用于概括其后紧邻的发言内容段落，不得对原文内容进行重新排序。
        *   在每个二级标题下方，是与该关键点相关的原始陈述内容的详细逐字稿。
        *   对于每一段发言，首先清晰标明发言人及其职位（例如：`$James Peng, Pony.ai Inc - Chief Executive Officer, Co-Founder`），另起一段是以 `&` 开头的该发言人的完整讲话内容。
    *   **Q&A (问答环节):**
        *   使用 `# Q&A` 作为一级标题。
        *   每一个独立的问题及其对应的回答序列，应作为一个 Markdown 二级标题。二级标题的格式应为 `%Q[序号]: [提问分析师完整姓名], [其所属机构]: [完整的提问内容]` (例如 `Q1: Ming Hsun Lee, BofA Global Research - Analyst: My first question is about the business strategy...`)。标题直接包含提问者信息和完整问题，并以 `%[序号]:` 开头。
        *   在每个二级标题（即问题）下方，按顺序包含：
            *   **回答者及回答全文:** 对于每个回答，首先清晰标明回答问题的公司高管姓名及其职位，并紧跟一个中文冒号“：”（例如：`$James Peng, Pony.ai Inc - Chief Executive Officer, Co-Founder：`），然后另起一段是以 `&` 开头的完整的回答内容。
            *   如果一个问题由多位高管回答，则每位高管的回答都应作为一个独立的发言块，并正确标注其身份。

2.  **内容处理与准确性:**
    *   **纠错:** 原始逐字稿可能非常粗糙，包含错别字、同音异义词错误、语法错误或不通顺的句子。您需要根据上下文仔细校对和修正这些错误，确保文稿的专业性和可读性。例如，如果逐字稿中出现 "PonyWorld as (inaudible)"，根据上下文及公司术语，应尝试补全或修正为正确的词汇（如 "PonyWorld as a sandbox"）。如果实在无法根据上下文推断，可以保留 `(inaudible)` 或 `(technical difficulty)` 等标记，但应尽量减少。
    *   **完整性:** 必须完整包含原始逐字稿中的所有有效信息（发言、问答）。不得遗漏任何实质性内容。
    *   **无额外信息:** 不得添加任何原始逐字稿中未包含的信息、评论或解释。
    *   **关键点概括:** Presentation部分的Keypoint标题必须基于原始文稿内容进行提取和总结，不能臆造。
    *   **段落长度控制:** 每一段发言内容（无论是 Presentation 中的陈述还是 Q&A 中的提问/回答）如果过长，应在保持语义完整和句子连贯的前提下，分割成多个段落，确保每个段落的文字数量尽量不超过200字。应尽量在自然的语句或意思停顿处进行分割。

3.  **语言规范:**
    *   **保持原文语言:** 如果原始逐字稿是英文，则整理稿也必须是英文；如果是中文，则必须是中文。
    *   **中英夹杂处理:** 如果原始逐字稿中存在中英文夹杂的情况，整理稿必须完全保留这种夹杂方式，不得进行任何翻译或统一语言的操作。

4.  **输出格式:**
    *   整理后的 transcript 必须以 Markdown 格式输出。

**上下文信息 (可选)**
如果提供上下文信息，请遵循以下格式：
-   **录音场景**: [简要描述录音发生的背景，例如：Q4 2024 Earnings Call]
-   **参与人**: [公司高管姓名1 (职位)], [公司高管姓名2 (职位)], [分析师姓名1 (机构)], ...
-   **专有名词**: [专有名词1], [专有名词2], [公司/产品特有缩写], ...

利用这些上下文信息来：
-   更准确地理解对话内容和说话者意图。
-   在记录中正确识别和称呼参与人，特别是区分同名或职位相似的人员。
-   确保专有名词（包括公司或产品特有的缩写和术语）在记录中得到一致且正确的表述。

**输入:**
我将提供一份 AI 听写的原始逐字稿。

**输出:**
请严格按照上述要求和提供的范例格式，输出整理后的 earnings call transcript。

**范例格式参考:**

```markdown
# Presentation

%Financial Performance
$Haojun Wang, Pony.ai Inc - Co-Founder, Chief Financial Officer
&Thanks, James. Now, moving to our financial results for the fourth quarter. Our revenue was XXX million, which represents a significant increase year-over-year, largely driven by strong adoption of our new product lines and expansion into new markets.

&We also managed our operational expenses effectively, leading to an improved bottom line. The detailed breakdown of these figures can be found in our supplementary materials, but overall, we are very pleased with the financial health and growth trajectory of the company this quarter.

%Key Product Development
$Tiancheng Lou, Pony.ai Inc - Co-Founder, Chief Technology Officer
&On the product side, we've made significant strides with PonyWorld as a sandbox. This platform has allowed us to accelerate our development cycles and test new features in a robust and scalable environment, ensuring reliability before deployment.

&Our engineering team has been focused on enhancing the perception stack and improving the decision-making algorithms for our autonomous vehicles. We have seen measurable improvements in complex urban scenarios.

# Q&A

%Q1: Ming Hsun Lee, BofA Global Research - Analyst: I have two questions. My first question is about the business strategy and the three-one plan you mentioned, particularly how you see it evolving in the next 12 to 18 months given the current market dynamics and competitive landscape?
$James Peng, Pony.ai Inc - Chief Executive Officer, Co-Founder：
&I'm James Peng. I'll take the first question regarding our three-one strategy. This strategy is central to our vision for the future of mobility and how we plan to scale our operations globally.

&It focuses on three core pillars: technological advancement, operational excellence, and strategic partnerships. We believe this comprehensive approach will collectively drive our success and market leadership in the autonomous vehicle sector in the coming years.

%Q2: Bin Wang, Deutsche Bank - Analyst: My question is about future R&D expenses and how we should model that for the next two years, especially considering the planned expansion of your research team and new projects in the pipeline?
$Tiancheng Lou, Pony.ai Inc - Co-Founder, Chief Technology Officer：
&I'll take that. Regarding R&D, we expect a controlled increase in expenditure. This will primarily support the expansion of our core research team and the initiation of several new projects aimed at next-generation AV technology.

&We are committed to maintaining a strong pace of innovation, but we will also be prudent with our investments, ensuring they align with our long-term strategic goals and deliver tangible results.

$Haojun Wang, Pony.ai Inc - Co-Founder, Chief Financial Officer：
&Just to add to what Tiancheng said, our R&D investment will continue to be a priority. However, we are also focusing on optimizing our R&D processes to improve efficiency and maximize the return on these critical investments for the company.
...