# hire-me

A Claude skill that creates complete job application packages: cover letters, resumes/CVs, application emails, and portal messages.

## Features

- **Profile System**: Fill in once, reuse for every application. Import from existing resume/CV supported.
- **Personality Analysis**: Structured self-assessment that controls framing in all texts. Introverts get different language than extroverts, automatically matched to job requirements.
- **Job Posting Analysis**: Paste a URL and the skill extracts requirements, matches them against your profile, and identifies your unique selling points.
- **International Formats**: Full support for DE, AT, CH, US, UK, FR, ES, IT, NL, Scandinavia, JP, AU/NZ, Middle East, and more. Auto-detects the right format based on target country.
- **Canva Integration**: Optionally create application documents through Canva instead of Word.
- **Application Photo**: Upload your photo, use a placeholder, or skip it entirely.
- **Humanizer**: All texts are automatically checked for AI patterns and rewritten to sound natural.
- **All outputs as .docx**: Everything is editable. No locked PDFs.

## Installation

### Option 1: Download the .skill file
1. Download `hire-me.skill` from the [Releases](../../releases) tab
2. In Claude, go to Settings > Skills and upload the file

### Option 2: Manual installation
Copy the `hire-me/` folder to your Claude skills directory.

## File Structure

```
hire-me/
├── SKILL.md                        # Main instructions (read by Claude)
└── references/
    ├── profile-schema.md           # JSON schema for the applicant profile
    └── country-formats.md          # Country-specific application formats
```

## Dependencies

This skill uses other Claude skills:

- **docx skill** (built-in): For creating all Word documents
- **humanizer skill** (user skill): For rewriting all texts to sound human
- **Canva** (optional, MCP server): If you choose Canva as creation tool

## Usage

Just tell Claude:

- "I want to apply for this job: [URL]"
- "Write me a cover letter for [position]"
- "Tailor my resume for this posting"
- "Help me apply at [company]"

The skill guides you through the entire process.

## How It Works

1. **Profile**: You enter your data once (or import from an existing CV). Includes a personality analysis that shapes how your application sounds.
2. **Job Analysis**: The skill fetches the job posting, extracts requirements, and shows you how your profile matches.
3. **Document Generation**: Creates cover letter, resume, email, and portal message, all tailored to the specific job and formatted for the target country.
4. **Quality Checks**: Verifies page count, consistency, cliché-free writing, and country-appropriate formatting.

## Contributing

Pull requests welcome. If you want to add support for a new country format, edit `references/country-formats.md` and add the country's specifications.

## License

MIT
