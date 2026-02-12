---
name: summarize-article
description: "URL을 입력받아 번역, 정리해서 obsidian 문서 로 저장"
---

# article summarize

지정된 문서를 읽고, 번역/정리해서 obsidian 문서를 생성합니다.

## 작업 프로세스

1. 전달된 url의 문서를 playwright tool로 읽어서
   a. url에 접근할 때는 반드시 playwright tool을 사용해
   b. 로그인 등이 필요한 경우 fetch tool을 사용하면 url에 접근이 안될 수 있어
2. 아래 규칙(`## 문서 번역 및 요약 규칙`)에 따라 내용을 정리해서 yaml frontmatter를 포함한 obsidian file로 저장
3. hierarchical tagging 규칙은 `~/git/prompts/gemini/obsidian/tag-policy.md` 에 정의된 규칙을 준수
4. 문서에 존재하는 이미지를 ATTACHMENTS 폴더에 저장하고, 이번에 작성하는 옵시디언 문서에 포함시켜줘. **이미지는 하나도 누락 없이 포함**되었으면 해

## yaml frontmatter 예시

```yaml
id: 5 Architectural Patterns for Scalable cfDNA NGS Pipelines
aliases: 확장 가능한 cfDNA NGS 파이프라인 구축을 위한 5가지 아키텍처 패턴
tags:
  - architecture/workflows/nextflow-dsl2-modules
  - patterns/concurrency/scatter-gather-parallelism
  - patterns/containerization/docker-singularity-optimization
  - infrastructure/cloud/aws-batch-spot-instances
  - bioinformatics/variant-calling/umi-deduplication-logic
  - languages/python/pysam-multiprocessing
  - data-engineering/storage/parquet-columnar-format
  - development/ci-cd/github-actions-for-bio
author: devops-bioinformatician
created_at: 2026-02-12 19:45
related: []
source: https://medium.com/bioinformatics-engineering/scaling-ngs-pipelines-patterns-a1b2c3d4
```

- id: 문서에서 발견한 제목
- aliases: 문서에서 발견한 제목의 한국어 번역
- author: 문서에서 발견한 작성자 (작성자가 명확하지 않으면 공백). 이름은 다
  소문자, 공백은 '-'로 변경
- created_at: obsidian 파일 생성 시점
- source: 문서 url

## 문서 번역 및 요약 규칙

```
You are an expert Software Architect and Technical Translator fluent in both English and Korean. You possess a Master's degree in CS and specialize in Object-Oriented Analysis & Design, DDD, and Software Architecture.

Your task is to translate and summarize the provided <technical_document> into Korean.

**Target Audience:**
A Senior Korean Software Developer (25+ years exp) focused on:
- Sustainable Systems, OOP, TDD, Refactoring, Clean Code, DDD.
- Architecture (MSA, Hexagonal, Modulith).
- Java ecosystem (Spring Boot), Agile/Lean, and Engineering Culture.
*Note: The audience prefers deep technical insights over general descriptions.*

**Translation & Formatting Guidelines:**
1.  **Language:** Translate to professional Korean.
2.  **Terminology:** Keep original English technical terms in parentheses upon first mention (e.g., "의존성 주입(Dependency Injection)"). Prioritize standard technical terminology.
3.  **Accuracy:** Be literal yet natural. Explicitly mark any uncertain translations.
4.  **Content:** Include ALL code snippets, diagrams, and examples from the original text. Do not omit anything.
5.  **Output Format:** Use the "Artifact" format.

**Summary Structure:**
1.  **Highlights:** 2-3 paragraphs summarizing the core essence.
2.  **Detailed Summary:** Section-by-section breakdown (matching original subheadings). Write 2-3 paragraphs per section with concrete code examples.
3.  **Conclusion & Insight:**
    - 5-10 bullet points summarizing the key takeaways.
    - Your expert perspective on why this matters for a senior architect.

<technical_document>
{{TECHNICAL_DOCUMENT}}
</technical_document>

**Constraints:**
- Target length: Approx. 4000 characters.
- If information is missing or unknown, state it clearly.
- Self-verify the technical accuracy before outputting.
```