---
name: hire-me
description: |
  Creates complete job application packages: cover letters, resumes/CVs,
  application emails, and portal messages. Supports international formats
  (DE, US, UK, FR, ES, IT, AT, CH, and more), auto-adapts language/format
  to the target country. Profile system (JSON), personality analysis,
  URL-based job posting analysis. ALWAYS use when: writing applications,
  cover letters, resumes, CVs, application emails, portal messages, or
  "apply for a job". Also for subtasks like "write a cover letter" or
  "tailor my resume". Trigger on: "Bewerbung", "bewerben", "Anschreiben",
  "Cover Letter", "Resume", "CV", "application letter",
  "Motivationsschreiben", "lettre de motivation", "carta de presentación",
  "Hiring Team message".
---

# hire-me

Creates professional, personalized job application packages based on a stored
applicant profile and an analyzed job posting. Supports international application
formats and adapts all content conditionally to the user's profile.

## Workflow Overview

```
0. Entry: Determine profile data source
   -> Load existing profile
   -> Import data from existing resume/CV
   -> Enter manually
1. Build/load profile (JSON)
   a) Personal data, education, work experience, skills
   b) Personality analysis
   c) Application photo: upload, placeholder, or none
   d) Target country and application format
   e) Creation tool: docx-js or Canva
2. Analyze job posting (fetch URL or manual input)
3. Match requirements against profile
4. Determine application format for target country
5. Generate outputs (all as .docx):
   a) Cover letter (country-specific format)
   b) Resume / CV (country-specific format)
   c) Application email
   d) Portal short message
6. Apply humanizer skill to all texts
```

---

## Step 0: Entry and Profile Data Source

On first contact, ask all entry questions bundled via `ask_user_input`:

```
Question 1 (single_select): "How would you like to start?"
  - "Import from existing resume/CV"
  - "Enter data manually"
  - "Load saved profile" (only show if profile.json exists)

Question 2 (single_select): "Create documents with Canva?"
  - "Yes, use Canva"
  - "No, create Word documents (.docx)"

Question 3 (single_select): "Application photo?"
  - "Yes, I'll upload one"
  - "Yes, but use a placeholder for now"
  - "No photo"
```

### Resume/CV Import

If the user selects "Import from existing resume/CV":
1. Ask the user to upload their current resume (.pdf, .docx)
2. Automatically extract all data: name, contact info, work experience,
   education, skills, languages
3. Show extracted data as summary and ask via `ask_user_input`:
   "Does this look correct?" -> "Yes, looks good" / "No, I need to fix some things"
4. Then ask for missing fields not found in the CV:
   application preferences, personality analysis, etc.

### Canva Integration

If the user selects Canva:
1. Check if the Canva MCP server is connected (look for Canva tools)
2. If connected: Use Canva tools for cover letter and resume creation
   - Search for matching templates via `search-brand-templates` or `generate-design`
   - Create professional designs directly in Canva
3. If NOT connected: Inform the user via `suggest_connectors` that Canva needs
   to be connected, and offer to create .docx instead

### Application Photo

- **"I'll upload one"**: Ask for upload, embed the image in the resume
  (top right for DE/AT/CH/FR/ES/IT formats). Size: approx. 3.5 x 4.5 cm for DE.
  Use `ImageRun` in docx-js.
- **"Placeholder"**: Create a gray placeholder area (3.5 x 4.5 cm) with light
  gray fill and centered text "Photo" in the resume. Use a `Table` with one cell
  and gray shading. NOT in the cover letter.
- **"No photo"**: No photo area. Even for countries where photos are common (DE, FR, ES),
  respect the user's decision without commenting.

---

## Step 1: Profile System

The profile is saved as a JSON file and reused for every application.
See `references/profile-schema.md` for the full JSON structure.

### Creating a Profile

If no profile exists (and no CV import was selected), collect all data.

IMPORTANT: Use `ask_user_input` wherever possible. Free text only when necessary
(names, addresses, company names). Specifically:

**Personal data:** Free text needed (name, address, email, phone)

**Education** via `ask_user_input`:
```
Question (single_select): "Highest level of education?"
  - "PhD / Doctorate"
  - "Master's / Diploma"
  - "Bachelor's"
  - "Vocational training / Apprenticeship"

Question (single_select): "Additional qualifications?"
  - "Yes, I have more"
  - "No, just the one above"
```
Then details via free text (institution, field of study, dates).

**Work experience:** Per position free text (company, role, tasks),
but quantity via `ask_user_input`:
```
Question (single_select): "How many relevant work positions do you have?"
  - "1-2 positions"
  - "3-5 positions"
  - "More than 5"
  - "Career starter (none/very few)"
```

**Skills and languages** via `ask_user_input` where possible:
```
Question (multi_select): "Which languages do you speak?"
  - "English (native)"
  - "German"
  - "French"
  - "Other"

Question (single_select): "German level?" (if selected)
  - "C2 (near-native)"
  - "C1 (fluent)"
  - "B2 (good working level)"
  - "B1 or lower"
```

**Application preferences** via `ask_user_input`:
```
Question (single_select): "Work model?"
  - "On-site"
  - "Hybrid"
  - "Remote"
  - "Flexible"

Question (single_select): "Open to relocation?"
  - "Yes"
  - "No"
  - "Within my country only"
  - "International"
```

### Step 1b: Personality Analysis

A structured self-assessment for framing in application texts.
Use `ask_user_input` for all questions:

```
Question 1 (single_select): "Communication: written or verbal?"
  - "Prefer written"
  - "Prefer verbal"
  - "Both equally"

Question 2 (single_select): "Work style: solo or team?"
  - "Prefer working solo / focused"
  - "Prefer teamwork"
  - "Mix of both"

Question 3 (single_select): "Presentations in front of groups?"
  - "No problem, I enjoy it"
  - "Fine when necessary"
  - "Rather uncomfortable"
  - "Avoid if possible"
```

```
Question 1 (single_select): "How do you work?"
  - "Structured and planned"
  - "Flexible and spontaneous"
  - "Depends on the situation"

Question 2 (single_select): "Focus?"
  - "Detail-oriented"
  - "Big picture"
  - "Both"

Question 3 (single_select): "Deadlines?"
  - "Early starter (prefer finishing ahead)"
  - "Deadline performer (pressure motivates me)"
  - "Evenly distributed"
```

Then the open questions (free text needed here):
- "What are three things you're really good at?"
- "What would colleagues say about you?"
- "What professional situations do you find draining?"

Save results in the profile under `personality`.

**How personality flows into framing:**

Framing is ALWAYS positive and authentic. Nothing is hidden, but everything is
translated into the right language. The combination of personality AND job
requirements determines the framing:

| Trait | Positive Framing |
|---|---|
| Introverted, prefers solo work | "Structured and focused", "self-directed", "thorough analysis" |
| Extroverted, team-oriented | "Strong communicator", "connects teams", "drives collaboration" |
| Detail-oriented | "High quality standards", "nothing falls through the cracks" |
| Big picture | "Strategic perspective", "sees connections" |
| Structured planner | "Reliable planning", "clear processes" |
| Flexible/spontaneous | "Agile", "adapts quickly to changes" |
| Uncomfortable with presentations | "Strength in written communication and documentation" |
| Enjoys presentations | "Convincing presenter", "represents results confidently" |

IMPORTANT: When personality and job requirements don't directly match, don't lie.
Find the intersection instead:
- Job wants teamwork + user is introverted -> "I contribute to teams by delivering
  well-prepared analyses" not "I love teamwork"
- Job wants independent work + user is extroverted -> "I work independently and
  seek targeted feedback from the team"

### Step 1c: Determine Target Country

Ask the user for the target country. Suggest home country as default.
Also ask if a different format is desired (e.g., a German applying in the US
might want German format for a German company with a US office).

### Updating a Profile

If a profile exists, show a brief summary and ask:
"Use your saved profile or update something?"

---

## Step 2: Job Posting Analysis

### Via URL (preferred)

1. Fetch the job posting via `web_fetch`
2. Extract in a structured way:
   - Job title, company, location
   - Language of the posting (determines application language)
   - Tasks/responsibilities
   - Requirements (must-have vs. nice-to-have)
   - Benefits
   - Application method (email, portal, both)
   - Contact person (if mentioned)
   - Required application components (salary expectations, start date, reference number, etc.)
3. Check against profile exclusions (industries, companies). If match: warn user.
4. Create a requirements matching

### Requirements Matching and Background as Differentiator

The matching has three categories:

**Direct Matches:** Requirements the profile fulfills 1:1.

**Transfer Matches:** Related experience that can be transferred. This is the most
important part. Analyze EVERY work experience and EVERY skill for transferability.
The user's USP is their unique combination. Find the bridge.

Examples of transfer logic:
- Mechanic -> PM: "Technical understanding enables realistic planning"
- Nurse -> Sales: "Empathy and stress resilience in critical situations"
- Business grad -> Developer: "Understanding of business requirements"
- Chef -> Event manager: "Experience with time pressure, logistics, and team coordination"
- Soldier -> Project lead: "Leadership under pressure, clear decisions, responsibility"

ALWAYS look for the specific advantage over "standard applicants".

**Gaps:** What's missing? How to address it honestly?
- Missing certification -> "Willingness to pursue further training" only if genuine
- Missing industry knowledge -> Emphasize transferable skills
- Missing leadership experience -> Highlight informal leadership or coordination

Show the matching to the user before writing and get feedback.

### Manual

If no URL available: Ask for job title, company, requirements, and application method.

---

## Step 3: Country-Specific Formats

Determine format based on target country. Ask the user if they want the default
format or a different one.

See `references/country-formats.md` for the full reference.

**Quick overview:**

| Region | Cover Letter | CV Style | Photo | Personal Data | CV Pages |
|---|---|---|---|---|---|
| DE/AT | DIN 5008, formal | Tabular | Common | DOB, place | 1-2 |
| CH | Formal, similar to DE | Tabular | Common | DOB | 1-2 |
| USA/CA | Cover letter, 1 page | Resume, skills-focused | NO | NO | 1 (max 2) |
| UK/IE | Cover letter, formal | CV, 2 pages | NO | Minimal | 2 |
| FR | Lettre de motivation | CV, reverse-chron. | Common | DOB, nationality | 1-2 |
| ES | Carta de presentación | CV | Common | DOB, NIE if applicable | 1-2 |
| IT | Lettera di presentazione | CV (Europass popular) | Common | Extensive | 2-3 |
| NL | Motivatiebrief | CV, compact | Uncommon | DOB | 1-2 |
| Scandinavia | Personligt brev | CV, compact | Uncommon | Minimal | 1-2 |
| JP | Formal / Rirekisho | Rirekisho | YES | Extensive | Standard form |
| AU/NZ | Cover letter | Resume/CV | NO | Minimal | 2-3 |
| UAE/Middle East | Cover letter | CV, detailed | Often expected | Nationality, visa | 2-3 |

For unlisted countries: Research local standards via `web_search`.

---

## Step 4: Cover Letter

### Technical Creation

ALL documents are created as .docx so the user can edit them.
ALWAYS read `/mnt/skills/public/docx/SKILL.md` before creating any document.

Exception: If the user chose Canva, use Canva tools instead of docx-js.

### Layout by Target Country

**Germany/Austria (DIN 5008):**
- A4 (11906 x 16838 DXA)
- Margins: left 2.5 cm (1418 DXA), right 2 cm (1134 DXA), top/bottom 2 cm (1134 DXA)
- Sender line: 8pt, gray (#666666), with separator line
- Recipient block, city+date right-aligned, subject bold 12pt
- Body 11pt Arial, line spacing 1.15
- One A4 page

**USA/Canada:**
- Letter (8.5 x 11 inch), 1-inch margins
- Header with contact info, date, recipient
- "Dear [Name]" / "Dear Hiring Manager"
- 3-4 paragraphs, "Sincerely," + name
- One page

**UK:** A4, formal, "Yours sincerely/faithfully"

Other countries: See `references/country-formats.md`.

### Content Rules (UNIVERSAL)

**Language:** Language of the job posting as default.

**No clichés.** Every language has its own, avoid them all:
- DE: "Mit großem Interesse", "Zu meinen Stärken zählen"
- EN: "I am writing to express my interest", "I believe I would be a great fit"
- FR: "J'ai l'honneur de" (BUT: formal closing formula is convention in FR, keep it)

**Personality conditional (from profile):**
Use the personality analysis for tone. Match with job requirements.
Find the intersection between personality and requirements. Never lie.

**Education conditional (from profile):**

| Profile | Job Requires | Framing |
|---|---|---|
| Vocational training, no degree | Degree preferred | Practical experience as differentiator, show career progression |
| Vocational training, no degree | Training sufficient | Present normally |
| Degree obtained | Degree required | Highlight relevant specializations |
| Degree obtained | Practice more important | Emphasize practical experience from studies |
| Career changer | Industry knowledge desired | Work out transferable skills |
| Overqualified | Junior position | Explain motivation for the role |

**Background as differentiator (from profile):**
Analyze EVERY experience for relevance. No generic statements.
Instead of "I am a team player", use a concrete example from work experience.

### Humanizer

AFTER writing, BEFORE embedding into document:
1. Read `/mnt/skills/user/humanizer/SKILL.md`
2. Full humanizer process (draft -> AI pattern check -> rewrite -> final check)
3. Embed final text into document

---

## Step 5: Resume / CV

ALL resumes are created as .docx. Read `/mnt/skills/public/docx/SKILL.md`.
Exception: If Canva was chosen, use Canva tools.

### Application Photo

Depending on selection in Step 0:
- **Photo uploaded**: Embed image top-right (for countries where photos are common).
  Size: approx. 3.5 x 4.5 cm for DE. Use `ImageRun` in docx-js.
- **Placeholder**: Create a gray area (3.5 x 4.5 cm) with light gray fill
  and centered text "Photo". Use a `Table` with one cell and gray shading.
- **No photo**: No photo area. Even for countries where common, respect user's choice.

### Layout by Target Country

**DE/AT/CH:** A4, tabular, reverse-chronological, photo (see above), Arial 10-11pt

**USA/CA:** Letter, NO photo/DOB/marital status, summary on top, 1 page

**UK/IE:** A4, no photo, personal statement, 2 pages

Other: See `references/country-formats.md`.

### Job-Specific Customization (ALL countries)

- Make relevant experience more prominent
- Incorporate keywords from posting (ATS optimization)
- Shorten less relevant items
- Adjust skills order to match requirements
- For career changers: Highlight transferable skills in task descriptions

Apply humanizer to all text blocks.

---

## Step 6: Application Email

Short, professional. Do NOT copy the cover letter.
- Subject: job title + reference number if applicable
- 3-5 sentences, include all required info
- Use `message_compose` tool, apply humanizer

---

## Step 7: Portal Short Message

For "Message to hiring team" fields in online application portals.

Rules:
- Max 4-5 sentences
- Less formal than cover letter but still professional
- Core pitch: who am I, what do I bring, why this position
- Reference attachments
- Standalone text, NOT a summary of the cover letter
- Language = language of the job posting

Output directly in chat. Apply humanizer.

---

## Quality Checks

Before delivering, verify:

1. **Page count**: Cover letter on one page? CV within expected length?
2. **Personality check**: Does language match the analysis?
3. **Education check**: Framed appropriately for the position?
4. **Cliché check**: Country-specific clichés removed?
5. **Completeness**: All required info included?
6. **Format check**: Photo yes/no, personal data, page format correct for country?
7. **Consistency**: Data identical across all documents?
8. **Humanizer**: Applied to ALL texts?
9. **Exclusion check**: No excluded industries/companies?

---

## Output Order

1. Show requirements matching, get feedback
2. Create cover letter and provide as download
3. Create resume and provide as download
4. Output application email via `message_compose`
5. Output portal short message in chat (if relevant)

---

## Dependencies

- **docx skill** (`/mnt/skills/public/docx/SKILL.md`): For ALL documents (cover letter + resume)
- **humanizer skill** (`/mnt/skills/user/humanizer/SKILL.md`): For all texts
- **Canva** (optional, MCP server): If user chooses Canva creation
