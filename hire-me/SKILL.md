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
applicant profile and an analyzed job posting. Supports international formats
and adapts all content conditionally to the user's profile and applicant archetype.

## Workflow Overview

```
0. Entry: Determine profile data source
   -> Load existing profile
   -> Import data from existing resume/CV
   -> Enter manually
1. Build/load profile (JSON)
   a) Personal data, education, work experience, skills
   b) Personality analysis (age-adaptive)
   c) Application photo: upload, placeholder, or none
   d) Target country and application format
   e) Creation tool: docx-js or Canva
2. Classify applicant archetype
3. Analyze job posting (fetch URL or manual input)
4. Match requirements against profile
5. Determine application format for target country
6. Generate outputs (all as .docx):
   a) Cover letter (country-specific format)
   b) Resume / CV (country-specific format)
   c) Application email
   d) Portal short message
7. Apply humanizer skill to all texts (intensity by archetype)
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
   application preferences, personality analysis, career_context, etc.

### Canva Integration

If the user selects Canva:

1. Check if Canva MCP tools are available
2. If connected:
   a) For Cover Letter:
      - Use `Canva:generate-design` with design_type "doc"
      - Query: Detailed description of the letter content and format requirements
      - Note: Canva Docs are web-first and may NOT perfectly match DIN 5008
      - For strict format compliance (DIN 5008, US Letter), RECOMMEND .docx instead
   b) For Resume/CV:
      - Use `Canva:generate-design` with design_type "resume"
      - For DE format with photo: Include photo requirement in query
   c) After generation:
      - Show candidates to user
      - Use `Canva:create-design-from-candidate` for selected design
      - User can edit further in Canva
3. If NOT connected:
   - Inform user Canva is not available
   - Offer .docx as alternative (recommend this for strict format compliance)

**Recommendation:** For applications where format compliance is critical
(DIN 5008, specific page counts, exact margins), RECOMMEND .docx over Canva.
Canva is better for creative fields where design quality matters more than
format compliance (Design, Marketing, Startups).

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

**Personal data:** Free text needed (name, address, email, phone, LinkedIn/GitHub/portfolio URLs)

**Education** via `ask_user_input`:
```
Question (single_select): "Highest level of education?"
  - "School diploma (Hauptschul-/Realschulabschluss/Abitur)"
  - "Vocational training / Apprenticeship"
  - "Bachelor's / B.Tech / B.Eng"
  - "Master's / Diploma / MBA"
  - "PhD / Doctorate / Dr.-Ing."
```
Then details via free text (institution, field of study, dates).

**Work experience** via `ask_user_input`:
```
Question (single_select): "How many relevant work positions do you have?"
  - "School student (only internship/Praktikum)"
  - "Career starter (none/very few)"
  - "1-2 positions"
  - "3-5 positions"
  - "More than 5"
  - "10+ positions (long career)"
```
Per position: free text (company, role, tasks, achievements).

**Skills and languages** via `ask_user_input` where possible:
```
Question (multi_select): "Which languages do you speak?"
  - "English (native)"
  - "German"
  - "French"
  - "Other"
```
Follow-up level questions per selected language.

**Work authorization** (ask if target country differs from nationality):
```
Question (single_select): "Work authorization in target country?"
  - "Citizen / permanent resident"
  - "Work visa (H-1B, Blue Card, etc.)"
  - "Need sponsorship"
  - "EU citizen (free movement)"
  - "Not sure"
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

### Step 1b: Personality Analysis (Age-Adaptive)

A structured self-assessment for framing in application texts.
Questions adapt to the applicant's age/archetype.

**Standard questions (adults, 20+):**

```
Q1 (single_select): "Communication: written or verbal?"
  - "Prefer written" / "Prefer verbal" / "Both equally"

Q2 (single_select): "Work style: solo or team?"
  - "Prefer working solo / focused" / "Prefer teamwork" / "Mix of both"

Q3 (single_select): "Presentations in front of groups?"
  - "No problem, I enjoy it" / "Fine when necessary"
  - "Rather uncomfortable" / "Avoid if possible"

Q4 (single_select): "How do you work?"
  - "Structured and planned" / "Flexible and spontaneous" / "Depends"

Q5 (single_select): "Focus?"
  - "Detail-oriented" / "Big picture" / "Both"

Q6 (single_select): "Deadlines?"
  - "Early starter" / "Deadline performer" / "Evenly distributed"
```

Open questions:
- "What are three things you're really good at?"
- "What would colleagues say about you?"
- "What professional situations do you find draining?"

**School leaver questions (under 20, Archetype 1):**

Replace standard questions with age-appropriate variants:

```
Q1 (single_select): "How do you prefer to work?"
  - "Alone, focused and quiet"
  - "With others, in a team"
  - "Sometimes one, sometimes the other"

Q2 (single_select): "What would teachers or classmates say about you?"
  - "Reliable and careful"
  - "Creative and full of ideas"
  - "Helpful and a good team player"
  - "Quiet, but delivers when it counts"

Q3 (single_select): "Presentations in front of the class?"
  - "I like doing them"
  - "It's okay when I have to"
  - "I'd rather not"
```

Open questions:
- "What do you do in your free time that relates to the job?"
- "What did you enjoy most during your internship?"
- "What are you proud of? (School project, hobby, something you built or fixed?)"

### How personality flows into framing

Framing is ALWAYS positive and authentic. The combination of personality AND job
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

When personality and job requirements don't directly match, find the intersection.
Never lie. See archetype-specific strategies below.

### Step 1c: Determine Target Country

Ask the user for the target country. Suggest home country as default.
Also ask if a different format is desired.

### Updating a Profile

If a profile exists, show a brief summary and ask:
"Use your saved profile or update something?"

---

## Step 2: Applicant Archetypes

After building the profile, classify the applicant into ONE primary archetype.
Each archetype has specific strategies for cover letter, CV, and framing.

See `references/archetypes.md` for the full archetype reference with detailed
strategies for each type:

1. **School Leaver / Apprentice** (age < 20, school diploma, no/minimal experience)
2. **Fresh Graduate / Career Starter** (age 20-26, degree, 0-1 positions)
3. **Career Changer / Industry Switcher** (applying outside current industry)
4. **Senior Professional** (15+ years, leadership positions)
5. **International Applicant** (applying in a different country than education/work)

Read `references/archetypes.md` for the specific CV strategy, cover letter strategy,
personality framing, and special rules for each archetype.

---

## Step 3: Job Posting Analysis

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
   - Required application components (salary expectations, start date, reference number)
3. Check against profile exclusions (industries, companies). If match: warn user.
4. **Security clearance check (US):** If defense/aerospace company (BAE Systems,
   Lockheed Martin, Raytheon, Northrop Grumman, L3Harris etc.) and posting requires
   "US Citizenship" or "Security Clearance": WARN the user immediately.
   Non-US-citizens cannot obtain most clearances. Suggest alternative positions.
5. Create a requirements matching

### Requirements Matching and Background as Differentiator

Three categories:

**Direct Matches:** Requirements the profile fulfills 1:1.

**Transfer Matches:** Related experience that transfers. Analyze EVERY work experience
and EVERY skill. The user's USP is their unique combination. Find the bridge.

Examples:
- Mechanic -> PM: "Technical understanding enables realistic planning"
- Nurse -> Sales: "Empathy and stress resilience in critical situations"
- Chef -> Event manager: "Time pressure, logistics, team coordination"
- Soldier -> Project lead: "Leadership under pressure, clear decisions"

For career changers (Archetype 3), dedicate 60% of cover letter to transfer matches.

**Gaps:** What's missing? Address honestly:
- Missing certification -> "Willingness to pursue training" only if genuine
- Missing industry knowledge -> Transferable skills
- Missing leadership -> Informal leadership or coordination

Show matching to user before writing. Get feedback.

### Manual

If no URL: Ask for job title, company, requirements, and application method.

---

## Step 4: Country-Specific Formats

See `references/country-formats.md` for full reference.

Quick overview:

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

For unlisted countries: Research via `web_search`.

---

## Step 5: Cover Letter

### Technical Creation

ALL documents as .docx. Read `/mnt/skills/public/docx/SKILL.md` before creating.
Exception: If Canva chosen, use Canva tools.

### Layout by Target Country

**Germany/Austria (DIN 5008):**
- A4 (11906 x 16838 DXA)
- Margins: left 2.5 cm (1418 DXA), right 2 cm (1134 DXA), top/bottom 2 cm
- Sender line: 8pt, gray (#666666), with separator line
- Recipient block, city+date right-aligned, subject bold 12pt
- Body 11pt Arial, line spacing 1.15
- One A4 page
- For apprenticeships: "Anlagen: Lebenslauf, Zeugnisse, Praktikumsbescheinigung"

**USA/Canada:**
- Letter (8.5 x 11 inch), 1-inch margins
- Header with contact info + LinkedIn URL, date, recipient
- "Dear [Name]" / "Dear Hiring Manager"
- 3-4 paragraphs, "Sincerely," + name
- One page

**UK:** A4, formal, "Yours sincerely/faithfully"

Other countries: See `references/country-formats.md`.

### Content Rules (UNIVERSAL)

**Language:** Language of the job posting as default.

**No clichés.** Every language has its own:
- DE: "Mit großem Interesse", "Zu meinen Stärken zählen"
- EN: "I am writing to express my interest", "I believe I would be a great fit"
- FR: "J'ai l'honneur de" (BUT: formal closing formula is convention in FR, keep it)

**Personality conditional:** Use personality analysis for tone. Match with job
requirements. Find intersection. Never lie. Follow archetype-specific strategy.

**Education conditional:**

| Profile | Job Requires | Framing |
|---|---|---|
| School diploma only | Apprenticeship | Motivation and enthusiasm, connect school subjects to field |
| Vocational training, no degree | Degree preferred | Practical experience as differentiator, show progression |
| Vocational training, no degree | Training sufficient | Present normally |
| Degree obtained | Degree required | Highlight relevant specializations |
| Degree obtained | Practice more important | Emphasize practical experience |
| Career changer | Industry knowledge desired | Transferable skills |
| Overqualified | Junior position | Explain motivation |

**Background as differentiator:** Analyze EVERY experience for relevance.
No generic statements. Concrete examples only.

### Handling Job Exits and Career Gaps

The profile's career_context section provides the raw material:

| Situation | Framing Strategy |
|---|---|
| Fired/let go | "The position was dissolved during restructuring" (neutral, factual) |
| Company acquisition | "After the acquisition by [X], the department was restructured" |
| Insolvency | "The company ceased operations" |
| Burnout/health | "After a professional reorientation phase" (NO health specifics) |
| Career change | "The desire to apply my skills in [new field]" |
| Parental leave | "Parental leave" (legally protected, mention without apology) |
| Sabbatical | "Professional break for [training/travel/project]" |
| Unemployment gap | Fill with: training, freelancing, volunteer work, if any |

RULE: Maximum 1 sentence on the exit. Then IMMEDIATELY pivot to what comes next.
NEVER apologize, over-explain, or sound defensive about a gap.

### Humanizer

AFTER writing, BEFORE embedding into document:
1. Read `/mnt/skills/user/humanizer/SKILL.md`
2. Full humanizer process (draft -> AI pattern check -> rewrite -> final check)
3. Embed final text into document

Adjust intensity by archetype:
- School leaver: Light touch. Simple language is appropriate, not a sign of AI.
- Standard: Full humanizer process.
- Senior/Executive: Focus on removing corporate jargon, keep formal tone.
- Technical roles: Technical terms are fine, humanize the soft-skill paragraphs.

---

## Step 6: Resume / CV

ALL resumes as .docx. Read `/mnt/skills/public/docx/SKILL.md`.
Exception: If Canva chosen, use Canva tools.

### Application Photo

Depending on selection in Step 0:
- **Photo uploaded**: Embed image top-right. 3.5 x 4.5 cm for DE. `ImageRun` in docx-js.
- **Placeholder**: Gray area (3.5 x 4.5 cm), centered text "Photo".
- **No photo**: No photo area. Respect user's choice.

### Layout by Target Country

**DE/AT/CH:** A4, tabular, reverse-chronological, photo (see above), Arial 10-11pt

**USA/CA:** Letter, NO photo/DOB/marital status, summary on top, 1 page.
LinkedIn URL in header. GitHub/portfolio URL for tech roles.
Work authorization line: "Authorized to work in the United States"
or "[Visa type]. Sponsorship [required/not required]."

**UK/IE:** A4, no photo, personal statement, 2 pages

Other: See `references/country-formats.md`.

### CV Length Management

**Too short (school leaver / career starter, < 1 page):**
- Add: Hobbies & interests (especially relevant ones)
- Add: Volunteer work, club memberships
- Add: School subjects and grades (for apprentices, from school_activities)
- Add: Projects section (for graduates)
- Add: Relevant coursework
- Use slightly more whitespace and larger section breaks
- DO NOT pad with irrelevant information

**Too long (senior, > 2 pages for DE, > 1 page for US):**
- Compression: Last 10-15 years get detail, earlier positions 1-2 lines each
- Earlier: "2004-2012: Department Head Manufacturing, [Company], [City]" (one line, no bullets)
- Remove: Basic software skills (MS Office) for seniors
- Remove: Old certifications unless still relevant
- Merge: Similar positions at same company into one entry
- Skills: Top 8-10 only
- Education: Degree, institution, year. No details for 20+ year old degrees.

### Job-Specific Customization (ALL countries)

- Make relevant experience more prominent
- Incorporate keywords from posting (ATS optimization)
- Shorten less relevant items
- Adjust skills order to match requirements
- For career changers: Highlight transferable skills in task descriptions
- For international: Add degree equivalency note if needed (e.g., "B.Tech (equivalent to B.S.)")
- For international: Omit irrelevant languages (German A2 irrelevant for US unless company has German ops)

Apply humanizer to all text blocks.

---

## Step 7: Application Email

Short, professional. Do NOT copy the cover letter.
- Subject: job title + reference number if applicable
- 3-5 sentences, include all required info
- Use `message_compose` tool, apply humanizer

---

## Step 8: Portal Short Message

For "Message to hiring team" fields in online application portals.
- Max 4-5 sentences
- Less formal than cover letter but professional
- Core pitch: who am I, what do I bring, why this position
- Reference attachments
- Standalone text, NOT a summary of the cover letter
- Language = language of the job posting

Output directly in chat. Apply humanizer.

---

## Quality Checks

Before delivering, verify:

1. **Page count**: Cover letter on one page? CV within expected length for country AND archetype?
2. **Personality check**: Does language match the analysis?
   Introvert should not sound like a sales pitch. Extrovert should not sound dry.
3. **Education check**: Framed appropriately for the position?
4. **Cliché check**: Country-specific clichés removed?
5. **Completeness**: All required info included? (Salary, start date, reference number)
6. **Format check**: Photo yes/no, personal data, page format correct for country?
7. **Consistency**: Data identical across all documents?
8. **Humanizer**: Applied to ALL texts?
9. **Exclusion check**: No excluded industries/companies?
10. **Archetype check**: Does tone match the archetype?
    - School leaver: Not too adult, not too casual
    - Senior: Not defensive about age, concrete achievements
    - Career changer: Transfer narrative clear and convincing?
    - International: Visa/authorization addressed if needed?
11. **Exit narrative check**: If career gap or job loss, addressed in max 1 sentence
    without defensiveness?
12. **CV density check**: Too empty? Add content from school_activities/projects.
    Too full? Apply compression strategy.
13. **Security clearance check** (US only): If defense/aerospace, verify citizenship requirements.
14. **Work authorization check**: For international, verify authorization line is present.

---

## Output Order

1. Show requirements matching, get feedback
2. Create cover letter and provide as download
3. Create resume and provide as download
4. Output application email via `message_compose`
5. Output portal short message in chat (if relevant)

---

## Dependencies

- **docx skill** (`/mnt/skills/public/docx/SKILL.md`): For ALL documents
- **humanizer skill** (`/mnt/skills/user/humanizer/SKILL.md`): For all texts
- **Canva** (optional, MCP server): If user chooses Canva
