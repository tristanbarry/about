---
name: build-cover-letter
description: Build a factual, Canada-specific cover letter tailored to a specific role using the user's Markdown profile and an optional job description. Save a reviewable Markdown draft.
---

# Build Cover Letter

## Inputs

- Read `profile/**/*.md` in full, including `profile/contact.md` when present.
- Accept a target role, company, and either a pasted job description, a job-posting URL, or a job-description file path.
- If a supplied path is missing, the profile contains no usable facts, or the role/company is unclear, ask for the missing input instead of guessing.

## Process

1. Treat profile files as the source of truth. Do not invent employers, titles, dates, degrees, certifications, skills, responsibilities, outcomes, metrics, motivations, or company knowledge.
2. Use the job description or posting as tailoring context. Extract the main responsibilities, stated requirements, and the most important signals about the team, product, or business. Use that context to decide which profile evidence to foreground.
3. Read `profile/experience.md` as role-based evidence and `profile/projects.md` as project evidence. Draw specific examples from them, but do not copy STAR labels or dump resume bullets into prose.
4. Keep the letter Canada-specific: use a professional business-letter structure, avoid photos, age, marital status, nationality, visa, salary expectations, references, or a full street address. Use the city and region only when location is needed.
5. Aim for three or four short paragraphs and keep the body under one page. The letter should be easy to skim, direct, and specific.
6. Open with a concrete reason for writing that names the role and company and, when supported by the provided material, a specific point about the team, product, mission, or problem that makes the role compelling. Avoid generic openings such as "I am writing to express my interest".
7. In the body, select two or three of the strongest supported examples that match the role. Prefer distinctive scope, tools, leadership, reliability, migration, delivery, or business-impact evidence over generic skill lists. Use job-description language only where it accurately describes documented experience.
   - For individual-contributor roles, foreground direct implementation and production ownership, not executive leadership or people-management scope. When a recent role was a hands-on player-coach role, describe it by the technical systems, operations, migrations, and delivery outcomes owned directly.
8. Match the tone to the employer and role using only the evidence in the posting and user-supplied context: keep it direct and conversational for startups, measured and polished for larger enterprises, and more criteria-driven for public-sector or highly formal postings. Do not force personality where the source material suggests a more reserved tone.
9. Keep the tone warm, confident, and factual. Do not oversell with phrases like "perfect fit" or undersell with apologetic language. Do not claim enthusiasm for a company detail unless it was supplied by the user or clearly present in the job description.
10. Avoid common cover-letter mistakes: do not rehash the resume bullet by bullet, do not use generic flattery, do not bury the strongest matching example, and do not make the letter so broad that it could be sent unchanged to many companies.
11. If the profile or job description reveals a material gap, stretch, employment gap, relocation issue, or level mismatch that should be addressed, handle it briefly and directly only when the source supports doing so. Do not invent explanations.
12. Use Canadian spelling and conventions where practical, but do not force wording changes that sound unnatural. A simple formal close such as "Sincerely," or "Kind regards," is acceptable.
13. Include the candidate's name and available contact fields from `profile/contact.md` in the header. Include only supplied, non-placeholder fields. If the profile says to ask for email or phone, do not fabricate them; omit them or leave a brief HTML review comment at the end if needed.
14. If a hiring manager name is provided, address the letter to that person. Otherwise use a neutral salutation such as `Dear Hiring Team,` or `Dear <Company> Hiring Team,`.
15. Before saving, verify that every factual claim is supported by the profile, the strongest relevant examples are present, the company-specific sentence is genuinely specific rather than generic flattery, and the letter does not simply restate the resume.
16. Create `output/cover-letters/` if needed, then save the finished draft as Markdown at `output/cover-letters/<role>-cover-letter.md`, using a short lowercase hyphenated filename. If the filename already exists, choose a distinct filename rather than overwriting it.

## Tone Matching

Read the job listing and any user-supplied company context to calibrate tone. Use company-website details only when the user provided them or they are already present in the supplied source material.

| Company type | Tone | Example phrasing |
|-------------|------|-------------------|
| Startup / tech | Conversational, direct | "I've spent the last several years building and improving exactly this kind of platform." |
| Corporate / enterprise | Professional, measured | "My experience in enterprise integration and service reliability aligns closely with your stated objectives." |
| Government / public sector | Formal, criteria-driven | "My background maps directly to the operational and delivery requirements outlined in the posting." |
| Creative agency | Personality-forward but still specific | "The role caught my attention because it combines hands-on delivery with the kind of collaborative product work I do best." |


Keep the wording factual and specific. Do not adopt a tone that implies company knowledge, enthusiasm, or mission alignment unless the source material supports it.

## Output Format

Use a simple Markdown business-letter layout:

1. Candidate name
2. Available contact line(s)
3. Date
4. Salutation
5. Three or four short paragraphs
6. Professional close and candidate name

The job description is context only: never paste it into the letter or output file. If no target role or job description is supplied, ask for enough information to tailor the letter before drafting.
