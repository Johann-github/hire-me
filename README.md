# hire-me

A Claude skill that creates complete job application packages: cover letters, resumes/CVs, application emails, and portal messages.

## Features

- **Profile System**: Fill in once, reuse for every application. Import from existing resume/CV supported.
- **Applicant Archetypes**: Automatically classifies you (school leaver, fresh graduate, career changer, senior professional, international applicant) and adapts strategy accordingly.
- **Personality Analysis**: Structured self-assessment with age-adaptive questions. Controls framing in all texts so they actually sound like you.
- **Job Posting Analysis**: Paste a URL and the skill extracts requirements, matches them against your profile, and identifies your unique selling points.
- **International Formats**: Full support for DE, AT, CH, US, UK, FR, ES, IT, NL, Scandinavia, JP, AU/NZ, Middle East, and more.
- **Canva Integration**: Optionally create application documents through Canva instead of Word. Recommended for creative fields, .docx recommended for strict format compliance.
- **Application Photo**: Upload your photo, use a placeholder, or skip it entirely.
- **Career Gap Handling**: Honest, non-defensive framing for job losses, career changes, parental leave, and other gaps.
- **Humanizer**: All texts are checked for AI patterns and rewritten to sound natural. Intensity adapts to the archetype.
- **All outputs as .docx**: Everything is editable. No locked PDFs.

## Installation

### Option 1: Download the .skill file
1. Download `hire-me.skill` from the [latest release](../../releases/latest)
2. In Claude, go to Settings > Skills and upload the file

### Option 2: Manual installation
Copy the `hire-me/` folder to your Claude skills directory.

## File Structure

```
hire-me/
├── SKILL.md                         # Main instructions (read by Claude)
└── references/
    ├── profile-schema.md            # JSON schema for the applicant profile
    ├── country-formats.md           # Country-specific application formats
    └── archetypes.md                # Applicant archetype strategies
```

## Applicant Archetypes

The skill recognizes five applicant types and adapts its strategy:

| Archetype | Who | Key Strategy |
|---|---|---|
| School Leaver | Under 20, applying for apprenticeships | Motivation over experience, school activities prominent |
| Fresh Graduate | Recent degree, 0-1 jobs | Education first, projects and internships featured |
| Career Changer | Switching industries | 60% of cover letter on transferable skills |
| Senior Professional | 15+ years, leadership roles | Compression, achievements with numbers, no age signaling |
| International | Applying abroad, visa relevant | Work authorization handling, degree equivalency |

## Dependencies

- **docx skill** (built-in): For creating all Word documents
- [**humanizer skill**](https://github.com/blader/humanizer) (user skill): For rewriting all texts to sound human
- **Canva** (optional, MCP server): If you choose Canva as creation tool

## Usage

Just tell Claude:

- "I want to apply for this job: [URL]"
- "Write me a cover letter for [position]"
- "Tailor my resume for this posting"
- "Help me apply at [company]"

The skill guides you through the entire process.

## How It Works

1. **Profile**: Enter your data once or import from an existing CV. Includes personality analysis.
2. **Archetype Classification**: Figures out what kind of applicant you are, picks the right strategy.
3. **Job Analysis**: Fetches the posting, extracts requirements, checks for deal-breakers (security clearance, visa issues), shows the match.
4. **Document Generation**: Cover letter, resume, email, portal message. Tailored to the job, formatted for the target country, adapted to your archetype.
5. **Quality Checks**: 14 checks including page count, personality consistency, cliché removal, work authorization, and archetype-appropriate tone.

## Contributing

Pull requests welcome. Useful contributions:

- Add support for a new country format in `references/country-formats.md`
- Add a new archetype in `references/archetypes.md`
- Improve transfer match examples in `SKILL.md`
- Report bugs or suggest improvements via Issues

## License

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) - Free for personal use. Commercial use is not permitted.
