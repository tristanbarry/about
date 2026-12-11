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
3. Use job-description language only where it accurately describes documented experience. Do not claim a required skill merely because it appears in the posting.
4. Read `profile/experience.md` as role-based evidence: use its context, scope, responsibilities, team impact, and project references to understand each position. It is not STAR-formatted.
5. Read `profile/projects.md` as project evidence organized by Situation, Task, Action, and Result. Use those details to select technically relevant accomplishments; do not force STAR labels into the finished resume.
6. Follow `templates/resume.md` for format. It mirrors the user's preferred resume layout: a name and contact masthead, an untitled first-person summary paragraph, TECHNICAL SKILLS as categorized bold-label bullets, EXPERIENCE with accomplishment bullets under each role, a compact EARLIER ROLES section, and EDUCATION AND CERTIFICATIONS. Do not add a separate projects or strengths section. Keep the single-column, text-based layout and use a warm, direct, approachable voice without weakening factual precision.
7. Fold technical implementation, tools, and project outcomes from `profile/projects.md` into the bullets of the role they belong to, alongside role scope, leadership, coaching, and collaboration from `profile/experience.md`. Give the most relevant recent roles three or four bullets and older roles fewer; move the oldest or least relevant roles into EARLIER ROLES as one-line entries.
8. Preserve source distinctions between technical leadership, project coordination, coaching, and formal people management. Do not infer direct-report counts, performance-management responsibilities, or which roles included them.
9. Avoid repeating the same accomplishment across roles or bullets, and do not copy a project's STAR structure into the bullets.
10. Keep the result concise and easy to scan, ideally about two pages, without flattening distinctive accomplishments into generic summaries. Retain the strongest relevant examples and their meaningful scale or results when documented; do not omit a project that directly addresses a core job requirement merely to shorten the resume. Omit sections with no supported content and do not include profile placeholders as facts.
11. If an important detail is ambiguous or missing, do not fill it in. Leave a clearly labeled placeholder in the profile source when appropriate; in a finished resume, omit the unknown detail or add a brief HTML review comment at the end, such as `<!-- REVIEW: Confirm the end date for [role]. -->`.
12. Use `profile/contact.md` for the resume header. Include only supplied, non-placeholder fields. Use city and region as the location; never include a street address.
13. Title each role `Job Title | Organization`. Put role location and dates together in one italic metadata line, followed on the same line by a one-sentence role context. Keep education and certification dates on the same line as the credential; do not render dates as standalone bullets or isolated detail lines.
14. Before saving, check that the summary names a credible role identity aligned to the target (rather than defaulting to the candidate's latest title), the most relevant project examples are present in the right roles and ordered intentionally, and every tool, date, scope statement, and result is supported by the profile. Check for duplicate or awkwardly grouped skills and repeated accomplishments.
15. Create `output/resumes/` if needed, then save the finished draft as Markdown at `output/resumes/<role>-resume.md`, using a short lowercase hyphenated filename. If the filename already exists, choose a distinct filename rather than overwriting it.

The job description is context only: never copy it into the resume or output file. If no target role or job description is supplied, create a general resume from the profile.