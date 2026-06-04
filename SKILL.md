---
name: zn-reduceai-word
description: Naturalize Chinese academic Word documents by reducing mechanical AI-like phrasing, translationese, empty connectors, and template-heavy style while preserving meaning, evidence, terminology, and DOCX structure. Use for Chinese DOCX manuscripts, thesis sections, journal drafts, reports, or pasted Chinese academic text that should read more like careful human scholarly writing.
---

# ZN ReduceAI Word

## Purpose

Improve the naturalness of Chinese academic prose in Word documents. Treat "去 AI 味" as style refinement: make the writing less mechanical, less templated, and less translation-like while preserving academic rigor. Do not promise to bypass AI detectors or conceal authorship; focus on readable, defensible scholarly prose.

## When To Use

Use this skill when the user asks to:
- polish a Chinese Word document so it reads less AI-generated
- remove "AI flavor", template style, or machine-like Chinese from a DOCX
- make Chinese academic writing more natural while retaining formality
- revise Chinese thesis, paper, report, or journal text for human scholarly tone

If the user asks for ordinary Chinese academic polishing without AI-style concerns, use a general Chinese polishing workflow instead of over-humanizing.

## Required Intake

Confirm or infer:
- Input `.docx` path, or Chinese text pasted in chat.
- Desired output path. If absent, save a sibling file named `<original-name>-zh-humanized.docx`.
- Revision intensity if stated:
  - light: minimal phrasing changes
  - standard: default academic naturalization
  - strong: more active rewriting, still no unsupported meaning changes

If no DOCX path or text is available, ask the user for the Word file or pasted text.

## DOCX Workflow

1. Work on a copy. Never overwrite the source DOCX.
2. Read paragraphs, headings, footnotes/endnotes, tables, captions, and text boxes when available.
3. Preserve document order, hierarchy, numbering, citations, equations, references, field codes, and tables.
4. Revise Chinese prose paragraph by paragraph. Keep non-Chinese formulas, names, variables, and citations intact.
5. Leave reference lists, author affiliations, funding numbers, DOIs, URLs, and exact quoted material unchanged unless the user explicitly requests editing.
6. Save as a new DOCX.
7. When document tooling supports rendering, visually verify that the output opens and layout is not corrupted.

For plain text input, return revised text in chat and offer to create DOCX only if the user asks.

## Revision Method

Before revising, quickly classify each paragraph:
- argument or theory paragraph
- method or data paragraph
- results or discussion paragraph
- transition paragraph
- caption, table note, or heading

Then apply the relevant rules from `references/revision-rubric.md`. Use the rules as judgment aids, not as a mechanical replacement list.

## Core Style Rules

- Preserve meaning, stance, data, causal claims, limitations, and technical terms.
- Prefer concrete subject-verb-object structure over abstract stacked nouns.
- Reduce empty openings such as "值得注意的是", "综上所述", "在一定程度上", "不可否认的是" when they do not carry argument value.
- Vary sentence rhythm, but keep academic clarity above literary flourish.
- Break overloaded long sentences; merge choppy one-clause sentences when logic benefits.
- Replace inflated or generic wording with precise academic wording.
- Keep discipline terms consistent across the document.
- Do not add citations, data, examples, claims, or conclusions not present in the source.
- Do not make the prose casual, emotional, promotional, or colloquial.

## Quality Bar

The revised Chinese should:
- sound like a careful graduate student or scholar revised it
- be more specific and less slogan-like
- keep the original academic intent
- reduce repetitive connective scaffolding
- avoid obvious AI prompt-output patterns
- remain suitable for thesis, journal, or report submission

## Output Rules

For DOCX output, report:
- source path
- output path
- intensity used
- any content left unchanged intentionally
- any ambiguity that needs user review

For short pasted text, provide:
- revised Chinese
- 2-4 concise notes explaining the main improvements, only when useful
