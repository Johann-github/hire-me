# Profile Schema

The file `profile.json` has the following structure:

```json
{
  "meta": {
    "created": "2026-03-16",
    "last_updated": "2026-03-16"
  },
  "personal": {
    "name": "Jane Doe",
    "address": {
      "street": "123 Main Street",
      "zip": "10001",
      "city": "New York",
      "country": "United States"
    },
    "email": "jane@example.com",
    "phone": "+1 555 123 4567",
    "date_of_birth": "1995-08-22",
    "place_of_birth": "Chicago",
    "nationality": "American",
    "marital_status": "single",
    "linkedin_url": "https://linkedin.com/in/janedoe",
    "github_url": "https://github.com/janedoe",
    "portfolio_url": null,
    "work_authorization": {
      "status": "US Citizen",
      "sponsorship_needed": false,
      "details": null
    }
  },
  "education": [
    {
      "period": { "from": "2013-09", "to": "2017-05" },
      "type": "Bachelor's",
      "degree": "B.Sc. Mechanical Engineering",
      "institution": "University of Michigan",
      "field": "Mechanical Engineering",
      "grade": "3.7 GPA",
      "details": "Focus on automation, senior project: robotic assembly line"
    }
  ],
  "school_activities": {
    "favorite_subjects": ["Physics", "Technology", "Mathematics"],
    "grades_highlight": "GPA 3.5 / Physics A / Technology A+",
    "clubs_and_projects": ["Robotics Club", "School First Aid Team"],
    "internships": [
      {
        "period": { "from": "2025-03", "to": "2025-03" },
        "company": "Mueller Heating GmbH",
        "city": "Gummersbach",
        "type": "School internship (2 weeks)",
        "tasks": ["Accompanied maintenance of heating systems", "Tool handling"]
      }
    ],
    "volunteer_work": ["Youth fire brigade since 2022"]
  },
  "certifications": [
    {
      "period": { "from": "2024-01", "to": "2024-03" },
      "name": "PMP Certification",
      "institution": "PMI",
      "details": "Project Management Professional"
    }
  ],
  "work_experience": [
    {
      "period": { "from": "2022-06", "to": "present" },
      "company": "Acme Corp",
      "city": "New York",
      "industry": "Manufacturing",
      "position": "Junior Project Manager",
      "tasks": [
        "Coordinating cross-functional project teams",
        "Budget and timeline management with MS Project",
        "Stakeholder communication and reporting"
      ],
      "achievements": [
        "Delivered $1.2M facility upgrade 3 weeks ahead of schedule"
      ]
    }
  ],
  "projects": [
    {
      "name": "ML Recommender System",
      "context": "University Senior Project",
      "period": { "from": "2024-09", "to": "2025-05" },
      "description": "Built a recommendation engine using collaborative filtering",
      "technologies": ["Python", "TensorFlow", "PostgreSQL"],
      "results": "92% accuracy on test dataset, presented at university symposium"
    }
  ],
  "skills": {
    "technical": [
      "MS Project",
      "Excel (advanced)",
      "SAP / ERP systems",
      "Technical drawings"
    ],
    "languages": [
      { "language": "English", "level": "Native" },
      { "language": "German", "level": "B2" }
    ],
    "drivers_license": "Class B"
  },
  "personality": {
    "communication": {
      "preference": "written",
      "team_vs_solo": "prefer solo",
      "presentation_comfort": "rather uncomfortable"
    },
    "work_style": {
      "structure_vs_flexible": "structured and planned",
      "detail_vs_bigpicture": "detail-oriented",
      "deadline_style": "early starter"
    },
    "strengths_own_words": [
      "Structured work approach",
      "Quick to understand technical contexts",
      "Thorough documentation"
    ],
    "colleagues_would_say": "Reliable, calm, gets things done properly",
    "challenges": [
      "Networking in large groups",
      "Impromptu presentations"
    ]
  },
  "career_context": {
    "reason_for_change": "Looking for new challenges after 3 years in current role",
    "career_narrative": "advancement",
    "gaps": []
  },
  "application_preferences": {
    "target_positions": ["Project Manager", "Project Coordinator"],
    "salary_expectation": {
      "amount": "65,000 - 75,000",
      "currency": "USD",
      "basis": "gross/year"
    },
    "earliest_start": "Subject to notice period",
    "location": {
      "preferred": "New York",
      "remote_ok": true,
      "hybrid_ok": true,
      "relocation_ok": false,
      "notes": null
    },
    "industry_exclusions": [],
    "company_exclusions": [],
    "default_target_country": "United States"
  }
}
```

## Field Descriptions

### personal

- `linkedin_url`: Standard for US/UK applications. Included in resume header.
- `github_url`: For tech applicants. Included in resume header.
- `portfolio_url`: For designers, creatives, frontend developers.
- `work_authorization.status`: Current visa/permit type or citizenship.
  Values: "US Citizen", "Permanent Resident", "H-1B Visa", "EU Citizen",
  "Work Permit", "Blue Card", or free text.
- `work_authorization.sponsorship_needed`: Boolean. Affects which jobs are realistic.
- `work_authorization.details`: Additional context ("H-1B valid through 2028",
  "Green card in process").

How work_authorization is used by country:
- US/UK: "Authorized to work" line in resume header
- DE: Usually not needed (EU citizens) or mentioned in cover letter
- Middle East: Nationality and visa status in CV

### education

Supported `type` values:
```
"Hauptschulabschluss" | "Realschulabschluss" | "Fachabitur" | "Abitur" |
"Vocational Training" | "Associate's" | "Bachelor's" | "B.Tech" | "B.Eng" |
"Master's" | "Diploma" | "Diplom (FH)" | "Diplom (Uni)" | "Staatsexamen" |
"MBA" | "PhD" | "Dr.-Ing." | "Certificate" | free text
```

- Array order is chronological (oldest first)
- In the CV, display is reverse-chronological (newest first)

### school_activities

For apprentice/school leaver applicants only (Archetype 1):

- `favorite_subjects`: Used to connect school to apprenticeship field
- `grades_highlight`: Only mention if above average or relevant to the field
- `clubs_and_projects`: Shows initiative and interests
- `internships`: Separate from work_experience to indicate school-mandated
- `volunteer_work`: Important for apprenticeship applications in DE

### projects

For career starters and tech applicants (Archetype 2):

- `context`: "University Senior Project", "Personal Project", "Hackathon", etc.
- `technologies`: Used for ATS keyword matching
- `results`: Measurable outcomes make projects credible

### career_context

Controls narrative framing for career transitions and gaps:

- `reason_for_change`: Free text explaining why the person is looking.
  Used in cover letter paragraph 1-2. Keep factual.
- `career_narrative`: Classifies the type of move. Determines archetype selection.
  Values: "career_changer" | "advancement" | "relocation" | "reentry" |
  "first_job" | "industry_exit" | null
- `gaps`: Array of employment gaps. Each gap gets a positive framing strategy.
  - `period`: When the gap occurred
  - `reason`: What happened (used for honest but positive framing)

### personality

See SKILL.md Step 1b for how these are collected (age-adaptive questions).

- `communication.preference`: "written", "verbal", or "both equally"
- `communication.team_vs_solo`: "prefer solo", "prefer team", or "mix of both"
- `communication.presentation_comfort`: "enjoy it", "fine when necessary",
  "rather uncomfortable", or "avoid if possible"
- `work_style.structure_vs_flexible`: "structured and planned",
  "flexible and spontaneous", or "depends on the situation"
- `work_style.detail_vs_bigpicture`: "detail-oriented", "big picture", or "both"
- `work_style.deadline_style`: "early starter", "deadline performer",
  or "evenly distributed"
- `strengths_own_words`: Free text, used for authentic phrasing
- `challenges`: Free text, determines what is NOT emphasized in applications

### application_preferences

- `industry_exclusions` and `company_exclusions`: Checked during job posting analysis.
- `default_target_country`: Determines default application format.
- `salary_expectation.currency`: Important for international applications.

## Optional Fields

The following fields can be `null` or omitted:
- `date_of_birth`, `place_of_birth`, `nationality`, `marital_status`
- `linkedin_url`, `github_url`, `portfolio_url`
- `work_authorization` (null if applying in home country)
- `school_activities` (only for Archetype 1)
- `projects` (only for Archetype 2 / tech applicants)
- `career_context` (null if straightforward application)
- `education[].grade`, `education[].details`
- `work_experience[].achievements`
- `skills.drivers_license`
