# Anglo-American Literary Research

[中文说明](README.md)

An AI Skill for graduate research in British and American literature, from the first research question to the final manuscript. Bring a research question and several abstracts to choose what to read closely. Bring a passage to examine voice, syntax or disclosure order. With notes or a draft, develop a literature review, test your outline or revise a paragraph line by line. The Skill also supports successive manuscript reviews, abstract and conclusion writing, citation auditing, and version comparison. You can practice explaining a critic’s reasoning or organize a lecture for seminar discussion.

**Try this first** — “Here is my topic and three abstracts. Which paper should I read first, and what should I look for?”

## Start in Codex

Copy the folder into your project at `.agents/skills/anglo-american-literary-research/`, with `SKILL.md` at its root. In a new session invoke `$anglo-american-literary-research` alone for an introduction or attach your material and ask a question. Other Agent Skills clients can load the folder through their skill installation mechanism. Replies default to Chinese. Request English or bilingual feedback as needed.

## What you can ask

| Task | Example request |
|---|---|
| Plan a literature search | “Suggest Chinese and English search terms and criteria for selecting relevant papers.” |
| Request online research | “Search online for relevant scholarship and verify the quotation and page if you can access the original.” |
| Prioritize readings | “Which of these abstracts warrants a close reading, and what question should I bring to it?” |
| Develop a literary question | “What changes when this phrase recurs at the end of the novel?” |
| Write a literature review | “Do these critics disagree about the same textual detail or address different questions?” |
| Design an argument | “Does each section contribute to the central claim, and can this argument sustain the intended length?” |
| Revise a paragraph | “Locate the missing inference, identify the evidence needed, and give a revision that preserves my accurate sentences.” |
| Review a manuscript | “Check whether the sections perform distinct analytical tasks or repeatedly use the same evidence for the same conclusion.” |
| Continue a review | “This is my third draft. Which earlier issues remain unresolved? Preserve confirmed edits.” |
| Reduce AI-like prose | “Do not just substitute words. Check what this paragraph establishes and remove empty or repeated conclusions.” |
| Verify citations | “Using the supplied sources, give the original wording, printed page, and the specific claim each citation supports.” |
| Draft an abstract | “Write an abstract from the manuscript’s demonstrated findings, not a mechanical outline of its sections.” |
| Audit Works Cited | “Normalize MLA citations, match them against Works Cited in both directions, remove unused entries, and flag unverified sources.” |
| Compare versions | “Compare these two drafts and highlight added or rewritten text in the latest document without changing its content.” |
| Practice critical reading | “Ask one question at a time until I can explain the critic’s argument in my own words.” |
| Organize a lecture | “Separate the lecturer’s claims, evidence, discussion questions and my own reflections.” |

## Sources and online research

The default is offline research using the texts and documents you supply. External literature searches and online verification require an explicit request and depend on available tools and access permissions. Ordinary manuscript reviews and edits do not automatically initiate web searches. Reading a file or repository expressly designated for a task does not itself authorize an external literature search.

The assistant identifies missing evidence, explains what it would establish, and assesses the material you supply. It will not treat abstracts or search snippets as verified full texts, invent quotations or page numbers, or imply direct consultation of a source read only through an intermediary. Unavailable material and unresolved verification are reported. Unpublished manuscript text and personal information are not used as external search queries.

## Editorial approach

Revision starts with the argument, not stylistic substitution. The assistant identifies what a paragraph establishes, what the evidence warrants and what inference is missing, then proposes concrete changes grounded in the available text. It distinguishes textual presentation, character reports or conjectures, reader judgments and critical interpretations; it explains how a formal feature produces a particular meaning rather than merely naming a technique.

Theory and criticism must support a defined proposition. Reused evidence should perform distinct analytical work; a necessary detail must not be removed just to shorten a paragraph. Effective authorial phrasing and confirmed decisions are preserved. Academic prose should state the actual analytical finding, not rely on abstract transitions, redundant conclusions or unwarranted qualifications. An available Humanizer may help after the argument is sound, followed by a check of attribution, modality, terminology and citations.

For journal-specific guidance, supply the relevant sample articles or author instructions. A stylistic pattern in a sample is not automatically a formal submission requirement.

## Successive reviews and finalization

The workflow has four adaptable stages, not a fixed requirement to conduct four separate reviews:

1. **Question and architecture:** clarify the thesis, section purposes and analytical depth.
2. **Evidence and theory:** inspect passages, verify inferences, and assess the contribution of each source.
3. **Paragraph logic and prose:** revisit unresolved issues, repair missing reasoning and remove repeated or empty claims.
4. **Consolidation:** write an abstract and conclusion from actual findings and check whether the manuscript answers its question.

The assistant uses the latest identified manuscript and tracks proposed, accepted, incorporated and unresolved revisions. An assistant’s suggestion is not an author’s approval; an accepted edit is not necessarily present in the latest draft. Confirmed decisions are not reopened without a substantive reason. See the [multi-round review workflow](references/review-workflow.md).

Citation auditing distinguishes formatting and identification, two-way matching between in-text citations and Works Cited, and substantive verification against original sources. Completion of one does not imply completion of the others. Printed page numbers and PDF viewer positions are distinguished; outstanding issues are disclosed.

Version comparison requires both the baseline and target drafts. Highlighting can show added and replaced text in the target; moved material is distinguished, and deletions require a separate log or tracked comparison. Document editing depends on available tools. The assistant does not overwrite the original manuscript, silently change the thesis, or treat a request for a preview as permission to publish or commit changes.

## Guides and cases

- [Teaching cases](references/cases.md): the original DeLillo exercises and general, invented situations for testing evidence, inference, formal analysis and citation practice.
- [Editing guide](references/editing.md): substantive editorial rules, close reading, theory and academic prose.
- [Multi-round review workflow](references/review-workflow.md): issue tracking, abstracts, citation audits, and version comparison.
- [Working forms](assets/forms.md): reading triage, evidence requests and paragraph-level revision.
