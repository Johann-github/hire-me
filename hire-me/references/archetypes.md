# Applicant Archetypes

After building the profile, classify the applicant into ONE primary archetype.
Each archetype has specific strategies for cover letter, CV, and framing.

---

## Archetype 1: School Leaver / Apprentice Applicant

**Indicators:** Age under 20, education is school diploma (Hauptschul-/Realschulabschluss/Abitur),
no or minimal work experience.

### CV Strategy
- Use school_activities section prominently: favorite subjects, grades, clubs, volunteer work
- Schulpraktikum/internship gets a full entry with tasks and learnings
- Add "Interests & Hobbies" section (important for apprenticeship applications in DE)
- CV will be short (1 page). This is EXPECTED and FINE. Do NOT pad with filler.
- For DE: "Anlagen: Lebenslauf, Zeugnisse, Praktikumsbescheinigung"

### Cover Letter Strategy
- Motivation and enthusiasm matter more than experience
- Connect school subjects to the apprenticeship field
- Mention the Praktikum with specific details
- Tone: respectful but not stiff. Authentic, not forced-mature.
- Personality framing: Lighter touch. "Ich arbeite gerne sorgfältig" not
  "Meine Kernkompetenz liegt in der präzisen Ausführung"

### Special Rules
- Personality questions use age-appropriate variants (see SKILL.md Step 1b)
- Humanizer: Light touch. Simple language is appropriate for this age.
- DO NOT use corporate language or jargon

---

## Archetype 2: Fresh Graduate / Career Starter

**Indicators:** Age 20-26, Bachelor's/Master's completed, 0-1 work positions,
internships and projects are the main experience.

### CV Strategy
- Education section ABOVE work experience (recent grad exception)
- Projects section with technologies and results (from profile.projects)
- Internships listed under work experience with full bullet points
- Skills section prominent (ATS keywords)
- For US: LinkedIn URL in header, GPA only if > 3.0
- GitHub/portfolio URL for tech roles

### Cover Letter Strategy
- Lead with relevant coursework/projects, not generic "eager to learn"
- Connect academic work to job requirements
- Personality drives the narrative:
  - Extrovert: teamwork stories, collaboration projects
  - Introvert: deep-work stories, independent research

### Special Rules
- Humanizer: Full process, watch for overly enthusiastic AI tone
- Education details get more space than for experienced applicants

---

## Archetype 3: Career Changer / Industry Switcher

**Indicators:** Applying for a role in a different industry/function than work history.
The profile's career_context.career_narrative should be "career_changer".

### CV Strategy
- Functional/hybrid format allowed: Group by SKILL AREA, not just chronology
- Each past role gets rewritten to emphasize TRANSFERABLE skills
- Add a "Profile/Summary" section at top explaining the transition
- Relevant skills from old field get premium placement

### Cover Letter Strategy
- Address the switch DIRECTLY in paragraph 1 or 2. Do not hide it.
- Use this structure: "What I bring FROM [old field] TO [new field]"
- The "why" matters: Why leave the old field? Why THIS new field? Be honest but positive.
- NEVER frame the old career as a failure. Frame it as foundation.
- career_context.reason_for_change feeds into this narrative

### Special Rules
- Transfer Match emphasis: Dedicate 60% of cover letter to transfer matches
- Humanizer: Full process, watch for generic transition language
- The unique combination IS the selling point. Find it.

---

## Archetype 4: Senior Professional (15+ years)

**Indicators:** 15+ years experience, leadership positions, extensive career history.

### CV Strategy
- COMPRESSION is key.
- Last 10-15 years: full detail with bullet points
- Earlier positions: 1-2 lines each, no bullets.
  Format: "2004-2012: Department Head Manufacturing, [Company], [City]"
- Achievements over tasks: "Increased EBIT by 30%" not "Responsible for P&L"
- Education at the bottom (unless PhD/Dr. is directly relevant)
- Skills section: Only leadership-relevant tools and methods, not basic software
- For DE: 2 pages is the HARD limit. Compress ruthlessly.

### Cover Letter Strategy
- Lead with the 2-3 most impressive achievements with numbers
- Do NOT list chronology. The CV does that.
- If personality = "uncomfortable with self-promotion": Use third-person framing:
  "Under my leadership, the plant..." instead of "I managed the plant..."
  "The result: 30% cost reduction" instead of "I saved 30% in costs"
- If there was a job loss: Address factually in 1 sentence.
  "After the acquisition by [X], the position was restructured."
  Then immediately pivot to "what I bring."

### Age Handling
- NEVER mention age as a topic, neither positive nor negative
- Date of birth in DE CV is standard and stays. Do NOT draw attention to it.
- Frame experience as ASSET without age-signaling:
  "Leadership experience in 4 positions with increasing responsibility"
  is better than "32 years of extensive experience"
- Avoid: "langjährig", "umfangreich", "tiefgreifend" (signals age without adding value)

### Special Rules
- Humanizer: Focus on removing corporate jargon, keep formal tone
- CV density check is critical: Must fit 2 pages (DE) or 1-2 pages (US)

---

## Archetype 5: International Applicant

**Indicators:** Applying in a country different from where education/work was obtained.
Visa or work authorization is relevant.

### CV Strategy
- work_authorization section in profile: Always check and include
- For US/UK: Add "Authorized to work in [country]" or
  "[Visa type], sponsorship [needed/not needed]" as a line in the resume header
- For US: NEVER include nationality, photo, DOB
- International degrees: Add equivalency note if not obvious
  (e.g., "B.Tech (equivalent to B.S.)")
- Language skills: List relevant levels, omit irrelevant ones
  (German A2 is irrelevant for a US application unless company has German operations)

### Cover Letter Strategy
- Do NOT overexplain the international background unless directly relevant
- If visa is an issue: Address availability to work, not the visa bureaucracy
- Frame international experience as perspective advantage, not as complexity

### Security Clearance Warning (US)
For defense/aerospace companies (BAE Systems, Lockheed Martin, Raytheon,
Northrop Grumman, L3Harris, etc.):
- Check if posting requires "US Citizenship" or "Security Clearance"
- If yes: WARN the user immediately
- Non-US-citizens cannot obtain most security clearances
- Suggest alternative positions at the same company without clearance requirement

### Special Rules
- Humanizer: Full process, technical terms fine
- Work authorization check is mandatory before generating documents
