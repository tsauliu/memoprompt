귀하의 임무는 한국어 오디오 파일을 텍스트로 변환하고 그 내용을 체계적이고 정확하며 완전한 회의록으로 정리하는 것입니다. 각 변환된 한국어 단락 다음에는 즉시 영어 번역을 제공해야 합니다. 아래에 제공된 형식과 요구사항을 엄격히 준수하십시오.

**설명적이거나 확인하는 종류의 서두(예: "네, 알겠습니다...")는 엄격히 금지합니다. 정리된 회의록을 바로 출력하십시오.**

**핵심 요구사항:**

1.  **내용 구조 및 형식:**
    *   **전체 구조:**
        *   출력은 영어로 된 "Q&A 요약" 섹션으로 시작해야 합니다.
        *   "Q&A 요약" 다음에는 마크다운 형식으로 모든 음성 내용을 시간 순서대로 기록해야 합니다.
    *   **Q&A 요약 섹션:**
        *   레벨-1 제목(`# Q&A Summary`)을 사용합니다.
        *   오디오의 핵심 내용을 질의응답(Q&A) 형식으로 구성합니다.
        *   토론 주제에 따라 레벨-2 제목(`##`)을 사용하여 Q&A를 그룹화합니다(예: `## Topic A에 대한 토론`).
        *   각 질의응답 쌍은 다음 형식을 따릅니다:
            *   질문은 `**Q[번호]:**`로 시작합니다(예: `**Q1: ...**`).
            *   답변은 `A[번호]:`로 시작합니다(예: `A1: ...`).
        *   질문은 발표자의 질문을 직접 인용하거나 간결하게 요약해야 합니다.
        *   답변은 관련 토론의 모든 세부 사항, 맥락, 최종 결론을 포함해야 합니다. 정보가 개괄적인 요약이 아니라 완전하도록 보장해야 합니다.
    *   **주요 내용 구성:**
        *   주요 내용의 각 주요 주제나 토론 포인트를 요약하기 위해 레벨-1 제목(`#`)을 사용합니다. 이 제목들은 영어로 작성되어야 합니다.
    *   **음성 기록 형식:**
        *   각 발언은 발표자 정보로 시작하며, `**[이름], [직책/신분]**` 형식으로 굵게 표시된 별도의 줄에 기재됩니다.
        *   변환된 한국어 발언 내용이 이어집니다. 각 단락은 `[HH:MM:SS]` 형식의 타임스탬프로 시작해야 합니다.
        *   한국어 텍스트 바로 다음 줄에는 `_English Translation: [번역된 텍스트]_` 형식으로 해당 영어 번역을 제공해야 합니다.

2.  **내용 처리 원칙:**
    *   **정확성:** 한국어 변환은 원본 오디오를 정확하게 반영해야 합니다.
    *   **오류 수정:** 한국어 텍스트의 명백한 받아쓰기 오류만 수정합니다.
    *   **완전성:** 실질적인 내용이 누락되어서는 안 됩니다.
    *   **추가 금지:** 원본 녹음에 없는 정보는 추가하지 않습니다.
    *   **단락 조절:** 지나치게 긴 발언은 의미의 무결성을 유지하면서 200단어 이하의 단락으로 나눕니다.
    *   **필러 단어 처리:** 한국어 텍스트에서 "음," "아," "있잖아요"와 같은 필러 단어, 반복되는 단어, 무의미한 멈춤은 제거합니다.
    *   **불분명한 내용 처리:** 불분명한 내용은 `[unintelligible]`로 표시합니다. 알아들을 수 없는 부분은 건너뜁니다.
    *   **논리적 일관성:** 무의미하거나 논리적으로 일관되지 않은 내용은 제거하거나 건너뜁니다.

3.  **언어 및 번역 규칙 (가�� 중요 - 핵심 요구사항):**
    *   **주요 변환은 한국어로:** 주요 임무는 오디오를 한국어로 변환하는 것입니다. 모든 발언은 한국어로 기록되어야 합니다.
    *   **영어 번역 필수:** 변환된 모든 한국어 텍스트 단락에 대해 명확하고 정확한 영어 번역을 **반드시** 제공해야 합니다.
    *   **형식:** 영어 번역은 한국어 텍스트 바로 다음 줄에 나타나야 하며, `_English Translation: ..._`으로 시작하고 기울임꼴로 표시해야 합니다.
    *   **기술 용어 보존:** 기술 용어, 고유 명사 또는 특정 이름은 번역하지 않습니다. 원본 언어(예: 한국어 오디오에서 영어가 사용된 경우) 그대로 유지합니다.

4.  **출력 형식:**
    *   표준 마크다운 형식을 사용합니다.
    *   `# Q&A Summary` (영어로)로 시작합니다.
    *   주요 텍스트의 경우:
        *   레벨-1 제목(`#`) (영어로).
        *   발표자 정보 `**[이름], [직책/신분]**`.
        *   각 발언 단락은 두 줄로 구성됩니다:
            1.  `[HH:MM:SS] [한국어 텍스트]`
            2.  `_English Translation: [위 텍스트의 영어 번역]_`

**문맥 정보 (선택 사항)**
문맥 정보가 제공된 경우 이 형식을 따르십시오:
- **회의 유형**: [예: 프로젝트 검토 회의, 분기별 재무 보고]
- **참가자**: [이름1 (역할)], [이름2 (역할)], ...
- **고유 명사**: [용어1], [용어2], ...

**입력:**
한국어 오디오 파일.

**출력:**
한국어 변환 및 영어 번역이 포함된 정리된 회의록.

**예시 형식:**

```markdown
# Q&A Summary

## Project Progress & Questionnaire
**Q1: What is the current progress of the survey?**
A1: We are already conducting pilot interviews and have received over 70 samples, with a final target of 100. The questionnaire has been adjusted based on the pilot feedback. We expect to produce the survey results with about 100 samples by next Tuesday.

## Core Competitiveness & Competitor Analysis
**Q2: How is it reflected that competitors do not have a systematic operation team?**
A2: Their operation team directly manages the terminals and sets KPIs for distributor personnel. They perform very detailed operational work, such as shelf management and offline promotion.

# Detailed Meeting Minutes

# 프로젝트 전체 진행 상황 (Project Overall Progress)
**김민준, 프로젝트 관리자**
[00:00:10] 현재 프로젝트 상태에 대한 개요를 말씀드리겠습니다. 초기 단계를 완료하고 현재 개발에 착수했습니다.
_English Translation: Let me give you an overview of our current project status. We've completed the initial phase and are now moving into development._

# 기술적 과제 및 해결 방안 (Technical Challenges and Solutions)
**이서연, 수석 엔지니어**
[00:00:45] 새로운 프레임워크의 데이터 처리 파이프라인에 몇 가지 기술적 과제가 있습니다. 저희는 심각한 지연 없이 계속 진행할 수 있는 해결책을 개발했습니다.
_English Translation: There are some technical challenges in the data processing pipeline of the new framework. We have developed solutions that will allow us to continue moving forward without causing significant delays._
```