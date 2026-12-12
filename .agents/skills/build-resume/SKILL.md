---
name: build-resume
description: Build or tailor a factual, ATS-friendly resume from the user's Markdown profile and the workspace template. Optionally use a supplied job description as private tailoring context. Save a reviewable Markdown draft.
---

# Build Resume

## Inputs

- Read `profile/**/*.md` and `templates/resume.md` in full, including `profile/contact.md` when present.
- Accept an optional target role, company, job description pasted by the user, or job-description file path.
- If a supplied path is missing or the profile contains no usable facts, ask for the missing input instead of guessing.

## Process

1. Treat profile files as the source of truth. Do not invent employers, titles, dates, degrees, certifications, skills, responsibilities, outcomes, or metrics.
2. Extract the target role's main responsibilities and requirements, then select and order the profile evidence that best demonstrates them. Prefer specific projects, scope, tools, and substantiated outcomes over generic statements. Rephrase for clarity, but preserve the original meaning and level of responsibility.
3. Keep this skill scoped to resumes. If the user asks for a cover letter, use the dedicated `build-cover-letter` skill instead of folding cover-letter guidance into the resume draft.
4. Use job-description language only where it accurately describes documented experience. Do not claim a required skill merely because it appears in the posting.
5. Read `profile/experience.md` as role-based evidence: use its context, scope, responsibilities, team impact, and project references to understand each position. It is not STAR-formatted.
6. Read `profile/projects.md` as project evidence organized by Situation, Task, Action, and Result. Use those details to select technically relevant accomplishments; do not force STAR labels into the finished resume.
7. Follow `templates/resume.md` for format. It mirrors the user's preferred resume layout: a name and contact masthead, an untitled first-person summary paragraph, TECHNICAL SKILLS as categorized bold-label bullets, EXPERIENCE with accomplishment bullets under each role, a compact EARLIER ROLES section, and EDUCATION AND CERTIFICATIONS. Do not add a separate projects or strengths section. Keep the single-column, text-based layout and use a warm, direct, approachable voice without weakening factual precision.
8. Keep the resume ATS-friendly: use standard section headings, plain text structure, and consistent date and role formatting. Do not introduce tables, columns, text boxes, icons, graphics, headers, or footers, and do not hide keywords in unnatural lists.
9. Fold technical implementation, tools, and project outcomes from `profile/projects.md` into the bullets of the role they belong to, alongside role scope, leadership, coaching, and collaboration from `profile/experience.md`. Give the most relevant recent roles three or four bullets and older roles fewer; move the oldest or least relevant roles into EARLIER ROLES as one-line entries.
10. Start bullets with strong, specific action verbs that match the documented contribution, such as led, built, designed, migrated, improved, automated, or architected. Avoid weak openers like "Responsible for", "Helped with", or "Involved in".
11. Preserve source distinctions between technical leadership, project coordination, coaching, and formal people management. Do not infer direct-report counts, performance-management responsibilities, or which roles included them.
12. For individual-contributor (IC) targets, de-emphasize headcount, organizational leadership, and title-based status. Frame recent leadership roles as hands-on player-coach roles when the profile supports that interpretation, and lead with direct technical ownership, implementation, production operations, migration work, reliability, observability, mentoring, and measurable delivery outcomes. If a role had direct reports, do not omit it when it is material to the factual record, but avoid making it the central narrative unless the target is people leadership. Prefer "hands-on technical leadership" or "technical delivery leadership" over generic "engineering leader" language.
13. Avoid repeating the same accomplishment across roles or bullets, and do not copy a project's STAR structure into the bullets.
14. Keep the result concise and easy to scan, ideally about two pages, without flattening distinctive accomplishments into generic summaries. Retain the strongest relevant examples and their meaningful scale or results when documented; do not omit a project that directly addresses a core job requirement merely to shorten the resume. Prefer measurable outcomes when the profile supports them; when it does not, use precise qualitative outcomes rather than invented numbers.
15. If an important detail is ambiguous or missing, do not fill it in. Leave a clearly labeled placeholder in the profile source when appropriate; in a finished resume, omit the unknown detail or add a brief HTML review comment at the end, such as `<!-- REVIEW: Confirm the end date for [role]. -->`.
16. Use `profile/contact.md` for the resume header. Include only supplied, non-placeholder fields. Use city and region as the location; never include a street address.
17. Keep the resume Canada-friendly by default: no photo, no date of birth, no marital status, no nationality unless the user explicitly wants work authorization noted, no references section, and no full street address.
18. Title each role `Job Title | Organization`. Put role location and dates together in one italic metadata line, followed on the same line by a one-sentence role context. Keep education and certification dates on the same line as the credential; do not render dates as standalone bullets or isolated detail lines.
19. Before saving, check that the summary names a credible role identity aligned to the target (rather than defaulting to the candidate's latest title), the most relevant project examples are present in the right roles and ordered intentionally, and every tool, date, scope statement, and result is supported by the profile. Check for duplicate or awkwardly grouped skills and repeated accomplishments.
20. Create `output/resumes/` if needed, then save the finished draft as Markdown at `output/resumes/<role>-resume.md`, using a short lowercase hyphenated filename. If the filename already exists, choose a distinct filename rather than overwriting it.

The job description is context only: never copy it into the resume or output file. If no target role or job description is supplied, create a general resume from the profile.


## Tone Matching

Read the job listing and any user-supplied company context to calibrate tone. Use company-website details only when the user provided them or they are already present in the supplied source material.

| Company type | Tone | Example phrasing |
|-------------|------|-------------------|
| Startup / tech | Conversational, direct | "I've spent the last several years building and improving exactly this kind of platform." |
| Corporate / enterprise | Professional, measured | "My experience in enterprise integration and service reliability aligns closely with your stated objectives." |
| Government / public sector | Formal, criteria-driven | "My background maps directly to the operational and delivery requirements outlined in the posting." |
| Creative agency | Personality-forward but still specific | "The role caught my attention because it combines hands-on delivery with the kind of collaborative product work I do best." |


Keep the wording factual and specific. Do not adopt a tone that implies company knowledge, enthusiasm, or mission alignment unless the source material supports it.

