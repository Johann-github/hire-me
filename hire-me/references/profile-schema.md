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
    "marital_status": "single"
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
      "Impromptu presentations",
      "Cold calling / sales"
    ]
  },
  "application_preferences": {
    "target_positions": ["Junior Project Manager", "Project Coordinator"],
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
      "notes": "Fully remote acceptable within the US"
    },
    "industry_exclusions": ["Oil & Gas"],
    "company_exclusions": [],
    "default_target_country": "United States"
  }
}
```

## Field Descriptions

### personality

The personality analysis controls framing in all application texts:

- `communication.preference`: "written", "verbal", or "both equally"
- `communication.team_vs_solo`: "prefer solo", "prefer team", or "mix of both"
- `communication.presentation_comfort`: "enjoy it", "fine when necessary",
  "rather uncomfortable", or "avoid if possible"
- `work_style.structure_vs_flexible`: "structured and planned", "flexible and spontaneous",
  or "depends on the situation"
- `work_style.detail_vs_bigpicture`: "detail-oriented", "big picture", or "both"
- `work_style.deadline_style`: "early starter", "deadline performer", or "evenly distributed"
- `strengths_own_words`: Free text, used for authentic phrasing
- `challenges`: Free text, determines what is NOT emphasized

### education

- `type`: "High School", "Vocational Training", "Associate's", "Bachelor's", "Master's",
  "Diploma", "PhD", "Certificate", or free text
- Array order is chronological (oldest first)
- In the CV, display is reverse-chronological (newest first)

### application_preferences

- `industry_exclusions` and `company_exclusions`: Checked during job posting analysis.
  If matched, user is warned.
- `default_target_country`: Determines default application format. Can be overridden per application.
- `salary_expectation.currency`: Important for international applications (USD, EUR, GBP, etc.)

## Optional Fields

The following fields can be `null` or omitted:
- `date_of_birth`, `place_of_birth`, `nationality`, `marital_status` (country-dependent)
- `education[].grade`, `education[].details`
- `work_experience[].achievements`
- `skills.drivers_license`
- `application_preferences.location.notes`
